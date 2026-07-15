## Fabio Celso de Mattos 
## MBA Engenharia de Sofware com IA - Fullcycle
## Turma: Setembro 2025


# Da Reunião ao Documento: Design Docs Gerados por IA

> O anúncio original do desafio (descrição, critérios de aceite, estrutura obrigatória) permanece disponível no README do repositório base: [devfullcycle/mba-ia-desafio-design-docs-com-ia](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia). O conteúdo abaixo documenta o **processo de produção** desta entrega específica.

## Sobre o Desafio

Este desafio parte de uma transcrição literal de uma reunião técnica (`TRANSCRICAO.md`) em que a Tech Lead, o PM, dois engenheiros e a engenheira de segurança decidem como construir um Sistema de Webhooks de Notificação de Pedidos sobre um Order Management System (OMS) real já existente em `src/`. Nada dessa decisão foi documentado além da própria call. A tarefa é transformar essa conversa — mais o código-fonte da aplicação — em um pacote de documentação técnica acionável: PRD, RFC, FDD, entre 5 e 8 ADRs, um Tracker de rastreabilidade e este README.

O trabalho não envolve escrever nenhuma linha de código de aplicação (`src/`, `prisma/`, `tests/` permanecem intocados): é um exercício de leitura crítica de uma reunião ruidosa — que mistura decisões fechadas, requisitos, pontos descartados e ideias adiadas — e de código real, extraindo apenas o que tem origem identificável e organizando isso na "altura" certa de cada documento.

## Ferramentas de IA Usadas

| Ferramenta | Papel nesta entrega |
| --- | --- |
| **Claude Code** (Anthropic, modelo Sonnet 5) | Ferramenta única e principal de produção. Leu `TRANSCRICAO.md` e todo o código-fonte relevante (`src/modules/orders`, `src/shared/errors`, `src/middlewares`, `prisma/schema.prisma`); mapeou decisões, requisitos e pontos de integração; redigiu todos os documentos (ADRs, RFC, FDD, PRD, Tracker, este README); executou o versionamento em git (branch dedicada, commits por fase) e a configuração do fork via GitHub CLI. |

Apenas uma ferramenta de IA foi usada nesta execução — toda a produção ocorreu em uma sessão orquestrada de Claude Code, com o autor no papel de maestro: definindo a tarefa, corrigindo o rumo (ex.: nome correto do repositório no fork) e revisando o resultado final contra os critérios de aceite do desafio.

## Fluxo de Trabalho Adotado

A produção seguiu a ordem sugerida pelo enunciado do desafio — decisões primeiro, documentos de maior altitude por último — porque cada documento depende do anterior:

1. **Exploração.** Leitura completa de `TRANSCRICAO.md` e dos arquivos de código relevantes (`order.service.ts`, `order.status.ts`, `app-error.ts`, `http-errors.ts`, `error.middleware.ts`, `auth.middleware.ts`, `validate.middleware.ts`, `schema.prisma`, um módulo de referência completo — `customers` — para entender o padrão de controller/service/repository/routes/schemas). Nenhum documento foi escrito nesta fase; o objetivo era só mapear decisões com timestamp, requisitos, itens descartados e pontos de integração.
2. **ADRs primeiro** (`docs/adrs/`, 8 arquivos) — as decisões fechadas na reunião formam o esqueleto de tudo o que vem depois.
3. **RFC** (`docs/RFC.md`) — a proposta técnica consolidada em cima dos ADRs, com as alternativas descartadas e as questões deixadas em aberto na reunião.
4. **FDD** (`docs/FDD.md`) — o detalhamento de implementação (fluxos, contratos HTTP, matriz de erros, integração com 8 arquivos reais do código).
5. **PRD** (`docs/PRD.md`) — produzido por último entre os documentos "grandes", como consolidação de mais alto nível agora que RFC/FDD/ADRs já existiam.
6. **Tracker** (`docs/TRACKER.md`) — varredura de todos os documentos prontos, linha a linha, ligando cada item a um timestamp da transcrição ou a um caminho de arquivo real.
7. **Este README** — escrito por último, documentando o processo já concluído.

Cada fase foi commitada separadamente em uma branch de trabalho (`docs/webhooks-design-docs`), sem nenhum commit direto na `main`, conforme instrução explícita de manter a `main` limpa até revisão.

## Prompts Personalizados

Dois exemplos de instruções que guiaram etapas específicas da produção (adaptadas das orientações do próprio enunciado do desafio, especializadas para este cenário):

**1. Instrução usada na fase de exploração, antes de escrever qualquer documento:**

```
Leia integralmente TRANSCRICAO.md e o código em src/ e prisma/schema.prisma.
Antes de escrever qualquer documento, produza um mapeamento de:
(1) decisões fechadas, com timestamp e quem decidiu;
(2) requisitos funcionais explícitos;
(3) itens explicitamente descartados ou adiados para fases futuras;
(4) pontos de integração com o código existente (arquivos, métodos, padrões
    de erro reutilizáveis).
Não gere PRD, RFC, FDD ou ADRs ainda — apenas o mapeamento.
```

**2. Instrução usada na produção do Tracker, para conter alucinação:**

```
Para cada item registrado em PRD, RFC, FDD e nos ADRs, encontre a linha
exata em TRANSCRICAO.md (formato [hh:mm] Nome:) ou o caminho de arquivo em
src/ ou prisma/ que sustenta aquela afirmação. Se não for possível localizar
uma origem defensável, não inclua o item no documento de origem — remova ou
ajuste antes de rastrear. Gere docs/TRACKER.md como tabela com colunas
ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização.
```

## Iterações e Ajustes

O processo teve três passagens principais — exploração, produção sequencial dos documentos, e revisão cruzada — com pontos de ajuste explícitos ao longo do caminho:

1. **Convenção de rotas.** A primeira ideia para os contratos do FDD seguia um padrão REST aninhado (`/customers/:id/webhooks`). Ao reler `order.schemas.ts` e `customer.routes.ts`, ficou claro que o projeto usa exclusivamente rotas planas com `customerId` no corpo (criação) ou na query (listagem/filtro) — o mesmo padrão de `orders` e `customers`. Os 7 endpoints do FDD foram ajustados para essa convenção real, em vez de uma convenção REST genérica plausível mas inconsistente com o resto da API.
2. **Códigos de erro inferidos vs. literais.** A transcrição cita literalmente apenas três códigos de erro (`WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`, [09:28] Bruno). Os demais códigos da matriz de erros do FDD (ex.: `WEBHOOK_DEAD_LETTER_NOT_FOUND`) foram inferidos por analogia ao padrão já existente em `http-errors.ts`. No Tracker, esses dois grupos foram deliberadamente marcados com fontes diferentes (`TRANSCRICAO` vs. `CODIGO`) em vez de atribuir a todos uma origem única e imprecisa — evitar essa mistura foi um ajuste consciente para não fabricar rastreabilidade que não existe.
3. **Sobreposição de riscos entre PRD e FDD.** Uma primeira lista de riscos repetia quase literalmente os mesmos itens em PRD e FDD. Foram reseparados por altitude: o PRD ficou com riscos de negócio (churn do cliente, prazo), o FDD com riscos técnicos de implementação (worker travado em `PROCESSING`, crescimento de tabela) — seguindo o próprio alerta do enunciado de que conteúdo duplicado entre documentos é sinal de que algo está no lugar errado.
4. **Setup de ferramental fora do plano inicial.** A entrega exige um fork público no GitHub, mas o ambiente não tinha o `gh` CLI disponível. Isso exigiu uma etapa adicional não prevista originalmente: instalar o CLI via `winget`, autenticar, e só então criar o fork e configurar os remotes (`origin` apontando para o fork, `upstream` para o repositório base) — um ajuste de processo, não de conteúdo.

## Como Navegar a Entrega

Ordem de produção (bottom-up, decisões primeiro) e ordem sugerida de leitura (top-down, contexto primeiro) são propositalmente diferentes:

1. **[docs/PRD.md](./docs/PRD.md)** — comece aqui para entender o problema, o público e o escopo.
2. **[docs/RFC.md](./docs/RFC.md)** — a proposta técnica de alto nível, com alternativas descartadas e questões em aberto.
3. **[docs/adrs/](./docs/adrs/)** — cada decisão individual referenciada pelo RFC, com contexto e consequências (comece pelo [índice](./docs/adrs/README.md)).
4. **[docs/FDD.md](./docs/FDD.md)** — o detalhamento de implementação: fluxos, contratos HTTP, matriz de erros e integração com o código existente.
5. **[docs/TRACKER.md](./docs/TRACKER.md)** — para conferir, item a item, a origem de qualquer afirmação nos documentos acima (transcrição ou código).
6. **[TRANSCRICAO.md](./TRANSCRICAO.md)** — a fonte primária, para quem quiser validar diretamente contra a reunião.
