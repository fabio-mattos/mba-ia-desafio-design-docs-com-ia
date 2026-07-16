# FDD — Feature Design Document: Sistema de Webhooks de Notificação de Pedidos

> Este documento detalha **como implementar** o recurso proposto em [docs/RFC.md](./RFC.md) e decidido nos [ADRs](./adrs/). Ele assume que o leitor já leu o RFC; não repete a justificativa de arquitetura, apenas o "como construir".

## 1. Contexto e Motivação Técnica

`OrderService.changeStatus` (`src/modules/orders/order.service.ts`) é hoje o único ponto de mutação do status de um pedido. A feature adiciona, a esse fluxo, a publicação de um evento de notificação para clientes B2B cadastrados, sem introduzir chamadas de rede síncronas nesse caminho crítico. A implementação depende de: (1) uma extensão pontual da transação de `changeStatus`; (2) um novo módulo `src/modules/webhooks`; (3) um novo processo worker (`src/worker.ts`); (4) quatro novas tabelas no schema Prisma.

## 2. Objetivos Técnicos

- Garantir que toda transição de status bem-sucedida gere, de forma atômica, um evento de notificação (quando houver webhook interessado naquele status).
- Entregar eventos com latência ponta a ponta tipicamente abaixo de 10 segundos (2s de polling + tempo de chamada HTTP), sem bloquear o fluxo de pedidos.
- Garantir at-least-once com dedup por `X-Event-Id`, autenticidade via HMAC-SHA256, e recuperação de falhas via retry + DLQ + replay manual.
- Manter 100% de aderência aos padrões existentes do projeto (módulos, erros, logging, validação) — nenhuma nova convenção introduzida.

## 3. Escopo e Exclusões

**Dentro do escopo:** CRUD de configuração de webhook, filtro de eventos por status, entrega assíncrona via outbox + worker, retry com backoff, DLQ com replay manual via endpoint admin, histórico de entregas (últimas 100), HMAC-SHA256 com rotação de secret, headers de rastreabilidade (`X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id`).

**Fora do escopo (não implementar nesta feature):**
- Notificação de fallback por e-mail em caso de falhas consecutivas ([09:37]–[09:38]).
- Rate limiting de saída por cliente ([09:38]–[09:39]) — apenas observar em produção.
- Dashboard visual para o cliente acompanhar seus webhooks ([09:39]–[09:40]).
- Rotina de arquivamento de eventos entregues na `webhook_outbox` ([09:08]).
- Suporte a múltiplos workers concorrentes com particionamento ([09:12]–[09:13]).
- Endurecimento de autorização do CRUD de configuração além de "qualquer usuário autenticado" ([09:36]–[09:37]).

## 4. Fluxos Detalhados

### 4.1 Criação do evento na outbox (dentro de `changeStatus`)

1. `OrderController.changeStatus` recebe `PATCH /orders/:id/status` (fluxo já existente, inalterado).
2. `OrderService.changeStatus` abre a transação (`this.prisma.$transaction`), valida a transição (`canTransition`), debita/repõe estoque conforme já implementado.
3. Após `tx.order.update` e `tx.orderStatusHistory.create` (passos já existentes), o service chama `publishWebhookEvent(tx, refreshedOrder, from, to)`, do módulo `webhooks`.
4. `publishWebhookEvent` busca, dentro do mesmo `tx`, os `WebhookEndpoint` ativos do `customerId` do pedido cujo campo `events` contenha `to` (o novo status).
5. Se nenhum endpoint estiver interessado, a função retorna sem inserir nada (economia de linhas, conforme decidido em [09:34]).
6. Para cada endpoint interessado, monta o payload de notificação (snapshot do pedido no estado atual — ver seção 4.5) e insere uma linha em `webhook_outbox` com `status = PENDING`, `id` UUID gerado no momento da inserção.
7. Se qualquer inserção falhar, a exceção propaga e toda a transação (incluindo a mudança de status) sofre rollback — nenhuma mudança de status "órfã" é possível.

### 4.2 Processamento pelo worker

1. `src/worker.ts` inicializa seu próprio `PrismaClient` e entra em loop com `setInterval`/`setTimeout` recursivo de 2 segundos.
2. A cada ciclo, busca até N eventos (`status = PENDING` ou `status = PROCESSING` com `nextAttemptAt <= now()`) ordenados por `createdAt`, em lote pequeno (ex.: 20).
3. Para cada evento, marca `status = PROCESSING`, monta os headers (`X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id`, `Content-Type: application/json`) e faz `POST` para a `url` do `WebhookEndpoint`, com timeout de 10s.
4. **Sucesso** (2xx): grava uma linha em `webhook_deliveries` (sucesso, status HTTP, tempo de resposta), marca o evento como `DELIVERED`.
5. **Falha** (timeout, erro de rede, status não-2xx): grava uma linha em `webhook_deliveries` (falha, detalhes), incrementa `attempts`, calcula `nextAttemptAt` pelo backoff (seção 4.3) e volta o evento para `PENDING` — ou, se já era a 5ª tentativa, segue para o fluxo de DLQ (seção 4.4).

### 4.3 Retry com backoff exponencial

Tabela de progressão (`attempts` → intervalo até a próxima tentativa), decidida em [09:15]–[09:17]:

| Tentativa que falhou | Intervalo até a próxima |
| --- | --- |
| 1ª | 1 minuto |
| 2ª | 5 minutos |
| 3ª | 30 minutos |
| 4ª | 2 horas |
| 5ª | move para DLQ (sem nova tentativa) |

Total de ~15 horas entre a primeira falha e a última tentativa.

### 4.4 Dead Letter Queue (DLQ) e replay

1. Ao esgotar as 5 tentativas, o worker cria uma linha em `webhook_dead_letter` (payload, `failureReason`, `attempts`, timestamp) e remove/marca o evento correspondente como finalizado na `webhook_outbox`.
2. Reprocessamento é manual: `POST /admin/webhooks/dead-letter/:id/replay`, protegido por `requireRole('ADMIN')`. O handler cria uma nova linha em `webhook_outbox` com `status = PENDING` e `attempts = 0`, a partir do payload salvo na DLQ, e registra em log (Pino) o `userId` do administrador que executou o replay, para auditoria ([09:36], Sofia).

### 4.5 Snapshot do payload

O payload é montado uma única vez, no passo 4.1.6, com o formato descrito na seção 5.3. Ele reflete o estado do pedido **no momento da transição**, não é re-consultado no envio ([ADR-008](./adrs/ADR-008-snapshot-payload-insercao-outbox.md)).

## 5. Contratos Públicos

Prefixo de rota: `/api/v1` (padrão já usado por todos os módulos, ver `src/routes/index.ts`). Todas as rotas exigem `authenticate` (JWT Bearer); a rota de replay exige adicionalmente `requireRole('ADMIN')`.

### 5.1 `POST /api/v1/webhooks` — cadastrar webhook

Request:

```json
{
  "customerId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "url": "https://api.atlascomercial.com.br/hooks/orders",
  "events": ["PAID", "SHIPPED", "DELIVERED"]
}
```

Response `201 Created`:

```json
{
  "id": "b2a1e9d0-1234-4c56-9abc-1122334455aa",
  "customerId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "url": "https://api.atlascomercial.com.br/hooks/orders",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "secret": "<secret-exemplo-gerado-no-momento-da-criacao>",
  "active": true,
  "createdAt": "2025-11-03T14:22:10.000Z"
}
```

A `secret` só é exibida em texto plano nesta resposta (criação) e na resposta de rotação (5.5).

### 5.2 `GET /api/v1/webhooks?customerId=...` — listar webhooks de um cliente

Request: sem corpo; `customerId` (obrigatório) e `page`/`pageSize` (opcionais) via query string, ex. `GET /api/v1/webhooks?customerId=3fa85f64-5717-4562-b3fc-2c963f66afa6&page=1&pageSize=20`.

Response `200 OK`:

```json
{
  "data": [
    {
      "id": "b2a1e9d0-1234-4c56-9abc-1122334455aa",
      "customerId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "url": "https://api.atlascomercial.com.br/hooks/orders",
      "events": ["PAID", "SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2025-11-03T14:22:10.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

A `secret` nunca é retornada em listagem (apenas na criação e na rotação).

### 5.3 `PATCH /api/v1/webhooks/:id` — editar webhook

Request:

```json
{ "events": ["SHIPPED", "DELIVERED"], "active": true }
```

Response `200 OK`: mesmo formato do item de 5.2.

### 5.4 `DELETE /api/v1/webhooks/:id` — remover webhook

Request: sem corpo; `id` do webhook no path.

Response: `204 No Content` (sem corpo).

### 5.5 `POST /api/v1/webhooks/:id/rotate-secret` — rotacionar secret

Request: sem corpo; `id` do webhook no path.

Response `200 OK`:

```json
{
  "id": "b2a1e9d0-1234-4c56-9abc-1122334455aa",
  "secret": "<novo-secret-exemplo-gerado-na-rotacao>",
  "previousSecretValidUntil": "2025-11-04T14:22:10.000Z"
}
```

A secret anterior permanece válida (aceita na verificação de `X-Signature`) até `previousSecretValidUntil` (grace period de 24h — [ADR-004](./adrs/ADR-004-hmac-sha256-secret-por-endpoint.md)).

### 5.6 `GET /api/v1/webhooks/:id/deliveries` — histórico de entregas

Request: sem corpo; `id` do webhook no path, `page`/`pageSize` opcionais via query string (padrão: últimas 100).

Response `200 OK` (últimas 100, mais recente primeiro):

```json
{
  "data": [
    {
      "id": "d4c5b6a7-0011-4223-8899-aabbccddeeff",
      "eventType": "order.status_changed",
      "success": true,
      "httpStatus": 200,
      "responseTimeMs": 342,
      "attemptNumber": 1,
      "attemptedAt": "2025-11-03T14:23:05.000Z"
    },
    {
      "id": "e5f6a7b8-0022-4334-99aa-bbccddeeff00",
      "eventType": "order.status_changed",
      "success": false,
      "httpStatus": 503,
      "responseTimeMs": 10000,
      "attemptNumber": 1,
      "attemptedAt": "2025-11-03T13:10:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 100, "total": 2, "totalPages": 1 }
}
```

### 5.7 `POST /api/v1/admin/webhooks/dead-letter/:id/replay` — reprocessar evento em DLQ (ADMIN)

Request: sem corpo; `id` do registro na DLQ no path. Requer `Authorization: Bearer <jwt de usuário com role ADMIN>`.

Response `200 OK`:

```json
{
  "outboxEventId": "f6a7b8c9-0033-4445-aabb-ccddeeff0011",
  "deadLetterId": "c3d4e5f6-9988-7766-5544-332211aabbcc",
  "status": "PENDING",
  "requeuedAt": "2025-11-05T09:12:00.000Z"
}
```

### 5.8 Payload do evento enviado ao cliente (não é um endpoint da nossa API — é o corpo do `POST` que o worker envia ao `url` cadastrado)

Headers:

```
Content-Type: application/json
X-Event-Id: 7c9e6679-7425-40de-944b-e07fc1f90ae7
X-Signature: 5f4dcc3b5aa765d61d8327deb882cf99b2e6a...
X-Timestamp: 2025-11-03T14:23:00.000Z
X-Webhook-Id: b2a1e9d0-1234-4c56-9abc-1122334455aa
```

Body:

```json
{
  "event_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "event_type": "order.status_changed",
  "timestamp": "2025-11-03T14:23:00.000Z",
  "order_id": "a1b2c3d4-e5f6-4789-a0b1-c2d3e4f5a6b7",
  "order_number": "ORD-000482",
  "from_status": "PAID",
  "to_status": "PROCESSING",
  "customer_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "total_cents": 458900
}
```

Não inclui `items` do pedido, por design ([09:43], Diego) — o cliente consulta `GET /orders/:id` se precisar de detalhe.

## 6. Matriz de Erros

Todos os erros seguem o envelope já usado pelo `errorMiddleware` (`src/middlewares/error.middleware.ts`): `{ "error": { "code", "message", "details"? } }`.

| Código | HTTP | Quando ocorre |
| --- | --- | --- |
| `WEBHOOK_NOT_FOUND` | 404 | Cadastro de webhook não encontrado pelo `id` informado. |
| `WEBHOOK_INVALID_URL` | 400 | URL cadastrada não usa `https` (validação de schema Zod). |
| `WEBHOOK_SECRET_REQUIRED` | 400 | Tentativa de rotacionar a secret de um webhook que não possui uma secret ativa associada. |
| `WEBHOOK_INVALID_EVENT_TYPE` | 400 | Um valor em `events` não corresponde a um `OrderStatus` válido do domínio de pedidos. |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | 422 | Payload do evento montado excede 64KB; o envio é recusado (não truncado). |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | `id` informado em `POST /admin/webhooks/dead-letter/:id/replay` não existe na DLQ. |
| `WEBHOOK_DELIVERY_NOT_FOUND` | 404 | Consulta de uma entrega específica por `id` que não existe. |

Erros de autenticação/autorização (`UNAUTHORIZED`, `FORBIDDEN`) e de validação genérica (`VALIDATION_ERROR`) reusam as classes já existentes em `src/shared/errors/http-errors.ts`, sem prefixo `WEBHOOK_` — consistente com o restante da API.

## 7. Estratégias de Resiliência

- **Timeout de chamada HTTP:** 10 segundos por tentativa ([09:42]). Ausência de resposta é tratada como falha.
- **Retry com backoff exponencial:** 5 tentativas, progressão 1m/5m/30m/2h/12h (seção 4.3).
- **Fallback (DLQ):** após esgotar as tentativas, o evento é isolado em `webhook_dead_letter`, sem impacto na fila ativa; reprocessamento é manual e auditado.
- **Isolamento de falha por endpoint:** a falha de entrega para um `WebhookEndpoint` não afeta a entrega para outros endpoints do mesmo ou de outros clientes — cada linha da outbox é independente.
- **Atomicidade na origem:** a inserção do evento é parte da transação de `changeStatus`; nenhuma falha de rede pode invalidar essa garantia, pois a chamada HTTP nunca ocorre dentro dessa transação ([ADR-001](./adrs/ADR-001-outbox-pattern-mysql.md)).

## 8. Observabilidade

- **Métricas** (via logs estruturados Pino, agregáveis por ferramentas de observabilidade já em uso na infra): contagem de eventos pendentes na outbox, taxa de sucesso/falha de entrega por endpoint, tempo de resposta por entrega (`responseTimeMs`, já persistido em `webhook_deliveries`), contagem de eventos movidos para DLQ, contagem de replays manuais.
- **Logs:** o worker usa a mesma instância Pino do projeto (`src/shared/logger/index.ts`); cada tentativa de entrega gera um log estruturado com `eventId`, `webhookEndpointId`, `attempt`, `success`, `httpStatus`, `responseTimeMs`. O endpoint de replay loga o `userId` do administrador que executou a ação, para auditoria ([09:36]).
- **Rastreamento (tracing):** requisições HTTP recebidas pela API reusam o `request-logger.middleware.ts` já existente (correlação por `requestId`); no worker, `eventId` (mesmo valor de `X-Event-Id`) funciona como identificador de correlação entre tentativas de um mesmo evento, permitindo reconstruir o histórico completo de um evento pelos logs.

## 9. Dependências e Compatibilidade

- Nenhuma nova dependência de infraestrutura (sem Redis, sem broker de mensagens) — usa o MySQL e o Prisma já existentes (`prisma/schema.prisma`, `src/config/database.ts`).
- Assinatura HMAC-SHA256 usa o módulo nativo `crypto` do Node.js — sem nova dependência de pacote.
- Geração de UUID reusa o pacote já presente em `package.json` (`uuid@11.0.3`).
- Novo processo requer um novo script em `package.json` (`"worker": "tsx watch --env-file=.env src/worker.ts"`, espelhando o script `dev` existente) e um novo processo gerenciado em produção (mesmo `DATABASE_URL`).
- Não há mudança de versão do Node, Express, Prisma ou TypeScript.

## 10. Critérios de Aceite Técnicos

- Uma mudança de status que gera evento e a inserção na outbox falha (ex.: erro simulado) resulta em rollback completo — o status do pedido não muda.
- Um endpoint de webhook cadastrado para o status `SHIPPED` recebe uma chamada HTTP assinada corretamente (HMAC-SHA256 verificável com a secret retornada na criação) em até ~12 segundos após a transição para `SHIPPED` (2s de polling + latência de rede).
- Um endpoint que responde com erro 5 vezes seguidas tem o evento correspondente movido para `webhook_dead_letter`, com `failureReason` preenchido.
- `POST /admin/webhooks/dead-letter/:id/replay` sem role `ADMIN` retorna `403 FORBIDDEN`; com role `ADMIN`, recoloca o evento na outbox como `PENDING`.
- Rotação de secret mantém a secret anterior válida por 24h e a invalida após esse período.
- Nenhum teste ou rota do módulo de webhooks quebra o contrato de erro (`{ error: { code, message, details? } }`) já usado pelo restante da API.

## 11. Riscos e Mitigação

| Risco | Mitigação |
| --- | --- |
| Crescimento não controlado da `webhook_outbox`/`webhook_dead_letter` degrada performance de leitura do worker. | Índices em `status` + `createdAt` (já previstos); arquivamento fica documentado como trabalho futuro necessário ([09:08]). |
| Worker cai no meio de um lote (crash) deixando eventos em `PROCESSING` presos. | Job de recuperação deve tratar eventos `PROCESSING` com `nextAttemptAt` vencido como elegíveis para nova tentativa (detalhe de implementação, não coberto pela reunião — sinalizar para revisão da Sofia). |
| Secret vazada do lado do cliente compromete autenticidade de eventos daquele endpoint. | Isolamento por endpoint + rotação com grace period de 24h ([ADR-004](./adrs/ADR-004-hmac-sha256-secret-por-endpoint.md)); revisão de segurança dedicada antes do deploy ([09:46]). |
| Cliente não implementa deduplicação por `X-Event-Id` e processa eventos duplicados do lado dele. | Documentação destacada no portal do desenvolvedor ([09:26], Marcos); fora do controle técnico da plataforma. |

## 12. Integração com o Sistema Existente

- **`src/modules/orders/order.service.ts`** — o método `changeStatus` é estendido para, após as escritas já existentes (`tx.order.update`, `tx.orderStatusHistory.create`) e dentro do mesmo `tx`, chamar `publishWebhookEvent(tx, refreshedOrder, from, to)` do novo módulo de webhooks. Nenhuma outra lógica do método muda.
- **`src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts`** — as novas classes de erro do módulo (`WebhookNotFoundError`, `WebhookInvalidUrlError`, etc.) estendem `AppError` (ou as subclasses HTTP já existentes, como `NotFoundError`/`BadRequestError`), reaproveitando o mesmo construtor `(message, statusCode, errorCode, details?)`.
- **`src/middlewares/error.middleware.ts`** — não sofre nenhuma alteração; por já tratar qualquer instância de `AppError` de forma genérica, captura automaticamente todos os erros `WEBHOOK_*`.
- **`src/middlewares/auth.middleware.ts`** — o módulo reusa diretamente `authenticate` (todas as rotas) e `requireRole('ADMIN')` (rota de replay de DLQ), sem nenhuma modificação nesse arquivo.
- **`src/routes/index.ts`** — `buildApiRouter` passa a registrar `router.use('/webhooks', buildWebhookRouter(controllers.webhooks))` e a sub-rota administrativa, seguindo o mesmo padrão de composição usado por `auth`, `users`, `customers`, `products` e `orders`.
- **`src/app.ts`** — `buildControllers` passa a instanciar `WebhookRepository`, `WebhookService` e `WebhookController` (mesmo padrão de injeção de dependência manual já usado para os demais módulos) e adicioná-los ao objeto `Controllers`.
- **`prisma/schema.prisma`** — recebe quatro novos models (`WebhookEndpoint`, `WebhookOutboxEvent`, `WebhookDelivery`, `WebhookDeadLetter`), seguindo as convenções já estabelecidas no arquivo: `id String @id @default(uuid()) @db.Char(36)`, `@@map` em snake_case, índices explícitos em campos de filtro frequente (`status`, `createdAt`, `customerId`).
- **`src/worker.ts`** (novo arquivo, não existente hoje) — espelha a estrutura de bootstrap de `src/server.ts` (inicialização de logger, conexão Prisma, shutdown gracioso em `SIGINT`/`SIGTERM`), mas em vez de subir um `Express` app, inicia o loop de polling do worker.
