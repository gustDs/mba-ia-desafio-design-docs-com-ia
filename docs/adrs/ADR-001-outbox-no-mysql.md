# ADR-001: Padrão Outbox no MySQL para publicação de eventos de webhook

## Status

Aceito. Decidido na reunião técnica ([09:08] Larissa).

**Participantes da decisão:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos)

## Contexto

Clientes B2B querem ser notificados quando o status dos seus pedidos muda ([09:00] Marcos). A aplicação não tem hoje nenhum mecanismo de eventos, filas ou notificação externa.

A mudança de status acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), dentro de uma única transação Prisma que:

- atualiza o status em `orders`;
- insere o registro em `order_status_history`;
- debita ou repõe o estoque em `products`, dependendo da transição.

Essa transação já é considerada pesada ([09:04] Bruno). Precisamos registrar a notificação sem torná-la refém da disponibilidade do cliente e sem permitir que o status mude e o evento se perca ([09:40] Bruno).

## Decisão

Adotar o padrão **Transactional Outbox**, usando o MySQL que a aplicação já possui.

- O evento é inserido na tabela `webhook_outbox` **dentro da mesma transação** que altera o pedido ([09:06] Diego).
- Se a inserção na outbox falhar, a mudança de status também sofre rollback ([09:40] Bruno).
- A inserção é feita por uma função `publishWebhookEvent(tx, order, fromStatus, toStatus)`, chamada por `changeStatus`, que recebe o client da transação corrente. Não é preciso injetar um repository de webhooks no `OrderService` ([09:41] Bruno e Diego).
- O evento só é inserido se algum webhook do customer quiser receber aquele status ([09:34] Bruno).
- O envio HTTP fica fora da transação, a cargo de um worker separado (ADR-002).

## Alternativas Consideradas

### Chamada HTTP síncrona dentro da mudança de status

Descartada ([09:06] Diego). Um cliente lento travaria a mudança de status de outros pedidos, e um cliente fora do ar levantaria a questão de desfazer ou não a mudança, o que não é aceitável ([09:04] Bruno).

### Redis Streams

Descartada. Exigiria subir mais infraestrutura ([09:07] Larissa), o que foi considerado overengineering para um time pequeno, já que o MySQL existente resolve ([09:07] Diego).

## Consequências

### Positivas

- Status e evento são gravados juntos ou não são gravados: não há mudança confirmada sem evento correspondente.
- Lentidão ou indisponibilidade do cliente não afeta a operação de pedidos.
- Nenhuma infraestrutura nova para provisionar ou monitorar.

### Negativas

- A transação de `changeStatus` ganha mais trabalho, e um defeito na gravação da outbox passa a impedir a mudança de status.
- A entrega deixa de ser imediata e passa a depender do ciclo do worker (ADR-002).
- A tabela cresce continuamente. Índices em status e `created_at` mantêm a leitura eficiente, mas o arquivamento dos eventos entregues, citado para depois de cerca de 30 dias, ficou fora do escopo desta feature ([09:08] Diego).

### Trade-off

Aceitamos usar o banco transacional como fila, com mais escrita e mais dados no MySQL, em troca de consistência entre pedido e evento sem operar infraestrutura nova.

## Referências

- `src/modules/orders/order.service.ts`: método `changeStatus`, ponto de inserção do evento
- `prisma/schema.prisma`: modelos `Order` e `OrderStatusHistory`; receberá o modelo da outbox
- `TRANSCRICAO.md`: [09:03] a [09:08], [09:34], [09:40] e [09:41]
