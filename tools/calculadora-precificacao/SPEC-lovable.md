Crie um SaaS em português do Brasil chamado "Precificação Clínica": calculadora de preço de consultas e procedimentos para clínicas médicas e consultórios. Público: médico gestor e secretária, sem formação em contabilidade. Rigor financeiro por baixo, interface muito simples por cima.

## Stack e dados
- Lovable Cloud / Supabase: Auth (e-mail e senha + link mágico), Postgres com RLS em todas as tabelas.
- Multi-clínica: um usuário pode pertencer a várias clínicas; cada clínica tem papéis "gestor" (edita tudo, convida membros) e "secretaria" (usa simulador, salva preços, não altera custos fixos nem impostos).
- Tabelas:
  - clinics (id, nome, created_by, created_at)
  - clinic_members (clinic_id, user_id, role: 'gestor'|'secretaria')
  - clinic_settings (clinic_id PK, custos_fixos jsonb [{nome, valor}], salas, dias_mes, horas_dia, ocupacao_pct, regime 'simples'|'lp'|'custom', anexo 'auto'|'3'|'5', rbt12, folha12, iss_pct, equiparacao_hospitalar bool, aliquota_custom_pct, mix jsonb {pix,deb,cred,parc}, taxa_debito_pct, taxa_credito_pct, acrescimo_parcela_pct, parcelas_media, modo_taxa 'mix'|'pior', validacao jsonb {itens: bool[6], data, por}, updated_at, updated_by)
  - procedures (id, clinic_id, nome, tempo_sala_min, retorno bool, retorno_min, retorno_pct, repasse_tipo 'fixo'|'pct', repasse_valor, margem_pct, preco_tabela, created_at, updated_at)
  - procedure_materials (id, procedure_id, nome, custo_embalagem, qtd_embalagem, qtd_usada)
  - price_snapshots (id, procedure_id, clinic_id, preco_sugerido, preco_minimo, custo_direto, aliquota_efetiva, taxa_pagamento, premissas jsonb, created_by, created_at) — histórico gravado toda vez que alguém clica "Salvar preço"
  - insurance_checks (id, clinic_id, procedure_id, convenio_nome, valor_pago, glosa_pct, prazo_dias, juros_am_pct, qtd_mes, created_at)
- RLS: só membros da clínica leem/escrevem dados dela; clinic_settings só gestor altera. Nenhum dado de paciente é armazenado (LGPD).

## Motor de cálculo (módulo TypeScript puro, src/lib/pricing.ts, com testes unitários Vitest)
Percentuais guardados como número (6 = 6%).
1. Custos fixos F = soma dos custos.
2. Minutos disponíveis = salas × dias × horas × 60. Minutos produtivos = disponíveis × ocupação. Custo/min = F ÷ produtivos (0 se produtivos = 0).
3. Alíquota efetiva:
   - Simples (LC 123/2006, redação LC 155/2016), tabelas [limite RBT12, alíquota nominal, parcela a deduzir]:
     Anexo III: [180000, 6%, 0], [360000, 11,2%, 9360], [720000, 13,5%, 17640], [1800000, 16%, 35640], [3600000, 21%, 125640], [4800000, 33%, 648000]
     Anexo V: [180000, 15,5%, 0], [360000, 18%, 4500], [720000, 19,5%, 9900], [1800000, 20,5%, 17100], [3600000, 23%, 62100], [4800000, 30,5%, 540000]
     Fator R = folha12 ÷ rbt12. Anexo automático: III se Fator R ≥ 28%, senão V; sem dados, usar V (conservador).
     Efetiva = (rbt12 × nominal − dedução) ÷ rbt12; se rbt12 = 0, efetiva = nominal da faixa 1.
     Avisos: Fator R entre 25% e 31% (perto do limite); Anexo III forçado com Fator R < 28%; rbt12 > 3,6 mi (ISS fora do DAS); rbt12 > 4,8 mi (fora do Simples).
   - Lucro Presumido: presunção IRPJ 32% (8% com equiparação hospitalar), CSLL 32% (12% com equiparação). IRPJ = 15% × presunção; CSLL = 9% × presunção; PIS 0,65%; COFINS 3%; ISS informado. Adicional IRPJ = max(0, presunçãoIRPJ × (rbt12/12) − 20000) × 10% ÷ (rbt12/12).
   - Personalizado: valor digitado.
4. Taxa de pagamento: tDeb, tCred, tParc = tCred + (parcelas_media − 1) × acréscimo. Mix = (deb×tDeb + cred×tCred + parc×tParc) ÷ (soma do mix); PIX = 0. Pior caso = max(tDeb, tCred, tParc). Usar mix ou pior conforme modo_taxa.
5. Insumos: Σ custo_embalagem ÷ qtd_embalagem × qtd_usada (ignorar item com qtd_embalagem 0).
6. Sala = tempo × custo/min. Retorno = retorno_min × custo/min × retorno_pct (se retorno ativo).
7. Custos diretos CD = sala + retorno + insumos + repasse fixo.
8. Markup divisor: Preço = CD ÷ (1 − (impostos + taxa pagamento + repasse% + margem)). Se divisor ≤ 0,001: erro "impossível precificar" explicando a soma dos percentuais.
9. Preço mínimo = CD ÷ (1 − (impostos + taxa + repasse%)).
10. Preço de tabela arredondado para cima: < 100 → múltiplo de 5; < 1000 → múltiplo de 10; senão múltiplo de 50.
11. Composição (soma = preço): sala+retorno, insumos, repasse (fixo + % × preço), impostos+taxas ((impostos+taxa) × preço), lucro (margem × preço).
12. Simulador de desconto: P = preço de tabela; R = P × (1 − desconto); taxa = 0 (PIX), tDeb (débito) ou tCred + (n−1) × acréscimo (crédito em n parcelas). Lucro = R − impostos×R − taxa×R − repasse%×R − CD. Mostrar desconto máximo sem prejuízo = 1 − CD ÷ ((1 − impostos − taxa − repasse%) × P) e mantendo a meta (subtrair margem no denominador). Valor da parcela = R ÷ n.
13. Convênio: V pago, glosa g, prazo d dias, juros i ao mês. fv = 1 ÷ (1+i)^(d/30). Recebido = V(1−g). Custo do prazo = recebido × (1 − fv). Impostos sobre V (conservador). Repasse% sobre recebido. Resultado = recebido − custo prazo − impostos − repasse% × recebido − CD. Valor mínimo do plano = CD ÷ ((1−g)(fv − repasse%) − impostos); para a meta, subtrair margem no denominador. Impacto mensal = resultado × qtd/mês.
Testes obrigatórios (exemplo): custos fixos 21.200; 3 salas, 22 dias, 9 h, 70% → custo/min ≈ R$ 0,8498. Simples automático com rbt12 1.080.000 e folha12 324.000 → Anexo III, faixa 4, efetiva 12,70%. Mix 40/15/25/20 com débito 1,5%, crédito 3,5%, acréscimo 1,4%, 3 parcelas → 2,36%. Procedimento 40 min, retorno 20 min × 30%, insumos R$ 20,60, repasse fixo R$ 300, margem 20% → CD R$ 359,69; preço R$ 553,88; mínimo R$ 423,46. Lucro Presumido sem equiparação, ISS 3%, rbt12 1.080.000 → 15,31%.

## Interface
- Visual clínico moderno: branco, cinza claro, azul-petróleo (#0b4c57 / #0b5a66) dominante, verde-esmeralda (#0c8f66) para lucro e status ok, âmbar e vermelho para alertas. Tipografia Manrope (títulos e números) + Inter (texto). Modo claro e escuro.
- Linguagem simples, sem jargão: perguntas como "De cada 10 horários na agenda, quantos são realmente atendidos?". Ícone (?) com tooltip educativo e exemplo real em cada campo.
- Fluxo em 3 abas/passos: 1) Estrutura da clínica (custos fixos com soma automática, capacidade com slider de ocupação padrão 70% e cards de horas disponíveis/atendidas, custo por hora e por minuto; impostos com regime, faturamento 12m, folha 12m, anexo e memória da alíquota efetiva; "Como os pacientes pagam?" com mix e taxas; checklist "Validar com a contabilidade" com 6 itens, data, responsável e botão que gera mensagem pronta para a contabilidade). 2) Procedimento (nome, tempo de sala, retorno gratuito com % que volta, tabela dinâmica de insumos com custo por uso calculado, repasse fixo ou %). 3) Preço e simulações (slider de margem 0–50% padrão 20% com faixa colorida: até 10% arriscada, 15–35% saudável, acima alta; abas Composição do preço com memória de cálculo, Desconto e parcelamento, Validador de convênio).
- Painel de resultado fixo à direita (barra fixa embaixo no celular): preço ideal grande, preço arredondado para tabela, preço mínimo, custo direto, gráfico de rosca "para onde vai cada real" (5 fatias) com legenda R$ e %, alertas (prejuízo, percentuais acima de 80%, premissas não validadas).
- Lista de procedimentos da clínica com busca, duplicar, excluir e histórico de preços (price_snapshots) em gráfico de linha simples.
- Botões: "Carregar exemplo de clínica" (dados fictícios acima), "Limpar dados" (com confirmação), "Exportar ficha técnica" (página de impressão limpa / PDF com preço, composição, insumos, premissas, status de validação e data).
- Onboarding: após cadastro, criar a primeira clínica e oferecer carregar o exemplo.
- Totalmente responsivo; inputs de 16px, alvos de toque de 44px, formato monetário pt-BR (R$ 1.234,56).

Comece pelo motor de cálculo com testes, depois banco + RLS, depois as telas.
