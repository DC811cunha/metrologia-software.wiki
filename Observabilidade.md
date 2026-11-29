# Observabilidade

Resumo; o documento completo, mantido junto ao código, é
[`docs/observabilidade.md`](https://github.com/DC811cunha/metrologia-software/blob/main/docs/observabilidade.md).

| Camada | O que observa | Ferramenta | Aviso |
|---|---|---|---|
| Disponibilidade externa | Site, `/health` e validade do certificado HTTPS (a cada 30 min, de fora da AWS) | Workflow `monitoramento.yml` (GitHub Actions) | E-mail do GitHub + aba Actions |
| Comportamento da aplicação | Requisições, latência p50/p95/p99 e erros por rota; análises por status, fila do Celery, usuários e repositórios; memória e CPU do processo | **Prometheus + Grafana** no servidor (ADR-017), painel em `/grafana/` com login | Painel (consulta sob demanda) |
| Saúde da máquina | Falha de verificação de status da instância | **AWS CloudWatch** (alarme) → SNS | E-mail do dono |
| Saúde dos serviços | `healthcheck` do Postgres e do Redis; `restart: unless-stopped` | Docker Compose | Reinício automático |
| Pós-deploy | `/health` precisa responder | `scripts/deploy.sh` | Deploy vermelho |
| Custos | Gasto real > 85 % / > 100 % e previsão > 100 % de US$ 25/mês | AWS Budgets | E-mail do dono |
| Código | Bugs, vulnerabilidades, duplicação, cobertura | **SonarCloud**, pip-audit, npm audit, Dependabot | Checks do PR |

## Prometheus + Grafana

- A API expõe `GET /metrics` (HTTP por rota + análises por status, usuários, repositórios, relatórios e tamanho da fila), **só na rede interna** do Compose.
- O **Prometheus** coleta a cada 30 s e guarda 7 dias; o **Grafana** carrega o painel **"SoftMeter — Visão geral"** e o datasource a partir de arquivos versionados (`deploy/monitoring/`).
- **Acesso:** https://softmeter.com.br/grafana/ — login obrigatório, sem cadastro livre nem acesso anônimo; a senha de `admin` é gerada no servidor e nunca aparece em logs ou no repositório.
- **Isolamento:** Prometheus e `/metrics` não são alcançáveis pela internet; cada container tem teto de 256 MiB.
- Decisão e alternativas: [ADR-017](https://github.com/DC811cunha/metrologia-software/blob/main/docs/adr/ADR-017-observabilidade-prometheus-grafana.md).

**Logs:** `logging` do Python no backend e no worker; falhas de análise gravadas no banco (`motivo_falha`) e mostradas ao usuário;
rotação dos logs dos containers (10 MB × 3). Leitura em produção sem SSH: Session Manager → `docker compose -f docker-compose.prod.yml logs backend`.

**Evolução planejada:** alertas por e-mail no Grafana, `node-exporter` (memória e disco do servidor) e logs estruturados em JSON.
