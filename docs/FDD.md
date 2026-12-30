# FDD: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| Autor | Gustavo (`gustDs`) |
| Status | Em revisão |
| Data | 29/12/2026 |
| Documentos relacionados | [RFC](RFC.md), [ADRs](adrs/) |

## 1. Contexto e motivação técnica

Clientes B2B precisam saber quando o status dos seus pedidos muda e hoje dependem de consultas repetidas a `GET /orders` ([09:00] Marcos). A aplicação não tem nenhum mecanismo de eventos ou notificação externa.

A mudança de status acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), em uma única transação Prisma. O envio não pode ocorrer dentro dessa transação, porque um cliente lento travaria a operação de pedidos ([09:04] Bruno).

A proposta e as alternativas estão no [RFC](RFC.md), e a justificativa de cada decisão está nos [ADRs](adrs/). Este documento descreve como construir.

## 2. Objetivos técnicos

- Registrar o evento de forma atômica com a mudança de status ([09:06] Diego).
- Entregar em menos de 10 segundos em operação normal ([09:02] Marcos).
- Garantir entrega at-least-once, com identificador para deduplicação ([09:24] e [09:25] Diego).
- Permitir que o cliente valide a origem e a integridade da mensagem ([09:19] Sofia).
- Seguir a estrutura e os padrões dos módulos existentes ([09:30] Larissa).

## 3. Escopo e exclusões

### 3.1 Incluso

- Módulo `src/modules/webhooks`, com cadastro, edição, remoção, listagem, rotação de secret e histórico de entregas.
- Gravação do evento na outbox a partir de `changeStatus`.
- Worker em processo separado, com retry e DLQ.
- Endpoint administrativo de replay da DLQ.

### 3.2 Exclusões

- E-mail de aviso ao cliente sobre falhas ([09:37] Larissa).
- Painel visual ([09:40] Larissa).
- Limite de envio por cliente ([09:39] Larissa).
- Arquivamento de eventos entregues ([09:08] Diego).
- Vários workers em paralelo ([09:13] Diego).
- Restrição por role no cadastro de webhooks ([09:37] Sofia).

### 3.3 Definições de implementação

A reunião não desceu a todos os detalhes necessários para codificar. As definições abaixo completam essas lacunas, sempre a partir de uma decisão ou de uma convenção do código, e devem ser validadas na revisão deste documento.

| ID | Definição | Origem |
|---|---|---|
| DEF-01 | Uma linha na outbox por webhook interessado, cada uma com o próprio `event_id` e o próprio controle de tentativas | Um cliente pode ter vários webhooks ([09:44] Sofia) |
| DEF-02 | `FAILED` indica falha com reenvio agendado; ao esgotar as tentativas, a linha sai da outbox e vai para a DLQ | Status da outbox ([09:08] Diego) e DLQ em tabela separada ([09:18] Diego) |
| DEF-03 | Qualquer resposta fora da faixa 2xx, erro de rede ou timeout é falha. Redirecionamentos não são seguidos | Falha por timeout ([09:42] Diego) e HTTPS obrigatório ([09:23] Sofia) |
| DEF-04 | Durante as 24 horas da rotação, `X-Signature` leva duas assinaturas, uma por secret | Secrets válidas em paralelo ([09:21] Sofia) |
| DEF-05 | O replay mantém o `event_id` original | `X-Event-Id` único por evento ([09:25] Diego) |
| DEF-06 | Ao iniciar, o worker devolve para `PENDING` as linhas presas em `PROCESSING` | Garantia at-least-once ([09:24] Diego) |
| DEF-07 | Lote inicial de 10 eventos por ciclo, processados em sequência | "Batch pequeno" ([09:08] Diego) e ordem de criação ([09:12] Diego) |
| DEF-08 | `customerId` enviado no body do cadastro e na query da listagem | Body ou path, não JWT ([09:32] Larissa); mesmo padrão de `src/modules/orders/order.schemas.ts` |
| DEF-09 | A secret só é devolvida na criação e na rotação, nunca na listagem | Secret devolvida na criação ([09:31] Marcos) |
| DEF-10 | Remover um webhook apaga também seus eventos pendentes, o histórico e os registros de DLQ | Remoção de webhook ([09:33] Bruno) |
| DEF-11 | Desativar um webhook impede novos eventos, mas não cancela os que já estão na outbox | Filtro aplicado na inserção ([09:34] Bruno) |
| DEF-12 | Cada registro da DLQ só pode ser reprocessado uma vez e permanece na tabela depois disso | DLQ como evidência para debug e reprocessamento ([09:18] Diego) |
| DEF-13 | O limite de 64KB é verificado na gravação do evento, e o erro desfaz a mudança de status | Erro acima de 64KB ([09:24] Larissa) e rollback se a outbox falhar ([09:40] Bruno) |
| DEF-14 | Secret com 64 caracteres hexadecimais e assinatura no formato `sha256=<hmac>`, em hexadecimal | HMAC-SHA256 em `X-Signature` ([09:20] Sofia) |
| DEF-15 | Resposta do cliente truncada no limite da coluna `TEXT` | Histórico com a resposta recebida ([09:34] Marcos) |

## 4. Modelo de dados

Novos modelos em `prisma/schema.prisma`, com UUID como identificador ([09:51] Larissa) e nomes de tabela em snake_case, como os atuais.

```prisma
enum WebhookOutboxStatus {
  PENDING
  PROCESSING
  FAILED
  DELIVERED
}

model WebhookEndpoint {
  id                      String    @id @default(uuid()) @db.Char(36)
  customerId              String    @db.Char(36)
  url                     String    @db.VarChar(2048)
  secret                  String    @db.VarChar(64)
  previousSecret          String?   @db.VarChar(64)
  previousSecretExpiresAt DateTime?
  events                  Json
  active                  Boolean   @default(true)
  createdAt               DateTime  @default(now())
  updatedAt               DateTime  @updatedAt

  customer    Customer            @relation(fields: [customerId], references: [id], onDelete: Cascade)
  outbox      WebhookOutbox[]
  deliveries  WebhookDelivery[]
  deadLetters WebhookDeadLetter[]

  @@index([customerId])
  @@map("webhook_endpoints")
}

model WebhookOutbox {
  id            String              @id @default(uuid()) @db.Char(36)
  webhookId     String              @db.Char(36)
  orderId       String              @db.Char(36)
  payload       String              @db.MediumText
  status        WebhookOutboxStatus @default(PENDING)
  attempts      Int                 @default(0)
  nextAttemptAt DateTime?
  createdAt     DateTime            @default(now())
  updatedAt     DateTime            @updatedAt

  webhook WebhookEndpoint @relation(fields: [webhookId], references: [id], onDelete: Cascade)

  @@index([status, createdAt])
  @@index([webhookId])
  @@map("webhook_outbox")
}

model WebhookDelivery {
  id           String   @id @default(uuid()) @db.Char(36)
  webhookId    String   @db.Char(36)
  eventId      String   @db.Char(36)
  attempt      Int
  success      Boolean
  statusCode   Int?
  payload      String   @db.MediumText
  responseBody String?  @db.Text
  errorCode    String?  @db.VarChar(64)
  durationMs   Int
  createdAt    DateTime @default(now())

  webhook WebhookEndpoint @relation(fields: [webhookId], references: [id], onDelete: Cascade)

  @@index([webhookId, createdAt])
  @@map("webhook_deliveries")
}

model WebhookDeadLetter {
  id         String    @id @default(uuid()) @db.Char(36)
  eventId    String    @db.Char(36)
  webhookId  String    @db.Char(36)
  orderId    String    @db.Char(36)
  payload    String    @db.MediumText
  reason     String    @db.VarChar(500)
  createdAt  DateTime  @default(now())
  replayedAt DateTime?

  webhook WebhookEndpoint @relation(fields: [webhookId], references: [id], onDelete: Cascade)

  @@index([webhookId])
  @@map("webhook_dead_letter")
}
```

Observações:

- `WebhookOutbox.id` é o próprio `event_id` enviado ao cliente.
- `payload` guarda o JSON já renderizado como texto ([09:52] Larissa), para que todos os reenvios tenham exatamente o mesmo conteúdo.
- `orderId` não tem chave estrangeira, porque `OrderService.delete` permite excluir pedidos cancelados, e isso não deve impedir o envio de um evento já registrado.
- `responseBody` é truncado no limite da coluna `TEXT`.
- O modelo `Customer` recebe a relação inversa `webhooks WebhookEndpoint[]`.

## 5. Fluxos detalhados

### 5.1 Criação do evento na outbox

Função `publishWebhookEvent(tx, order, fromStatus, toStatus)`, chamada por `changeStatus` dentro da transação ([09:41] Bruno):

1. Buscar, com o `tx` recebido, os webhooks ativos do `order.customerId`.
2. Manter apenas os que têm `toStatus` na lista `events`. Se não sobrar nenhum, encerrar sem gravar nada ([09:34] Bruno).
3. Para cada webhook restante, gerar o `event_id` (UUID) e renderizar o payload.
4. Se o payload passar de 64KB, lançar `WEBHOOK_PAYLOAD_TOO_LARGE` ([09:24] Larissa).
5. Inserir a linha em `webhook_outbox` com status `PENDING`.

Qualquer erro nesse fluxo desfaz a transação inteira, inclusive a mudança de status ([09:40] Bruno). O caso do passo 4 não é esperado na prática, já que o payload tem apenas campos curtos e não inclui itens.

A criação do pedido não passa por `changeStatus`, portanto não gera evento. Como nenhuma transição em `src/modules/orders/order.status.ts` leva a `PENDING`, esse status nunca é notificado.

### 5.2 Processamento pelo worker

A cada 2 segundos ([09:10] Larissa):

1. Buscar até 10 linhas `PENDING`, ou `FAILED` com `nextAttemptAt` vencido, em ordem de `createdAt`.
2. Para cada linha, em sequência:
   1. Marcar como `PROCESSING`.
   2. Assinar o payload com a secret do webhook (seção 6.3).
   3. Enviar `POST` para a URL cadastrada, com timeout de 10 segundos ([09:42] Diego).
   4. Registrar a tentativa em `webhook_deliveries`.
   5. Se a resposta for 2xx, marcar como `DELIVERED`. Caso contrário, seguir o fluxo de retry.
3. Aguardar 2 segundos e repetir.

O próximo ciclo só começa depois que o atual termina, para que não haja dois lotes em paralelo.

### 5.3 Retry

`attempts` conta os envios já feitos. Após cada falha:

| Envio que falhou | Próximo passo |
|---|---|
| Envio inicial | 1ª tentativa de reenvio em 1 minuto |
| 1ª tentativa de reenvio | 2ª em 5 minutos |
| 2ª tentativa de reenvio | 3ª em 30 minutos |
| 3ª tentativa de reenvio | 4ª em 2 horas |
| 4ª tentativa de reenvio | 5ª em 12 horas |
| 5ª tentativa de reenvio | DLQ |

Em cada reenvio agendado, a linha passa para `FAILED` com `nextAttemptAt` preenchido. Intervalos definidos em [09:17] (Diego e Larissa); a contagem das tentativas está explicada no [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md).

### 5.4 DLQ e replay

Ao falhar a 5ª tentativa de reenvio, em uma única transação:

1. Inserir em `webhook_dead_letter` o payload, o motivo da falha e o timestamp ([09:18] Diego).
2. Remover a linha de `webhook_outbox`.

O replay é manual e exige role `ADMIN` ([09:36] Larissa). Também em uma única transação:

1. Verificar se o registro existe e ainda não foi reprocessado.
2. Recolocar o evento na outbox como `PENDING`, com o `event_id` original e `attempts` zerado ([09:18] Diego).
3. Preencher `replayedAt`. O registro permanece na DLQ como evidência.

Após o commit, registrar em log quem fez o replay ([09:36] Sofia).

## 6. Contratos públicos

Todas as rotas ficam sob `/api/v1`, exigem `Authorization: Bearer <token>` e usam JSON em camelCase, como o restante da API. Erros seguem o formato de `src/middlewares/error.middleware.ts`:

```json
{
  "error": {
    "code": "WEBHOOK_NOT_FOUND",
    "message": "Webhook not found"
  }
}
```

Além dos códigos listados em cada rota, todas podem responder `400 VALIDATION_ERROR` e `401 UNAUTHORIZED`.

### 6.1 Configuração de webhooks

Disponível para qualquer usuário autenticado ([09:36] Marcos, [09:37] Sofia).

#### POST /api/v1/webhooks

Cadastra um webhook. A secret é gerada pela plataforma e devolvida nesta resposta ([09:31] Marcos).

Request:

```json
{
  "customerId": "5b0f6c1e-8a53-4c7e-9d0b-2f4a7e1c3d90",
  "url": "https://integracao.cliente.example/webhooks/pedidos",
  "events": ["SHIPPED", "DELIVERED"]
}
```

Response `201 Created`:

```json
{
  "id": "c2a7d3f4-1b6e-4f0a-8c9d-7e5b3a1f2d64",
  "customerId": "5b0f6c1e-8a53-4c7e-9d0b-2f4a7e1c3d90",
  "url": "https://integracao.cliente.example/webhooks/pedidos",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "<64 caracteres hexadecimais>",
  "createdAt": "2026-01-15T12:00:00.000Z",
  "updatedAt": "2026-01-15T12:00:00.000Z"
}
```

| Status | Situação |
|---|---|
| 201 | Webhook criado |
| 400 | `WEBHOOK_INVALID_URL`: URL inválida ou sem HTTPS |
| 404 | `WEBHOOK_CUSTOMER_NOT_FOUND`: cliente inexistente |

#### GET /api/v1/webhooks

Lista os webhooks de um cliente ([09:33] Bruno). Parâmetros de query: `customerId` (obrigatório), `page` e `pageSize`, no padrão de paginação do projeto.

Request: `GET /api/v1/webhooks?customerId=5b0f6c1e-8a53-4c7e-9d0b-2f4a7e1c3d90`

Response `200 OK`:

```json
{
  "data": [
    {
      "id": "c2a7d3f4-1b6e-4f0a-8c9d-7e5b3a1f2d64",
      "customerId": "5b0f6c1e-8a53-4c7e-9d0b-2f4a7e1c3d90",
      "url": "https://integracao.cliente.example/webhooks/pedidos",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-01-15T12:00:00.000Z",
      "updatedAt": "2026-01-15T12:00:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

#### PATCH /api/v1/webhooks/:id

Edita URL, lista de eventos ou estado ativo ([09:33] Bruno). Todos os campos são opcionais. Desativar um webhook impede novos eventos, mas não cancela os que já estão na outbox.

Request:

```json
{
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true
}
```

Response `200 OK`: webhook atualizado, no mesmo formato dos itens da listagem.

```json
{
  "id": "c2a7d3f4-1b6e-4f0a-8c9d-7e5b3a1f2d64",
  "customerId": "5b0f6c1e-8a53-4c7e-9d0b-2f4a7e1c3d90",
  "url": "https://integracao.cliente.example/webhooks/pedidos",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true,
  "createdAt": "2026-01-15T12:00:00.000Z",
  "updatedAt": "2026-01-16T09:30:00.000Z"
}
```

| Status | Situação |
|---|---|
| 200 | Webhook atualizado |
| 400 | `WEBHOOK_INVALID_URL`: URL inválida ou sem HTTPS |
| 404 | `WEBHOOK_NOT_FOUND` |

#### DELETE /api/v1/webhooks/:id

Remove o webhook ([09:33] Bruno), junto dos eventos pendentes, do histórico e dos registros de DLQ associados. Sem body.

| Status | Situação |
|---|---|
| 204 | Webhook removido |
| 404 | `WEBHOOK_NOT_FOUND` |

#### POST /api/v1/webhooks/:id/rotate-secret

Gera uma nova secret. A anterior continua válida por 24 horas ([09:21] Sofia). Sem body.

Response `200 OK`:

```json
{
  "id": "c2a7d3f4-1b6e-4f0a-8c9d-7e5b3a1f2d64",
  "secret": "<64 caracteres hexadecimais>",
  "previousSecretExpiresAt": "2026-01-17T09:30:00.000Z"
}
```

| Status | Situação |
|---|---|
| 200 | Secret rotacionada |
| 404 | `WEBHOOK_NOT_FOUND` |

#### GET /api/v1/webhooks/:id/deliveries

Histórico de entregas, da mais recente para a mais antiga ([09:34] Marcos). Aceita `page` e `pageSize`, com padrão e máximo de 100 itens por página.

Response `200 OK`:

```json
{
  "data": [
    {
      "id": "0d9e8c7b-6a5f-4e3d-9c2b-1a0f9e8d7c6b",
      "eventId": "7f1c2b9a-3d4e-4a5b-8c6d-0e1f2a3b4c5d",
      "attempt": 1,
      "success": true,
      "statusCode": 200,
      "payload": "{\"event_id\":\"7f1c2b9a-3d4e-4a5b-8c6d-0e1f2a3b4c5d\"}",
      "responseBody": "ok",
      "errorCode": null,
      "durationMs": 182,
      "createdAt": "2026-01-15T14:20:02.410Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 100, "total": 1, "totalPages": 1 }
}
```

O campo `payload` traz o conteúdo completo enviado e foi abreviado no exemplo.

| Status | Situação |
|---|---|
| 200 | Histórico retornado |
| 404 | `WEBHOOK_NOT_FOUND` |

### 6.2 Administração

#### POST /api/v1/admin/webhooks/dead-letter/:id/replay

Recoloca um evento da DLQ na outbox ([09:35] Diego). Exige role `ADMIN`. Sem body.

Response `200 OK`:

```json
{
  "id": "e4b3a2c1-5d6f-4b7a-9e8c-3f2d1a0b9c8d",
  "eventId": "7f1c2b9a-3d4e-4a5b-8c6d-0e1f2a3b4c5d",
  "status": "PENDING",
  "replayedAt": "2026-01-16T10:00:00.000Z"
}
```

| Status | Situação |
|---|---|
| 200 | Evento recolocado na outbox |
| 403 | `FORBIDDEN`: usuário sem role `ADMIN` |
| 404 | `WEBHOOK_DEAD_LETTER_NOT_FOUND` |
| 409 | `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` |

### 6.3 Requisição enviada ao cliente

`POST` para a URL cadastrada, com os headers definidos em [09:44] (Diego e Sofia):

| Header | Conteúdo |
|---|---|
| `Content-Type` | `application/json` |
| `X-Event-Id` | UUID do evento, igual em todos os reenvios |
| `X-Webhook-Id` | Identificador do webhook cadastrado |
| `X-Timestamp` | Momento do envio, em ISO 8601 |
| `X-Signature` | `sha256=<hmac>`, calculado sobre o corpo exato da requisição |

Durante a rotação, `X-Signature` leva as duas assinaturas, separadas por vírgula: `sha256=<hmac da nova>,sha256=<hmac da anterior>`. O cliente aceita a mensagem se uma delas conferir.

Body ([09:43] Diego):

```json
{
  "event_id": "7f1c2b9a-3d4e-4a5b-8c6d-0e1f2a3b4c5d",
  "event_type": "order.status_changed",
  "timestamp": "2026-01-15T14:20:00.000Z",
  "order_id": "9a8b7c6d-5e4f-4a3b-8c2d-1e0f9a8b7c6d",
  "order_number": "ORD-000042",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "5b0f6c1e-8a53-4c7e-9d0b-2f4a7e1c3d90",
  "total_cents": 15990
}
```

O campo `timestamp` é o momento da mudança de status, enquanto `X-Timestamp` é o momento do envio. Qualquer resposta 2xx confirma o recebimento.

## 7. Matriz de erros previstos

Todos os códigos do módulo usam o prefixo `WEBHOOK_` ([09:29] Larissa).

### 7.1 Erros da API

| Código | HTTP | Quando ocorre |
|---|---|---|
| `WEBHOOK_NOT_FOUND` | 404 | Webhook inexistente |
| `WEBHOOK_INVALID_URL` | 400 | URL malformada ou sem HTTPS |
| `WEBHOOK_CUSTOMER_NOT_FOUND` | 404 | `customerId` inexistente no cadastro |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | 422 | Payload acima de 64KB na gravação do evento |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | Registro inexistente na DLQ |
| `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | 409 | Registro da DLQ já reprocessado |

### 7.2 Erros de entrega

Não são respostas HTTP. Ficam em `webhook_deliveries.errorCode` e no motivo da DLQ, e todos seguem o fluxo de retry.

| Código | Quando ocorre |
|---|---|
| `WEBHOOK_DELIVERY_TIMEOUT` | Sem resposta em 10 segundos |
| `WEBHOOK_DELIVERY_HTTP_ERROR` | Resposta fora da faixa 2xx |
| `WEBHOOK_DELIVERY_NETWORK_ERROR` | Falha de DNS, conexão ou TLS |
| `WEBHOOK_SECRET_REQUIRED` | Webhook sem secret disponível para assinar |

`WEBHOOK_SECRET_REQUIRED` foi citado em [09:28] (Bruno). Como a secret é gerada pela plataforma, ele não se aplica à entrada da API e fica como proteção do worker.

## 8. Estratégias de resiliência

- **Timeout:** 10 segundos por chamada ([09:42] Diego), com `AbortSignal.timeout` no `fetch` nativo do Node.
- **Retries e backoff:** 5 tentativas de reenvio, em 1m, 5m, 30m, 2h e 12h ([09:17] Larissa).
- **Fallback:** eventos com tentativas esgotadas vão para a DLQ e podem ser reprocessados manualmente ([09:18] Diego).
- **Queda do worker:** os eventos permanecem na outbox. Ao reiniciar, as linhas em `PROCESSING` voltam para `PENDING`, o que pode gerar uma entrega duplicada, prevista na garantia at-least-once.
- **Falha isolada:** um erro ao processar um evento é registrado e não interrompe os demais do lote.
- **Encerramento:** em `SIGINT` e `SIGTERM`, o worker termina o evento em andamento e desconecta do banco, como `src/server.ts` faz hoje.

## 9. Observabilidade

O projeto usa Pino e não tem biblioteca de métricas ou tracing. Seguindo a decisão de não introduzir ferramentas novas ([09:29] Bruno), métricas e rastreamento são obtidos a partir dos logs estruturados e das tabelas do módulo.

### 9.1 Logs

O worker usa um logger filho com `component: "webhook-worker"`.

| Evento | Nível | Campos |
|---|---|---|
| `webhook_worker_started` | info | |
| `webhook_delivery_succeeded` | info | `eventId`, `webhookId`, `orderId`, `attempt`, `statusCode`, `durationMs` |
| `webhook_delivery_failed` | warn | os mesmos, mais `errorCode` e `nextAttemptAt` |
| `webhook_dead_lettered` | error | `eventId`, `webhookId`, `orderId`, `deadLetterId`, `reason` |
| `webhook_dead_letter_replayed` | info | `deadLetterId`, `eventId`, `userId` |

`webhook_dead_letter_replayed` é o registro de auditoria pedido em [09:36] (Sofia). Secrets nunca são registradas em log.

### 9.2 Métricas

| Métrica | Origem | O que mostra |
|---|---|---|
| Eventos pendentes | Contagem por status em `webhook_outbox` | Acúmulo na fila |
| Idade do pendente mais antigo | `createdAt` em `webhook_outbox` | Worker parado ou lento |
| Taxa de sucesso | `success` em `webhook_deliveries` | Saúde das entregas, por webhook |
| Tempo de resposta | `durationMs` em `webhook_deliveries` | Clientes lentos |
| Eventos na DLQ | Contagem em `webhook_dead_letter` | Falhas permanentes |

### 9.3 Tracing

O `eventId` é o identificador de correlação: liga a outbox, as tentativas, a DLQ, os logs do worker e o `X-Event-Id` recebido pelo cliente. O `orderId` liga o evento à requisição que mudou o status, já registrada por `src/middlewares/request-logger.middleware.ts` com `requestId` e caminho.

## 10. Integração com o sistema existente

| Arquivo | Integração |
|---|---|
| `src/modules/orders/order.service.ts` | `changeStatus` chama `publishWebhookEvent(tx, order, from, to)` depois de gravar o `orderStatusHistory` e antes de recarregar o pedido |
| `prisma/schema.prisma` | Recebe os novos modelos e a relação inversa em `Customer`, em uma nova migration |
| `src/shared/errors/app-error.ts` | Classe base dos erros do módulo |
| `src/shared/errors/http-errors.ts` | Referência para as novas classes; não é alterado |
| `src/middlewares/error.middleware.ts` | Já converte qualquer `AppError` em resposta; não é alterado |
| `src/middlewares/auth.middleware.ts` | `authenticate` em todas as rotas e `requireRole('ADMIN')` no replay |
| `src/middlewares/validate.middleware.ts` | Validação de body, query e params com Zod |
| `src/shared/http/response.ts` | `paginated` nas duas listagens |
| `src/shared/logger/index.ts` | Reutilizado; `redactPaths` recebe `*.secret` e `*.previousSecret` |
| `src/app.ts` | `buildControllers` instancia repository, service e controller do módulo |
| `src/routes/index.ts` | Registra os routers em `/webhooks` e `/admin/webhooks` |
| `src/config/database.ts` | `createPrismaClient` cria a instância própria do worker |
| `src/server.ts` | Modelo de inicialização e encerramento para `src/worker.ts` |
| `package.json` | Novo script `worker` |

### Extensão de changeStatus

```ts
await tx.orderStatusHistory.create({ /* sem alteração */ });

await publishWebhookEvent(tx, order, from, to);

const refreshed = await tx.order.findUnique({ /* sem alteração */ });
```

A função recebe a transação e não exige mudança no construtor de `OrderService` ([09:41] Diego).

### Reuso das classes de erro

`NotFoundError` tem o código `NOT_FOUND` fixo, então o módulo define as próprias classes a partir de `AppError`:

```ts
export class WebhookNotFoundError extends AppError {
  constructor() {
    super('Webhook not found', 404, 'WEBHOOK_NOT_FOUND');
  }
}
```

O middleware `validate` transforma qualquer erro de Zod em `VALIDATION_ERROR`. Para expor `WEBHOOK_INVALID_URL`, a regra de HTTPS fica em um schema Zod próprio ([09:23] Sofia), aplicado pelo service com `safeParse`, que lança o erro do módulo quando a URL é recusada.

### Arquivos a criar

```
src/worker.ts
src/modules/webhooks/
├── webhook.controller.ts
├── webhook.service.ts
├── webhook.repository.ts
├── webhook.routes.ts
├── webhook.schemas.ts
├── webhook.errors.ts
├── webhook.publisher.ts
└── webhook.processor.ts
```

`webhook.publisher.ts` contém `publishWebhookEvent`, e `webhook.processor.ts` contém o ciclo do worker ([09:28] Bruno).

## 11. Dependências e compatibilidade

- **Bibliotecas:** nenhuma nova. O projeto exige Node 20 ou superior, que já inclui `fetch` e `crypto`. Prisma, Zod, Pino e `uuid` já são dependências.
- **Banco:** mesmo MySQL e mesma `DATABASE_URL` ([09:30] Bruno). A migration só cria tabelas novas.
- **API:** nenhuma rota existente muda de contrato.
- **Implantação:** a migration deve ser aplicada antes da nova versão da API, porque `changeStatus` passa a consultar as novas tabelas.
- **Configuração:** o worker carrega `src/config/env.ts`, portanto precisa das mesmas variáveis obrigatórias da API.
- **Script:** `"worker": "node --env-file=.env dist/worker.js"`, no padrão do script `start`.
- **Revisão de segurança:** pelo menos dois dias úteis para a Sofia revisar HMAC e geração de secret antes do deploy ([09:46] Sofia).

## 12. Critérios de aceite técnicos

- [ ] Mudança de status e evento são gravados na mesma transação; falha em um desfaz o outro.
- [ ] Nenhuma linha é gravada na outbox se nenhum webhook ativo do cliente quiser o status.
- [ ] Com o worker ativo e o cliente respondendo, o evento é entregue em menos de 10 segundos.
- [ ] O worker roda com `npm run worker`, em processo separado da API.
- [ ] Uma chamada sem resposta em 10 segundos é registrada como falha.
- [ ] Os reenvios seguem 1m, 5m, 30m, 2h e 12h; após a 5ª falha de reenvio, o evento vai para a DLQ.
- [ ] Todos os envios de um evento têm o mesmo `X-Event-Id` e o mesmo body.
- [ ] A assinatura pode ser reproduzida com HMAC-SHA256 sobre o body e a secret do webhook.
- [ ] Após a rotação, a secret anterior é aceita por 24 horas e deixa de ser usada depois disso.
- [ ] URL sem HTTPS é recusada com `WEBHOOK_INVALID_URL`.
- [ ] O replay responde 403 para usuários sem role `ADMIN` e registra em log quem o executou.
- [ ] Os testes existentes em `tests/orders.test.ts` continuam passando.

## 13. Riscos e mitigação

| Risco | Impacto | Mitigação |
|---|---|---|
| Cliente lento segura a fila, já que o processamento é sequencial | Entregas de outros clientes podem passar de 10 segundos | Timeout de 10 segundos; acompanhar a idade do pendente mais antigo |
| Evento em reenvio é ultrapassado por outro do mesmo pedido | Cliente recebe os status fora de ordem | Sem solução decidida, ver questões em aberto do [RFC](RFC.md); o payload traz `timestamp`, `from_status` e `to_status` |
| Usuário autenticado gerencia webhooks de qualquer cliente | Exposição de dados de pedidos | Sem solução decidida, ver questões em aberto do [RFC](RFC.md) |
| Vazamento de secret | Mensagens falsas aceitas pelo cliente | Secret por endpoint, rotação e mascaramento nos logs |
| Defeito na gravação da outbox | Mudanças de status passam a falhar | Testes de integração de `changeStatus` com e sem webhooks cadastrados |
| Crescimento das tabelas | Consultas mais lentas | Índice em status e `createdAt`; arquivamento em fase futura ([09:08] Diego) |
