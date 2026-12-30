# ADR-003: Retry com backoff exponencial e DLQ em tabela separada

## Status

Aceito. Decidido na reunião técnica ([09:17] Larissa para a política de retry, [09:48] Larissa para a DLQ).

**Participantes da decisão:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (PM), Sofia (Segurança)

## Contexto

O worker (ADR-002) chama endpoints que estão fora do nosso controle e que podem estar lentos ou fora do ar. Já houve cliente com duas horas de indisponibilidade em manutenção planejada ([09:16] Diego).

É preciso definir por quanto tempo insistir e o que fazer com o evento quando a entrega não acontece.

## Decisão

### Retry

- Uma chamada sem resposta em 10 segundos é tratada como falha e vai para retry ([09:42] Diego).
- São **5 tentativas de reenvio**, com backoff de **1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas** ([09:17] Diego e Larissa).
- Esgotadas as 5 tentativas, a falha é considerada permanente e o evento vai para a DLQ ([09:15] Diego).

**Como contar as tentativas.** As 5 tentativas são as retentativas feitas após a falha do envio inicial, uma para cada intervalo. É assim que a reunião usa o termo: Diego diz que, com 3, "retentaria três vezes em 30 minutos" ([09:16]) e fala em quase 15 horas "entre primeira falha e última tentativa" ([09:17]), o que corresponde à soma dos cinco intervalos (14h36).

### DLQ

- Eventos com falha permanente vão para uma tabela própria, `webhook_dead_letter`, com payload, motivo da falha e timestamp ([09:18] Diego).
- O reprocessamento é manual, por `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente ([09:18] Diego).
- O replay exige role `ADMIN`, reaproveitando o `requireRole` existente ([09:36] Larissa), e registra em log quem o executou, para auditoria ([09:36] Sofia).

## Alternativas Consideradas

### Apenas 3 tentativas

Descartada. As três tentativas se esgotariam em cerca de 30 minutos, menos que uma indisponibilidade de duas horas já vista em cliente ([09:16] Diego).

### Retry indefinido com backoff

Descartada. O evento ficaria pendurado para sempre se o cliente deixasse de existir ([09:15] Diego).

### Marcar como "failed" na própria outbox

Levantada por Larissa ([09:17]) e descartada em favor da tabela separada, que mantém mais limpa a leitura da outbox e preserva a evidência para debug e reprocessamento ([09:18] Diego). O status "falhou" previsto para a outbox ([09:08] Diego) indica apenas um evento com reenvio agendado, e não uma falha permanente.

## Consequências

### Positivas

- Indisponibilidades de algumas horas são absorvidas sem intervenção manual.
- Nenhum evento fica em retentativa para sempre.
- Falhas permanentes ficam registradas com o motivo e podem ser reprocessadas.

### Negativas

- Um evento pode chegar ao cliente quase 15 horas depois da mudança de status, atraso considerado aceitável ([09:17] Marcos).
- Um cliente fora do ar por mais tempo que isso depende de ação manual de um administrador para receber os eventos.
- O cliente não é avisado de que seu webhook está falhando: a notificação por e-mail ficou fora desta fase ([09:37] Larissa).
- Um evento em retentativa pode ser ultrapassado por outro mais novo do mesmo pedido (ver ADR-002).

### Trade-off

Aceitamos entregas atrasadas e reprocessamento manual nos casos extremos em troca de um limite claro de insistência e de uma outbox sem eventos mortos.

## Referências

- `src/middlewares/auth.middleware.ts`: função `requireRole`, reutilizada no endpoint de replay
- `src/shared/logger/index.ts`: logger Pino, usado no registro de auditoria do replay
- `TRANSCRICAO.md`: [09:14] a [09:18], [09:35] a [09:37], [09:42] e [09:48]
