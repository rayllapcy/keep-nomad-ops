# keep-nomad-ops

Repositório central de operação da **Keep Nomad** (CEO: Igor) — infoproduto/ecossistema voltado a quem quer viver de forma nômade e gerar renda online. Operado pela **Ray Marketing** (CEO: Raylla).

## Mercados e meu papel

| Mercado | Pasta | Meu papel |
|---|---|---|
| LATAM (espanhol) | `01-latam/` | Gestora de tráfego pago |
| Indonésia | `02-indonesia/` | Gestora de tráfego pago |
| Brasil | `03-brasil/` | Head de Marketing (escopo ampliado) |

- **LATAM e Indonésia:** foco em Meta/Google Ads, tracking, criativos, otimização e relatórios de performance.
- **Brasil:** estratégia, posicionamento, branding, funil completo, orgânico, parcerias e tráfego.

## Estrutura de lançamento (padrão nos 3 mercados)

Cada lançamento vive em `lancamentos/<nome>/` e segue 4 fases:

1. **Captação** (semanal) — `01-captacao/semana-XX/`
2. **Teste de criativos** — `02-teste-criativos/` (hipoteses, criativos-rodando, analise-cpr)
3. **Escala** — `03-escala/` (vencedores, estrutura, otimizações diárias)
4. **Dashboard** — `04-dashboard/` (futuro: integração Meta Ads API)

Detalhes em [`99-shared/playbooks/playbook-lancamento.md`](99-shared/playbooks/playbook-lancamento.md).

## Convenção de nomenclatura

- Novo lançamento: copiar `_template/` e renomear para `YYYY-MM_nome-do-lancamento/`
- Captação semanal: `semana-01/`, `semana-02/`, ...
- Relatórios: `YYYY-MM-DD_tipo_descricao.md`
- Sempre datar entradas.

## Pasta compartilhada

`99-shared/` reúne briefings, benchmarks, playbooks e specs de integrações (ex.: Meta Ads API) usados em todos os mercados.
