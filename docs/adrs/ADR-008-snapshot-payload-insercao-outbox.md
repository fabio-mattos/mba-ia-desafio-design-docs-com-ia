# ADR-008: Snapshot do payload no momento da inserção na outbox

## Status

Aceito

## Contexto

Ao inserir um evento na `webhook_outbox`, era preciso decidir se a linha guarda apenas uma referência (`order_id`) e o payload de notificação é renderizado somente na hora do envio pelo worker, ou se o payload já é montado e persistido ("congelado") no momento da inserção do evento, dentro da mesma transação de `changeStatus`.

Renderizar sob demanda parece mais simples à primeira vista, mas cria uma inconsistência: entre o momento em que o status mudou e o momento em que o worker efetivamente processa o evento (podem se passar minutos ou até horas, em cenário de retry — ver [ADR-003](./ADR-003-retry-backoff-exponencial-dlq.md)), o pedido pode ter sofrido novas mudanças. Um payload renderizado tardiamente refletiria o estado *atual* do pedido, não o estado no instante da transição que originou aquele evento específico.

## Decisão

O payload do evento é **montado e persistido ("snapshot") no momento da inserção na `webhook_outbox`**, dentro da mesma transação que altera o status do pedido (`OrderService.changeStatus`). O worker, ao processar o evento, envia o payload exatamente como foi gravado — sem re-consultar o estado atual do pedido.

## Alternativas Consideradas

1. **Guardar apenas `order_id` e renderizar o payload no momento do envio** — descartada porque, se o pedido sofrer novas mudanças entre a inserção do evento e o processamento pelo worker (cenário plausível em caso de retry com backoff de até 12h), o payload enviado refletiria um estado diferente daquele que efetivamente motivou aquela notificação, criando inconsistências difíceis de depurar do lado do cliente.

## Consequências

**Positivas**
- Cada evento entregue reflete fielmente o estado do pedido no instante exato da transição de status que o originou, mesmo que o pedido tenha mudado (ou mudado várias vezes) depois.
- Elimina uma classe de bugs de "condição de corrida" entre o estado atual do pedido e o conteúdo do evento entregue.
- O worker não precisa fazer uma consulta adicional ao pedido no momento do envio — o payload já está pronto na própria linha da outbox.

**Negativas**
- A `webhook_outbox` armazena dados duplicados (o snapshot do payload), aumentando o tamanho da tabela em comparação a guardar apenas uma referência.
- Qualquer erro na montagem do payload no momento da inserção fica "congelado" no evento — não há como corrigi-lo retroativamente sem reprocessar manualmente.

## Fontes

- Transcrição: [09:51]–[09:52] (Bruno, Larissa, Diego) — "guarda payload renderizado já, ou guarda só order_id e renderiza na hora do envio?" / decisão por snapshot na inserção.
- Código: `src/modules/orders/order.service.ts` (método `changeStatus`, onde o snapshot seria montado dentro da transação).
