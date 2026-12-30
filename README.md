# Da Reunião ao Documento: Design Docs Gerados por IA

## Sobre o desafio

Uma empresa com um Order Management System em produção decidiu, em uma reunião técnica, construir um sistema de webhooks para avisar clientes B2B quando o status dos seus pedidos muda. A única memória dessa decisão era a transcrição da call. O trabalho foi transformar essa transcrição, junto com o código existente, em um pacote de documentação que permita ao time começar a implementar.

O maior cuidado não foi escrever, e sim filtrar: separar o que foi decidido do que foi descartado, adiado ou deixado em aberto, e garantir que toda informação tenha origem na transcrição ou no código. Nenhum arquivo da aplicação foi alterado. O enunciado original está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia).

## Ferramentas de IA utilizadas

- **Claude (Opus 5.6), no aplicativo desktop:** ferramenta principal. Leu a transcrição e o código, redigiu os documentos e escreveu os scripts de verificação. Teve acesso à pasta do repositório, o que permitiu consultar o código real em vez de trechos colados.
- **Template e prompt de PRD do curso:** serviram de base para o formato do PRD.

## Workflow adotado

O trabalho foi feito em uma conversa contínua, um documento por vez. A cada etapa, a IA redigia, eu revisava, pedia ajustes quando necessário e fazia o commit antes de seguir para o próximo.

1. **Leitura da transcrição**, com duas listas: o que foi decidido e o que ficou de fora, cada item com horário e autor da fala.
2. **Leitura do código**, em busca de diferenças entre o que foi dito na reunião e o que existe no projeto.
3. **ADRs**, um por vez. O primeiro foi revisado com mais atenção, porque serviria de modelo para os demais.
4. **RFC**, consolidando a proposta em cima dos ADRs.
5. **FDD**, detalhando a implementação no padrão da API existente.
6. **PRD**, com o template do curso.
7. **Tracker**, varrendo os documentos prontos.
8. **README** e revisão final contra os critérios de aceite.

As verificações mecânicas foram feitas por script: se cada horário citado corresponde a uma fala daquela pessoa, se os arquivos mencionados existem, se os exemplos JSON são válidos e se o schema proposto passa no `prisma validate`.

## Prompts customizados

Os dois primeiros prompts são uma versão formal de instruções que dei ao longo da conversa, reescritas para facilitar a leitura. O terceiro foi redigido com apoio da IA, aprovado por mim e usado como está.

**Validar conteúdo sem origem.** Usado quando a IA incluiu, no ADR-001, argumentos que ninguém tinha dito na reunião:

```text
O ADR-001 traz argumentos a favor das alternativas descartadas que não foram
ditos na reunião.

Antes de alterar o documento:
1. Verifique o que o enunciado diz sobre esse tipo de conteúdo.
2. Avalie o risco de mantê-lo, considerando uma correção rigorosa.
3. Recomende como seguir e justifique.
```

**Fixar o critério para o restante do trabalho:**

```text
Siga o enunciado à risca nos próximos documentos:
- Entregue tudo o que é pedido, sem deixar nenhum item de fora.
- Não acrescente nada desnecessário que possa gerar questionamento.
- Só solicite uma decisão minha quando ela for realmente necessária.
```

**Revisar o pacote contra o enunciado.** Usado na revisão final, com a instrução de listar os problemas antes de corrigir:

```text
Revise o pacote de documentação contra os critérios de aceite do enunciado.

Para cada critério, responda: atende, atende em parte ou não atende,
com o arquivo e a seção que comprovam.

Depois procure, em todos os documentos:
1. Requisito, decisão ou restrição sem origem na transcrição ou no código.
2. Item descartado ou adiado na reunião que apareça como requisito.
3. Contradição entre documentos, ou com a transcrição.
4. Arquivo citado que não existe no repositório.
5. Detalhe de implementação repetido no RFC e no FDD.

Não corrija nada ainda. Liste os problemas por gravidade, com o trecho exato.
```

## Iterações e ajustes

Foram cinco ajustes principais até o resultado final.

**1. Argumentos sem origem no ADR-001.** A primeira versão trazia, para cada alternativa descartada, um ponto "a favor" que ninguém mencionou na reunião. Questionei se isso respeitava o enunciado, e a seção passou a ter apenas o motivo do descarte, com a citação de quem falou. A partir daí, a regra foi não incluir o que não tem origem identificável. O mesmo erro reapareceu no rascunho do RFC e foi corrigido antes da entrega.

**2. Contagem das tentativas de retry.** A reunião fala em "5 tentativas", mas define cinco intervalos de espera. A primeira versão do ADR-003 falava em "6 envios", contando o envio inicial, o que poderia parecer uma contradição com a transcrição. O texto passou a usar "5 tentativas de reenvio" e a explicar a contagem com as falas do próprio Diego ([09:16] e [09:17]).

**3. Diferenças entre a reunião e o código.** Cruzar as duas fontes mostrou pontos que o time não percebeu na call:

- Marcos cita usuários que representam o cliente ([09:32]), mas o schema não relaciona `User` a `Customer`.
- Um evento em retentativa pode ser ultrapassado por outro do mesmo pedido, o que a ordenação por pedido discutida em [09:13] não cobre.
- `NotFoundError` tem o código fixo, portanto os códigos `WEBHOOK_*` exigem classes próprias.

Os dois primeiros foram registrados no RFC como questões em aberto, separados do que foi levantado na reunião. O terceiro foi tratado no FDD.

**4. Lacunas de implementação no FDD.** Para ser acionável, o FDD precisava de detalhes que a reunião não definiu, como qual secret usar para assinar durante a rotação. Em vez de misturá-los com as decisões do time, eles foram reunidos em uma seção própria (3.3), cada um com a fala ou o código que o motivou, para validação na revisão.

**5. Problemas encontrados na revisão final.** A revisão com o prompt acima mostrou que parte das definições de implementação estava espalhada pelo FDD, fora da seção 3.3, como o efeito de remover um webhook. Elas foram incluídas na seção e no Tracker. Mostrou também uma aparente contradição: o ADR-003 descarta marcar falhas permanentes na outbox, enquanto o FDD usa um status `FAILED` nela. O ADR passou a explicar que esse status indica apenas reenvio agendado.

Houve também ajustes menores: as metas padrão sugeridas pelo template de PRD, como 99,9% de disponibilidade, ficaram de fora por não terem sido discutidas, e o Tracker foi ampliado para incluir cenários de uso e critérios de aceite.

## Como navegar a entrega

Ordem sugerida de leitura:

| Ordem | Documento | O que responde |
|---|---|---|
| 1 | [docs/PRD.md](docs/PRD.md) | Por que a feature existe e o que ela precisa fazer |
| 2 | [docs/RFC.md](docs/RFC.md) | Como pretendemos resolver e o que está em aberto |
| 3 | [docs/adrs/](docs/adrs/) | Por que cada decisão foi tomada |
| 4 | [docs/FDD.md](docs/FDD.md) | Como construir, em detalhe |
| 5 | [docs/TRACKER.md](docs/TRACKER.md) | De onde veio cada informação |

ADRs:

- [ADR-001: Padrão Outbox no MySQL](docs/adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002: Worker em processo separado com polling de 2 segundos](docs/adrs/ADR-002-worker-separado-em-polling.md)
- [ADR-003: Retry com backoff exponencial e DLQ](docs/adrs/ADR-003-retry-com-backoff-e-dlq.md)
- [ADR-004: Autenticação HMAC-SHA256 com secret por endpoint](docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-005: Garantia at-least-once com X-Event-Id](docs/adrs/ADR-005-at-least-once-com-x-event-id.md)
- [ADR-006: Reuso dos padrões existentes do projeto](docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md)
- [ADR-007: Snapshot do payload na inserção](docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md)

A transcrição original está em [TRANSCRICAO.md](TRANSCRICAO.md).
