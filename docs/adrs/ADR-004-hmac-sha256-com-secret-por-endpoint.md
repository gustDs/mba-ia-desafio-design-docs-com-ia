# ADR-004: Autenticação HMAC-SHA256 com secret por endpoint

## Status

Aceito. Decidido na reunião técnica ([09:22] Sofia).

**Participantes da decisão:** Sofia (Segurança), Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos)

## Contexto

Os webhooks enviam dados de pedidos para endpoints fora da nossa infraestrutura. O cliente precisa conseguir validar que a requisição veio mesmo da nossa plataforma e que o payload não foi adulterado no caminho ([09:19] Sofia).

Vazamento de secret é um risco concreto: já houve cliente que expôs a sua em log de aplicação ([09:22] Diego).

## Decisão

Assinar cada requisição com **HMAC-SHA256 sobre o corpo**, usando uma **secret única por endpoint de webhook** ([09:22] Sofia).

- A assinatura é enviada no header `X-Signature`, e o cliente a verifica do lado dele ([09:20] Sofia).
- A secret é gerada pela nossa plataforma e devolvida na criação do webhook ([09:31] Marcos).
- A secret fica armazenada na configuração do webhook, junto de URL, `customer_id` e estado ativo ([09:21] Bruno e Sofia).
- O cliente pode pedir uma nova secret pela API. Após a rotação, a secret antiga continua válida em paralelo por **24 horas** e depois deixa de valer ([09:21] Sofia).

## Alternativas Consideradas

### Secret global da plataforma

Descartada. Se uma única secret compartilhada vazasse, todos os clientes ficariam expostos ([09:21] Sofia).

## Consequências

### Positivas

- O cliente consegue verificar a origem e a integridade de cada notificação.
- O vazamento de uma secret afeta apenas o endpoint a que ela pertence.
- O cliente pode trocar a secret sem interromper o recebimento, com 24 horas para migrar seus sistemas.
- HMAC-SHA256 é padrão de mercado, com bibliotecas amplamente disponíveis ([09:20] Sofia).

### Negativas

- A plataforma passa a guardar e gerenciar uma secret por endpoint, inclusive duas ao mesmo tempo durante a rotação.
- Durante as 24 horas de convivência, uma secret vazada ainda é aceita.
- A validação da assinatura depende de implementação do lado do cliente.
- O logger atual mascara senhas e tokens, mas não um campo `secret` (`src/shared/logger/index.ts`), o que exige cuidado para não registrá-la em log.

### Trade-off

Aceitamos a complexidade de gerenciar e rotacionar secrets individuais em troca de limitar o impacto de um vazamento a um único endpoint.

## Referências

- `src/shared/logger/index.ts`: lista de campos mascarados nos logs
- `TRANSCRICAO.md`: [09:19] a [09:22] e [09:31]
