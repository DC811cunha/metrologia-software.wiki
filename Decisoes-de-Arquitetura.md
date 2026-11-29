# Decisões de arquitetura (ADRs)

Cada decisão relevante tem um *Architecture Decision Record* no repositório, com contexto, alternativas e consequências:
[`docs/adr/`](https://github.com/DC811cunha/metrologia-software/tree/main/docs/adr).

| ADR | Decisão |
|---|---|
| [001](https://github.com/DC811cunha/metrologia-software/blob/main/docs/adr/ADR-001-stack-tecnologica.md) | Escolha da stack tecnológica |
| [002](https://github.com/DC811cunha/metrologia-software/blob/main/docs/adr/ADR-002-modelo-de-dados.md) | Modelo de dados relacional inspirado em metrologia industrial |
| [003](https://github.com/DC811cunha/metrologia-software/blob/main/docs/adr/ADR-003-stack-backend-fastapi.md) | Pivô do backend (Node) para FastAPI/Python e motor de análise assíncrono |
| [004](https://github.com/DC811cunha/metrologia-software/blob/main/docs/adr/ADR-004-cobertura-via-artifact-ci.md) | Leitura da cobertura de testes via *artifact* do GitHub Actions |
| [005](https://github.com/DC811cunha/metrologia-software/blob/main/docs/adr/ADR-005-recuperacao-de-senha-via-email.md) | Recuperação de senha por e-mail transacional (Resend) |
| [006](https://github.com/DC811cunha/metrologia-software/blob/main/docs/adr/ADR-006-revogacao-de-sessao-e-limite-de-senha.md) | Revogação de sessão por versão de token e limite de senha em bytes |
| [007](https://github.com/DC811cunha/metrologia-software/blob/main/docs/adr/ADR-007-configuracao-segura-de-producao.md) | Configuração segura de produção (recusar iniciar com padrões inseguros) |
| [008](https://github.com/DC811cunha/metrologia-software/blob/main/docs/adr/ADR-008-rate-limit-e-limite-de-corpo.md) | Rate limit compartilhado e limite real do corpo da requisição |
| [009](https://github.com/DC811cunha/metrologia-software/blob/main/docs/adr/ADR-009-limites-de-custo-da-analise.md) | Limites de custo ao baixar e analisar repositórios de terceiros |
| [010](https://github.com/DC811cunha/metrologia-software/blob/main/docs/adr/ADR-010-corretude-das-metricas.md) | Corretude das métricas: acoplamento, duplicação e LOC |
| [011](https://github.com/DC811cunha/metrologia-software/blob/main/docs/adr/ADR-011-escopo-dos-arquivos-analisados.md) | Escopo dos arquivos analisados e escolha da cobertura |
| [012](https://github.com/DC811cunha/metrologia-software/blob/main/docs/adr/ADR-012-monorepo-e-escopo-visivel.md) | Suporte a monorepo e escopo da medição visível |
| [013](https://github.com/DC811cunha/metrologia-software/blob/main/docs/adr/ADR-013-erros-temporarios-do-github.md) | Erros temporários do GitHub (cota esgotada e indisponibilidade) |
| [014](https://github.com/DC811cunha/metrologia-software/blob/main/docs/adr/ADR-014-nome-canonico-do-repositorio.md) | Nome canônico do repositório e detecção de troca de dono do nome |
| [015](https://github.com/DC811cunha/metrologia-software/blob/main/docs/adr/ADR-015-escopo-contextual-acoplamento-indefinido-e-mi-ponderado.md) | Pastas ambíguas por contexto, acoplamento indefinido e MI ponderado |
| [016](https://github.com/DC811cunha/metrologia-software/blob/main/docs/adr/ADR-016-deploy-publico-na-aws.md) | Deploy público na AWS: servidor único, Caddy e entrega contínua por SSM |
| [017](https://github.com/DC811cunha/metrologia-software/blob/main/docs/adr/ADR-017-observabilidade-prometheus-grafana.md) | Observabilidade com Prometheus e Grafana, sem exposição de portas |

## Escolhas de stack em uma tabela

| Necessidade | Escolha | Alternativa descartada | Motivo |
|---|---|---|---|
| API | FastAPI | Express (Node) | Bibliotecas de análise (Radon, tree-sitter) em Python; tipagem e OpenAPI nativos (ADR-003) |
| Banco | PostgreSQL | SQLite | Concorrência, índice único parcial, uso em produção (SQLite é vedado pelo Playbook) |
| Tarefas longas | Celery + Redis | Processar na requisição | Análises de repositórios grandes não podem prender a API (ADR-003, ADR-009) |
| Hospedagem | AWS EC2 + Docker Compose | Vercel/Netlify/Render | Controle total da arquitetura (exigência do Playbook) e custo previsível (ADR-016) |
| Deploy | GitHub Actions + AWS SSM | SSH/FTP | Deploy manual por SSH é vedado; SSM não abre a porta 22 (ADR-016) |
| E-mail | Resend com domínio próprio | SMTP próprio | Entregabilidade (SPF/DKIM) sem operar servidor de e-mail (ADR-005) |
