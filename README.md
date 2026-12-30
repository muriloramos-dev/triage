# triage

Caixa de entrada única do que precisa da sua atenção no trabalho.
Backend em **Spring Boot** e app mobile em **Flutter**.

> Status: em planejamento. Veja [`docs/architecture.md`](docs/architecture.md).

## Problema

Tarefas, pedidos de review, falhas de CI e menções chegam em ferramentas
diferentes. O `triage` recebe esses eventos, filtra o ruído, prioriza e avisa
no celular só o que importa.

## Escopo do MVP

- Login com GitHub (OAuth)
- Webhooks do GitHub (PR com review pedido, check de CI, menção), com assinatura validada
- Inbox priorizada no app, com lido/resolvido e link para abrir a origem
- Push para itens urgentes (FCM)
- Regras de prioridade simples
- Resumo diário gerado por IA

Fase 2: integração com Jira (usando um projeto Jira do próprio `triage`).

## Dogfooding

O projeto é gerenciado com as mesmas ferramentas que ele integra: o repositório
usa GitHub Actions e, na fase 2, as tarefas ficam num projeto Jira de teste. O
`triage` recebe os eventos do próprio desenvolvimento.

## Stack

| Camada | Tecnologia |
|---|---|
| Backend | Spring Boot (Java), Postgres |
| App | Flutter, Drift (SQLite) para offline |
| Push | Firebase Cloud Messaging |
| IA | API da Anthropic (atrás de uma interface) |
| CI | GitHub Actions |

## Estrutura

```
backend/   API Spring Boot
app/       app Flutter
docs/      arquitetura e ADRs
```

## Como a IA é usada

Veja [`AGENTS.md`](AGENTS.md) e a seção "Como usei IA" em `docs/ai-usage.md`.
