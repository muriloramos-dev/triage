# Arquitetura

```
GitHub / Jira --webhook--> API --> tabela de eventos (Postgres)
                                         |
                                  worker (SKIP LOCKED)
                          dedup -> prioridade -> resumo IA
                                         |
                       Postgres <--------+--> Push (FCM) + API REST --> App Flutter
```

## Componentes

- **Ingestão:** endpoints de webhook; valida a assinatura (HMAC) e grava o evento bruto.
- **Processamento:** worker que consome eventos, deduplica, aplica regras de prioridade e cria itens da inbox.
- **API REST:** inbox, filtros, marcar como lido/resolvido.
- **Notificações:** push via FCM para itens urgentes, com agrupamento de ruído.
- **Resumo diário:** gerado por IA a partir dos itens do dia, atrás de uma interface para ser testável sem a API real.

## Prioridade (rascunho)

1. CI falhou em PR meu
2. Review solicitado a mim
3. Menção direta
4. Comentário de bot (ruído, agrupado)

## Decisões

Veja [`docs/adr/`](adr/).

## Fora do MVP

Jira (fase 2), Slack, regras customizáveis, múltiplos times.
