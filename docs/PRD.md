# PRD: Order Management System, Sistema de Webhooks de Notificação de Pedidos

Versão: 1.0

Data: 29/12/2026

Responsável: Gustavo (`gustDs`)

---

## Resumo e contexto da feature

O Sistema de Webhooks avisa automaticamente os clientes B2B quando o status dos seus pedidos muda. O cliente cadastra um endereço, escolhe quais status quer acompanhar e passa a receber uma notificação a cada mudança, sem precisar consultar a API repetidamente.

O fluxo é apenas de saída: a plataforma envia e o cliente recebe ([09:02] Marcos).

**Onde a feature será implantada:** no Order Management System existente, como um novo módulo da API e um processo separado responsável pelos envios ([09:11] Diego, [09:30] Larissa).

---

## Problema e motivação

Três clientes B2B pediram formalmente para ser notificados em tempo real: Atlas Comercial, MaxDistribuição e Nova Cargo ([09:00] Marcos).

**Problemas priorizados**

- **Integração lenta e cara para o cliente.** Hoje ele consulta `GET /orders` de tempos em tempos para descobrir se algo mudou ([09:00] Marcos).
- **Risco de perder cliente.** A Atlas sugeriu que pode migrar para um concorrente se a entrega não ocorrer até o fim do trimestre ([09:00] Marcos).
- **Ausência de alternativa na plataforma.** A aplicação não tem nenhum mecanismo de notificação externa.

---

## Público-alvo e cenários de uso

**Público-alvo**

- Clientes B2B que integram seus sistemas à plataforma pela API ([09:00] e [09:32] Marcos).
- Administradores da plataforma, que tratam as notificações com falha permanente ([09:36] Sofia).

**Cenários de uso principais**

- O cliente cadastra um webhook para saber apenas quando seus pedidos chegam a `SHIPPED` e `DELIVERED` ([09:33] Marcos).
- O sistema do cliente fica fora do ar por duas horas em uma manutenção planejada e recebe as notificações depois que volta ([09:16] Diego).
- O cliente consulta o histórico para verificar o que foi enviado e o que falhou ([09:34] Marcos).
- O cliente descobre que sua secret vazou e a troca sem interromper o recebimento ([09:21] Sofia, [09:22] Diego).
- Um administrador reprocessa uma notificação que esgotou as tentativas ([09:18] Diego).

---

## Objetivos e métricas de sucesso

| Objetivo | Métrica | Meta |
|---|---|---|
| Notificar em tempo real | Tempo entre a mudança de status e a entrega, com o sistema do cliente disponível | Menor que 10 segundos ([09:02] Marcos) |
| Não perder mudanças de status | Mudanças acompanhadas por algum webhook que geraram notificação registrada | 100% ([09:40] Bruno) |
| Atender os clientes que pediram a feature | Clientes solicitantes recebendo notificações por webhook | 3 de 3 ([09:00] Marcos) |

---

## Escopo

### Incluso

- Cadastro, listagem, edição e remoção de webhooks por API.
- Escolha dos status que cada webhook recebe.
- Envio assinado das notificações, com reenvio automático em caso de falha.
- Rotação da secret pelo cliente.
- Histórico de entregas.
- Reprocessamento manual de falhas permanentes por administradores.

### Fora de escopo

| Item | Situação | Origem |
|---|---|---|
| E-mail avisando o cliente que seu webhook está falhando | Adiado para uma possível próxima fase | [09:37] Larissa |
| Painel visual para o cliente acompanhar seus webhooks | Projeto separado, do time de frontend | [09:40] Larissa |
| Limite de envio por cliente | Observar e decidir depois | [09:39] Larissa |
| Arquivamento de notificações entregues | Fora desta feature | [09:08] Diego |
| Garantia de ordem global entre notificações | Limitação conhecida | [09:13] Larissa |
| Recebimento de webhooks enviados pelos clientes | Não solicitado | [09:02] Marcos |

---

## Requisitos funcionais

As prioridades não foram definidas na reunião e são uma proposta deste documento. Contratos, códigos de erro e comportamento detalhado estão no [FDD](FDD.md).

### FR-01 Cadastrar webhook

Permitir que um usuário autenticado cadastre um endereço para receber notificações de um cliente ([09:31] Marcos).

**Fluxo principal**

- O usuário informa o cliente, a URL e a lista de status desejados.
- A plataforma gera a secret e a devolve na resposta.

**Fluxos alternativos e exceções**

- Um mesmo cliente pode ter vários webhooks ([09:44] Sofia).
- O cliente é informado na requisição, e não obtido do JWT ([09:32] Larissa).

**Erros previstos**

- URL sem HTTPS ([09:23] Sofia).
- Cliente inexistente.

**Prioridade:** alta

### FR-02 Listar webhooks

Permitir consultar os webhooks cadastrados de um cliente ([09:33] Bruno).

**Fluxo principal**

- O usuário informa o cliente e recebe seus webhooks, com URL, status acompanhados e situação.

**Fluxos alternativos e exceções**

- A secret não é exibida na listagem.

**Erros previstos**

- Cliente não informado.

**Prioridade:** alta

### FR-03 Editar webhook

Permitir alterar a configuração de um webhook ([09:33] Bruno).

**Fluxo principal**

- O usuário altera a URL, os status acompanhados ou o estado ativo.

**Fluxos alternativos e exceções**

- Um webhook desativado deixa de gerar novas notificações.

**Erros previstos**

- Webhook inexistente.
- URL sem HTTPS.

**Prioridade:** alta

### FR-04 Remover webhook

Permitir excluir um webhook ([09:33] Bruno).

**Fluxo principal**

- O usuário remove o webhook, que deixa de receber notificações.

**Fluxos alternativos e exceções**

- Notificações pendentes do webhook removido não são enviadas.

**Erros previstos**

- Webhook inexistente.

**Prioridade:** alta

### FR-05 Filtrar notificações por status

Notificar apenas os status escolhidos em cada webhook ([09:33] Marcos).

**Fluxo principal**

- O status de um pedido muda.
- A plataforma registra a notificação somente para os webhooks que acompanham o novo status.

**Fluxos alternativos e exceções**

- Se nenhum webhook do cliente acompanha aquele status, nada é registrado ([09:34] Bruno).

**Erros previstos**

- Status inexistente na lista do webhook.

**Prioridade:** alta

### FR-06 Notificar mudança de status

Enviar uma notificação ao endereço cadastrado quando o status de um pedido muda ([09:00] Marcos).

**Fluxo principal**

- A mudança de status e a notificação são registradas juntas ([09:06] Diego).
- A plataforma envia os dados básicos do pedido, com o status anterior e o novo ([09:43] Diego).

**Fluxos alternativos e exceções**

- Os itens do pedido não são enviados. O cliente consulta `GET /orders/:id` se precisar de detalhes ([09:43] Diego).
- Os dados refletem o pedido no momento da mudança, mesmo se a entrega atrasar ([09:52] Larissa).

**Erros previstos**

- Falha ao registrar a notificação, caso em que a mudança de status também é desfeita ([09:40] Bruno).

**Prioridade:** alta

### FR-07 Permitir a validação da notificação

Dar ao cliente meios de confirmar a origem, a integridade e a unicidade de cada notificação ([09:19] Sofia, [09:25] Diego).

**Fluxo principal**

- Cada notificação leva uma assinatura gerada com a secret do webhook ([09:20] Sofia).
- Cada notificação leva um identificador único, que permite descartar repetições ([09:25] Diego).

**Fluxos alternativos e exceções**

- A mesma notificação pode chegar mais de uma vez, sempre com o mesmo identificador ([09:24] Diego).

**Erros previstos**

- Nenhum do lado da plataforma. A verificação é feita pelo cliente.

**Prioridade:** alta

### FR-08 Rotacionar secret

Permitir que o cliente troque a secret de um webhook pela API ([09:21] Sofia).

**Fluxo principal**

- O usuário solicita a rotação e recebe a nova secret.
- A secret anterior continua válida por 24 horas e depois deixa de valer.

**Fluxos alternativos e exceções**

- Durante as 24 horas, o cliente pode validar as notificações com qualquer uma das duas.

**Erros previstos**

- Webhook inexistente.

**Prioridade:** alta

### FR-09 Reenviar notificações com falha

Tentar novamente quando a entrega não for concluída ([09:15] Diego).

**Fluxo principal**

- A entrega falha ou o cliente não responde a tempo.
- A plataforma faz até 5 tentativas de reenvio, em intervalos crescentes de 1 minuto a 12 horas ([09:17] Larissa).

**Fluxos alternativos e exceções**

- Se uma das tentativas for bem-sucedida, os reenvios param.
- Esgotadas as tentativas, a notificação é guardada como falha permanente, com o motivo ([09:18] Diego).

**Erros previstos**

- Cliente fora do ar, lento ou respondendo com erro.

**Prioridade:** alta

### FR-10 Reprocessar falhas permanentes

Permitir que um administrador reenvie uma notificação que esgotou as tentativas ([09:18] Diego).

**Fluxo principal**

- O administrador solicita o reprocessamento.
- A notificação volta para a fila de envio.
- A plataforma registra quem fez a solicitação ([09:36] Sofia).

**Fluxos alternativos e exceções**

- O reprocessamento é sempre manual.

**Erros previstos**

- Usuário sem role `ADMIN` ([09:36] Larissa).
- Notificação inexistente ou já reprocessada.

**Prioridade:** média

### FR-11 Consultar histórico de entregas

Permitir que o cliente veja as últimas notificações enviadas a um webhook ([09:34] Marcos).

**Fluxo principal**

- O usuário consulta um webhook e recebe as últimas 100 entregas, com sucesso ou falha, conteúdo enviado, resposta e tempo de resposta.

**Fluxos alternativos e exceções**

- Cada tentativa de reenvio aparece como uma entrega separada.

**Erros previstos**

- Webhook inexistente.

**Prioridade:** média

---

## Requisitos não funcionais

**Performance**

- NFR-01: entrega em menos de 10 segundos com o sistema do cliente disponível ([09:02] Marcos).
- NFR-02: cada envio aguarda no máximo 10 segundos pela resposta do cliente ([09:42] Diego).

**Disponibilidade**

- NFR-03: a indisponibilidade de um cliente não pode afetar a mudança de status dos pedidos ([09:04] Bruno).
- NFR-04: reiniciar a API não pode interromper os envios ([09:11] Diego).

**Segurança e autorização**

- NFR-05: apenas URLs HTTPS são aceitas ([09:23] Sofia).
- NFR-06: cada webhook tem a própria secret ([09:21] Sofia).
- NFR-07: a configuração exige usuário autenticado, e o reprocessamento exige role `ADMIN` ([09:36] Larissa, [09:37] Sofia).

**Confiabilidade e integridade de dados**

- NFR-08: a mudança de status e o registro da notificação são atômicos ([09:06] Diego).
- NFR-09: a garantia de entrega é at-least-once, portanto a mesma notificação pode chegar mais de uma vez ([09:24] Diego).
- NFR-10: notificações acima de 64KB são recusadas com erro ([09:24] Larissa).

**Observabilidade**

- NFR-11: os logs seguem o padrão já usado no projeto ([09:29] Bruno), e o reprocessamento registra quem o executou ([09:36] Sofia).

**Compatibilidade**

- NFR-12: a feature segue a estrutura e os padrões dos módulos existentes ([09:30] Larissa).

---

## Decisões e trade-offs principais

| Decisão | Justificativa | Trade-off | ADR |
|---|---|---|---|
| Registrar a notificação no MySQL, junto da mudança de status | Consistência sem infraestrutura nova | Mais dados e escrita no banco transacional | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| Enviar por um processo separado, a cada 2 segundos | Atende a meta de 10 segundos com simplicidade | Até 2 segundos de espera e um único worker nesta fase | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| Limitar os reenvios a 5 tentativas | Cobre indisponibilidades de várias horas sem insistir para sempre | Notificações podem chegar com quase 15 horas de atraso | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) |
| Usar uma secret por webhook | Um vazamento afeta apenas um endereço | Mais secrets para gerenciar | [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) |
| Aceitar notificações repetidas | Muito mais simples que garantir entrega única | O cliente precisa descartar as repetições | [ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md) |

---

## Dependências

- **Organizacional, revisão de segurança:** a Sofia precisa de pelo menos dois dias úteis para revisar HMAC e geração de secret antes do deploy ([09:46] Sofia).
- **Organizacional, documentação para clientes:** o Marcos documenta no portal do desenvolvedor a integração por API e o tratamento de notificações repetidas ([09:26] e [09:40] Marcos).
- **Externa, implementação do cliente:** cada cliente precisa expor um endereço HTTPS, validar a assinatura e descartar repetições ([09:20] e [09:23] Sofia, [09:25] Diego).
- **Técnica, sistema existente:** a feature depende da mudança de status em `src/modules/orders/order.service.ts` e do banco MySQL atual ([09:07] Diego, [09:40] Bruno).

---

## Riscos e mitigação

As probabilidades são uma avaliação deste documento, já que a reunião não as definiu.

### Notificações atrasadas por causa de um cliente lento

- **Probabilidade:** média
- **Impacto:** alto. Os envios são feitos em sequência, e um cliente lento pode atrasar os demais além da meta de 10 segundos.
- **Mitigação:**
  - Limitar a espera por resposta a 10 segundos ([09:42] Diego).
  - Acompanhar o tempo das notificações pendentes.
- **Plano de contingência:** avaliar vários workers, com particionamento por pedido ([09:13] Diego).

### Usuário gerencia webhooks de outro cliente

- **Probabilidade:** média
- **Impacto:** alto. Dados de pedidos poderiam ser enviados a um endereço indevido, já que `prisma/schema.prisma` não relaciona usuários a clientes.
- **Mitigação:**
  - Levar o ponto à revisão do [RFC](RFC.md), onde está registrado como questão em aberto.
- **Plano de contingência:** endurecer as permissões do cadastro, possibilidade já prevista em [09:37] (Sofia).

### Vazamento da secret de um cliente

- **Probabilidade:** média. Já aconteceu com um cliente ([09:22] Diego).
- **Impacto:** alto. Terceiros poderiam enviar mensagens falsas que o cliente aceitaria como legítimas.
- **Mitigação:**
  - Usar uma secret por webhook ([09:21] Sofia).
  - Revisar o código de segurança antes do deploy ([09:46] Sofia).
- **Plano de contingência:** rotacionar a secret, com 24 horas para migração ([09:21] Sofia).

### Cliente processa a mesma notificação mais de uma vez

- **Probabilidade:** média
- **Impacto:** médio. O sistema do cliente pode repetir uma ação já executada.
- **Mitigação:**
  - Enviar um identificador único por notificação ([09:25] Diego).
  - Destacar esse comportamento no portal do desenvolvedor ([09:26] Marcos).
- **Plano de contingência:** usar o histórico de entregas para identificar as repetições.

---

## Critérios de aceitação

- [ ] É possível cadastrar, listar, editar e remover webhooks pela API.
- [ ] A secret é gerada pela plataforma e devolvida no cadastro.
- [ ] Um webhook recebe apenas os status que escolheu.
- [ ] Com o sistema do cliente disponível, a notificação chega em menos de 10 segundos.
- [ ] Toda mudança de status acompanhada por um webhook gera uma notificação registrada.
- [ ] O cliente consegue validar a assinatura e identificar notificações repetidas.
- [ ] Após a rotação, a secret anterior vale por 24 horas.
- [ ] Uma entrega com falha é reenviada até 5 vezes e depois guardada como falha permanente.
- [ ] Apenas usuários com role `ADMIN` reprocessam falhas permanentes, e a ação fica registrada.
- [ ] O histórico mostra as últimas 100 entregas de um webhook.
- [ ] Um cliente fora do ar não impede nem atrasa a mudança de status dos pedidos.
- [ ] A revisão de segurança foi concluída antes do deploy.

---

## Estratégia de testes e validação

A reunião definiu testes de ponta a ponta ([09:46] Larissa) e a revisão de segurança ([09:46] Sofia). Os demais tipos seguem as ferramentas que o projeto já usa, Vitest e Supertest (`package.json`).

**Tipos de teste obrigatórios**

- **Unitários:** filtro por status, assinatura, intervalos de reenvio e validação de URL.
- **Integração:** endpoints do módulo e mudança de status com e sem webhooks cadastrados, seguindo o modelo de `tests/orders.test.ts`.
- **Ponta a ponta:** da mudança de status até a entrega em um servidor de teste, incluindo falha, reenvio e reprocessamento.
- **Segurança:** permissões por role, recusa de URL sem HTTPS e rotação de secret.

**Estratégia de validação**

- Executar a checklist de critérios de aceitação antes da entrega.
- Concluir a revisão da Sofia antes do deploy.
