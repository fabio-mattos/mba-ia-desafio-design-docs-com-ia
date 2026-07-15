# ADR-006: Reuso máximo dos padrões arquiteturais já existentes no projeto

## Status

Aceito

## Contexto

O projeto já possui convenções consolidadas para módulos de domínio: cada recurso (`auth`, `users`, `customers`, `products`, `orders`) vive em `src/modules/<nome>` com `*.controller.ts`, `*.service.ts`, `*.repository.ts`, `*.routes.ts` e `*.schemas.ts`; erros seguem uma hierarquia baseada em `AppError` (`src/shared/errors/app-error.ts`) com subclasses específicas por domínio (ex.: `InsufficientStockError`, `InvalidStatusTransitionError` em `src/shared/errors/http-errors.ts`) e códigos de erro em `SCREAMING_SNAKE_CASE`; logging é centralizado via Pino (`src/shared/logger/index.ts`); e o middleware de erro centralizado (`src/middlewares/error.middleware.ts`) já trata instâncias de `AppError`, `ZodError` e `Prisma.PrismaClientKnownRequestError` de forma genérica.

A equipe discutiu explicitamente se o módulo de webhooks deveria introduzir algum padrão novo (nova forma de tratar erros, novo logger, nova estrutura de pastas) e decidiu que não: o objetivo é que o módulo de webhooks seja indistinguível, em estilo, dos módulos já existentes.

## Decisão

O módulo de webhooks é implementado como `src/modules/webhooks`, seguindo exatamente a mesma estrutura interna dos módulos existentes (controller, service, repository, routes, schemas), mais os arquivos específicos do worker (`webhook.worker.ts` ou `webhook.processor.ts`, contendo a lógica de processamento, referenciado a partir do novo entry point `src/worker.ts`).

Erros do módulo estendem `AppError` com códigos prefixados por `WEBHOOK_` (ex.: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`), seguindo o mesmo padrão de `INSUFFICIENT_STOCK` e `INVALID_STATUS_TRANSITION`. Nenhuma mudança é necessária no `error.middleware.ts` — ele já captura qualquer subclasse de `AppError` genericamente.

Logging usa a instância Pino já existente (`src/shared/logger/index.ts`), sem introduzir um logger paralelo. Validação de entrada usa Zod, seguindo o padrão de `*.schemas.ts` e o middleware `validate` (`src/middlewares/validate.middleware.ts`) já usado pelos demais módulos. Autenticação e autorização reusam `authenticate` e `requireRole` de `src/middlewares/auth.middleware.ts` sem alterações.

O worker usa sua própria instância de `PrismaClient`, conectando ao mesmo `DATABASE_URL`, mas como processo Node separado (ver [ADR-002](./ADR-002-worker-processo-separado-polling.md)).

## Alternativas Consideradas

1. **Criar um subsistema de erros próprio para webhooks** (ex.: classe base separada de `AppError`) — descartada porque duplicaria comportamento já coberto pelo middleware de erro genérico e quebraria a consistência de contrato de erro (`{ error: { code, message, details } }`) que o resto da API já expõe.
2. **Introduzir um logger dedicado para o worker** — descartada porque Pino já é a solução de logging estruturado do projeto inteiro; um logger paralelo fragmentaria observabilidade sem ganho correspondente.

## Consequências

**Positivas**
- Curva de aprendizado mínima para qualquer desenvolvedor já familiarizado com o projeto — o módulo de webhooks "parece" com os outros módulos.
- Zero mudanças necessárias em `error.middleware.ts`, `validate.middleware.ts` ou `auth.middleware.ts` — reuso direto, sem forks nem duplicação.
- Contrato de erro da API permanece uniforme entre todos os módulos, inclusive webhooks.

**Negativas**
- Caso o worker precise, no futuro, de necessidades de observabilidade ou tratamento de erro muito diferentes do padrão HTTP request/response atual (ex.: alertas específicos de falha de entrega), será necessário estender os padrões existentes sem quebrá-los para os demais módulos — não avaliado nesta decisão.
- O acoplamento ao padrão de módulo existente significa que qualquer refatoração futura da arquitetura de módulos do projeto (ex.: mudar de camadas para outro estilo) afeta também o módulo de webhooks.

## Fontes

- Transcrição: [09:27]–[09:30] (Bruno, Diego, Larissa) — estrutura de módulo, padrão de erros com prefixo `WEBHOOK_`, reuso de Pino e do middleware de erro, PrismaClient separado por processo.
- Código: `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts`, `src/middlewares/error.middleware.ts`, `src/middlewares/auth.middleware.ts`, `src/middlewares/validate.middleware.ts`, `src/shared/logger/index.ts`, `src/modules/customers/` (exemplo de módulo seguindo o padrão).
