# SoftMeter — Wiki

**Metrologia de Software**: plataforma web que mede a qualidade de repositórios do GitHub com 6 métricas objetivas
(Complexidade Ciclomática, LOC, Índice de Manutenibilidade, Cobertura de Testes, Acoplamento e Duplicação), compara cada valor com limites
de especificação, exibe o resultado em *gauges* de estilo metrológico, guarda o histórico e gera laudos em PDF.

- 🌐 **Aplicação em produção:** https://softmeter.com.br
- 💻 **Repositório:** https://github.com/DC811cunha/metrologia-software
- 👤 **Autor:** Diego Cunha — Trabalho de Portfólio / TCC, Católica SC

## Índice

| Página | Conteúdo |
|---|---|
| [Requisitos](Requisitos) | Histórias de usuário, requisitos funcionais e fluxos de negócio |
| [Arquitetura](Arquitetura) | Diagramas C4 (contexto, contêineres), fluxo de uma requisição, modelo de dados |
| [Decisões de arquitetura](Decisoes-de-Arquitetura) | Índice dos 17 ADRs e do porquê de cada escolha |
| [Como rodar localmente](Como-rodar-localmente) | Passo a passo do ambiente de desenvolvimento |
| [Testes e qualidade](Testes-e-Qualidade) | Estratégia de testes (TDD), cobertura, SonarCloud |
| [CI/CD e deploy](CI-CD-e-Deploy) | Pipeline, deploy automático na AWS, rollback |
| [Observabilidade](Observabilidade) | Monitoramento, alarmes, logs e resposta a alertas |
| [Conformidade](Conformidade) | LGPD, acessibilidade, licenças e segurança (OWASP) |
| [Contribuindo](Contribuindo) | Fluxo de branches, PRs e revisão |

## Visão rápida da stack

| Camada | Tecnologia |
|---|---|
| Frontend | React 18 + TypeScript + Vite + Tailwind CSS |
| Backend | Python 3.12 + FastAPI + SQLAlchemy + Alembic |
| Análise assíncrona | Celery + Redis |
| Banco de dados | PostgreSQL |
| Motor de métricas | Radon (Python) + tree-sitter (JavaScript/TypeScript) |
| Relatórios | ReportLab (PDF) |
| Infraestrutura | AWS EC2 + Docker Compose + Caddy (HTTPS automático) |
| Observabilidade | Prometheus + Grafana, CloudWatch, monitoramento externo agendado |
| CI/CD | GitHub Actions + AWS Systems Manager |
| Qualidade | SonarCloud, pytest, Jest, Playwright, ruff, mypy, ESLint |
