# Tracker de Rastreabilidade

Mapeia cada item registrado no PRD, RFC, FDD e ADRs até sua origem: um timestamp específico da `TRANSCRICAO.md` (formato `[hh:mm] Nome:`) ou um caminho de arquivo real do código-fonte. Itens sem origem identificável não foram incluídos nos documentos (ver seção "Iterações e ajustes" do [README.md](../README.md) para exemplos descartados durante a produção).

Legenda de **Tipo**: RF = Requisito Funcional · RNF = Requisito Não Funcional · DEC = Decisão · ALT = Alternativa Descartada · OPEN = Questão em Aberto · OOS = Fora de Escopo · RISK = Risco · TRADE = Trade-off · DEP = Dependência · CONTR = Contrato Público · ERR = Código de Erro · FLOW = Fluxo · OBS = Observabilidade · AC = Critério de Aceite · INTEG = Ponto de Integração com Código Existente.

## PRD (`docs/PRD.md`)

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-FR-01 | docs/PRD.md | RF | Cadastro de webhook (URL + status de interesse); secret gerada pela plataforma | TRANSCRICAO | [09:31] Marcos: |
| PRD-FR-02 | docs/PRD.md | RF | Edição de webhook cadastrado (PATCH) | TRANSCRICAO | [09:33] Bruno: |
| PRD-FR-03 | docs/PRD.md | RF | Remoção de webhook cadastrado (DELETE) | TRANSCRICAO | [09:33] Bruno: |
| PRD-FR-04 | docs/PRD.md | RF | Listagem dos webhooks de um customer (GET) | TRANSCRICAO | [09:33] Bruno: |
| PRD-FR-05 | docs/PRD.md | RF | Filtro de status aplicado na inserção do evento na outbox | TRANSCRICAO | [09:34] Bruno: |
| PRD-FR-06 | docs/PRD.md | RF | Histórico das últimas 100 entregas por webhook | TRANSCRICAO | [09:34] Marcos: |
| PRD-FR-07 | docs/PRD.md | RF | Replay manual de evento em DLQ, restrito a ADMIN, com auditoria | TRANSCRICAO | [09:18] Diego: |
| PRD-FR-08 | docs/PRD.md | RF | Notificação automática de mudança de status sem bloquear a transação | TRANSCRICAO | [09:08] Larissa: |
| PRD-FR-09 | docs/PRD.md | RF | Assinatura HMAC-SHA256 do payload para verificação de autenticidade | TRANSCRICAO | [09:20] Sofia: |
| PRD-FR-10 | docs/PRD.md | RF | Rotação de secret via API com grace period de 24h | TRANSCRICAO | [09:21] Sofia: |
| PRD-FR-11 | docs/PRD.md | RF | Garantia at-least-once com `X-Event-Id` para dedup do cliente | TRANSCRICAO | [09:25] Diego: |
| PRD-FR-12 | docs/PRD.md | RF | Reentrega automática com backoff antes de mover para DLQ | TRANSCRICAO | [09:15] Diego: |
| PRD-NFR-01 | docs/PRD.md | RNF | Latência de notificação abaixo de 10 segundos | TRANSCRICAO | [09:02] Marcos: |
| PRD-NFR-02 | docs/PRD.md | RNF | URL do webhook deve ser HTTPS obrigatoriamente | TRANSCRICAO | [09:23] Sofia: |
| PRD-NFR-03 | docs/PRD.md | RNF | Payload limitado a 64KB; erro em vez de truncar | TRANSCRICAO | [09:24] Larissa: |
| PRD-NFR-04 | docs/PRD.md | RNF | Timeout de 10s por chamada HTTP de entrega | TRANSCRICAO | [09:42] Diego: |
| PRD-NFR-05 | docs/PRD.md | RNF | Módulo deve seguir os padrões arquiteturais já existentes | TRANSCRICAO | [09:30] Larissa: |
| PRD-OOS-01 | docs/PRD.md | OOS | Notificação de fallback por e-mail — adiada para fase futura | TRANSCRICAO | [09:37] Larissa: |
| PRD-OOS-02 | docs/PRD.md | OOS | Dashboard visual para o cliente — fora de escopo | TRANSCRICAO | [09:40] Larissa: |
| PRD-OOS-03 | docs/PRD.md | OOS | Rate limiting de envio — observar e decidir depois | TRANSCRICAO | [09:39] Larissa: |
| PRD-OOS-04 | docs/PRD.md | OOS | Arquivamento de eventos entregues após 30 dias — fora do escopo | TRANSCRICAO | [09:08] Diego: |
| PRD-OOS-05 | docs/PRD.md | OOS | Escala para múltiplos workers com ordering global — problema futuro | TRANSCRICAO | [09:13] Larissa: |
| PRD-OOS-06 | docs/PRD.md | OOS | Webhooks inbound (cliente → plataforma) — descartado | TRANSCRICAO | [09:02] Marcos: |
| PRD-OBJ-01 | docs/PRD.md | Métrica | 100% das transições elegíveis notificadas em até 10s | TRANSCRICAO | [09:10] Larissa: |
| PRD-OBJ-02 | docs/PRD.md | Métrica | Entrega estimada em 3 sprints, incluindo revisão de segurança | TRANSCRICAO | [09:46] Larissa: |
| PRD-OBJ-03 | docs/PRD.md | Métrica | Resiliência a ~15h de indisponibilidade do cliente antes de DLQ | TRANSCRICAO | [09:17] Diego: |
| PRD-TRADE-01 | docs/PRD.md | TRADE | Entrega assíncrona (outbox) em vez de chamada síncrona | TRANSCRICAO | [09:04] Bruno: |
| PRD-TRADE-02 | docs/PRD.md | TRADE | Outbox em MySQL em vez de fila externa (Redis) | TRANSCRICAO | [09:07] Diego: |
| PRD-TRADE-03 | docs/PRD.md | TRADE | At-least-once em vez de exactly-once | TRANSCRICAO | [09:25] Diego: |
| PRD-TRADE-04 | docs/PRD.md | TRADE | 5 tentativas com backoff em vez de 3 ou retry indefinido | TRANSCRICAO | [09:16] Diego: |
| PRD-TRADE-05 | docs/PRD.md | TRADE | Secret por endpoint em vez de secret global | TRANSCRICAO | [09:21] Sofia: |
| PRD-DEP-01 | docs/PRD.md | DEP | Depende de `OrderService.changeStatus` como fonte de eventos | CODIGO | src/modules/orders/order.service.ts |
| PRD-DEP-02 | docs/PRD.md | DEP | Depende do MySQL/Prisma já existente, sem infra nova | CODIGO | prisma/schema.prisma |
| PRD-DEP-03 | docs/PRD.md | DEP | Depende de revisão de segurança dedicada antes do deploy | TRANSCRICAO | [09:46] Sofia: |
| PRD-DEP-04 | docs/PRD.md | DEP | Depende de comunicação do PM com clientes sobre o contrato de integração | TRANSCRICAO | [09:26] Marcos: |
| PRD-RISK-01 | docs/PRD.md | RISK | Atlas Comercial migra para concorrente se prazo não for cumprido | TRANSCRICAO | [09:00] Marcos: |
| PRD-RISK-02 | docs/PRD.md | RISK | Secret vazada compromete autenticidade (incidente já ocorrido) | TRANSCRICAO | [09:22] Diego: |
| PRD-RISK-03 | docs/PRD.md | RISK | Indisponibilidade >15h causa perda definitiva de eventos do período | TRANSCRICAO | [09:18] Diego: |
| PRD-RISK-04 | docs/PRD.md | RISK | Ausência de rate limiting pode sobrecarregar cliente em picos | TRANSCRICAO | [09:38] Diego: |

## RFC (`docs/RFC.md`)

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| RFC-ALT-01 | docs/RFC.md | ALT | Chamada síncrona dentro da transação — descartada (trava outros pedidos) | TRANSCRICAO | [09:04] Bruno: |
| RFC-ALT-02 | docs/RFC.md | ALT | Fila/stream externo (Redis Streams) — descartada (overengineering p/ time pequeno) | TRANSCRICAO | [09:07] Diego: |
| RFC-ALT-03 | docs/RFC.md | ALT | Trigger de banco — descartada (MySQL sem LISTEN/NOTIFY) | TRANSCRICAO | [09:09] Diego: |
| RFC-ALT-04 | docs/RFC.md | ALT | Garantia exactly-once — descartada (complexidade de coordenação) | TRANSCRICAO | [09:25] Diego: |
| RFC-OPEN-01 | docs/RFC.md | OPEN | Rate limiting de envio por cliente — não decidido | TRANSCRICAO | [09:39] Larissa: |
| RFC-OPEN-02 | docs/RFC.md | OPEN | Escala para múltiplos workers e ordering — não decidido | TRANSCRICAO | [09:13] Diego: |
| RFC-OPEN-03 | docs/RFC.md | OPEN | Endurecimento de autorização do CRUD de webhook — não decidido | TRANSCRICAO | [09:37] Sofia: |
| RFC-OPEN-04 | docs/RFC.md | OPEN | Arquivamento de eventos entregues — não decidido | TRANSCRICAO | [09:08] Diego: |
| RFC-IMPACT-01 | docs/RFC.md | RISK | Inserção na outbox passa a integrar a transação crítica de status | CODIGO | src/modules/orders/order.service.ts |
| RFC-IMPACT-02 | docs/RFC.md | RISK | Crescimento de outbox/DLQ sem rotina de arquivamento definida | TRANSCRICAO | [09:08] Diego: |
| RFC-IMPACT-03 | docs/RFC.md | RISK | Vazamento de secret compromete integridade dos eventos do cliente | TRANSCRICAO | [09:22] Diego: |
| RFC-IMPACT-04 | docs/RFC.md | RISK | Prazo de 3 sprints, incluindo revisão de segurança | TRANSCRICAO | [09:45] Marcos: |

## ADRs (`docs/adrs/`)

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| ADR-001 | docs/adrs/ADR-001-outbox-pattern-mysql.md | DEC | Padrão outbox transacional em MySQL, sem infra nova | TRANSCRICAO | [09:06] Diego: |
| ADR-002 | docs/adrs/ADR-002-worker-processo-separado-polling.md | DEC | Worker como processo separado, polling de 2s | TRANSCRICAO | [09:09] Diego: |
| ADR-003 | docs/adrs/ADR-003-retry-backoff-exponencial-dlq.md | DEC | 5 tentativas, backoff 1m/5m/30m/2h/12h, DLQ em tabela separada | TRANSCRICAO | [09:17] Larissa: |
| ADR-004 | docs/adrs/ADR-004-hmac-sha256-secret-por-endpoint.md | DEC | HMAC-SHA256, secret por endpoint, rotação com grace period de 24h | TRANSCRICAO | [09:22] Sofia: |
| ADR-005 | docs/adrs/ADR-005-garantia-at-least-once-event-id.md | DEC | At-least-once com dedup via `X-Event-Id` | TRANSCRICAO | [09:26] Larissa: |
| ADR-006 | docs/adrs/ADR-006-reuso-padroes-existentes-projeto.md | DEC | Reuso de padrões de módulo, erro, log e validação existentes | TRANSCRICAO | [09:30] Larissa: |
| ADR-007 | docs/adrs/ADR-007-uuid-para-eventos-outbox.md | DEC | UUID como identificador dos eventos da outbox | TRANSCRICAO | [09:51] Larissa: |
| ADR-008 | docs/adrs/ADR-008-snapshot-payload-insercao-outbox.md | DEC | Snapshot do payload no momento da inserção | TRANSCRICAO | [09:52] Larissa: |

## FDD (`docs/FDD.md`)

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| FDD-FLOW-01 | docs/FDD.md | FLOW | Criação do evento dentro da transação de `changeStatus` via `publishWebhookEvent` | TRANSCRICAO | [09:41] Bruno: |
| FDD-FLOW-02 | docs/FDD.md | FLOW | Loop de polling do worker a cada 2s, lote ordenado por `created_at` | TRANSCRICAO | [09:09] Diego: |
| FDD-FLOW-03 | docs/FDD.md | FLOW | Progressão de retry com backoff exponencial | TRANSCRICAO | [09:17] Diego: |
| FDD-FLOW-04 | docs/FDD.md | FLOW | Movimentação para DLQ após 5ª falha e replay manual | TRANSCRICAO | [09:18] Diego: |
| FDD-CONTR-01 | docs/FDD.md | CONTR | `POST /api/v1/webhooks` — cadastro | TRANSCRICAO | [09:31] Marcos: |
| FDD-CONTR-02 | docs/FDD.md | CONTR | `GET /api/v1/webhooks` — listagem por customer | TRANSCRICAO | [09:33] Bruno: |
| FDD-CONTR-03 | docs/FDD.md | CONTR | `PATCH /api/v1/webhooks/:id` — edição | TRANSCRICAO | [09:33] Bruno: |
| FDD-CONTR-04 | docs/FDD.md | CONTR | `DELETE /api/v1/webhooks/:id` — remoção | TRANSCRICAO | [09:33] Bruno: |
| FDD-CONTR-05 | docs/FDD.md | CONTR | `POST /api/v1/webhooks/:id/rotate-secret` — rotação de secret | TRANSCRICAO | [09:21] Sofia: |
| FDD-CONTR-06 | docs/FDD.md | CONTR | `GET /api/v1/webhooks/:id/deliveries` — histórico de entregas | TRANSCRICAO | [09:34] Marcos: |
| FDD-CONTR-07 | docs/FDD.md | CONTR | `POST /api/v1/admin/webhooks/dead-letter/:id/replay` — replay (ADMIN) | TRANSCRICAO | [09:18] Diego: |
| FDD-CONTR-08 | docs/FDD.md | CONTR | Payload do evento e headers (`X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id`) | TRANSCRICAO | [09:43] Diego: |
| FDD-ERR-01 | docs/FDD.md | ERR | `WEBHOOK_NOT_FOUND` (404) | TRANSCRICAO | [09:28] Bruno: |
| FDD-ERR-02 | docs/FDD.md | ERR | `WEBHOOK_INVALID_URL` (400) | TRANSCRICAO | [09:28] Bruno: |
| FDD-ERR-03 | docs/FDD.md | ERR | `WEBHOOK_SECRET_REQUIRED` (400) | TRANSCRICAO | [09:28] Bruno: |
| FDD-ERR-04 | docs/FDD.md | ERR | `WEBHOOK_INVALID_EVENT_TYPE` (400) — inferido do padrão de validação Zod | CODIGO | src/modules/orders/order.schemas.ts |
| FDD-ERR-05 | docs/FDD.md | ERR | `WEBHOOK_PAYLOAD_TOO_LARGE` (422) | TRANSCRICAO | [09:23] Sofia: |
| FDD-ERR-06 | docs/FDD.md | ERR | `WEBHOOK_DEAD_LETTER_NOT_FOUND` (404) — inferido do padrão `NotFoundError` | CODIGO | src/shared/errors/http-errors.ts |
| FDD-ERR-07 | docs/FDD.md | ERR | `WEBHOOK_DELIVERY_NOT_FOUND` (404) — inferido do padrão `NotFoundError` | CODIGO | src/shared/errors/http-errors.ts |
| FDD-RESIL-01 | docs/FDD.md | RISK | Timeout de 10s por tentativa de entrega | TRANSCRICAO | [09:42] Diego: |
| FDD-RESIL-02 | docs/FDD.md | RISK | Retry com backoff exponencial (5 tentativas) | TRANSCRICAO | [09:15] Diego: |
| FDD-RESIL-03 | docs/FDD.md | RISK | DLQ como fallback após esgotar tentativas | TRANSCRICAO | [09:18] Diego: |
| FDD-RESIL-04 | docs/FDD.md | RISK | Isolamento de falha por endpoint (linhas independentes na outbox) | TRANSCRICAO | [09:06] Diego: |
| FDD-RESIL-05 | docs/FDD.md | RISK | Atomicidade: chamada HTTP nunca ocorre dentro da transação | TRANSCRICAO | [09:41] Diego: |
| FDD-OBS-01 | docs/FDD.md | OBS | Métricas de entrega (sucesso/falha, tempo de resposta) via `responseTimeMs` | TRANSCRICAO | [09:34] Marcos: |
| FDD-OBS-02 | docs/FDD.md | OBS | Log de auditoria do usuário admin que executa o replay | TRANSCRICAO | [09:36] Sofia: |
| FDD-OBS-03 | docs/FDD.md | OBS | Correlação de logs via `requestId`, reusando middleware existente | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-DEP-01 | docs/FDD.md | DEP | Nenhuma infraestrutura nova — reusa MySQL/Prisma existentes | CODIGO | prisma/schema.prisma |
| FDD-DEP-02 | docs/FDD.md | DEP | Implementação de HMAC atende à decisão de segurança da reunião | TRANSCRICAO | [09:20] Sofia: |
| FDD-DEP-03 | docs/FDD.md | DEP | Reuso do pacote `uuid` já presente no projeto | CODIGO | package.json |
| FDD-DEP-04 | docs/FDD.md | DEP | Novo script `worker`, espelhando o script `dev` existente | CODIGO | package.json |
| FDD-DEP-05 | docs/FDD.md | DEP | Novo processo a ser gerenciado em produção, separado da API | TRANSCRICAO | [09:11] Diego: |
| FDD-AC-01 | docs/FDD.md | AC | Falha na inserção da outbox causa rollback completo da mudança de status | TRANSCRICAO | [09:41] Bruno: |
| FDD-AC-02 | docs/FDD.md | AC | Entrega em até ~12s da transição (2s polling + latência de rede) | TRANSCRICAO | [09:02] Marcos: |
| FDD-AC-03 | docs/FDD.md | AC | 5 falhas consecutivas movem o evento para `webhook_dead_letter` | TRANSCRICAO | [09:17] Diego: |
| FDD-AC-04 | docs/FDD.md | AC | Replay sem role ADMIN retorna 403 (`requireRole`) | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-AC-05 | docs/FDD.md | AC | Secret anterior válida por 24h após rotação | TRANSCRICAO | [09:21] Sofia: |
| FDD-AC-06 | docs/FDD.md | AC | Envelope de erro do módulo consistente com o restante da API | CODIGO | src/middlewares/error.middleware.ts |
| FDD-RISK-01 | docs/FDD.md | RISK | Crescimento da outbox/DLQ sem rotina de arquivamento | TRANSCRICAO | [09:08] Diego: |
| FDD-RISK-02 | docs/FDD.md | RISK | Vazamento de secret compromete autenticidade das entregas | TRANSCRICAO | [09:22] Diego: |
| FDD-RISK-03 | docs/FDD.md | RISK | Cliente não implementa dedup por `X-Event-Id` corretamente | TRANSCRICAO | [09:25] Diego: |
| FDD-INTEG-01 | docs/FDD.md | INTEG | Extensão de `OrderService.changeStatus` para publicar evento na outbox | CODIGO | src/modules/orders/order.service.ts |
| FDD-INTEG-02 | docs/FDD.md | INTEG | Novas classes de erro estendem `AppError` | CODIGO | src/shared/errors/app-error.ts |
| FDD-INTEG-03 | docs/FDD.md | INTEG | Middleware de erro captura `AppError` sem alteração | CODIGO | src/middlewares/error.middleware.ts |
| FDD-INTEG-04 | docs/FDD.md | INTEG | Reuso de `authenticate` e `requireRole('ADMIN')` | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-INTEG-05 | docs/FDD.md | INTEG | Registro do router de webhooks em `buildApiRouter` | CODIGO | src/routes/index.ts |
| FDD-INTEG-06 | docs/FDD.md | INTEG | Instanciação de repository/service/controller em `buildControllers` | CODIGO | src/app.ts |
| FDD-INTEG-07 | docs/FDD.md | INTEG | Novos models Prisma seguindo convenções existentes (`uuid`, `@@map`) | CODIGO | prisma/schema.prisma |
| FDD-INTEG-08 | docs/FDD.md | INTEG | Novo entry point `src/worker.ts` espelhando o bootstrap de `server.ts` | CODIGO | src/server.ts |

## Resumo de Cobertura

- Total de linhas: 108.
- Linhas com Fonte = TRANSCRICAO: 89 (~82%).
- Linhas com Fonte = CODIGO: 19 (~18%), todas com caminho de arquivo real e existente no repositório.
- Todos os 8 ADRs, os 4 pares de alternativas/questões em aberto do RFC, os 12 requisitos funcionais e 5 não funcionais do PRD, os 7 endpoints + payload do FDD e os 8 pontos de integração com código existente estão cobertos.
