# ADR 0001: Spring Boot no backend

- **Status:** aceito

## Contexto
O backend recebe webhooks, processa eventos de forma assíncrona e expõe uma API
REST para o app.

## Decisão
Spring Boot (Java).

## Motivos
- Amplamente usado no mercado.
- Domínio prévio do autor, o que reduz risco de prazo.
- Ecossistema maduro para segurança (OAuth), persistência e testes.

## Alternativas descartadas
- **Rust (axum):** diferencial interessante, mas aumenta o risco de prazo.

## Consequências
Boa produtividade e contratação; consumo de memória maior que uma stack nativa.
