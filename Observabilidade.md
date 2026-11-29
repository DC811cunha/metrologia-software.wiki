# Observabilidade

Resumo; o documento completo, mantido junto ao código, é
[`docs/observabilidade.md`](https://github.com/DC811cunha/metrologia-software/blob/main/docs/observabilidade.md).

| Camada | O que observa | Ferramenta | Aviso |
|---|---|---|---|
| Disponibilidade externa | Site, `/health` e validade do certificado HTTPS (a cada 30 min, de fora da AWS) | Workflow `monitoramento.yml` (GitHub Actions) | E-mail do GitHub + aba Actions |
| Saúde da máquina | Falha de verificação de status da instância | **AWS CloudWatch** (alarme) → SNS | E-mail do dono |
| Saúde dos serviços | `healthcheck` do Postgres e do Redis; `restart: unless-stopped` | Docker Compose | Reinício automático |
| Pós-deploy | `/health` precisa responder | `scripts/deploy.sh` | Deploy vermelho |
| Custos | Gasto real > 85 % / > 100 % e previsão > 100 % de US$ 25/mês | AWS Budgets | E-mail do dono |
| Código | Bugs, vulnerabilidades, duplicação, cobertura | **SonarCloud**, pip-audit, npm audit, Dependabot | Checks do PR |

**Logs:** `logging` do Python no backend e no worker; falhas de análise gravadas no banco (`motivo_falha`) e mostradas ao usuário;
rotação dos logs dos containers (10 MB × 3). Leitura em produção sem SSH: Session Manager → `docker compose -f docker-compose.prod.yml logs backend`.

**Evolução planejada:** métricas de aplicação com Prometheus + Grafana, agente do CloudWatch para memória/disco e logs estruturados em JSON.
