# ADR-003: Retry com backoff exponencial (5 tentativas) e Dead Letter Queue em tabela separada

## Status

Aceito

## Contexto

Endpoints de clientes podem estar temporariamente indisponíveis (deploy, manutenção, instabilidade de rede). O worker (ver [ADR-002](./ADR-002-worker-processo-separado-polling.md)) precisa de uma política de nova tentativa que equilibre dar tempo suficiente para o cliente se recuperar sem deixar eventos "pendurados" indefinidamente.

A equipe discutiu o número de tentativas: 3 tentativas foi proposto e descartado, pois a equipe já teve um caso real de cliente com indisponibilidade de duas horas em manutenção planejada — três tentativas em uma janela curta matariam o evento antes do cliente voltar. Retry indefinido também foi descartado, por deixar eventos presos para sempre caso o cliente tenha saído de operação.

Também foi discutido onde registrar eventos que esgotam as tentativas: usar um campo de status "failed" na própria `webhook_outbox`, ou uma tabela dedicada. A equipe optou por uma tabela separada (`webhook_dead_letter`) para manter a outbox principal enxuta (só eventos ativos) e ter um local dedicado com evidências para debug e reprocessamento manual.

## Decisão

O worker tenta entregar cada evento até **5 vezes**, com backoff exponencial entre tentativas: **1 minuto, 5 minutos, 30 minutos, 2 horas, 12 horas** — totalizando cerca de 15 horas entre a primeira falha e a última tentativa.

Timeout de cada chamada HTTP: **10 segundos**; ausência de resposta nesse intervalo é tratada como falha e conta como uma tentativa.

Após a 5ª tentativa falhar, o evento é movido para uma tabela dedicada, `webhook_dead_letter`, contendo o payload, o motivo da falha e o timestamp. O evento correspondente sai do fluxo ativo da `webhook_outbox`.

Reprocessamento de eventos em DLQ é **manual**, via endpoint administrativo `POST /admin/webhooks/dead-letter/:id/replay`, protegido por role `ADMIN` (ver [ADR-004](./ADR-004-hmac-sha256-secret-por-endpoint.md) para autenticação de webhooks e FDD para detalhes de autorização deste endpoint), que recoloca o evento na outbox com status pendente.

## Alternativas Consideradas

1. **3 tentativas** — descartada por ser agressiva demais: um cliente com indisponibilidade de algumas horas (caso real já observado pela equipe) perderia eventos antes de voltar ao ar.
2. **Retry indefinido** — descartada por deixar eventos presos indefinidamente na fila caso o cliente nunca volte a responder, sem um ponto de decisão claro de "isto é uma falha permanente".
3. **Marcar como `failed` na própria `webhook_outbox` em vez de tabela separada** — descartada em favor de uma tabela dedicada (`webhook_dead_letter`), por manter a outbox principal com leitura mais limpa (só eventos ativos) e por oferecer um local mais adequado para reter evidências de falha (motivo, payload) para debug e reprocessamento.

## Consequências

**Positivas**
- Janela de retry de ~15 horas cobre casos reais de indisponibilidade prolongada de clientes (manutenções, incidentes), reduzindo perda de eventos por falhas transitórias.
- Separar sucesso/pendente (outbox) de falha permanente (DLQ) simplifica as consultas do worker, que só precisa varrer eventos ativos.
- DLQ com motivo e payload documentados viabiliza diagnóstico e reprocessamento manual controlado (endpoint admin), sem exigir acesso direto ao banco.

**Negativas**
- Um cliente cujo endpoint fica fora do ar por mais de ~15 horas perde definitivamente os eventos gerados nesse período, exigindo intervenção manual (replay) para recuperá-los.
- Cinco tentativas com backoff de até 12 horas mantêm eventos "vivos" na outbox por mais tempo, exigindo que a tabela suporte esse volume até a resolução (sucesso ou DLQ).
- Reprocessamento manual via endpoint admin depende de um operador identificar e agir sobre a falha — não há reenvio automático após entrada na DLQ.

## Fontes

- Transcrição: [09:14]–[09:19] (Diego, Bruno, Larissa) — número de tentativas, progressão do backoff, decisão de tabela separada para DLQ e endpoint de replay.
- Transcrição: [09:42] (Sofia, Diego) — timeout de 10 segundos por chamada HTTP.
