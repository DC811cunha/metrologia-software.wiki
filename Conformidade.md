# Conformidade

Resumo; o documento completo é [`docs/conformidade.md`](https://github.com/DC811cunha/metrologia-software/blob/main/docs/conformidade.md).

## LGPD (Lei 13.709/2018)
- **Dados tratados:** e-mail e senha (somente o **hash bcrypt**), URLs de repositórios públicos, resultados de análise e PDFs do próprio usuário; um único cookie estritamente necessário (sessão).
- **Segurança:** HTTPS/HSTS, JWT de 15 min com revogação, rate limit, resposta idêntica para e-mail existente ou não, token de recuperação guardado como hash (60 min, uso único), configuração de produção que recusa segredos padrão.
- **Direitos do titular:** o usuário vê seus dados no painel e exclui repositórios (cascata, inclusive os arquivos PDF). Exclusão total da conta: pedido ao responsável (limite declarado da versão acadêmica).
- **Operadores:** AWS (us-east-2), Resend (e-mail) e GitHub (API pública, sem dados do usuário).

## Acessibilidade (WCAG 2.1)
`lang="pt-BR"`, navegação semântica com rótulos, foco visível, rótulos nos campos e botões, mensagens de erro/carregamento em todas as telas, layout responsivo.
Auditoria formal com leitor de tela: evolução futura.

## Licenças
Projeto sob **MIT**; dependências de código aberto com versões fixadas; atualização e auditoria automáticas (Dependabot, pip-audit, npm audit).

## OWASP Top 10
Mapeamento completo risco a risco em [`docs/conformidade.md`](https://github.com/DC811cunha/metrologia-software/blob/main/docs/conformidade.md#4-desenvolvimento-seguro--owasp-top-10) (controle de acesso por posse, bcrypt/JWT, ORM parametrizado, ADRs de segurança, dependências auditadas, pipeline como única via de deploy).
