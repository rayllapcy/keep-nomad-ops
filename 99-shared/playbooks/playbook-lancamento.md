# Playbook de Lançamento — Keep Nomad

Este playbook descreve o fluxo padrão de lançamento aplicado nos três mercados (LATAM, Indonésia, Brasil). Cada lançamento é uma cópia da pasta `_template/` dentro de `lancamentos/` do mercado correspondente.

## Como criar um novo lançamento

1. Vá até `<mercado>/lancamentos/`.
2. Copie a pasta `_template/` e renomeie para `YYYY-MM_nome-do-lancamento/`
   (ex.: `2026-05_nomade-pro`).
3. Mantenha intacta a estrutura interna das 4 fases.
4. Comece preenchendo `01-captacao/semana-01/`.

## As 4 fases

### 1. Captação (semanal) — `01-captacao/`
Roda em ciclos semanais. Cada semana tem sua própria subpasta (`semana-01/`, `semana-02/`, ...).
Conteúdo típico:
- Volume de leads por canal/campanha
- CPL por canal
- Origem dos leads (UTMs, tracking)
- Aprendizados e ajustes para a semana seguinte

### 2. Teste de criativos — `02-teste-criativos/`
Subdividido em 3 etapas sequenciais:
- **`hipoteses/`** — frameworks de copy, ângulos, dores, promessas, formatos a testar.
- **`criativos-rodando/`** — criativos atualmente em veiculação, agrupados por hipótese.
- **`analise-cpr/`** — leitura por **CPR (Cost Per Result)** como métrica primária. CTR e CPM são secundárias. Vencedores migram para a fase de escala.

### 3. Escala — `03-escala/`
- **`criativos-vencedores/`** — assets aprovados na fase de teste.
- **`estrutura-campanhas/`** — arquitetura de CBO/ABO, públicos, orçamentos, regras de duplicação.
- **`otimizacoes-diarias/`** — log diário de ajustes, cortes e novos lances.

### 4. Dashboard — `04-dashboard/`
Ainda não construído. Receberá futuramente os dados consolidados do lançamento via integração direta com a **Meta Ads API**. Esse modelo será o padrão para todos os clientes da Ray Marketing — specs ficam em `99-shared/integracoes/meta-ads-api/`.

Por enquanto, manter aqui:
- Notas sobre o que será integrado
- Mockups de visualizações desejadas
- Especificações técnicas conforme forem definidas

## Regras transversais

- **Copy:** nunca usar "print on demand" nem "dropshipping" como exemplos de negócio nômade. Preferir freelancer, serviço remoto, consultoria, mentoria, prestação de serviço online.
- **Datar tudo:** arquivos de relatório seguem `YYYY-MM-DD_tipo_descricao.md`.
- **CPR-first:** ranqueamento de criativos sempre começa por CPR.
