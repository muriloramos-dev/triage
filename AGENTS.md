# AGENTS.md

Instruções para agentes de IA que trabalham neste repositório.

## Projeto
`triage`: backend Spring Boot (`backend/`) e app Flutter (`app/`).
Leia `docs/architecture.md` e `docs/adr/` antes de propor mudanças.

## Regras
- Mudanças pequenas, um assunto por commit; mensagens no formato Conventional Commits.
- Todo código novo de regra de negócio vem com teste.
- Nunca commitar segredos (`.env`, tokens, chaves).
- Decisões de arquitetura novas viram um ADR em `docs/adr/`.
- Não usar dados nem credenciais de empregadores ou terceiros.

## Validação
O código gerado por IA é revisado por uma pessoa e validado por testes e CI
antes do merge.
