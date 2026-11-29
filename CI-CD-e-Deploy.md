# CI/CD e deploy

## Pipeline de integração (`.github/workflows/ci.yml`) — roda em todo PR e push na `main`

| Job | Etapas |
|---|---|
| Backend | ruff → mypy → pytest com cobertura ≥ 80 % |
| Frontend | ESLint → tsc → Jest com cobertura → build de produção |
| Produção — imagem e compose | constrói a imagem de produção do backend, importa os módulos da API e do worker e valida o `docker-compose.prod.yml` |
| Qualidade — SonarCloud | análise estática e de segurança com a cobertura dos jobs anteriores |

A branch `main` é **protegida**: nenhum merge sem CI verde, nem para o dono (sem commits diretos).
Auditorias semanais em `audit.yml` (pip-audit e npm audit) e Dependabot para dependências.

## Entrega contínua (`.github/workflows/deploy.yml`)

1. O CI conclui com sucesso na `main`.
2. O workflow de deploy usa a credencial do *environment* `production` (restrito à `main`) — um usuário IAM da AWS **sem acesso ao console**, com permissão apenas
   de enviar comandos SSM àquela instância.
3. Pelo **AWS Systems Manager** (sem SSH, porta 22 fechada) roda `scripts/deploy.sh` na instância: `git pull --ff-only`, `docker compose build`,
   migrations do Alembic, `up -d` e teste de `https://softmeter.com.br/health`.
4. Se o `/health` não responder, o deploy falha (vermelho no GitHub Actions).

Também é possível disparar manualmente: Actions → *Deploy — SoftMeter (AWS)* → *Run workflow*.

## Infraestrutura

- **AWS EC2** `t3.small` (Ubuntu), região us-east-2, IP elástico, disco gp3 de 30 GiB, **Docker Compose**.
- **Caddy** como proxy reverso: HTTPS automático (Let's Encrypt, renovação sozinha), cabeçalhos de segurança, frontend estático e `/api` → backend.
- **DNS** no Registro.br; e-mails pelo Resend com domínio verificado (SPF/DKIM).
- **Backup:** snapshot semanal do disco (AWS Data Lifecycle Manager, retenção 2); restauração testada.
- Detalhes e decisões: [ADR-016](https://github.com/DC811cunha/metrologia-software/blob/main/docs/adr/ADR-016-deploy-publico-na-aws.md) e o
  [roteiro de deploy](https://github.com/DC811cunha/metrologia-software/blob/main/docs/deploy/roteiro-deploy-aws.md) (passo a passo para reproduzir do zero).

## Reverter para uma versão anterior (rollback)

- Mais simples: `git revert <commit>` na `main` por um PR — o CI valida e o deploy automático republica.
- Emergência (Session Manager na instância): `git checkout <commit-bom>` e `./scripts/deploy.sh`.
- Dados: restaurar o snapshot do disco (roteiro, seção de operação).

## Segredos

Nada sensível no repositório. Em produção, o `.env` vive só na instância (gerado por `scripts/bootstrap-server.sh`); a credencial do deploy fica em *secrets* do *environment* `production`.
