# PRD — Sistema de Webhooks de Notificação de Pedidos

## Resumo e Contexto da Feature

O Order Management System (OMS) hoje não possui nenhum mecanismo de notificação externa: clientes integrados só descobrem mudanças de status de pedido consultando repetidamente `GET /orders`. Esta feature adiciona um sistema de **webhooks outbound**: quando o status de um pedido muda, o sistema notifica, via HTTP assinado, os endpoints previamente cadastrados pelo cliente, de forma assíncrona e sem impacto na transação de negócio existente (`OrderService.changeStatus`, `src/modules/orders/order.service.ts`). O detalhamento técnico da solução está no [RFC](./RFC.md) e no [FDD](./FDD.md); as decisões individuais estão nos [ADRs](./adrs/).

## Problema e Motivação

Três clientes B2B integrados à plataforma — Atlas Comercial, MaxDistribuição e Nova Cargo — solicitaram formalmente ser notificados em tempo real quando o status de seus pedidos muda. Hoje eles fazem polling periódico em `GET /orders`, o que a Atlas Comercial descreveu como uma integração "lenta e cara". A Atlas sinalizou risco de migração para um concorrente caso a feature não seja entregue até o fim do trimestre (`TRANSCRICAO.md`, [09:00]).

O requisito de latência declarado pelos clientes é qualquer valor abaixo de 10 segundos após a mudança de status ([09:02]).

## Público-Alvo e Cenários de Uso

- **Clientes B2B integrados via API** (perfil inicial: Atlas Comercial, MaxDistribuição, Nova Cargo) que consomem a API do OMS através de usuários próprios autenticados por JWT do sistema (não há JWT específico de "cliente" — o cliente é representado por um usuário operador existente) ([09:32]).
- **Cenário principal:** o cliente cadastra um webhook informando a URL de seu sistema e os status de pedido que deseja acompanhar; a partir daí, toda transição relevante gera uma notificação HTTP assinada para essa URL.
- **Cenário de auditoria/operação:** um administrador da plataforma (role `ADMIN`) reprocessa manualmente um evento que falhou definitivamente, após identificar e resolver a causa raiz do lado do cliente ([09:18]–[09:19], [09:35]–[09:36]).

## Objetivos e Métricas de Sucesso

| Objetivo | Métrica |
| --- | --- |
| Eliminar a necessidade de polling em `GET /orders` para os clientes integrados. | 100% das transições de status elegíveis (dentro do filtro de eventos configurado pelo cliente) geram uma tentativa de entrega em até 10 segundos após a mudança ([09:02], [09:10]). |
| Entregar a feature dentro do prazo comprometido com a Atlas Comercial. | Implementação estimada e comunicada em **3 sprints**, incluindo revisão de segurança dedicada no fim ([09:45]–[09:47]). |
| Manter notificações confiáveis mesmo com indisponibilidade temporária do cliente. | Eventos sobrevivem a até **~15 horas** de indisponibilidade do endpoint do cliente (5 tentativas com backoff de 1m/5m/30m/2h/12h) antes de exigir intervenção manual via DLQ ([09:15]–[09:17]). |

## Escopo

### Dentro do escopo

- Cadastro, edição, remoção e listagem de webhooks por cliente (CRUD), com filtro de status de interesse por webhook ([09:31]–[09:33]).
- Entrega assíncrona de eventos de mudança de status via padrão outbox + worker separado.
- Autenticação da notificação via HMAC-SHA256 com secret exclusiva por webhook, incluindo rotação com grace period de 24h ([09:20]–[09:22]).
- Garantia de entrega at-least-once, com `X-Event-Id` para deduplicação do lado do cliente ([09:24]–[09:26]).
- Retry com backoff exponencial e Dead Letter Queue para falhas permanentes, com reprocessamento manual via endpoint administrativo restrito a role `ADMIN` ([09:14]–[09:19], [09:35]–[09:36]).
- Histórico de entregas por webhook (últimas 100, com status, payload, response e tempo de resposta) ([09:34]).

### Fora de escopo

- **Notificação de fallback por e-mail** em caso de falhas consecutivas de entrega — explicitamente descartado para esta fase pela Tech Lead: "Email tá fora de escopo dessa fase. Talvez próxima fase" ([09:37]–[09:38]).
- **Dashboard visual** para o cliente acompanhar seus webhooks — adiado; é considerado projeto separado do time de frontend, a feature entrega apenas endpoints ([09:39]–[09:40]).
- **Rate limiting de envio** por cliente em picos de mudança de status — levantado como ponto em aberto e explicitamente adiado: "a gente observa e implementa se virar problema" ([09:38]–[09:39]).
- **Arquivamento/expurgo de eventos entregues** na outbox após um período — mencionado como necessário eventualmente, mas fora do escopo desta feature ([09:08]).
- **Escala para múltiplos workers concorrentes** com garantia de ordering global — tratado como problema futuro, não resolvido nesta fase ([09:12]–[09:13]).
- **Webhooks inbound** (clientes enviando eventos para a plataforma) — descartado logo no início da reunião; o escopo é exclusivamente outbound ([09:02]–[09:03]).

## Requisitos

### Requisitos Funcionais

| ID | Requisito | Fonte |
| --- | --- | --- |
| RF-01 | Cliente pode cadastrar um webhook informando URL e lista de status de interesse; a secret é gerada pela plataforma e devolvida na criação. | [09:31] |
| RF-02 | Cliente pode editar um webhook cadastrado (URL, status de interesse, estado ativo/inativo). | [09:33] |
| RF-03 | Cliente pode remover um webhook cadastrado. | [09:33] |
| RF-04 | Cliente pode listar os webhooks cadastrados de um customer. | [09:33] |
| RF-05 | O sistema só publica um evento se houver ao menos um webhook do customer inscrito naquele status específico (filtro aplicado na inserção). | [09:33]–[09:34] |
| RF-06 | Cliente pode consultar o histórico das últimas 100 entregas de um webhook (sucesso/falha, payload, response, tempo de resposta). | [09:34] |
| RF-07 | Administrador (role `ADMIN`) pode reprocessar manualmente um evento que caiu em Dead Letter Queue; a ação é registrada para auditoria. | [09:18]–[09:19], [09:35]–[09:36] |
| RF-08 | O sistema notifica automaticamente o(s) webhook(s) interessado(s) sempre que o status de um pedido muda, sem bloquear a transação de mudança de status. | [09:03]–[09:08] |
| RF-09 | Cada notificação é assinada com HMAC-SHA256, permitindo ao cliente verificar autenticidade e integridade do payload. | [09:19]–[09:20] |
| RF-10 | Cliente pode rotacionar a secret do seu webhook via API; a secret anterior permanece válida por 24h em paralelo. | [09:21]–[09:22] |
| RF-11 | O sistema garante entrega at-least-once e inclui um identificador único (`X-Event-Id`) em cada notificação, para deduplicação do lado do cliente. | [09:24]–[09:26] |
| RF-12 | Em caso de falha de entrega, o sistema tenta reentrega automaticamente com backoff exponencial, até 5 tentativas, antes de mover o evento para a Dead Letter Queue. | [09:14]–[09:18] |

### Requisitos Não Funcionais

| ID | Requisito | Fonte |
| --- | --- | --- |
| RNF-01 | Latência entre a mudança de status e a primeira tentativa de entrega deve ficar abaixo de 10 segundos em condições normais. | [09:02], [09:09]–[09:10] |
| RNF-02 | A URL cadastrada para um webhook deve obrigatoriamente usar HTTPS; cadastro com `http` é recusado. | [09:23] |
| RNF-03 | O payload de um evento não pode exceder 64KB; se exceder, o envio falha em vez de truncar o conteúdo. | [09:23]–[09:24] |
| RNF-04 | Cada chamada HTTP de entrega tem timeout de 10 segundos. | [09:42] |
| RNF-05 | O módulo de webhooks deve seguir os mesmos padrões arquiteturais já existentes no projeto (estrutura de módulo, tratamento de erros, logging, validação). | [09:27]–[09:30] |

## Decisões e Trade-offs Principais

- **Entrega assíncrona via outbox, não síncrona:** adiciona latência mínima (polling de 2s) em troca de nunca bloquear a transação de mudança de status de um pedido por causa de um cliente lento ou indisponível. Ver [ADR-001](./adrs/ADR-001-outbox-pattern-mysql.md).
- **Outbox em MySQL, não fila externa (Redis, etc.):** menor custo operacional para um time pequeno, em troca de menor capacidade de escala nativa da solução. Ver [ADR-001](./adrs/ADR-001-outbox-pattern-mysql.md).
- **At-least-once, não exactly-once:** simplicidade de implementação, transferindo a responsabilidade de deduplicação para o cliente via `X-Event-Id`. Ver [ADR-005](./adrs/ADR-005-garantia-at-least-once-event-id.md).
- **5 tentativas com backoff de até 12h (~15h total), não 3 tentativas nem retry indefinido:** cobre casos reais de indisponibilidade prolongada de clientes sem deixar eventos presos para sempre. Ver [ADR-003](./adrs/ADR-003-retry-backoff-exponencial-dlq.md).
- **Secret HMAC por endpoint, não secret global da plataforma:** maior granularidade de segurança (isola o impacto de um vazamento), em troca de mais registros de secret para gerenciar. Ver [ADR-004](./adrs/ADR-004-hmac-sha256-secret-por-endpoint.md).

## Dependências

- Depende do fluxo existente de mudança de status de pedidos (`OrderService.changeStatus`, `src/modules/orders/order.service.ts`) como única fonte de eventos.
- Depende da infraestrutura de banco de dados já existente (MySQL via Prisma) — nenhuma infraestrutura nova é introduzida.
- Depende de uma revisão de segurança dedicada (mínimo 2 dias úteis) pela engenheira de segurança antes do deploy, com foco em HMAC e geração/rotação de secret ([09:46]).
- Depende da comunicação ativa do Product Manager com os clientes B2B sobre o contrato de integração (formato de payload, headers, necessidade de deduplicação por `X-Event-Id`) via portal do desenvolvedor ([09:26], [09:36], [09:40]).

## Riscos e Mitigação

| Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- |
| Atlas Comercial migra para um concorrente caso o prazo não seja cumprido. | Média | Alto | Prazo de 3 sprints estimado e comunicado à Atlas pelo PM, incluindo folga para revisão de segurança ([09:45]–[09:47]). |
| Secret HMAC vazada do lado do cliente compromete autenticidade das notificações daquele endpoint (já ocorreu incidente similar no passado). | Média | Alto | Secret exclusiva por endpoint (isola o impacto), suporte a rotação com grace period de 24h, revisão de segurança dedicada antes do deploy ([09:21]–[09:22], [09:46]). |
| Indisponibilidade do cliente por mais de ~15h causa perda definitiva de eventos daquele período. | Baixa | Médio | Eventos não entregues após as 5 tentativas vão para Dead Letter Queue, com reprocessamento manual disponível via endpoint administrativo ([09:18]–[09:19]). |
| Ausência de rate limiting de saída sobrecarrega o endpoint do cliente em picos de mudança de status (ex.: 50 pedidos mudando em um minuto). | Baixa | Médio | Time decidiu observar o comportamento em produção e avaliar implementação futura caso vire problema real ([09:38]–[09:39]). |

## Critérios de Aceite

- Os três clientes solicitantes (Atlas Comercial, MaxDistribuição, Nova Cargo) conseguem cadastrar webhooks e recebem notificações de mudança de status dos seus pedidos.
- Nenhuma mudança de status de pedido é perdida por falha de rede com o cliente — em caso de falha de entrega, o evento permanece no fluxo de retry até sucesso ou DLQ.
- O cliente consegue verificar a autenticidade de cada notificação recebida usando a secret do seu webhook e o header `X-Signature`.
- O cliente consegue consultar o histórico de entregas do seu webhook via API.
- Um administrador consegue reprocessar manualmente um evento em Dead Letter Queue, e essa ação fica registrada para auditoria.

## Estratégia de Testes e Validação

- Testes automatizados de integração seguindo o padrão já estabelecido no projeto (`tests/orders.test.ts`, `tests/helpers/factories.ts`, `tests/setup.ts`, executados via Vitest + Supertest), cobrindo o CRUD de webhooks, o filtro de eventos, a geração e verificação de assinatura HMAC, e a extensão de `OrderService.changeStatus`.
- Teste dedicado simulando indisponibilidade do endpoint do cliente (mock HTTP) para validar a progressão de retry/backoff e a movimentação correta para a Dead Letter Queue após a 5ª falha.
- Teste do endpoint de replay de DLQ validando a restrição de role `ADMIN` e o registro de auditoria.
- Revisão de segurança manual dedicada (mínimo 2 dias úteis), feita pela engenharia de segurança, com foco em HMAC e no ciclo de vida da secret (geração, rotação, grace period), antes do deploy em produção ([09:46]).
