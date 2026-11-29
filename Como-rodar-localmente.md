# Como rodar localmente

Pré-requisitos: **Docker Desktop** (Compose v2) e Git. Nada mais precisa ser instalado na máquina.

```bash
git clone https://github.com/DC811cunha/metrologia-software.git
cd metrologia-software
cp .env.example .env            # valores de desenvolvimento já funcionam; GITHUB_TOKEN é opcional (aumenta a cota da API do GitHub)
docker compose up --build -d    # banco, Redis, backend, worker e frontend
docker compose exec backend alembic upgrade head   # cria as tabelas
```

Depois do último comando:

| O quê | Endereço |
|---|---|
| Frontend (Vite, hot reload) | http://localhost:3000 |
| API | http://localhost:3001 — documentação interativa em http://localhost:3001/docs |
| Health check | http://localhost:3001/health |

## Variáveis de ambiente

O arquivo [`.env.example`](https://github.com/DC811cunha/metrologia-software/blob/main/.env.example) lista todas: `ENVIRONMENT`, `DATABASE_URL`, `REDIS_URL`, `GITHUB_TOKEN`,
`RESEND_API_KEY`, `EMAIL_FROM`, `FRONTEND_URL`, `JWT_SECRET`, `JWT_REFRESH_SECRET`, expirações dos tokens, `RATE_LIMIT_*` e `COOKIE_SECURE`.
Sem `RESEND_API_KEY`, o link de recuperação de senha é apenas registrado no log do backend (útil em desenvolvimento).
Em produção, com `ENVIRONMENT=production`, a aplicação **recusa iniciar** se algum segredo estiver com valor padrão (ADR-007).

## Rodar os testes

```bash
# backend (dentro do container)
docker compose exec backend pytest --cov=app --cov-report=term-missing

# frontend
cd src/frontend && npm ci && npm test            # Jest com cobertura

# ponta a ponta (Playwright, com a stack de desenvolvimento no ar)
cd tests/e2e && npm install && npx playwright install --with-deps chromium && npm test
```

## Estrutura do repositório

```
src/backend/    FastAPI (app/), migrations (alembic/), testes (tests/unit, tests/integration)
src/frontend/   React + TypeScript (src/), testes Jest (tests/)
tests/e2e/      Playwright
docs/           ADRs, C4, RFC, deploy, observabilidade, conformidade
specs/          especificação, plano, contratos da API e tarefas
scripts/        deploy.sh e bootstrap-server.sh (produção)
deploy/         Caddyfile
```

## Ambientes

| | Desenvolvimento | Produção |
|---|---|---|
| Compose | `docker-compose.yml` | `docker-compose.prod.yml` |
| Frontend | Vite com hot reload | Build estático servido pelo Caddy |
| Backend | `--reload`, código montado por volume | Imagem imutável, usuário sem root |
| Credenciais | Padrões de desenvolvimento | Obrigatórias por variável de ambiente |
| Exposição | Portas 3000 e 3001 | Apenas 80/443, com HTTPS automático |
