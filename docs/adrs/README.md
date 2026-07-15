# Architectural Decision Records

Este diretório armazena os ADRs (Architectural Decision Records) do projeto.
Cada decisão arquitetural relevante é registrada aqui em arquivos individuais,
nomeados no formato `ADR-NNN-titulo-em-kebab-case.md`.

## Índice — Sistema de Webhooks de Notificação de Pedidos

| ADR | Título | Status |
| --- | --- | --- |
| [ADR-001](./ADR-001-outbox-pattern-mysql.md) | Padrão Outbox em MySQL para propagação de eventos de webhook | Aceito |
| [ADR-002](./ADR-002-worker-processo-separado-polling.md) | Worker de entrega em processo separado, com polling de 2 segundos | Aceito |
| [ADR-003](./ADR-003-retry-backoff-exponencial-dlq.md) | Retry com backoff exponencial (5 tentativas) e DLQ em tabela separada | Aceito |
| [ADR-004](./ADR-004-hmac-sha256-secret-por-endpoint.md) | Assinatura HMAC-SHA256 com secret por endpoint e rotação com grace period | Aceito |
| [ADR-005](./ADR-005-garantia-at-least-once-event-id.md) | Garantia de entrega at-least-once com idempotência via X-Event-Id | Aceito |
| [ADR-006](./ADR-006-reuso-padroes-existentes-projeto.md) | Reuso máximo dos padrões arquiteturais já existentes no projeto | Aceito |
| [ADR-007](./ADR-007-uuid-para-eventos-outbox.md) | UUID como identificador dos eventos da outbox | Aceito |
| [ADR-008](./ADR-008-snapshot-payload-insercao-outbox.md) | Snapshot do payload no momento da inserção na outbox | Aceito |

Ver [docs/RFC.md](../RFC.md) para a proposta técnica que originou estas decisões e
[docs/TRACKER.md](../TRACKER.md) para a rastreabilidade de cada item até a transcrição
da reunião (`TRANSCRICAO.md`) ou o código-fonte.
