# ADR-002: Worker de entrega em processo separado, com polling de 2 segundos

## Status

Aceito

## Contexto

Eventos inseridos na `webhook_outbox` (ver [ADR-001](./ADR-001-outbox-pattern-mysql.md)) precisam ser lidos e entregues aos endpoints HTTP dos clientes. A equipe discutiu duas dimensões dessa decisão: (1) onde o processo consumidor roda, e (2) como ele descobre que há trabalho a fazer.

Sobre onde rodar: rodar o consumidor dentro do mesmo processo da API (`src/server.ts`) foi descartado porque um restart da API (deploy, crash, scale down) derrubaria o worker junto, mesmo sem necessidade.

Sobre como descobrir trabalho: foi avaliado usar um trigger de banco de dados para notificar o worker de novos eventos. Isso foi descartado porque o MySQL não tem um mecanismo nativo equivalente ao `LISTEN`/`NOTIFY` do PostgreSQL — um trigger só executa SQL dentro do próprio banco, não consegue notificar um processo externo sem soluções improvisadas (escrever em arquivo, chamar um endpoint a partir do trigger), o que a equipe considerou frágil e fora do padrão do projeto.

O requisito de negócio de latência aceitável é "abaixo de 10 segundos" ([09:02], Marcos). Um polling de intervalo curto atende esse requisito com folga.

## Decisão

O worker roda como um **processo Node.js separado da API**, com um novo entry point `src/worker.ts` e um script `npm run worker`, seguindo a mesma convenção de entry point já usada por `src/server.ts`. O worker conecta-se ao mesmo banco (`DATABASE_URL`) e usa a mesma stack (Prisma, TypeScript), mas com sua **própria instância de `PrismaClient`**, já que `PrismaClient` é escopado por processo.

O worker consulta a `webhook_outbox` em **loop de polling a cada 2 segundos**, buscando os eventos pendentes mais antigos (ordenados por `created_at`) em lotes pequenos, processa e marca o status de cada um.

Como consequência de ser um único worker processando em ordem de `created_at`, a entrega ao cliente preserva a ordem relativa dos eventos de um mesmo `order_id`. Não há garantia de ordering global entre pedidos diferentes, e essa garantia por `order_id` deixa de existir se o sistema evoluir para múltiplos workers concorrentes no futuro (não implementado nesta fase).

## Alternativas Consideradas

1. **Worker embutido no mesmo processo da API** — descartado porque um restart da API (rotineiro em deploys) derrubaria a entrega de webhooks sem necessidade, acoplando disponibilidade de duas responsabilidades distintas.
2. **Notificação via trigger de banco de dados** — descartado porque o MySQL não oferece um mecanismo nativo de notificação de processos externos (diferente do `NOTIFY`/`LISTEN` do Postgres); a alternativa de fazer o trigger escrever em arquivo ou chamar um endpoint foi considerada frágil e fora do padrão de infraestrutura do time.
3. **Múltiplos workers concorrentes desde já** — não implementado nesta fase; discutido como problema futuro, a ser resolvido por particionamento por `order_id` ou lock pessimista somente se a necessidade de escala aparecer.

## Consequências

**Positivas**
- Ciclo de vida do worker é independente do ciclo de vida da API — um redeploy da API não interrompe a entrega de webhooks em andamento, e vice-versa.
- Latência máxima de 2 segundos entre inserção do evento e leitura pelo worker atende com folga o requisito de "abaixo de 10 segundos" do cliente.
- Implementação simples, sem dependência de infraestrutura de mensageria.

**Negativas**
- Latência mínima de 2 segundos é inerente ao modelo (pior caso: evento inserido logo após o worker terminar seu ciclo de leitura).
- Exige operar um segundo processo em produção (deploy, monitoramento, restart), com seu próprio ciclo de vida e healthcheck.
- Ordering de eventos só é garantida por `order_id` e apenas enquanto houver um único worker ativo; escalar para múltiplos workers exige trabalho adicional de particionamento que não está coberto por esta decisão.

## Fontes

- Transcrição: [09:09]–[09:13] (Diego, Bruno, Larissa, Marcos) — polling vs. trigger, decisão de 2 segundos, discussão de ordering.
- Transcrição: [09:11] (Diego, Larissa, Bruno) — worker como processo separado, entry point e Prisma client próprio.
- Código: `src/server.ts` (padrão de entry point a ser replicado por `src/worker.ts`), `src/config/database.ts` (PrismaClient), `package.json` (scripts `dev`/`start`).
