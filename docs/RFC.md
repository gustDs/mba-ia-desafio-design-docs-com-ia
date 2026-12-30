# RFC: Sistema de Webhooks de Notificação de Pedidos

## Metadados

| Campo | Valor |
|---|---|
| Autor | Gustavo (`gustDs`) |
| Status | Em revisão |
| Data | 29/12/2026 |
| Revisores | Larissa (Tech Lead), Marcos (Product Manager), Bruno (Engenheiro Pleno, Pedidos), Diego (Engenheiro Sênior, Plataforma), Sofia (Engenheira de Segurança) |

## Resumo executivo (TL;DR)

Propomos notificar clientes B2B por webhook sempre que o status de um pedido mudar. O evento é gravado em uma tabela outbox no MySQL, na mesma transação da mudança de status, e um worker em processo separado faz o envio HTTP.

A entrega é at-least-once, assinada com HMAC-SHA256, com até 5 tentativas de reenvio e uma dead letter queue (DLQ) para falhas permanentes. A solução não exige infraestrutura nova e segue os padrões que o projeto já usa.

## Contexto e problema

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram formalmente para ser notificados quando o status dos seus pedidos muda. Hoje eles consultam `GET /orders` repetidamente, o que deixa a integração lenta e cara. A Atlas indicou que pode migrar para um concorrente se isso não for resolvido ([09:00] Marcos).

Para esses clientes, qualquer entrega abaixo de 10 segundos já é "tempo real" ([09:02] Marcos). O fluxo é apenas de saída: a plataforma envia e o cliente recebe ([09:02] Marcos).

A aplicação não tem hoje nenhum mecanismo de eventos, filas ou notificação externa. A mudança de status ocorre em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), em uma transação que já atualiza pedido, histórico e estoque. A solução não pode tornar essa operação dependente da disponibilidade do cliente ([09:04] Bruno).

## Proposta técnica

### Visão geral

1. **Registro.** Quando o status muda, o evento é gravado na outbox dentro da mesma transação. Se a transação sofre rollback, o evento também deixa de existir ([ADR-001](adrs/ADR-001-outbox-no-mysql.md)).
2. **Filtro.** O evento só é gravado se algum webhook do cliente quiser receber aquele status ([09:34] Bruno).
3. **Envio.** Um worker em processo separado consulta a outbox a cada 2 segundos e faz as chamadas HTTP ([ADR-002](adrs/ADR-002-worker-separado-em-polling.md)).
4. **Falha.** Entregas que falham são reenviadas com backoff exponencial. Esgotadas as tentativas, o evento vai para a DLQ, de onde um administrador pode reprocessá-lo ([ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md)).

### Segurança

Cada endpoint de webhook tem a própria secret, usada para assinar o corpo da requisição com HMAC-SHA256. A secret pode ser rotacionada, com 24 horas de convivência entre a antiga e a nova ([ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)). Apenas URLs HTTPS são aceitas ([09:23] Sofia).

### Garantias de entrega

A entrega é at-least-once: o cliente pode receber o mesmo evento mais de uma vez e deduplica pelo header `X-Event-Id` ([ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md)). O payload é um retrato do pedido no momento da mudança ([ADR-007](adrs/ADR-007-snapshot-do-payload-na-insercao.md)). Não há garantia de ordenação global ([09:13] Larissa).

### API e organização do código

A funcionalidade é exposta apenas por API: cadastro, edição, remoção e listagem de webhooks, rotação de secret, histórico de entregas e reprocessamento da DLQ. O código fica em um módulo próprio, com a mesma estrutura e os mesmos padrões dos demais ([ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)).

Contratos, fluxos detalhados e tratamento de erros são especificados no FDD.

## Alternativas consideradas

| Alternativa | Trade-off que levou ao descarte |
|---|---|
| **Envio síncrono na mudança de status** | Um cliente lento ou fora do ar afetaria a operação de pedidos ([09:04] Bruno, [09:06] Diego) |
| **Redis Streams** | Exigiria subir mais infraestrutura, o que é excessivo para um time pequeno ([09:07] Larissa e Diego) |
| **Trigger do banco no lugar do polling** | Seria mais reativa, mas no MySQL ela não notifica um processo externo, e o polling de 2 segundos já atende o requisito ([09:09] Bruno e Diego) |
| **Garantia exactly-once** | Exigiria coordenação entre os dois lados, com complexidade muito maior ([09:25] Diego) |

## Questões em aberto

### Levantadas na reunião e não decididas ou adiadas

1. **Limite de envio por cliente.** Muitos pedidos mudando de status em pouco tempo geram uma rajada de chamadas ao mesmo cliente. O time decidiu observar e resolver depois ([09:38] Diego, [09:39] Larissa).
2. **Permissões do cadastro de webhooks.** Por enquanto, qualquer usuário autenticado pode gerenciar webhooks. A regra pode ser endurecida no futuro ([09:37] Sofia).
3. **Aviso ao cliente sobre falhas.** O envio de e-mail quando um webhook falha repetidamente ficou para uma possível próxima fase ([09:37] Larissa).
4. **Escala para vários workers.** Exigirá particionar por `order_id` ou usar lock para preservar a ordem dos eventos ([09:13] Diego).

### Identificadas na elaboração deste documento

5. **Ordem dos eventos durante retentativas.** Se um evento falha e aguarda reenvio, um evento posterior do mesmo pedido pode chegar antes dele. A ordenação por pedido assumida em [09:13] não cobre esse caso.
6. **Vínculo entre usuário e cliente.** A reunião assume que há usuários que representam o cliente ([09:32] Marcos), mas `prisma/schema.prisma` não relaciona `User` a `Customer`. Sem esse vínculo, um usuário autenticado pode gerenciar webhooks de qualquer cliente.

## Impacto e riscos

### Impacto

- **Pedidos:** `changeStatus` passa a gravar também na outbox. Uma falha nessa gravação desfaz a mudança de status ([09:40] Bruno).
- **Banco de dados:** novas tabelas para configuração de webhooks, outbox e DLQ.
- **Operação:** um novo processo para implantar e manter no ar.
- **Prazo:** estimativa de três sprints, incluindo a revisão de segurança, que precisa de pelo menos dois dias úteis antes do deploy ([09:46] Larissa e Sofia). A Atlas espera a entrega para o fim de novembro ([09:45] Marcos).

### Riscos

| Risco | Mitigação |
|---|---|
| Cliente lento atrasa os demais, já que há um único worker | Timeout de 10 segundos por chamada ([09:42] Diego) |
| Vazamento da secret de um cliente | Secret por endpoint e rotação com 24 horas de convivência ([09:21] Sofia) |
| Cliente processa o mesmo evento duas vezes | `X-Event-Id` e orientação em destaque no portal do desenvolvedor ([09:26] Marcos) |
| Crescimento contínuo da outbox | Índices em status e `created_at`; arquivamento fora do escopo desta feature ([09:08] Diego) |

## Decisões relacionadas

- [ADR-001: Padrão Outbox no MySQL](adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002: Worker em processo separado com polling de 2 segundos](adrs/ADR-002-worker-separado-em-polling.md)
- [ADR-003: Retry com backoff exponencial e DLQ](adrs/ADR-003-retry-com-backoff-e-dlq.md)
- [ADR-004: Autenticação HMAC-SHA256 com secret por endpoint](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-005: Garantia at-least-once com X-Event-Id](adrs/ADR-005-at-least-once-com-x-event-id.md)
- [ADR-006: Reuso dos padrões existentes do projeto](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)
- [ADR-007: Snapshot do payload na inserção](adrs/ADR-007-snapshot-do-payload-na-insercao.md)
