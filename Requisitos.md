# Requisitos

A especificação completa (cenários, casos de borda e critérios de sucesso) está em
[`specs/001-softmeter-plataforma-mvp/spec.md`](https://github.com/DC811cunha/metrologia-software/blob/main/specs/001-softmeter-plataforma-mvp/spec.md);
os contratos da API em [`contracts/`](https://github.com/DC811cunha/metrologia-software/tree/main/specs/001-softmeter-plataforma-mvp/contracts).
A proposta original está na [RFC-001](https://github.com/DC811cunha/metrologia-software/blob/main/docs/rfc/RFC-001-SoftMeter-Avaliacao.md).

## Histórias de usuário

| # | História | Prioridade |
|---|---|---|
| US1 | Cadastrar um repositório do GitHub e executar a análise automática | P1 |
| US2 | Ver as métricas em um dashboard de *gauges* metrológicos (Conforme / Condicional / Não-Conforme) | P1 |
| US3 | Consultar o histórico de análises e a tendência de cada métrica | P2 |
| US4 | Gerar um relatório técnico em PDF de uma análise | P2 |
| US5 | Autenticar-se (cadastro, login, logout) | P3 |
| US6 | Recuperar a senha por e-mail | P3 |
| US7 | Página inicial pública de apresentação | P3 |

## Fluxos de negócio completos (mínimo exigido: 3)

1. **Cadastro → análise → dashboard:** o usuário cadastra a URL de um repositório; o sistema valida a linguagem, baixa o código, calcula as 6 métricas
   (de forma síncrona ou, se o repositório é grande, pela fila Celery) e mostra o resultado nos *gauges*.
2. **Histórico → tendência → relatório PDF:** cada análise é um registro histórico; o usuário compara execuções no gráfico de tendência e gera o laudo em PDF.
3. **Recuperação de senha:** o usuário pede o link, recebe o e-mail (Resend, domínio próprio), redefine a senha e todas as sessões antigas são encerradas.

## Requisitos funcionais (resumo)

- **FR-001/002/015** — cadastrar repositórios do GitHub, validar linguagem suportada (Python, JavaScript, TypeScript) e impedir duplicidade.
- **FR-003/004/005** — disparar análise por ação explícita, calcular as 6 métricas e classificar cada uma contra limites fixos do catálogo.
- **FR-006/007/008** — dashboard em *gauges*, histórico persistido e tendência.
- **FR-009** — relatório PDF com resumo interpretativo, tabela de métricas e fórmula/fonte bibliográfica.
- **FR-010/011/018** — autenticação obrigatória, isolamento total dos dados por usuário, revogação de sessão no servidor.
- **FR-014/022/023** — falhas (repositório inacessível, cota do GitHub) registradas com motivo; no máximo uma análise em andamento por repositório.
- **FR-016/024** — recuperação de senha por e-mail, com resposta idêntica para e-mail existente ou não.
- **FR-020/021** — exclusão de repositório em cascata (inclui os PDFs) e limites de custo e de abuso (rate limit, tamanho, tempo).
- **FR-025** — agregação das métricas que evita distorção por arquivos triviais (ADR-015).

## Requisitos não funcionais

- **Segurança:** bcrypt, JWT de curta duração, cookie HttpOnly/Secure, HTTPS com HSTS, rate limit, configuração de produção que se recusa a iniciar com padrões inseguros.
- **Desempenho:** análises longas vão para fila; limites de tempo (300 s), de tamanho e de arquivos por análise.
- **Qualidade:** cobertura ≥ 80 % exigida pelo CI (backend 96 %, frontend 79 %), análise estática no SonarCloud.
- **Acessibilidade e privacidade:** ver [Conformidade](Conformidade).
