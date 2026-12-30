# ADR-002: Worker em processo separado com polling de 2 segundos

## Status

Aceito. Decidido na reunião técnica ([09:10] Larissa, [09:11] Diego).

**Participantes da decisão:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (PM)

## Contexto

Com o padrão outbox (ADR-001), os eventos ficam gravados na tabela `webhook_outbox` e algo precisa lê-los e fazer as chamadas HTTP aos clientes.

Para os clientes, qualquer entrega abaixo de 10 segundos já é considerada "tempo real" ([09:02] Marcos).

Hoje a aplicação tem um único ponto de entrada, `src/server.ts`, que sobe a API HTTP.

## Decisão

Criar um **worker que roda como processo próprio** e consulta a outbox em **polling a cada 2 segundos**.

- A cada ciclo, o worker busca um lote pequeno dos eventos pendentes mais antigos, processa e marca o resultado ([09:08] e [09:09] Diego).
- O ponto de entrada é um novo arquivo `src/worker.ts`, iniciado por um script `npm run worker` ([09:11] Larissa).
- A lógica de processamento fica dentro do módulo `src/modules/webhooks` ([09:28] Bruno).
- O worker usa o mesmo banco e a mesma `DATABASE_URL`, com uma instância própria de `PrismaClient`, por ser outro processo Node ([09:30] Bruno).
- Nesta fase roda **um único worker**, que processa os eventos em ordem de `created_at` ([09:12] Diego).

## Alternativas Consideradas

### Trigger do banco para reagir na hora

Descartada. O MySQL não tem um mecanismo nativo como o `NOTIFY/LISTEN` do Postgres: a trigger executa SQL, mas não avisa um processo externo, e contornar isso exigiria improviso. O polling de 2 segundos já atende o requisito ([09:09] Diego).

### Worker dentro do processo da API

Descartada. Se a API reiniciar, o worker cai junto ([09:11] Diego).

## Consequências

### Positivas

- O requisito de menos de 10 segundos é atendido com folga em operação normal ([09:09] Diego).
- Reiniciar a API não interrompe o envio de webhooks.
- Com um único worker, os eventos são processados em ordem de criação, sem lock nem particionamento.

### Negativas

- O polling acrescenta até 2 segundos de espera antes do envio, custo aceito pelo time ([09:10] Larissa).
- Passa a existir um segundo processo para implantar e manter no ar.
- A ordenação é uma limitação conhecida: não há garantia global, apenas por `order_id` e enquanto houver um único worker ([09:13] Larissa). Escalar exigirá particionar por `order_id` ou usar lock pessimista, o que ficou para o futuro ([09:13] Diego).
- As retentativas (ADR-003) enfraquecem essa ordenação: se um evento falha e aguarda nova tentativa, um evento posterior do mesmo pedido pode ser entregue antes dele. A reunião não tratou desse caso.

### Trade-off

Aceitamos até 2 segundos de latência e a limitação de um único worker em troca de uma solução simples, que atende o prazo de entrega esperado pelos clientes sem infraestrutura nova.

## Referências

- `src/server.ts`: ponto de entrada atual, modelo para `src/worker.ts`
- `src/config/database.ts`: função `createPrismaClient`, que cria a instância do Prisma
- `package.json`: receberá o script `worker`
- `TRANSCRICAO.md`: [09:02], [09:08] a [09:13], [09:28] a [09:30]
