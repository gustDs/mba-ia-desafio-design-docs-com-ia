# ADR-007: Snapshot do payload no momento da inserção na outbox

## Status

Aceito. Decidido na reunião técnica ([09:52] Larissa, Diego e Bruno).

**Participantes da decisão:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos)

## Contexto

O evento é gravado na outbox durante a mudança de status (ADR-001), mas enviado depois, pelo worker (ADR-002). Com as retentativas (ADR-003), o envio pode acontecer horas mais tarde. Nesse intervalo, o pedido pode mudar de novo.

Era preciso definir se a outbox guardaria o payload já renderizado ou apenas o `order_id`, com o payload montado na hora do envio ([09:51] Bruno).

## Decisão

Gravar na outbox o **payload já renderizado, no momento da inserção** ([09:52] Larissa).

- O payload reflete o estado do pedido quando o status mudou, e não quando o evento é enviado ([09:52] Larissa).
- O conteúdo é enxuto: identificação do evento, dados básicos do pedido e os status anterior e novo, sem os itens. Quem precisar de detalhes consulta `GET /orders/:id` ([09:43] Diego).

## Alternativas Consideradas

### Guardar apenas o order_id e renderizar no envio

Descartada. Se o pedido mudasse entre a inserção e o envio, o evento deixaria de refletir o estado do momento da mudança de status ([09:52] Larissa).

## Consequências

### Positivas

- Cada evento descreve fielmente a mudança que o originou, mesmo quando entregue com atraso.
- As retentativas enviam sempre o mesmo conteúdo.
- O worker não precisa consultar o pedido para montar o envio.

### Negativas

- A outbox ocupa mais espaço, pois guarda o payload completo em vez de uma referência.
- Os dados básicos do pedido em um evento atrasado podem não corresponder mais ao estado atual, que o cliente precisa consultar na API.

### Trade-off

Aceitamos armazenar mais dados na outbox em troca de eventos fiéis ao momento da mudança de status.

## Referências

- `src/modules/orders/order.service.ts`: método `changeStatus`, onde o payload é montado e gravado
- `TRANSCRICAO.md`: [09:43], [09:51] e [09:52]
