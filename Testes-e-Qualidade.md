# Testes e qualidade

## Estratégia

O desenvolvimento segue **TDD**: o teste que descreve a regra é escrito antes da implementação, e o CI barra qualquer PR que derrube a cobertura ou os testes.

| Nível | Ferramenta | Onde | O que cobre |
|---|---|---|---|
| Unitário (backend) | pytest | `src/backend/tests/unit/` | Cálculo das métricas, catálogo, conformidade, segurança (JWT/bcrypt), rate limit, PDF, e-mail, configuração segura |
| Integração (backend) | pytest + `TestClient` do FastAPI (banco SQLite **em memória**, só nos testes) | `src/backend/tests/integration/` | Rotas da API de ponta a ponta: autenticação, isolamento de dados entre usuários, repositórios, análises, relatórios, concorrência |
| Unitário/componente (frontend) | Jest + Testing Library | `src/frontend/tests/` | Páginas, componentes (gauge, gráfico de tendência), fluxos de formulário |
| Ponta a ponta | Playwright | `tests/e2e/` | Login, cadastro + análise, dashboard, histórico, exclusão, relatório PDF — pela interface real |

> **Sobre o banco nos testes:** os testes do backend rodam contra SQLite em memória (rápido e isolado; chaves estrangeiras ligadas para se comportar como o Postgres).
> A aplicação em si (desenvolvimento e produção) usa **PostgreSQL**; ele é exercitado pelos testes E2E (Playwright, contra a stack real) e pelas migrations do Alembic aplicadas em todo deploy.

## Cobertura (meta do Playbook para Web Apps: 75 % backend / 25 % frontend)

| Parte | Cobertura medida (SonarCloud) | Mínimo exigido pelo CI |
|---|---|---|
| Backend | **96 %** | 80 % (`pytest --cov-fail-under=80`) |
| Frontend | **79 %** | 80 % de linhas/instruções (`coverageThreshold` do Jest) |
| Projeto | **87,5 %** | — |

O relatório local sai com `pytest --cov=app --cov-report=term-missing` e `npm test` (Jest já gera a cobertura).

## Qualidade estática e segurança

- **SonarCloud** em todo PR (quality gate obrigatório) — https://sonarcloud.io/project/overview?id=DC811cunha_metrologia-software
- **ruff** (lint) e **mypy** (tipos) no backend; **ESLint** e **tsc** no frontend.
- **pip-audit** e **npm audit** semanais, mais **Dependabot** para atualizações (com exclusões documentadas para migrações grandes adiadas).
- Cada PR roda o job que **constrói a imagem de produção** e valida o `docker-compose.prod.yml`.

## Casos de teste que merecem destaque

- `test_data_isolation.py` — um usuário nunca acessa repositórios, análises ou relatórios de outro (404).
- `test_concurrent_analyses.py` — duas análises simultâneas do mesmo repositório: só uma é criada (índice único parcial no banco).
- `test_metric_correctness.py` — as métricas contra valores conhecidos (corretude, ADR-010).
- `test_security_middleware.py` / `test_rate_limit.py` — limite de corpo e de requisições.
