# Tracker de Rastreabilidade

Mapeia os itens registrados nos documentos à sua origem na transcrição (`TRANSCRICAO.md`) ou no código. Quando um item tem mais de uma origem, a tabela traz a principal, e as demais estão citadas no próprio documento.

**Total:** 232 itens, sendo 201 da transcrição (87%) e 31 do código (13%).

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Padrão outbox no MySQL, na mesma transação da mudança de status | TRANSCRICAO | [09:08] Larissa |
| ADR-001-DEC-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Falha ao gravar na outbox desfaz a mudança de status | TRANSCRICAO | [09:40] Bruno |
| ADR-001-DEC-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Função publishWebhookEvent recebe a transação corrente | TRANSCRICAO | [09:41] Bruno |
| ADR-001-CTX-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Contexto | changeStatus atualiza pedido, histórico e estoque em uma única transação | CODIGO | src/modules/orders/order.service.ts |
| ADR-001-ALT-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa Descartada | Chamada HTTP síncrona na mudança de status | TRANSCRICAO | [09:04] Bruno |
| ADR-001-ALT-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa Descartada | Redis Streams | TRANSCRICAO | [09:07] Larissa |
| ADR-001-CON-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Trade-off | Outbox cresce; arquivamento dos entregues fica fora do escopo | TRANSCRICAO | [09:08] Diego |
| ADR-002 | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão | Worker em polling a cada 2 segundos | TRANSCRICAO | [09:10] Larissa |
| ADR-002-DEC-01 | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão | Worker em processo separado da API | TRANSCRICAO | [09:11] Diego |
| ADR-002-DEC-02 | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão | Ponto de entrada src/worker.ts e script npm run worker | TRANSCRICAO | [09:11] Larissa |
| ADR-002-DEC-03 | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão | Instância própria de PrismaClient, com o mesmo banco | TRANSCRICAO | [09:30] Bruno |
| ADR-002-DEC-04 | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão | Um único worker, em ordem de created_at | TRANSCRICAO | [09:12] Diego |
| ADR-002-ALT-01 | docs/adrs/ADR-002-worker-separado-em-polling.md | Alternativa Descartada | Trigger do banco no lugar do polling | TRANSCRICAO | [09:09] Diego |
| ADR-002-ALT-02 | docs/adrs/ADR-002-worker-separado-em-polling.md | Alternativa Descartada | Worker dentro do processo da API | TRANSCRICAO | [09:11] Diego |
| ADR-002-CON-01 | docs/adrs/ADR-002-worker-separado-em-polling.md | Restrição | Ordenação apenas por order_id e enquanto houver um único worker | TRANSCRICAO | [09:13] Larissa |
| ADR-003 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Decisão | 5 tentativas de reenvio, com backoff de 1m, 5m, 30m, 2h e 12h | TRANSCRICAO | [09:17] Larissa |
| ADR-003-DEC-01 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Decisão | Contagem das tentativas a partir da primeira falha | TRANSCRICAO | [09:17] Diego |
| ADR-003-DEC-02 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Decisão | DLQ em tabela separada, com payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego |
| ADR-003-DEC-03 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Decisão | Replay manual por endpoint administrativo | TRANSCRICAO | [09:18] Diego |
| ADR-003-DEC-04 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Decisão | Replay exige role ADMIN | TRANSCRICAO | [09:36] Larissa |
| ADR-003-DEC-05 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Decisão | Replay registra em log quem o executou | TRANSCRICAO | [09:36] Sofia |
| ADR-003-ALT-01 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Alternativa Descartada | Apenas 3 tentativas | TRANSCRICAO | [09:16] Diego |
| ADR-003-ALT-02 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Alternativa Descartada | Retry indefinido com backoff | TRANSCRICAO | [09:15] Diego |
| ADR-003-ALT-03 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Alternativa Descartada | Marcar como failed na própria outbox | TRANSCRICAO | [09:17] Larissa |
| ADR-003-CON-01 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Trade-off | Notificação pode chegar quase 15 horas depois | TRANSCRICAO | [09:17] Marcos |
| ADR-004 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Decisão | HMAC-SHA256 sobre o corpo, com secret por endpoint | TRANSCRICAO | [09:22] Sofia |
| ADR-004-DEC-01 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Decisão | Assinatura enviada no header X-Signature | TRANSCRICAO | [09:20] Sofia |
| ADR-004-DEC-02 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Decisão | Secret gerada pela plataforma e devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| ADR-004-DEC-03 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Decisão | Rotação com 24 horas de convivência entre as secrets | TRANSCRICAO | [09:21] Sofia |
| ADR-004-ALT-01 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Alternativa Descartada | Secret global da plataforma | TRANSCRICAO | [09:21] Sofia |
| ADR-004-CON-01 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Risco | Logger atual não mascara o campo secret | CODIGO | src/shared/logger/index.ts |
| ADR-005 | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Decisão | Entrega at-least-once com X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| ADR-005-DEC-01 | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Decisão | Identificador UUID gerado na entrada da outbox, único por evento | TRANSCRICAO | [09:25] Diego |
| ADR-005-ALT-01 | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Alternativa Descartada | Garantia exactly-once | TRANSCRICAO | [09:25] Diego |
| ADR-005-CON-01 | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Trade-off | Deduplicação fica sob responsabilidade do cliente | TRANSCRICAO | [09:25] Sofia |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Reuso máximo dos padrões existentes | TRANSCRICAO | [09:30] Larissa |
| ADR-006-DEC-01 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Módulo src/modules/webhooks com a estrutura dos demais | TRANSCRICAO | [09:27] Bruno |
| ADR-006-DEC-02 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Prefixo WEBHOOK_ em todos os códigos de erro | TRANSCRICAO | [09:29] Larissa |
| ADR-006-DEC-03 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | UUID como identificador das novas tabelas | TRANSCRICAO | [09:51] Larissa |
| ADR-006-CTX-01 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Contexto | Erros do projeto derivam de AppError | CODIGO | src/shared/errors/app-error.ts |
| ADR-006-ALT-01 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Alternativa Descartada | Introduzir ferramentas novas para o módulo | TRANSCRICAO | [09:29] Bruno |
| ADR-006-ALT-02 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Alternativa Descartada | Injetar o repository de webhooks no OrderService | TRANSCRICAO | [09:41] Diego |
| ADR-006-CON-01 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Restrição | NotFoundError tem o código NOT_FOUND fixo | CODIGO | src/shared/errors/http-errors.ts |
| ADR-007 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Decisão | Payload renderizado e gravado no momento da inserção | TRANSCRICAO | [09:52] Larissa |
| ADR-007-ALT-01 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Alternativa Descartada | Guardar apenas order_id e renderizar no envio | TRANSCRICAO | [09:51] Bruno |
| ADR-007-DEC-01 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Decisão | Payload enxuto, sem os itens do pedido | TRANSCRICAO | [09:43] Diego |
| RFC-CTX-01 | docs/RFC.md | Contexto | Três clientes B2B pediram notificação de mudança de status | TRANSCRICAO | [09:00] Marcos |
| RFC-CTX-02 | docs/RFC.md | Contexto | Abaixo de 10 segundos já é considerado tempo real | TRANSCRICAO | [09:02] Marcos |
| RFC-CTX-03 | docs/RFC.md | Contexto | Fluxo apenas de saída, da plataforma para o cliente | TRANSCRICAO | [09:02] Marcos |
| RFC-ALT-01 | docs/RFC.md | Alternativa Descartada | Envio síncrono na mudança de status | TRANSCRICAO | [09:06] Diego |
| RFC-ALT-02 | docs/RFC.md | Alternativa Descartada | Redis Streams | TRANSCRICAO | [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Alternativa Descartada | Trigger do banco no lugar do polling | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa Descartada | Garantia exactly-once | TRANSCRICAO | [09:25] Diego |
| RFC-QA-01 | docs/RFC.md | Questão em Aberto | Limite de envio por cliente | TRANSCRICAO | [09:39] Larissa |
| RFC-QA-02 | docs/RFC.md | Questão em Aberto | Permissões do cadastro de webhooks | TRANSCRICAO | [09:37] Sofia |
| RFC-QA-03 | docs/RFC.md | Questão em Aberto | Aviso ao cliente sobre falhas por e-mail | TRANSCRICAO | [09:37] Larissa |
| RFC-QA-04 | docs/RFC.md | Questão em Aberto | Escala para vários workers | TRANSCRICAO | [09:13] Diego |
| RFC-QA-05 | docs/RFC.md | Questão em Aberto | Ordem dos eventos durante retentativas, não coberta pela limitação discutida | TRANSCRICAO | [09:13] Larissa |
| RFC-QA-06 | docs/RFC.md | Questão em Aberto | Usuários não têm vínculo com clientes no modelo de dados | CODIGO | prisma/schema.prisma |
| RFC-IMP-01 | docs/RFC.md | Impacto | changeStatus passa a gravar também na outbox | TRANSCRICAO | [09:40] Bruno |
| RFC-IMP-02 | docs/RFC.md | Impacto | Estimativa de três sprints | TRANSCRICAO | [09:46] Larissa |
| RFC-IMP-03 | docs/RFC.md | Impacto | Atlas espera a entrega para o fim de novembro | TRANSCRICAO | [09:45] Marcos |
| RFC-RISCO-01 | docs/RFC.md | Risco | Cliente lento atrasa os demais; mitigado por timeout de 10 segundos | TRANSCRICAO | [09:42] Diego |
| RFC-RISCO-02 | docs/RFC.md | Risco | Vazamento da secret de um cliente | TRANSCRICAO | [09:21] Sofia |
| RFC-RISCO-03 | docs/RFC.md | Risco | Cliente processa o mesmo evento duas vezes | TRANSCRICAO | [09:26] Marcos |
| RFC-RISCO-04 | docs/RFC.md | Risco | Crescimento contínuo da outbox | TRANSCRICAO | [09:08] Diego |
| FDD-OBJ-01 | docs/FDD.md | Objetivo | Evento registrado de forma atômica com a mudança de status | TRANSCRICAO | [09:06] Diego |
| FDD-OBJ-02 | docs/FDD.md | Objetivo | Entrega em menos de 10 segundos em operação normal | TRANSCRICAO | [09:02] Marcos |
| FDD-OBJ-03 | docs/FDD.md | Objetivo | Entrega at-least-once com identificador | TRANSCRICAO | [09:24] Diego |
| FDD-OBJ-04 | docs/FDD.md | Objetivo | Cliente consegue validar origem e integridade | TRANSCRICAO | [09:19] Sofia |
| FDD-OBJ-05 | docs/FDD.md | Objetivo | Padrões dos módulos existentes | TRANSCRICAO | [09:30] Larissa |
| FDD-EXC-01 | docs/FDD.md | Fora de Escopo | E-mail de aviso sobre falhas | TRANSCRICAO | [09:37] Larissa |
| FDD-EXC-02 | docs/FDD.md | Fora de Escopo | Painel visual | TRANSCRICAO | [09:40] Larissa |
| FDD-EXC-03 | docs/FDD.md | Fora de Escopo | Limite de envio por cliente | TRANSCRICAO | [09:39] Larissa |
| FDD-EXC-04 | docs/FDD.md | Fora de Escopo | Arquivamento de eventos entregues | TRANSCRICAO | [09:08] Diego |
| FDD-EXC-05 | docs/FDD.md | Fora de Escopo | Vários workers em paralelo | TRANSCRICAO | [09:13] Diego |
| FDD-EXC-06 | docs/FDD.md | Fora de Escopo | Restrição por role no cadastro | TRANSCRICAO | [09:37] Sofia |
| FDD-DEF-01 | docs/FDD.md | Definição de Implementação | Uma linha na outbox por webhook interessado | TRANSCRICAO | [09:44] Sofia |
| FDD-DEF-02 | docs/FDD.md | Definição de Implementação | FAILED indica reenvio agendado; esgotadas as tentativas, vai para a DLQ | TRANSCRICAO | [09:08] Diego |
| FDD-DEF-03 | docs/FDD.md | Definição de Implementação | Resposta fora de 2xx, erro de rede ou timeout é falha | TRANSCRICAO | [09:42] Diego |
| FDD-DEF-04 | docs/FDD.md | Definição de Implementação | Duas assinaturas em X-Signature durante a rotação | TRANSCRICAO | [09:21] Sofia |
| FDD-DEF-05 | docs/FDD.md | Definição de Implementação | Replay mantém o event_id original | TRANSCRICAO | [09:25] Diego |
| FDD-DEF-06 | docs/FDD.md | Definição de Implementação | Linhas em PROCESSING voltam para PENDING ao iniciar o worker | TRANSCRICAO | [09:24] Diego |
| FDD-DEF-07 | docs/FDD.md | Definição de Implementação | Lote de 10 eventos, processados em sequência | TRANSCRICAO | [09:08] Diego |
| FDD-DEF-08 | docs/FDD.md | Definição de Implementação | customerId no body do cadastro e na query da listagem | TRANSCRICAO | [09:32] Larissa |
| FDD-DEF-09 | docs/FDD.md | Definição de Implementação | Secret devolvida apenas na criação e na rotação | TRANSCRICAO | [09:31] Marcos |
| FDD-DEF-10 | docs/FDD.md | Definição de Implementação | Remover um webhook apaga também seus eventos pendentes, o histórico e os registros de DLQ | TRANSCRICAO | [09:33] Bruno |
| FDD-DEF-11 | docs/FDD.md | Definição de Implementação | Desativar um webhook impede novos eventos, mas não cancela os que já estão na outbox | TRANSCRICAO | [09:34] Bruno |
| FDD-DEF-12 | docs/FDD.md | Definição de Implementação | Cada registro da DLQ só pode ser reprocessado uma vez e permanece na tabela depois disso | TRANSCRICAO | [09:18] Diego |
| FDD-DEF-13 | docs/FDD.md | Definição de Implementação | O limite de 64KB é verificado na gravação do evento, e o erro desfaz a mudança de status | TRANSCRICAO | [09:24] Larissa |
| FDD-DEF-14 | docs/FDD.md | Definição de Implementação | Secret com 64 caracteres hexadecimais e assinatura no formato `sha256=<hmac>`, em hexadecimal | TRANSCRICAO | [09:20] Sofia |
| FDD-DEF-15 | docs/FDD.md | Definição de Implementação | Resposta do cliente truncada no limite da coluna `TEXT` | TRANSCRICAO | [09:34] Marcos |
| FDD-DADOS-01 | docs/FDD.md | Definição de Implementação | Configuração guarda URL, secret, customer_id e estado ativo | TRANSCRICAO | [09:21] Bruno |
| FDD-DADOS-02 | docs/FDD.md | Definição de Implementação | Status da outbox e índices em status e created_at | TRANSCRICAO | [09:08] Diego |
| FDD-DADOS-03 | docs/FDD.md | Definição de Implementação | Payload gravado já renderizado | TRANSCRICAO | [09:52] Larissa |
| FDD-DADOS-04 | docs/FDD.md | Definição de Implementação | orderId sem chave estrangeira, pois pedidos cancelados podem ser excluídos | CODIGO | src/modules/orders/order.service.ts |
| FDD-FLUXO-01 | docs/FDD.md | Fluxo | Criação do evento na outbox | TRANSCRICAO | [09:41] Bruno |
| FDD-FLUXO-02 | docs/FDD.md | Fluxo | Processamento pelo worker | TRANSCRICAO | [09:09] Diego |
| FDD-FLUXO-03 | docs/FDD.md | Fluxo | Retry com backoff | TRANSCRICAO | [09:17] Diego |
| FDD-FLUXO-04 | docs/FDD.md | Fluxo | DLQ e replay | TRANSCRICAO | [09:18] Diego |
| FDD-FLUXO-05 | docs/FDD.md | Fluxo | Nenhuma transição leva a PENDING, status que nunca é notificado | CODIGO | src/modules/orders/order.status.ts |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato | POST /webhooks | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato | GET /webhooks | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | docs/FDD.md | Contrato | PATCH /webhooks/:id | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato | DELETE /webhooks/:id | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | docs/FDD.md | Contrato | POST /webhooks/:id/rotate-secret | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-06 | docs/FDD.md | Contrato | GET /webhooks/:id/deliveries | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-07 | docs/FDD.md | Contrato | POST /admin/webhooks/dead-letter/:id/replay | TRANSCRICAO | [09:35] Diego |
| FDD-CONTRATO-08 | docs/FDD.md | Contrato | Headers X-Event-Id, X-Signature, X-Timestamp e Content-Type | TRANSCRICAO | [09:44] Diego |
| FDD-CONTRATO-09 | docs/FDD.md | Contrato | Header X-Webhook-Id | TRANSCRICAO | [09:44] Sofia |
| FDD-CONTRATO-10 | docs/FDD.md | Contrato | Campos do payload | TRANSCRICAO | [09:43] Diego |
| FDD-CONTRATO-11 | docs/FDD.md | Contrato | Formato das respostas de erro | CODIGO | src/middlewares/error.middleware.ts |
| FDD-CONTRATO-12 | docs/FDD.md | Contrato | Formato de paginação das listagens | CODIGO | src/shared/http/response.ts |
| FDD-ERRO-01 | docs/FDD.md | Erro | WEBHOOK_NOT_FOUND | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-02 | docs/FDD.md | Erro | WEBHOOK_INVALID_URL | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-03 | docs/FDD.md | Erro | WEBHOOK_CUSTOMER_NOT_FOUND | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-04 | docs/FDD.md | Erro | WEBHOOK_PAYLOAD_TOO_LARGE | TRANSCRICAO | [09:24] Larissa |
| FDD-ERRO-05 | docs/FDD.md | Erro | WEBHOOK_DEAD_LETTER_NOT_FOUND | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-06 | docs/FDD.md | Erro | WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-07 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_TIMEOUT | TRANSCRICAO | [09:42] Diego |
| FDD-ERRO-08 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_HTTP_ERROR | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-09 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_NETWORK_ERROR | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-10 | docs/FDD.md | Erro | WEBHOOK_SECRET_REQUIRED | TRANSCRICAO | [09:28] Bruno |
| FDD-RES-01 | docs/FDD.md | Requisito Não Funcional | Timeout de 10 segundos por chamada | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | docs/FDD.md | Requisito Não Funcional | 5 tentativas de reenvio com backoff | TRANSCRICAO | [09:17] Larissa |
| FDD-RES-03 | docs/FDD.md | Requisito Não Funcional | DLQ como fallback | TRANSCRICAO | [09:18] Diego |
| FDD-RES-04 | docs/FDD.md | Requisito Não Funcional | Encerramento controlado do worker, como na API | CODIGO | src/server.ts |
| FDD-OBS-01 | docs/FDD.md | Observabilidade | Logs estruturados com Pino, sem ferramentas novas | TRANSCRICAO | [09:29] Bruno |
| FDD-OBS-02 | docs/FDD.md | Observabilidade | Log de auditoria do replay | TRANSCRICAO | [09:36] Sofia |
| FDD-OBS-03 | docs/FDD.md | Observabilidade | Métricas de entrega a partir do histórico (sucesso e tempo de resposta) | TRANSCRICAO | [09:34] Marcos |
| FDD-OBS-04 | docs/FDD.md | Observabilidade | eventId como identificador de correlação | TRANSCRICAO | [09:25] Diego |
| FDD-OBS-05 | docs/FDD.md | Observabilidade | Requisição de mudança de status já registrada com requestId | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-INT-01 | docs/FDD.md | Integração | changeStatus chama publishWebhookEvent | CODIGO | src/modules/orders/order.service.ts |
| FDD-INT-02 | docs/FDD.md | Integração | Novos modelos e relação em Customer | CODIGO | prisma/schema.prisma |
| FDD-INT-03 | docs/FDD.md | Integração | Classe base dos erros do módulo | CODIGO | src/shared/errors/app-error.ts |
| FDD-INT-04 | docs/FDD.md | Integração | Referência para as novas classes de erro | CODIGO | src/shared/errors/http-errors.ts |
| FDD-INT-05 | docs/FDD.md | Integração | Conversão de AppError em resposta | CODIGO | src/middlewares/error.middleware.ts |
| FDD-INT-06 | docs/FDD.md | Integração | authenticate e requireRole nas rotas | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-INT-07 | docs/FDD.md | Integração | Validação com Zod | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-INT-08 | docs/FDD.md | Integração | Paginação das listagens | CODIGO | src/shared/http/response.ts |
| FDD-INT-09 | docs/FDD.md | Integração | Mascaramento de secret nos logs | CODIGO | src/shared/logger/index.ts |
| FDD-INT-10 | docs/FDD.md | Integração | Composição do módulo em buildControllers | CODIGO | src/app.ts |
| FDD-INT-11 | docs/FDD.md | Integração | Registro dos routers | CODIGO | src/routes/index.ts |
| FDD-INT-12 | docs/FDD.md | Integração | createPrismaClient no worker | CODIGO | src/config/database.ts |
| FDD-INT-13 | docs/FDD.md | Integração | Modelo de inicialização para o worker | CODIGO | src/server.ts |
| FDD-INT-14 | docs/FDD.md | Integração | Novo script worker | CODIGO | package.json |
| FDD-DEP-01 | docs/FDD.md | Dependência | Revisão de segurança com pelo menos dois dias úteis | TRANSCRICAO | [09:46] Sofia |
| FDD-DEP-02 | docs/FDD.md | Dependência | Variáveis de ambiente obrigatórias também para o worker | CODIGO | src/config/env.ts |
| FDD-CA-01 | docs/FDD.md | Critério de Aceite | Mudança de status e evento na mesma transação | TRANSCRICAO | [09:40] Bruno |
| FDD-CA-02 | docs/FDD.md | Critério de Aceite | Nenhuma linha gravada sem webhook interessado | TRANSCRICAO | [09:34] Bruno |
| FDD-CA-03 | docs/FDD.md | Critério de Aceite | Entrega em menos de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| FDD-CA-04 | docs/FDD.md | Critério de Aceite | Worker roda com npm run worker | TRANSCRICAO | [09:11] Larissa |
| FDD-CA-05 | docs/FDD.md | Critério de Aceite | Sem resposta em 10 segundos é falha | TRANSCRICAO | [09:42] Diego |
| FDD-CA-06 | docs/FDD.md | Critério de Aceite | Reenvios nos cinco intervalos e depois DLQ | TRANSCRICAO | [09:17] Larissa |
| FDD-CA-07 | docs/FDD.md | Critério de Aceite | Mesmo X-Event-Id e mesmo body em todos os envios | TRANSCRICAO | [09:25] Diego |
| FDD-CA-08 | docs/FDD.md | Critério de Aceite | Assinatura reproduzível com HMAC-SHA256 | TRANSCRICAO | [09:22] Sofia |
| FDD-CA-09 | docs/FDD.md | Critério de Aceite | Secret anterior aceita por 24 horas | TRANSCRICAO | [09:21] Sofia |
| FDD-CA-10 | docs/FDD.md | Critério de Aceite | URL sem HTTPS recusada | TRANSCRICAO | [09:23] Sofia |
| FDD-CA-11 | docs/FDD.md | Critério de Aceite | Replay restrito a ADMIN e registrado em log | TRANSCRICAO | [09:36] Sofia |
| FDD-CA-12 | docs/FDD.md | Critério de Aceite | Testes existentes continuam passando | CODIGO | tests/orders.test.ts |
| FDD-RISCO-01 | docs/FDD.md | Risco | Cliente lento segura a fila sequencial | TRANSCRICAO | [09:12] Diego |
| FDD-RISCO-02 | docs/FDD.md | Risco | Evento em reenvio ultrapassado por outro do mesmo pedido | TRANSCRICAO | [09:13] Larissa |
| FDD-RISCO-03 | docs/FDD.md | Risco | Usuário gerencia webhooks de qualquer cliente | CODIGO | prisma/schema.prisma |
| FDD-RISCO-04 | docs/FDD.md | Risco | Vazamento de secret | TRANSCRICAO | [09:22] Diego |
| FDD-RISCO-05 | docs/FDD.md | Risco | Defeito na gravação da outbox impede mudanças de status | TRANSCRICAO | [09:40] Bruno |
| FDD-RISCO-06 | docs/FDD.md | Risco | Crescimento das tabelas | TRANSCRICAO | [09:08] Diego |
| PRD-CENARIO-01 | docs/PRD.md | Cenário de Uso | Receber apenas SHIPPED e DELIVERED | TRANSCRICAO | [09:33] Marcos |
| PRD-CENARIO-02 | docs/PRD.md | Cenário de Uso | Receber notificações após manutenção de duas horas | TRANSCRICAO | [09:16] Diego |
| PRD-CENARIO-03 | docs/PRD.md | Cenário de Uso | Verificar o que foi enviado e o que falhou | TRANSCRICAO | [09:34] Marcos |
| PRD-CENARIO-04 | docs/PRD.md | Cenário de Uso | Trocar uma secret vazada sem interrupção | TRANSCRICAO | [09:21] Sofia |
| PRD-CENARIO-05 | docs/PRD.md | Cenário de Uso | Reprocessar notificação que esgotou as tentativas | TRANSCRICAO | [09:18] Diego |
| PRD-CA-01 | docs/PRD.md | Critério de Aceite | CRUD de webhooks pela API | TRANSCRICAO | [09:33] Bruno |
| PRD-CA-02 | docs/PRD.md | Critério de Aceite | Secret gerada pela plataforma e devolvida no cadastro | TRANSCRICAO | [09:31] Marcos |
| PRD-CA-03 | docs/PRD.md | Critério de Aceite | Webhook recebe apenas os status escolhidos | TRANSCRICAO | [09:33] Marcos |
| PRD-CA-04 | docs/PRD.md | Critério de Aceite | Notificação em menos de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-CA-05 | docs/PRD.md | Critério de Aceite | Toda mudança acompanhada gera notificação registrada | TRANSCRICAO | [09:40] Bruno |
| PRD-CA-06 | docs/PRD.md | Critério de Aceite | Cliente valida assinatura e identifica repetições | TRANSCRICAO | [09:20] Sofia |
| PRD-CA-07 | docs/PRD.md | Critério de Aceite | Secret anterior vale por 24 horas após a rotação | TRANSCRICAO | [09:21] Sofia |
| PRD-CA-08 | docs/PRD.md | Critério de Aceite | Até 5 reenvios antes da falha permanente | TRANSCRICAO | [09:17] Larissa |
| PRD-CA-09 | docs/PRD.md | Critério de Aceite | Reprocessamento restrito a ADMIN e registrado | TRANSCRICAO | [09:36] Sofia |
| PRD-CA-10 | docs/PRD.md | Critério de Aceite | Histórico com as últimas 100 entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-CA-11 | docs/PRD.md | Critério de Aceite | Cliente fora do ar não afeta a mudança de status | TRANSCRICAO | [09:04] Bruno |
| PRD-CA-12 | docs/PRD.md | Critério de Aceite | Revisão de segurança concluída antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-PROB-01 | docs/PRD.md | Problema | Integração lenta e cara por consulta repetida a GET /orders | TRANSCRICAO | [09:00] Marcos |
| PRD-PROB-02 | docs/PRD.md | Problema | Risco de a Atlas migrar para um concorrente | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-01 | docs/PRD.md | Objetivo | Entrega em menos de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Objetivo | 100% das mudanças acompanhadas com notificação registrada | TRANSCRICAO | [09:40] Bruno |
| PRD-OBJ-03 | docs/PRD.md | Objetivo | 3 de 3 clientes solicitantes atendidos | TRANSCRICAO | [09:00] Marcos |
| PRD-FORA-01 | docs/PRD.md | Fora de Escopo | E-mail de aviso sobre falhas | TRANSCRICAO | [09:37] Larissa |
| PRD-FORA-02 | docs/PRD.md | Fora de Escopo | Painel visual | TRANSCRICAO | [09:40] Larissa |
| PRD-FORA-03 | docs/PRD.md | Fora de Escopo | Limite de envio por cliente | TRANSCRICAO | [09:39] Larissa |
| PRD-FORA-04 | docs/PRD.md | Fora de Escopo | Arquivamento de notificações entregues | TRANSCRICAO | [09:08] Diego |
| PRD-FORA-05 | docs/PRD.md | Fora de Escopo | Garantia de ordem global | TRANSCRICAO | [09:13] Larissa |
| PRD-FORA-06 | docs/PRD.md | Fora de Escopo | Recebimento de webhooks dos clientes | TRANSCRICAO | [09:02] Marcos |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastrar webhook | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Listar webhooks | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Editar webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Remover webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Filtrar notificações por status | TRANSCRICAO | [09:33] Marcos |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Notificar mudança de status | TRANSCRICAO | [09:00] Marcos |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Permitir a validação da notificação | TRANSCRICAO | [09:19] Sofia |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Rotacionar secret | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Reenviar notificações com falha | TRANSCRICAO | [09:15] Diego |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Reprocessar falhas permanentes | TRANSCRICAO | [09:18] Diego |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | Consultar histórico de entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Entrega em menos de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Espera máxima de 10 segundos pela resposta | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Cliente fora do ar não afeta a mudança de status | TRANSCRICAO | [09:04] Bruno |
| PRD-NFR-04 | docs/PRD.md | Requisito Não Funcional | Reiniciar a API não interrompe os envios | TRANSCRICAO | [09:11] Diego |
| PRD-NFR-05 | docs/PRD.md | Requisito Não Funcional | Apenas URLs HTTPS | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-06 | docs/PRD.md | Requisito Não Funcional | Secret própria por webhook | TRANSCRICAO | [09:21] Sofia |
| PRD-NFR-07 | docs/PRD.md | Requisito Não Funcional | Configuração autenticada e reprocessamento com role ADMIN | TRANSCRICAO | [09:36] Larissa |
| PRD-NFR-08 | docs/PRD.md | Requisito Não Funcional | Mudança de status e notificação atômicas | TRANSCRICAO | [09:06] Diego |
| PRD-NFR-09 | docs/PRD.md | Requisito Não Funcional | Garantia at-least-once | TRANSCRICAO | [09:24] Diego |
| PRD-NFR-10 | docs/PRD.md | Requisito Não Funcional | Limite de 64KB por notificação | TRANSCRICAO | [09:24] Larissa |
| PRD-NFR-11 | docs/PRD.md | Requisito Não Funcional | Logs no padrão do projeto | TRANSCRICAO | [09:29] Bruno |
| PRD-NFR-12 | docs/PRD.md | Requisito Não Funcional | Estrutura e padrões dos módulos existentes | TRANSCRICAO | [09:30] Larissa |
| PRD-DEC-01 | docs/PRD.md | Trade-off | Notificação no MySQL: consistência em troca de mais dados no banco | TRANSCRICAO | [09:07] Diego |
| PRD-DEC-02 | docs/PRD.md | Trade-off | Processo separado: simplicidade em troca de até 2 segundos de espera | TRANSCRICAO | [09:10] Larissa |
| PRD-DEC-03 | docs/PRD.md | Trade-off | 5 reenvios: cobertura de horas em troca de possível atraso | TRANSCRICAO | [09:17] Marcos |
| PRD-DEC-04 | docs/PRD.md | Trade-off | Secret por webhook: isolamento em troca de mais secrets | TRANSCRICAO | [09:21] Sofia |
| PRD-DEC-05 | docs/PRD.md | Trade-off | Repetições aceitas: simplicidade em troca de deduplicação no cliente | TRANSCRICAO | [09:25] Diego |
| PRD-DEP-01 | docs/PRD.md | Dependência | Revisão de segurança antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-DEP-02 | docs/PRD.md | Dependência | Documentação no portal do desenvolvedor | TRANSCRICAO | [09:26] Marcos |
| PRD-DEP-03 | docs/PRD.md | Dependência | Cliente valida assinatura e descarta repetições | TRANSCRICAO | [09:20] Sofia |
| PRD-DEP-04 | docs/PRD.md | Dependência | Mudança de status existente | CODIGO | src/modules/orders/order.service.ts |
| PRD-RISCO-01 | docs/PRD.md | Risco | Atraso causado por cliente lento | TRANSCRICAO | [09:42] Diego |
| PRD-RISCO-02 | docs/PRD.md | Risco | Usuário gerencia webhooks de outro cliente | CODIGO | prisma/schema.prisma |
| PRD-RISCO-03 | docs/PRD.md | Risco | Vazamento da secret de um cliente | TRANSCRICAO | [09:22] Diego |
| PRD-RISCO-04 | docs/PRD.md | Risco | Cliente processa a mesma notificação mais de uma vez | TRANSCRICAO | [09:25] Diego |
| PRD-TESTE-01 | docs/PRD.md | Teste | Testes de ponta a ponta | TRANSCRICAO | [09:46] Larissa |
| PRD-TESTE-02 | docs/PRD.md | Teste | Vitest e Supertest como ferramentas de teste | CODIGO | package.json |

## Itens sem origem direta

A prioridade dos requisitos funcionais e a probabilidade dos riscos, no PRD, não vieram da reunião nem do código e, por isso, não têm linha na tabela. Ambas estão identificadas no próprio documento como proposta ou avaliação do autor.

As definições `FDD-DEF-01` a `FDD-DEF-15` completam lacunas da reunião. A localização indica a fala que motivou cada uma, e não uma decisão literal do time.
