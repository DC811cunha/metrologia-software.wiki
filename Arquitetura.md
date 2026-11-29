# Arquitetura

Estilo: **cliente-servidor em camadas** (SPA React + API REST FastAPI), com processamento assíncrono por fila.
A versão detalhada, em texto, está em
[`docs/architecture/C4-diagramas.md`](https://github.com/DC811cunha/metrologia-software/blob/main/docs/architecture/C4-diagramas.md).

## C4 — Nível 1: Contexto

```mermaid
flowchart LR
    U([Usuário<br/>desenvolvedor / gestor]) -->|HTTPS| S[SoftMeter<br/>softmeter.com.br]
    S -->|API pública<br/>download do código e cobertura| G[(GitHub)]
    S -->|e-mail de recuperação<br/>de senha| R[(Resend)]
```

## C4 — Nível 2: Contêineres (produção)

```mermaid
flowchart TB
    U([Navegador]) -->|HTTPS 443| W
    subgraph EC2["AWS EC2 — Docker Compose (rede interna)"]
        W["web — Caddy<br/>HTTPS automático + frontend estático"]
        B["backend — FastAPI / Uvicorn"]
        K["celery-worker<br/>análise assíncrona"]
        D[("PostgreSQL")]
        Q[("Redis<br/>fila + rate limit")]
        W -->|/api, /health| B
        W -->|/grafana, login| GF["grafana<br/>painéis"]
        GF --> PM["prometheus<br/>métricas, 7 dias"]
        PM -->|/metrics, rede interna| B
        B --> D
        B -->|enfileira| Q
        Q --> K
        K --> D
    end
    B -->|API| G[(GitHub)]
    K -->|download| G
    B -->|e-mail| R[(Resend)]
```

Só o Caddy publica portas (80/443). Postgres, Redis, Prometheus e a API ficam acessíveis apenas na rede interna do Compose; o Grafana só é alcançado pelo Caddy, com login.

## C4 — Nível 3: Componentes do backend (`src/backend/app/`)

| Pacote | Responsabilidade |
|---|---|
| `api/` | Rotas HTTP: `auth`, `repositories`, `analyses`, `reports` |
| `core/` | Configuração, segurança (JWT/bcrypt), dependências (usuário atual), rate limit, Celery |
| `models/` + `schemas/` | Tabelas SQLAlchemy e validação Pydantic de entrada/saída |
| `services/` | Regras de negócio: execução da análise, GitHub, e-mail, PDF, conformidade, tendência |
| `analysis/` | Motor de métricas (CC, LOC, MI, cobertura, acoplamento, duplicação) e catálogo de limites |
| `workers/` | Tarefas Celery (análise e e-mail) |
| `core/metrics.py` | Endpoint `/metrics` (Prometheus): HTTP por rota, contagens de negócio e fila |

## Fluxo de uma análise

```mermaid
sequenceDiagram
    participant N as Navegador (React)
    participant A as API (FastAPI)
    participant DB as PostgreSQL
    participant GH as GitHub
    participant Q as Redis/Celery
    N->>A: POST /api/v1/analyses (Bearer)
    A->>A: valida o token e a posse do repositório
    A->>DB: cria Analysis (pendente) — índice único evita duplicidade
    A->>GH: tamanho do repositório
    alt repositório pequeno
        A->>GH: baixa e extrai o código
        A->>A: calcula as 6 métricas e classifica
        A->>DB: persiste medições (concluída)
        A-->>N: 200 + resultado
    else repositório grande
        A->>Q: enfileira a tarefa
        A-->>N: 202 (o front consulta o status)
        Q->>GH: worker baixa o código
        Q->>DB: persiste o resultado
    end
```

## Modelo de dados

`users` 1—N `repositories` 1—N `analyses` 1—N `measurements` (uma por métrica) · `reports` (PDF, liga usuário, repositório e análise) ·
`password_reset_tokens` (apenas o hash do token). Detalhes: [ADR-002](https://github.com/DC811cunha/metrologia-software/blob/main/docs/adr/ADR-002-modelo-de-dados.md)
e [`data-model.md`](https://github.com/DC811cunha/metrologia-software/blob/main/specs/001-softmeter-plataforma-mvp/data-model.md). As alterações de esquema são versionadas com **Alembic**
(`src/backend/alembic/versions/`).

## Frontend (`src/frontend/src/`)

`pages/` (telas e rotas), `components/` (UI reutilizável: *gauge*, gráfico de tendência, botões, alertas), `services/` (cliente HTTP com renovação
automática do token), `conformity.ts` e `metricsCatalog.ts` (regras de exibição). Rotas privadas passam por `ProtectedRoute`.
