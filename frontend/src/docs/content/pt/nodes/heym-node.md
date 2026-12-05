# Heym

O nó **Heym** lê workflows, histórico de execuções e [quadros kanban](../tabs/board-tab.md), e envia mensagens para o [Heym Chat](../tabs/chat-tab.md). Utilize-o para criar inventários de instâncias, resumos de execuções ou relatórios sobre cartões de um board, ou para entregar uma tarefa ao assistente Heym a partir de um workflow.

## Visão geral

| Propriedade | Valor |
|----------|-------|
| Entradas | 1 |
| Saídas | 1, ou 2 (OUT e QUESTION) com Send Chat Message enquanto o nó aguarda a resposta e guarda o histórico de chat |
| Operações | `listWorkflows`, `getWorkflow`, `getExecutionHistory`, `getBoard`, `getBoardColumn`, `getBoardCardId`, `sendChatMessage` |
| Credencial | Nenhuma necessária |

## Parâmetros

| Parâmetro | Tipo | Descrição |
|-----------|------|-------------|
| `heymOperation` | Select | Qual leitura executar |
| `heymWorkflowId` | UUID | Workflow de destino. Obrigatório para `getWorkflow` e `getExecutionHistory`. Defina-o como `all` em `getExecutionHistory` para ler todos os workflows que pode alcançar. Aceita expressões. |
| `heymLimit` | String | Número máximo de linhas a retornar. **Deixe vazio ou insira `0` para retornar tudo** — esse é o padrão. Aceita expressões. |
| `heymStatus` | String | Filtro de status opcional para `getExecutionHistory`. Aceita expressões. |
| `heymSinceDays` | String | Período de retrospectiva opcional em dias para `getExecutionHistory`. Aceita expressões. |
| `heymBoardId` | UUID | **Board ID** para `getBoard`. Utilize o UUID do board a partir do URL do separador Board. |
| `heymBoardColumnId` | UUID | **Column ID** para `getBoardColumn`. Utilize um UUID de coluna a partir de `getBoard`. |
| `heymBoardCardId` | UUID | **Card ID** para `getBoardCardId`. Utilize um UUID de cartão a partir de `getBoardColumn` ou o último segmento do URL do cartão. |
| `heymChatMessage` | String | **Message** para `sendChatMessage`. Obrigatório, até 20.000 caracteres. Aceita expressões. |
| `heymChatNoHistory` | Boolean | **Don't save chat history**. Desligado por predefinição. |
| `heymChatContinue` | Boolean | **Continue a conversation**. Desligado por predefinição. Não pode estar ligado em conjunto com **Don't save chat history**. |
| `heymChatConversationId` | UUID | **Conversation ID** a continuar. Apresentado quando **Continue a conversation** está ligado. Aceita expressões. |
| `heymChatFireAndForget` | Boolean | **Don't wait for the reply**. Desligado por predefinição. |

O seletor de workflow é um menu suspenso pesquisável que lista todos os workflows que pode alcançar. Em Get Execution History, o primeiro item é **All workflows**.

Utilize o seletor pesquisável para selecionar um board acessível pelo nome. Para uma coluna ou cartão, selecione primeiro o respetivo board e, em seguida, escolha a coluna pelo nome ou o cartão pelo título. A seleção preenche o campo de ID correspondente. Também pode escrever um UUID ou uma expressão diretamente nesse campo. Quando o Heym está ligado como ferramenta Agent, utilize o ícone Agent junto ao ID para permitir que o agent o forneça em tempo de execução.

## Escopo de acesso

Os resultados são limitados ao **utilizador a quem a execução pertence**, o mesmo utilizador para quem são resolvidas as credenciais e variáveis globais da execução:

- **Alguém executa o workflow.** Uma execução iniciada a partir do canvas, da API, de um token de execução, do Chat ou do MCP lê com o alcance da pessoa que a iniciou. Um colaborador que executa um workflow partilhado vê os workflows que ele próprio pode abrir, e não os do proprietário.
- **Ninguém a executa.** Execuções Cron, de portal, de evento da plataforma, de webhook anónimo e de outros triggers pertencem ao **proprietário do workflow**, pelo que o nó lê com o alcance do proprietário.

Para esse utilizador, o conjunto visível é:

- workflows que possui,
- workflows partilhados diretamente com ele,
- workflows partilhados com uma equipa à qual pertence,
- todos os workflows na instância quando é um [administrador da instância](../tabs/workflows-tab.md#instance-administration).

O mesmo workflow pode, portanto, devolver resultados diferentes consoante quem o executa. Um relatório agendado baseado neste nó devolve a visão do proprietário em cada execução Cron, enquanto um colega de equipa que o testa a partir do editor vê a sua própria.

> **O acesso de escrita alcança execuções com trigger.** Qualquer pessoa com **Write** num workflow pode colocar um Cron ou outro trigger antes de um nó Heym. Essa execução pertence ao proprietário, pelo que lê com o alcance do proprietário, e a sua saída fica no histórico de execuções do workflow, que os colaboradores podem abrir. Dê **Read** a quem não deve ter acesso ao que alcança; consulte [Partilhar Workflows](../reference/workflow-organization.md#sharing-workflows). Para manter os dados de execução de um workflow fora de todos os nós Heym, ative [Encriptar histórico de execuções](../reference/run-history-encryption.md): as execuções encriptadas são contadas mas nunca listadas. Guarde os segredos em credenciais em vez de os colar em campos do nó, porque **Get Workflow** devolve a configuração do nó tal como foi guardada.

Um workflow que não consegue alcançar e um workflow que não existe produzem a mesma mensagem de erro, pelo que o nó não pode ser utilizado para sondar ids de workflows.

As operações de board utilizam permissões de board. O utilizador da execução pode ler boards que possui ou que são partilhados diretamente com ele ou através de uma equipa. As colunas e os cartões herdam o acesso do respetivo board.

**Send Chat Message** segue a mesma regra: a mensagem vai para o Chat da pessoa que executou o workflow e, numa execução Cron, de portal, de evento ou de outro trigger, para o Chat do proprietário do workflow. Um colaborador que executa um workflow partilhado escreve no seu próprio Chat com o seu próprio modelo predefinido, nunca no do proprietário. Como um colaborador com **Write** pode colocar um trigger antes do nó, pode fazer o Chat do proprietário agir, incluindo criar workflows, da mesma forma que as execuções com trigger usam as credenciais do proprietário. Partilhe **Read** com quem não deve.

## Operações

### Listar Workflows

Retorna todos os workflows que o utilizador da execução pode alcançar, com os atualizados mais recentemente primeiro.

| Expressão | Descrição |
|------------|-------------|
| `$nodeLabel.workflows` | Array de resumos de workflows |
| `$nodeLabel.workflows[0].id` | UUID do workflow |
| `$nodeLabel.workflows[0].name` | Nome do workflow |
| `$nodeLabel.workflows[0].description` | Descrição, ou `null` |
| `$nodeLabel.workflows[0].active` | Se o workflow está ativo |
| `$nodeLabel.workflows[0].folder_id` | UUID da pasta, ou `null` |
| `$nodeLabel.workflows[0].updated_at` | Timestamp ISO do último salvamento |
| `$nodeLabel.workflows[0].node_count` | Quantos nós o workflow contém |
| `$nodeLabel.total` | Contagem total acessível **antes** da aplicação do limite |

`total` é deliberadamente a contagem sem limite, de modo que `$inventory.total` ainda reporta o tamanho real quando restringe as linhas retornadas. Limpar o campo **Limit**, ou defini-lo como `0`, retorna todos os workflows — que é o padrão.

### Obter Workflow

Retorna a identidade e a forma de um workflow.

| Expressão | Descrição |
|------------|-------------|
| `$nodeLabel.id`, `$nodeLabel.name`, `$nodeLabel.description` | Identidade do workflow |
| `$nodeLabel.active`, `$nodeLabel.folder_id`, `$nodeLabel.updated_at` | Metadados do workflow |
| `$nodeLabel.node_count` | Número de nós |
| `$nodeLabel.nodes` | Array de `{ id, type, label, position, data }` |
| `$nodeLabel.edges` | Array de `{ id, source, target, sourceHandle, targetHandle }` |

`data` é a **configuração completa do nó** — cada campo exatamente como foi guardado. É isso que torna a auditoria possível: não é possível escanear um workflow em busca de uma chave de API que alguém colou em um campo se o nó se recusa a mostrar o campo.

Isso não concede nenhum alcance que o utilizador da execução já não tivesse. O nó está limitado aos workflows que esse utilizador pode abrir no editor de qualquer forma (o proprietário, numa execução com trigger), e os segredos de credenciais armazenados continuam aqui ausentes: os dados do nó contêm apenas **ids** de credenciais, enquanto os segredos em si residem encriptados na tabela de credenciais.

### Escaneando em busca de segredos embutidos no código

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

Forneça ao agent `$detail.nodes` e peça que ele sinalize qualquer valor de `data` que se pareça com uma chave ou token ativo. Os campos que merecem atenção são os de texto livre — `curl` em nós HTTP, `userMessage` e `systemInstruction` em nós LLM e Agent, e corpos de ferramentas Python — porque um id de credencial é um UUID inofensivo, mas um `sk-…` colado não é.

### Obter Histórico de Execuções

Retorna entradas do histórico de execuções de um workflow, ou de todos os workflows que pode alcançar quando escolhe **All workflows**, das mais recentes para as mais antigas.

| Expressão | Descrição |
|------------|-------------|
| `$nodeLabel.executions` | Array de entradas do histórico |
| `$nodeLabel.executions[0].id` | UUID da execução |
| `$nodeLabel.executions[0].status` | `success`, `error`, entre outros |
| `$nodeLabel.executions[0].started_at` | Timestamp ISO |
| `$nodeLabel.executions[0].execution_time_ms` | Duração em tempo real |
| `$nodeLabel.executions[0].trigger_source` | O que iniciou a execução, por exemplo `cron` ou `heym_event` |
| `$nodeLabel.executions[0].recovered` | Indica se a execução foi recuperada após uma falha |
| `$nodeLabel.executions[0].inputs` | O que a execução recebeu — o payload do trigger ou a entrada do chamador |
| `$nodeLabel.executions[0].outputs` | A saída do workflow para essa execução |
| `$nodeLabel.workflow_id`, `$nodeLabel.workflow_name` | O workflow a que o histórico pertence, ou `null` com **All workflows** |
| `$nodeLabel.executions[0].workflow_id`, `$nodeLabel.executions[0].workflow_name` | Com **All workflows**, o workflow a que cada execução pertence |
| `$nodeLabel.total` | Total de execuções correspondentes **antes** do limite |
| `$nodeLabel.by_status` | Contagens indexadas por status, por exemplo `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | Início da janela, ou `null` para o histórico completo |
| `$nodeLabel.encrypted_skipped` | Execuções deixadas de fora de `executions` porque o respetivo workflow [encripta o histórico de execuções](../reference/run-history-encryption.md) |

As entradas carregam tanto `inputs` quanto `outputs` — o que a execução recebeu e o que ela respondeu — mas nunca `node_results`: o trace por nó é a maior coluna da tabela e ofuscaria todo o restante. Consulte uma única execução através da API quando precisar do trace completo.

`total` e `by_status` sempre descrevem o histórico correspondente **completo**, mesmo quando **Limit** restringe as entradas retornadas — assim é possível obter as cinco execuções mais recentes e ainda reportar uma contagem precisa de falhas.

Deixe **Since (days)** vazio para abranger tudo, **Status filter** vazio para incluir todos os status, e **Limit** vazio ou `0` para retornar todas as entradas.

**All workflows** abrange o mesmo conjunto que [List Workflows](#list-workflows), e `total` e `by_status` contam então execuções em todo esse conjunto. Responde a perguntas à escala da instância num único nó, como quantas execuções falharam no último dia, sem primeiro percorrer a lista de workflows.

### Leituras de Board

| Operação | Resultado |
|-----------|--------|
| **Get Board** (`getBoard`) | O `id`, `name`, `description`, `auto_advance` e `columns` do board, pela ordem do board. Cada coluna tem `id`, `board_id`, `name`, `position` e `color`. |
| **Get Board Column** (`getBoardColumn`) | Os campos da coluna, `ai_instructions` e `cards`, pela ordem da coluna. Cada cartão tem `id`, `board_id`, `column_id`, `title`, `position`, `run_status` e `path`. Uma coluna vazia devolve `cards: []`. |
| **Get Board Card by ID** (`getBoardCardId`) | Os campos do cartão mais `content`, `card_metadata`, `created_at` e `updated_at`. O objeto `fields` contém `assignee_user_id`, `priority`, `due_date` e `labels`. |

Por exemplo, defina **Board ID** como `$input.board_id` num nó com o rótulo `board`. No nó Heym seguinte, com o rótulo `column`, defina **Column ID** como `$board.columns[0].id`. Se a coluna tiver cartões, passe `$column.cards[0].id` a **Get Board Card by ID**. Utilize o `path` devolvido com o seu endereço Heym para ligar diretamente ao cartão.

Utilize `$board.columns[0].name` para o nome da coluna e `$column.cards[0].title` para o nome de apresentação do cartão.

### Send Chat Message

Envia uma mensagem para o [Heym Chat](../tabs/chat-tab.md), o mesmo assistente do separador Chat, do MCP `heym_chat` e do A2A. Pode responder, utilizar as suas ferramentas, executar workflows e criar: guardar, testar e concluir workflows, e criar skills. O turno utiliza o **Chat default model** do utilizador a quem a execução pertence, pelo que o nó não tem campo de modelo nem de credencial. Escolha esse modelo no separador Chat; sem um, o nó falha e indica-o.

| Interruptor | Desligado (predefinição) | Ligado |
|--------|---------------|----|
| **Don't save chat history** | O turno é guardado como uma conversa no separador Chat, apresentada com um ícone de workflow | O turno é executado numa conversa temporária que nunca é listada e é eliminada quando o turno termina |
| **Continue a conversation** | Começa uma nova conversa | A mensagem é escrita na conversa em **Conversation ID** |
| **Don't wait for the reply** | O nó aguarda a resposta | O nó retorna assim que a mensagem é aceite; o turno termina em segundo plano |

**Don't save chat history** e **Continue a conversation** não podem estar ambos ligados: uma conversa que é continuada é guardada.

Com **Continue a conversation**, uma conversa que foi eliminada, não existe ou pertence a outra pessoa faz o nó falhar com `Conversation not found or not accessible`. O nó nunca inicia uma nova conversa em alternativa. Uma conversa que ainda está a decorrer também faz o nó falhar. Com **Don't wait for the reply**, estas verificações continuam a acontecer antes de o nó retornar.

**Saídas.** Enquanto o nó aguarda a resposta e guarda o histórico de chat, tem duas saídas:

| O turno termina com | Saída | `status` |
|--------------------|--------|----------|
| Uma resposta | OUT | `completed` |
| Paragem no separador Chat enquanto o nó aguarda | OUT | `canceled` |
| Uma pergunta de clarificação | QUESTION | `input_required` |
| Um formulário de credencial para preencher | QUESTION | `auth_required` |

A saída QUESTION não coloca a execução em pausa. Ligue-a a um nó que pergunte a uma pessoa, por exemplo Slack ou e-mail, e responda numa execução posterior com **Continue a conversation** e o mesmo `conversation_id`.

Com **Don't wait for the reply**, a resposta nunca chega ao nó, e com **Don't save chat history** a conversa é eliminada, pelo que não seria possível responder mais tarde a uma pergunta. Em ambos os casos o nó tem apenas OUT: dispara com `status: "started"` sem aguardar, e com todos os `status`, incluindo `input_required`, sem histórico. Ativar qualquer um dos interruptores remove as arestas que saíam de QUESTION.

| Expressão | Descrição |
|------------|-------------|
| `$nodeLabel.conversation_id` | A conversa para a qual a mensagem foi enviada, ou `null` sem histórico |
| `$nodeLabel.status` | `completed`, `canceled`, `input_required`, `auth_required` ou `started` |
| `$nodeLabel.reply` | A resposta do assistente |
| `$nodeLabel.questions` | Em QUESTION, as perguntas de clarificação feitas, cada uma com `id`, `text` (a própria pergunta) e `type`, mais `options` quando oferece escolhas; `[]` caso contrário |
| `$nodeLabel.tool_names` | As ferramentas que o turno utilizou |
| `$nodeLabel.verified` | `true` quando o turno guardou um workflow cuja última execução de teste passou |
| `$nodeLabel.workflow_links` | `{ name, url }` para cada workflow que o turno guardou |
| `$nodeLabel.eval_suite_links` | `{ name, url }` para cada suite de avaliação que o turno guardou |
| `$nodeLabel.credential_form_urls` | Formulários de credencial a abrir no Heym, em `auth_required` |

Sem aguardar, a saída contém apenas `conversation_id` e `status: "started"`.

**Paragem e timeouts.** Parar a execução, ou atingir o timeout do workflow, enquanto o nó aguarda também interrompe o turno de chat. Um turno iniciado com **Don't wait for the reply** continua a decorrer depois de o workflow terminar. Com o histórico de chat guardado, pare-o a partir do separador Chat, onde a sua conversa aparece. Com **Don't save chat history** também ligado, a conversa nunca é listada, pelo que o turno decorre até ao fim.

**Ciclos.** Um turno de chat pode executar um workflow que volta a enviar uma mensagem de chat. Cada salto desses, e cada chamada de sub-workflow, conta para um limite de 5; a mensagem seguinte falha com `Max Heym Chat call depth exceeded`.

**Clusters.** Um workflow com esta operação é executado na instância principal (main).

## Workflow de Exemplo

**Resumo diário de instâncias**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** `listWorkflows` rotulado como `inventory`
- **Loop** sobre `$inventory.workflows`
- **Heym** `getExecutionHistory` com `heymWorkflowId` definido como o `id` do item do loop, `heymSinceDays` de `1` e `heymLimit` de `5`
- **LLM** transforma as execuções coletadas e as contagens de status em um resumo legível

## Observações

- Nenhuma credencial é necessária; o nó lê o mesmo banco de dados no qual o Heym é executado. Send Chat Message utiliza o modelo predefinido do Chat do utilizador da execução.
- **Limit** é o mesmo campo para ambas as operações de listagem, e significa a mesma coisa em ambas: vazio ou `0` retorna tudo.
- O nó recebe uma entrada normal e pode ser anexado a um nó Agent como ferramenta, permitindo que um agente responda a perguntas sobre a sua instância Heym — ou a audite.
- Os payloads de `getWorkflow` crescem com o workflow: prompts longos e corpos de ferramentas Python viajam dentro de `data`.
- Combine-o com o [Heym Trigger](./heym-trigger-node.md) para reagir a alterações de workflow conforme elas ocorrem, em vez de consultar periodicamente em um agendamento.

## Relacionados

- [Heym Trigger](./heym-trigger-node.md) – Inicia um workflow a partir de eventos da plataforma
- [Execute](./execute-node.md) – Executa outro workflow em vez de descrevê-lo
- [Loop](./loop-node.md) – Itera sobre a lista de workflows retornada
