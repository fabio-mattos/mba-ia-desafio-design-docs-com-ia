# ADR-007: UUID como identificador dos eventos da outbox

## Status

Aceito

## Contexto

Ao modelar a tabela `webhook_outbox`, era necessário decidir o tipo de identificador primário de cada evento: um inteiro auto incremental (mais compacto, sequencial) ou um UUID (não sequencial, mais custoso em índice, mas consistente com o padrão já usado no restante do schema). Todas as entidades atuais do projeto (`User`, `Customer`, `Product`, `Order`, `OrderItem`, `OrderStatusHistory`) usam `id String @id @default(uuid()) @db.Char(36)` como chave primária (ver `prisma/schema.prisma`).

Esse mesmo identificador de evento é reutilizado como o valor do header `X-Event-Id` (ver [ADR-005](./ADR-005-garantia-at-least-once-event-id.md)), usado pelo cliente para deduplicação — portanto precisa ser globalmente único e gerado no momento da inserção do evento.

## Decisão

O identificador primário de cada linha da `webhook_outbox` é um **UUID**, gerado no momento da inserção do evento (mesmo padrão `@default(uuid())` já usado pelo Prisma no restante do schema). Esse mesmo UUID é o valor enviado no header `X-Event-Id` em toda tentativa de entrega daquele evento.

## Alternativas Consideradas

1. **Inteiro auto incremental** — avaliado por ser mais compacto e sequencial (potencialmente mais eficiente para índices e para leitura ordenada por `id`), mas descartado para manter consistência com o padrão de identificadores já estabelecido em todo o restante do schema (`prisma/schema.prisma`), evitando misturar duas convenções de chave primária no mesmo projeto.

## Consequências

**Positivas**
- Consistência total com o padrão de identificadores já usado por todas as demais entidades do projeto — nenhuma exceção a explicar ou documentar.
- O mesmo valor gerado como chave primária pode ser reutilizado diretamente como `X-Event-Id`, sem necessidade de um campo separado só para esse fim.
- UUID não vaza informação sobre volume total de eventos gerados (diferente de um contador sequencial exposto externamente).

**Negativas**
- Índices em `Char(36)` são mais custosos em espaço e desempenho de busca do que um inteiro auto incremental equivalente, especialmente em tabelas de alto volume como a outbox.
- Ordenação por `id` não reflete ordem cronológica de inserção (por isso o worker ordena por `created_at`, não por `id` — ver [ADR-002](./ADR-002-worker-processo-separado-polling.md)).

## Fontes

- Transcrição: [09:51] (Diego, Larissa) — "prefere id auto incremental ou UUID?" / "UUID, segue o padrão do resto do projeto. Tudo é uuid."
- Código: `prisma/schema.prisma` (todas as entidades usam `@id @default(uuid()) @db.Char(36)`).
