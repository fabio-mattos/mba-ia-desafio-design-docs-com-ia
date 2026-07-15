# RFC — Sistema de Webhooks de Notificação de Pedidos

## Metadados

| Campo | Valor |
| --- | --- |
| Autor | Larissa (Tech Lead) |
| Status | Em revisão |
| Data | Semana seguinte à reunião técnica de definição (ver `TRANSCRICAO.md`, [09:00]) |
| Revisores | Marcos (PM), Bruno (Eng. Pleno, time de Pedidos), Diego (Eng. Sênior, time de Plataforma), Sofia (Eng. de Segurança) |
| Documentos relacionados | [docs/PRD.md](./PRD.md) (motivação e escopo de produto), [docs/FDD.md](./FDD.md) (detalhamento de implementação), [docs/adrs/](./adrs/) (decisões individuais) |

## TL;DR

Vamos notificar clientes B2B (Atlas Comercial, MaxDistribuição, Nova Cargo) em tempo quase real quando o status de um pedido mudar, via webhooks HTTP assinados. A entrega não é síncrona: a mudança de status grava um evento em uma tabela outbox (`webhook_outbox`), dentro da mesma transação SQL, e um worker separado, em polling de 2 segundos, lê e entrega esses eventos com retry e backoff exponencial, movendo falhas permanentes para uma dead letter queue. Autenticidade é garantida por HMAC-SHA256 com secret por endpoint; a garantia de entrega é at-least-once, com deduplicação por `X-Event-Id` do lado do cliente. O módulo (`src/modules/webhooks`) segue os mesmos padrões já usados pelos demais módulos do projeto.

## Contexto e Problema

Clientes B2B integrados à nossa plataforma hoje só descobrem mudanças de status de pedido fazendo polling em `GET /orders` — um padrão caro e lento para eles, que já gerou reclamação formal de três clientes (Atlas Comercial, MaxDistribuição, Nova Cargo), com risco de churn explícito da Atlas Comercial caso a entrega não ocorra até o fim do trimestre. O requisito de negócio é notificação com latência abaixo de 10 segundos após a mudança de status ([09:02]).

A aplicação (`src/modules/orders/order.service.ts`, método `changeStatus`) hoje só sabe fazer mudança de status de forma transacional local (atualiza `orders`, insere em `order_status_history`, ajusta `stock_quantity`); não existe nenhum mecanismo de evento, fila ou notificação externa na base de código atual.

## Proposta Técnica

A proposta tem três partes que se conectam pelo padrão **outbox transacional**:

1. **Captura do evento.** Dentro da mesma transação SQL de `OrderService.changeStatus`, uma função `publishWebhookEvent(tx, order, fromStatus, toStatus)` insere um registro na tabela `webhook_outbox`, com o payload de notificação já montado ("snapshot") no momento da inserção. Se a inserção falhar, a transação inteira sofre rollback — garantindo que nunca existe mudança de status sem evento correspondente, nem evento sem mudança de status real. Ver [ADR-001](./adrs/ADR-001-outbox-pattern-mysql.md) e [ADR-008](./adrs/ADR-008-snapshot-payload-insercao-outbox.md).

2. **Entrega assíncrona.** Um processo Node separado (`src/worker.ts`, novo script `npm run worker`) faz polling na `webhook_outbox` a cada 2 segundos, busca eventos pendentes por ordem de `created_at`, e realiza a chamada HTTP ao(s) endpoint(s) de webhook cadastrados pelo cliente que estejam interessados naquele status. Timeout de 10 segundos por chamada. Falhas entram em uma política de retry com backoff exponencial (1m/5m/30m/2h/12h, 5 tentativas); após esgotadas, o evento é movido para uma tabela `webhook_dead_letter`, reprocessável manualmente via endpoint administrativo. Ver [ADR-002](./adrs/ADR-002-worker-processo-separado-polling.md) e [ADR-003](./adrs/ADR-003-retry-backoff-exponencial-dlq.md).

3. **Segurança e contrato de entrega.** Cada evento é assinado com HMAC-SHA256 usando uma secret exclusiva do endpoint cadastrado (não uma secret global), enviada no header `X-Signature`; secrets são rotacionáveis com grace period de 24h. A entrega é at-least-once: o cliente pode, em cenários de falha e retry, receber o mesmo evento mais de uma vez, e deve deduplicar usando o header `X-Event-Id` (UUID gerado na inserção do evento). Ver [ADR-004](./adrs/ADR-004-hmac-sha256-secret-por-endpoint.md) e [ADR-005](./adrs/ADR-005-garantia-at-least-once-event-id.md).

O módulo `src/modules/webhooks` segue a mesma estrutura (controller/service/repository/routes/schemas) e os mesmos padrões de erro (`AppError`, prefixo de código `WEBHOOK_`), logging (Pino) e validação (Zod) já usados pelo restante do projeto — ver [ADR-006](./adrs/ADR-006-reuso-padroes-existentes-projeto.md). Detalhamento de endpoints, matriz de erros e fluxos passo a passo está no [FDD](./FDD.md), não neste documento.

## Alternativas Consideradas

| Alternativa | Por que foi descartada |
| --- | --- |
| **Disparo síncrono da chamada HTTP dentro da transação de `changeStatus`** | Um cliente lento ou fora do ar travaria a mudança de status de outros pedidos; não há como fazer rollback de uma mudança de status já aceita só porque a notificação externa falhou ([09:04], Bruno). |
| **Fila/stream externo (ex.: Redis Streams)** | Exigiria subir e operar infraestrutura adicional que o time pequeno não tem capacidade de manter só para esta feature; o MySQL já existente resolve sem custo operacional extra ([09:07], Diego). |
| **Notificação via trigger de banco de dados** | MySQL não tem equivalente nativo ao `NOTIFY`/`LISTEN` do Postgres; um trigger só executa SQL, não consegue avisar um processo externo sem soluções improvisadas e frágeis ([09:09], Diego). |
| **Garantia de entrega exactly-once** | Exigiria coordenação transacional entre plataforma e cliente, complexidade desproporcional; at-least-once com `X-Event-Id` para dedup resolve na prática e é o padrão adotado por Stripe e GitHub ([09:25], Diego). |

## Questões em Aberto

- **Rate limiting de envio por cliente.** Se um cliente tiver muitos pedidos mudando de status em um curto intervalo (ex.: 50 em um minuto), hoje o worker dispara uma chamada HTTP para cada evento sem qualquer limitação. A equipe decidiu não implementar isso nesta fase, mas observar o comportamento em produção e decidir depois ([09:38]–[09:39], Diego/Larissa).
- **Escala para múltiplos workers.** A garantia de ordering por `order_id` depende de haver um único worker ativo. Se o volume exigir escalar para múltiplos workers em paralelo no futuro, será necessário particionar por `order_id` ou usar lock pessimista — nenhuma dessas soluções foi desenhada nesta fase ([09:12]–[09:13], Diego/Bruno).
- **Endurecimento de autorização do CRUD de configuração de webhook.** Hoje qualquer usuário autenticado (qualquer role) pode gerenciar cadastros de webhook; apenas o replay de DLQ exige role `ADMIN`. Sofia sinalizou que isso pode precisar ser restringido futuramente, sem decisão fechada nesta reunião ([09:36]–[09:37]).
- **Arquivamento de eventos entregues.** Não há, nesta fase, uma rotina definida para arquivar ou expurgar linhas já entregues da `webhook_outbox` — mencionado como necessário eventualmente, mas fora do escopo desta feature ([09:08], Diego).

## Impacto e Riscos

- **Impacto na transação de `changeStatus`:** a inserção na outbox passa a fazer parte da transação crítica de mudança de status; uma falha de inserção agora bloqueia a mudança de status inteira. Mitigação: a inserção é uma escrita simples em tabela local, sem chamada de rede, mantendo a transação previsível.
- **Volume de eventos na `webhook_outbox` e na `webhook_dead_letter`:** sem rotina de arquivamento (ver Questões em Aberto), o crescimento dessas tabelas ao longo do tempo pode degradar performance de leitura do worker se não houver atenção a índices.
- **Segurança de secrets:** vazamento de uma secret de webhook expõe a integridade dos eventos daquele cliente específico. Mitigado por isolamento (secret por endpoint) e rotação com grace period; Sofia reservou revisão de segurança dedicada antes do deploy ([09:46]).
- **Prazo:** estimativa de três sprints, incluindo a revisão de segurança da Sofia no fim ([09:45]–[09:47]).

## Decisões Relacionadas

- [ADR-001 — Padrão Outbox em MySQL](./adrs/ADR-001-outbox-pattern-mysql.md)
- [ADR-002 — Worker em processo separado com polling](./adrs/ADR-002-worker-processo-separado-polling.md)
- [ADR-003 — Retry com backoff exponencial e DLQ](./adrs/ADR-003-retry-backoff-exponencial-dlq.md)
- [ADR-004 — HMAC-SHA256 com secret por endpoint](./adrs/ADR-004-hmac-sha256-secret-por-endpoint.md)
- [ADR-005 — Garantia at-least-once com X-Event-Id](./adrs/ADR-005-garantia-at-least-once-event-id.md)
- [ADR-006 — Reuso de padrões existentes do projeto](./adrs/ADR-006-reuso-padroes-existentes-projeto.md)
- [ADR-007 — UUID como identificador de eventos](./adrs/ADR-007-uuid-para-eventos-outbox.md)
- [ADR-008 — Snapshot do payload na inserção](./adrs/ADR-008-snapshot-payload-insercao-outbox.md)
