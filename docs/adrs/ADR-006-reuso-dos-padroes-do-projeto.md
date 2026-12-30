# ADR-006: Reuso dos padrões existentes do projeto no módulo de webhooks

## Status

Aceito. Decidido na reunião técnica ([09:30] Larissa).

**Participantes da decisão:** Larissa (Tech Lead), Bruno (Pedidos), Diego (Plataforma)

## Contexto

A base de código já tem convenções estabelecidas, que a feature de webhooks pode seguir ou contornar:

- **Módulos por domínio:** cada domínio fica em `src/modules`, separado em controller, service, repository, routes e schemas ([09:27] Bruno), como em `src/modules/orders`.
- **Erros:** classes derivadas de `AppError` (`src/shared/errors/app-error.ts`), com códigos como `INSUFFICIENT_STOCK` e `INVALID_STATUS_TRANSITION` (`src/shared/errors/http-errors.ts`).
- **Tratamento centralizado:** `src/middlewares/error.middleware.ts` converte erros `AppError`, Zod e Prisma em respostas HTTP.
- **Validação:** schemas Zod aplicados por `src/middlewares/validate.middleware.ts`.
- **Autorização:** `authenticate` e `requireRole`, em `src/middlewares/auth.middleware.ts`.
- **Log:** Pino, em `src/shared/logger/index.ts`.

## Decisão

Reaproveitar ao máximo o que já existe e tratar webhooks como **um módulo igual aos outros** ([09:30] Larissa).

- Criar `src/modules/webhooks` com a mesma estrutura dos demais módulos ([09:27] Bruno).
- Criar os erros do módulo a partir de `AppError`, todos com o prefixo **`WEBHOOK_`**, como `WEBHOOK_NOT_FOUND` e `WEBHOOK_INVALID_URL` ([09:28] Bruno, [09:29] Larissa).
- Manter o Pino como logger e o middleware de erro centralizado ([09:29] Bruno).
- Validar as entradas com schemas Zod ([09:30] Larissa).
- Proteger o endpoint administrativo com o `requireRole` existente ([09:36] Larissa).
- Usar UUID como identificador das novas tabelas, como no restante do projeto ([09:51] Larissa).

## Alternativas Consideradas

### Introduzir ferramentas novas para o módulo

Descartada. O logger e o tratamento de erros atuais já estão no projeto inteiro e atendem o módulo, sem necessidade de nada novo ([09:29] Bruno).

### Injetar o repository de webhooks no OrderService

Descartada. A integração com pedidos será feita por uma função que recebe a transação corrente, sem acoplar o `OrderService` a um repository inteiro ([09:41] Bruno e Diego).

## Consequências

### Positivas

- Quem já conhece os outros módulos encontra a mesma organização no de webhooks.
- As respostas de erro seguem o mesmo formato do restante da API.
- Nenhuma dependência nova é necessária para log, validação ou tratamento de erros.

### Negativas

- O módulo herda as limitações dos padrões atuais. A classe `NotFoundError` sempre responde com o código `NOT_FOUND`, e os erros de Zod sempre saem como `VALIDATION_ERROR`. Para expor códigos `WEBHOOK_*`, o módulo precisa das próprias classes derivadas de `AppError`.
- O worker não passa pelo Express, portanto não é coberto pelo middleware de erro e precisa tratar as próprias falhas.

### Trade-off

Aceitamos as limitações dos padrões atuais em troca de consistência com o restante da base e de menos código novo para manter.

## Referências

- `src/modules/orders/`: módulo de referência para a estrutura
- `src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts`
- `src/middlewares/error.middleware.ts`, `src/middlewares/validate.middleware.ts` e `src/middlewares/auth.middleware.ts`
- `src/shared/logger/index.ts`
- `prisma/schema.prisma`: identificadores em UUID
- `TRANSCRICAO.md`: [09:27] a [09:30], [09:36], [09:41] e [09:51]
