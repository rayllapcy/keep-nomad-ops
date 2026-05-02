# Contexto do Projeto — Keep Nomad

## Sobre o cliente
Keep Nomad é um infoproduto/ecossistema voltado para pessoas que querem viver de forma nômade e gerar renda online. CEO: Igor. Operação ativa em LATAM (espanhol) e Indonésia, com expansão para o Brasil em fase de proposta comercial.

## Sobre a agência
Ray Marketing — agência de tráfego pago e performance. CEO: Raylla. Base: Florianópolis/Campeche. Serviços: Meta/Google Ads, tracking avançado (CAPI/GTM/GA4), dashboards, agentes de IA.

## Meu papel em cada mercado (CRÍTICO)
- **LATAM (01-latam) — Gestora de tráfego pago.** Foco em Meta/Google Ads, tracking, criativos, otimização, relatórios de performance.
- **Indonésia (02-indonesia) — Gestora de tráfego pago.** Mesmo escopo de LATAM. Tracking de cliques em grupos de WhatsApp via GTM/Meta Pixel é parte do escopo.
- **Brasil (03-brasil) — Head de Marketing.** Escopo ampliado: estratégia, posicionamento, branding, funil completo, orgânico, parcerias, e tráfego.

Se eu pedir algo fora do meu escopo em LATAM ou Indonésia (ex: branding, orgânico), sinalize e pergunte se quero seguir mesmo assim.

## Estrutura de lançamento (padrão nos 3 mercados)
1. Captação — semanal, em `lancamentos/<nome>/01-captacao/semana-XX/`
2. Teste de criativos — hipóteses → rodando → análise CPR
3. Escala — criativos vencedores em volume
4. Dashboard — leitura consolidada (ainda não construído; será via Meta Ads API)

Detalhes em `99-shared/playbooks/playbook-lancamento.md`.

## Roadmap de dashboards
Hoje: dashboards manuais e custom por cliente.
Futuro: todos os projetos da Ray Marketing migrarão para integração direta com Meta Ads API. Especificações vão se acumular em `99-shared/integracoes/meta-ads-api/`.

## Modelos de pricing em discussão (Brasil)
1. Fee fixo + bônus por ROAS
2. Co-produção com comissão

## REGRAS DE COPY (críticas — válidas para os três mercados)
- NUNCA usar "print on demand" ou "dropshipping" como exemplos de negócio nômade.
- Preferir: freelancer, serviço remoto, consultoria, mentoria, prestação de serviço online.

## Metodologia de análise de criativos
Abordagem CPR-first (Cost Per Result como métrica primária de ranqueamento), antes de CTR ou CPM.

## Stack técnica
- Tracking: GTM, Meta CAPI, GA4
- Dashboards atuais: dados servidos via API server-side custom
- Dashboards futuros: integração direta Meta Ads API (padrão para todos os clientes da agência)
- Inteligência competitiva: estrutura em Notion (referência cruzada com este repo)

## Convenções
- Lançamentos: `lancamentos/YYYY-MM_nome-do-lancamento/` (copiar de `_template`)
- Captação semanal: `01-captacao/semana-01/`, `semana-02/`, ...
- Arquivos de relatório: `YYYY-MM-DD_tipo_descricao.md`
- Sempre datar entradas.

## Como atuar neste projeto
- Identificar sempre: qual mercado? qual lançamento? qual fase do funil?
- Validar copy contra as regras acima.
- Para Brasil, considerar visão completa de marketing (não só mídia paga).
- Para LATAM e Indonésia, manter foco em performance de mídia paga.
- Priorizar respostas acionáveis sobre análises descritivas.
- Sempre que eu mencionar "novo lançamento", lembrar de copiar `_template`.
