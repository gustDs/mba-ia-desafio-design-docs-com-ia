# ADR-005: Garantia at-least-once com deduplicação por X-Event-Id

## Status

Aceito. Decidido na reunião técnica ([09:26] Larissa).

**Participantes da decisão:** Larissa (Tech Lead), Diego (Plataforma), Sofia (Segurança), Bruno (Pedidos), Marcos (PM)

## Contexto

A política de retry (ADR-003) reenvia um evento quando a entrega é considerada falha. Isso inclui o caso em que o cliente recebeu e processou a requisição, mas não respondeu dentro do timeout. Portanto, o mesmo evento pode chegar mais de uma vez ao cliente ([09:24] Diego), e ele precisa de um meio de perceber a repetição ([09:25] Bruno).

## Decisão

Garantir entrega **at-least-once** e identificar cada evento por um UUID enviado no header **`X-Event-Id`**.

- O identificador é gerado quando o evento entra na outbox e é único por evento ([09:25] Diego).
- As retentativas de um evento levam o mesmo `X-Event-Id`, já que ele é definido na inserção, e não no envio.
- A deduplicação é responsabilidade do cliente, a partir desse identificador ([09:25] Diego).
- O comportamento será documentado com destaque no portal do desenvolvedor ([09:26] Marcos).

## Alternativas Consideradas

### Garantia exactly-once

Descartada. Exigiria coordenação entre os dois lados e seria muito mais complexa, enquanto at-least-once com identificador de evento resolve a grande maioria dos casos ([09:25] Diego).

## Consequências

### Positivas

- Quando não há confirmação da entrega, o evento é reenviado em vez de ser dado como entregue.
- O cliente tem um identificador estável para reconhecer eventos repetidos.
- O modelo é o mesmo usado por plataformas como Stripe e GitHub ([09:25] Diego).

### Negativas

- A responsabilidade de deduplicar passa para o cliente ([09:25] Sofia).
- Um cliente que ignorar o `X-Event-Id` pode processar a mesma mudança de status mais de uma vez.

### Trade-off

Aceitamos a possibilidade de entregas duplicadas, com a deduplicação a cargo do cliente, em troca de uma garantia de entrega simples de implementar.

## Referências

- `TRANSCRICAO.md`: [09:24] a [09:26]
