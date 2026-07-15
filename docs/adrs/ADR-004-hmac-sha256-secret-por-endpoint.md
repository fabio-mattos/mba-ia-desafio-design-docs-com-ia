# ADR-004: Assinatura HMAC-SHA256 com secret por endpoint e rotação com grace period

## Status

Aceito

## Contexto

O sistema passa a expor dados de pedidos (evento `order.status_changed`) para endpoints HTTP fora da infraestrutura da empresa, controlados pelos clientes B2B. Sofia (segurança) levantou que o cliente precisa de um mecanismo para validar que a requisição realmente veio da plataforma e que o payload não foi adulterado em trânsito.

O padrão de mercado discutido foi assinar o corpo da requisição com um segredo compartilhado (HMAC) e enviar a assinatura em um header. A equipe também discutiu se deveria haver um segredo único por plataforma ou um segredo por cadastro de webhook — optando pelo segundo, para conter o raio de impacto de um vazamento. Diego citou um incidente real: um cliente já vazou uma secret em log de aplicação no passado, reforçando a necessidade de rotação sem downtime.

## Decisão

Cada requisição de webhook é assinada com **HMAC-SHA256** sobre o corpo (payload) do request, enviada no header `X-Signature`. A secret usada na assinatura é **única por endpoint de webhook cadastrado** (não uma secret global da plataforma) — a tabela de configuração armazena `url`, `secret`, `customerId` e um estado ativo/inativo por cadastro.

A secret é **gerada pela plataforma** no momento do cadastro do webhook e devolvida ao cliente na resposta da criação (não é definida pelo cliente). A secret é **rotacionável** via chamada de API: ao rotacionar, a secret anterior permanece válida em paralelo por um **grace period de 24 horas**, para o cliente migrar seus sistemas sem downtime; após esse período, apenas a nova secret é aceita.

Complementarmente (requisitos não funcionais de segurança, não decisões arquiteturais isoladas): a URL cadastrada deve ser `https` (validação de schema Zod, requisição em `http` é rejeitada), e o tamanho do payload é limitado a 64KB — se excedido, o envio falha em vez de truncar o payload.

## Alternativas Consideradas

1. **Secret única global da plataforma para todos os webhooks** — descartada porque o vazamento de uma única secret comprometeria a autenticidade de todos os webhooks de todos os clientes; secret por endpoint isola o impacto de um vazamento a um único cadastro.
2. **Sem suporte a rotação (secret fixa desde o cadastro)** — descartada porque, uma vez vazada (cenário já observado pela equipe em produção), não haveria forma de o cliente recuperar a segurança do canal sem recriar o cadastro inteiro; rotação com grace period permite troca segura sem downtime.
3. **HMAC com outro algoritmo de hash (ex.: SHA-1)** — não chegou a ser proposta como alternativa séria; SHA-256 foi adotado diretamente por ser o padrão de mercado, com suporte amplo em bibliotecas cliente.

## Consequências

**Positivas**
- Cliente consegue validar autenticidade e integridade de cada evento recebido, reduzindo risco de payloads forjados ou adulterados.
- Isolamento de impacto: vazamento de uma secret compromete apenas um cadastro de webhook, não a plataforma inteira.
- Rotação com grace period de 24h permite resposta a incidentes de vazamento sem quebrar a integração do cliente durante a transição.

**Negativas**
- Exige que a plataforma armazene e gerencie uma secret por cadastro de webhook (superfície adicional a proteger — validada com revisão de segurança dedicada antes do deploy, conforme [09:46]).
- Durante o grace period de 24h, duas secrets são simultaneamente válidas para o mesmo endpoint, o que exige lógica adicional de verificação (tentar a secret atual e, se falhar, a anterior dentro da janela).
- Toda a responsabilidade de guardar a secret com segurança do lado do cliente (ex.: não logar em texto plano) é delegada ao cliente; a plataforma não tem como impedir um vazamento do lado de fora.

## Fontes

- Transcrição: [09:19]–[09:24] (Sofia, Bruno, Diego, Larissa) — HMAC-SHA256, secret por endpoint, rotação com grace period de 24h, TLS obrigatório, limite de payload de 64KB.
- Transcrição: [09:46] (Sofia) — reserva de revisão de segurança dedicada a HMAC e geração de secret antes do deploy.
