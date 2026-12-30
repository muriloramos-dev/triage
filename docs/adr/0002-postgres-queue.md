# ADR 0002: Fila de eventos em Postgres

- **Status:** aceito

## Contexto
É preciso processar webhooks de forma assíncrona, sem perder eventos.

## Decisão
Tabela de eventos no Postgres consumida por workers com `SELECT ... FOR UPDATE SKIP LOCKED`.

## Motivos
- Uma peça de infraestrutura a menos para operar.
- Transação única entre gravar o evento e criar o item da inbox.
- Volume do MVP é baixo.

## Alternativas descartadas
- **RabbitMQ / SQS:** mais robustos em escala, mas desnecessários no MVP.

## Consequências
Reavaliar se o volume crescer ou se vários consumidores independentes forem necessários.
