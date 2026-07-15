# ADR-001: Padrão Outbox em MySQL para propagação de eventos de webhook

## Status

Aceito

## Contexto

O Sistema de Webhooks de Notificação de Pedidos precisa notificar sistemas externos (clientes B2B) sempre que o status de um pedido muda, sem impactar a transação de negócio que já existe em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`). Essa transação atualiza `orders`, insere em `order_status_history` e ajusta `stock_quantity` de produtos — é uma transação com múltiplas escritas que já é considerada "pesada" pelo time.

Disparar a chamada HTTP para o cliente de forma síncrona, dentro dessa mesma transação, foi descartado logo no início da discussão: se o endpoint do cliente estiver lento ou fora do ar, a mudança de status trava, e não há como fazer rollback de uma mudança de status já aceita apenas porque uma notificação externa falhou.

A equipe também considerou um mecanismo de fila externa (ex.: Redis Streams), mas descartou por ser um time pequeno sem necessidade de operar infraestrutura adicional só para esta feature.

A alternativa escolhida foi o padrão outbox: registrar o evento a ser publicado em uma tabela (`webhook_outbox`) dentro da **mesma transação SQL** que já altera o pedido. Um processo separado (worker) lê essa tabela de forma assíncrona e faz a entrega HTTP. Isso garante que evento e mudança de status nascem e morrem juntos: se a transação principal falhar, nada é publicado; se ela for bem-sucedida, o evento fica garantido na tabela para ser processado.

## Decisão

Implementar o padrão Transactional Outbox usando o próprio banco MySQL já utilizado pela aplicação (via Prisma), sem introduzir um novo componente de infraestrutura (fila, broker, stream).

Dentro de `OrderService.changeStatus`, no mesmo `tx` (`Prisma.TransactionClient`) que já atualiza `orders` e `order_status_history`, o módulo de webhooks insere um registro na tabela `webhook_outbox` através de uma função `publishWebhookEvent(tx, order, fromStatus, toStatus)`. Se essa inserção falhar, toda a transação sofre rollback — inclusive a mudança de status.

A tabela `webhook_outbox` terá índice em `status` (`pending`/`processing`/`failed`/`delivered`) e em `created_at`, para permitir que o worker leia eficientemente apenas os eventos pendentes mais antigos em lotes pequenos.

## Alternativas Consideradas

1. **Chamada HTTP síncrona dentro da transação de `changeStatus`** — descartada porque um cliente lento ou indisponível bloquearia a mudança de status de outros pedidos, e não há como reverter uma mudança de status já efetivada só porque a notificação falhou.
2. **Fila/stream externo (Redis Streams ou similar)** — descartada por exigir infraestrutura adicional (subir e operar um cluster) que o time pequeno não tem capacidade de manter só para esta feature; o MySQL já existente resolve sem custo operacional extra.
3. **Trigger de banco de dados para notificar o worker** — avaliada e descartada (ver [ADR-002](./ADR-002-worker-processo-separado-polling.md)) por não haver mecanismo nativo do MySQL equivalente a `LISTEN`/`NOTIFY` do Postgres.

## Consequências

**Positivas**
- Garantia forte de consistência: evento e mudança de estado do pedido são atômicos (mesma transação), eliminando a classe de bug "status mudou mas ninguém foi avisado".
- Nenhuma infraestrutura nova para operar — usa o MySQL e o Prisma client já existentes no projeto (`prisma/schema.prisma`, `src/config/database.ts`).
- Modelo simples de entender e depurar: o estado de cada evento é uma linha visível em uma tabela SQL.

**Negativas**
- Introduz acoplamento entre o schema de `orders` e o módulo de webhooks: `OrderService.changeStatus` passa a depender de uma função do módulo de webhooks.
- Consultas na outbox competem por recursos do mesmo banco relacional que serve o tráfego principal da aplicação; em alto volume, isso exige atenção a índices e a rotina de arquivamento das linhas já entregues (explicitamente fora do escopo desta feature, conforme discutido às [09:08]).
- Não é um mecanismo de mensageria "pronto para uso" (sem recursos como particionamento nativo ou consumidores concorrentes) — trade-off aceito em troca de simplicidade operacional.

## Fontes

- Transcrição: [09:03]–[09:08] (Larissa, Bruno, Diego) — discussão síncrono vs. outbox vs. fila externa.
- Código: `src/modules/orders/order.service.ts` (método `changeStatus`), `prisma/schema.prisma`.
