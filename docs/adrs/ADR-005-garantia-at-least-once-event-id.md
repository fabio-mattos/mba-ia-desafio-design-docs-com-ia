# ADR-005: Garantia de entrega at-least-once com idempotência via X-Event-Id

## Status

Aceito

## Contexto

Dado o modelo de retry com backoff (ver [ADR-003](./ADR-003-retry-backoff-exponencial-dlq.md)), é possível que uma entrega seja considerada falha pelo worker (ex.: timeout de 10s) mesmo que o cliente tenha efetivamente recebido e processado a requisição — nesse cenário, uma nova tentativa geraria uma entrega duplicada do mesmo evento. A equipe discutiu se deveria se comprometer com garantia de entrega exactly-once (nenhuma duplicata possível) ou at-least-once (duplicatas possíveis, mas nunca perda de evento).

Garantir exactly-once exigiria coordenação transacional entre os dois lados (plataforma e cliente), o que a equipe considerou complexidade desproporcional ao problema. A alternativa adotada — at-least-once combinada com um identificador único de evento para deduplicação do lado do cliente — foi reconhecida como o padrão adotado por provedores de webhook de mercado (citados na reunião: Stripe, GitHub).

## Decisão

O sistema garante entrega **at-least-once**: o mesmo evento pode, em cenários de falha (timeout, retry), ser entregue mais de uma vez ao cliente. Para permitir deduplicação do lado do cliente, cada evento carrega um identificador único **gerado como UUID no momento em que entra na `webhook_outbox`**, enviado no header `X-Event-Id` em toda tentativa de entrega daquele evento (inclusive retries). O cliente é responsável por usar esse identificador para deduplicar processamento repetido do mesmo evento.

Essa decisão é documentada de forma destacada na documentação voltada a desenvolvedores externos (portal do cliente), como responsabilidade explícita de integração.

## Alternativas Consideradas

1. **Garantia exactly-once** — descartada por exigir coordenação transacional entre plataforma e cliente (ex.: two-phase commit ou acknowledgment idempotente com contrato mais rígido), complexidade considerada desproporcional ao ganho, frente a uma solução mais simples (at-least-once + dedup) que resolve o problema na prática.
2. **Sem identificador de deduplicação (at-least-once "puro", sem X-Event-Id)** — descartada porque deixaria o cliente sem qualquer meio de distinguir uma entrega duplicada de um novo evento, tornando inviável qualquer tentativa de deduplicação do lado dele.

## Consequências

**Positivas**
- Modelo simples de implementar e operar do lado da plataforma — não exige rastrear acknowledgments granulares por cliente.
- Alinhado com prática de mercado já familiar a integradores (Stripe, GitHub), reduzindo fricção de adoção pelos clientes B2B.
- Combinado com o retry do [ADR-003](./ADR-003-retry-backoff-exponencial-dlq.md), prioriza nunca perder um evento em favor de, ocasionalmente, entregá-lo mais de uma vez.

**Negativas**
- Transfere para o cliente a responsabilidade de implementar deduplicação por `X-Event-Id`; um cliente que não implementar isso corretamente pode processar o mesmo evento de negócio mais de uma vez do lado dele.
- Não há, do lado da plataforma, uma forma de garantir que o cliente de fato deduplicou — a mitigação é puramente por documentação e contrato de API.

## Fontes

- Transcrição: [09:24]–[09:26] (Diego, Bruno, Sofia, Marcos) — decisão de at-least-once, X-Event-Id como UUID gerado na inserção do evento, comparação com Stripe/GitHub, documentação no portal do desenvolvedor.
