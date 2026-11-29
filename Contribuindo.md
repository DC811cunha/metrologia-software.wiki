# Contribuindo

O guia completo está em [`CONTRIBUTING.md`](https://github.com/DC811cunha/metrologia-software/blob/main/CONTRIBUTING.md). Em resumo:

1. **Nunca** faça commit direto na `main` (protegida, vale até para o dono). Crie uma branch: `git checkout -b tipo/descricao-curta`.
2. Escreva o teste antes do código (TDD) e rode a suíte local (ver [Como rodar localmente](Como-rodar-localmente)).
3. Abra um **Pull Request**; o CI (lint, tipos, testes com cobertura, imagem de produção, SonarCloud) precisa estar verde.
4. O PR é revisado por outra pessoa (revisão por pares) antes do merge; comentários viram ajustes no mesmo PR.
5. Depois do merge na `main`, o deploy para produção acontece sozinho (ver [CI/CD e deploy](CI-CD-e-Deploy)).

**Mensagens de commit:** prefixo convencional (`feat:`, `fix:`, `docs:`, `chore:`, `test:`) e a explicação do *porquê* no corpo.

**Tarefas e issues:** as tarefas do projeto estão em [`specs/001-softmeter-plataforma-mvp/tasks.md`](https://github.com/DC811cunha/metrologia-software/blob/main/specs/001-softmeter-plataforma-mvp/tasks.md);
bugs e melhorias entram como *issues* do GitHub.
