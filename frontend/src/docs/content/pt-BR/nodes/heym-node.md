# Heym

O nó **Heym** lê workflows, histórico de execução e [quadros kanban](../tabs/board-tab.md), e envia mensagens para o [Heym Chat](../tabs/chat-tab.md). Use-o para criar inventários de instâncias, resumos de execução ou relatórios sobre cards de um board, ou para entregar uma tarefa ao assistente Heym a partir de um workflow.

## Visão geral

| Propriedade | Valor |
|----------|-------|
| Entradas | 1 |
| Saídas | 1, ou 2 (OUT e QUESTION) com Send Chat Message enquanto o nó aguarda a resposta e salva o histórico de chat |
| Operações | `listWorkflows`, `getWorkflow`, `getExecutionHistory`, `getBoard`, `getBoardColumn`, `getBoardCardId`, `sendChatMessage` |
| Credencial | Nenhuma necessária |

## Parâmetros

| Parâmetro | Tipo | Descrição |
|-----------|------|-------------|
| `heymOperation` | Select | Qual leitura executar |
| `heymWorkflowId` | UUID | Workflow de destino. Obrigatório para `getWorkflow` e `getExecutionHistory`. Defina-o como `all` em `getExecutionHistory` para ler todos os workflows que você pode acessar. Aceita expressões. |
| `heymLimit` | String | Número máximo de linhas a retornar. **Deixe vazio ou insira `0` para retornar tudo** — esse é o padrão. Aceita expressões. |
| `heymStatus` | String | Filtro de status opcional para `getExecutionHistory`. Aceita expressões. |
| `heymSinceDays` | String | Período de busca retroativa opcional, em dias, para `getExecutionHistory`. Aceita expressões. |
| `heymBoardId` | UUID | **Board ID** para `getBoard`. Use o UUID do board a partir da URL da aba Board. |
| `heymBoardColumnId` | UUID | **Column ID** para `getBoardColumn`. Use um UUID de coluna de `getBoard`. |
| `heymBoardCardId` | UUID | **Card ID** para `getBoardCardId`. Use um UUID de card de `getBoardColumn` ou o último segmento da URL do card. |
| `heymChatMessage` | String | **Message** para `sendChatMessage`. Obrigatório, até 20.000 caracteres. Aceita expressões. |
| `heymChatNoHistory` | Boolean | **Don't save chat history**. Desligado por padrão. |
| `heymChatContinue` | Boolean | **Continue a conversation**. Desligado por padrão. Não pode estar ligado junto com **Don't save chat history**. |
| `heymChatConversationId` | UUID | **Conversation ID** a continuar. Exibido quando **Continue a conversation** está ligado. Aceita expressões. |
| `heymChatFireAndForget` | Boolean | **Don't wait for the reply**. Desligado por padrão. |

O seletor de workflow é um dropdown pesquisável que lista todos os workflows que você pode acessar. Em Get Execution History, o primeiro item é **All workflows**.

Use o seletor pesquisável para selecionar um board acessível pelo nome. Para uma coluna ou card, selecione primeiro o board e depois escolha a coluna pelo nome ou o card pelo título. A seleção preenche o campo de ID correspondente. Você também pode digitar um UUID ou uma expressão diretamente nesse campo. Quando o Heym está conectado como ferramenta Agent, use o ícone Agent ao lado do ID para permitir que o agent o forneça em tempo de execução.

## Escopo de acesso

Os resultados são limitados ao **usuário a quem a execução pertence**, o mesmo usuário para quem suas credenciais e variáveis globais são resolvidas:

- **Alguém executa o workflow.** Uma execução iniciada a partir do canvas, da API, de um token de execução, do Chat ou do MCP lê com o alcance da pessoa que a iniciou. Um colaborador que executa um workflow compartilhado vê os workflows que ele mesmo pode abrir, não os do proprietário.
- **Ninguém a executa.** Execuções de Cron, portal, evento da plataforma, webhook anônimo e outros triggers pertencem ao **proprietário do workflow**, então o nó lê com o alcance do proprietário.

Para esse usuário, o conjunto visível é:

- workflows que ele possui,
- workflows compartilhados diretamente com ele,
- workflows compartilhados com um time ao qual ele pertence,
- todos os workflows da instância quando ele é um [administrador da instância](../tabs/workflows-tab.md#instance-administration).

O mesmo workflow pode, portanto, retornar resultados diferentes dependendo de quem o executa. Um relatório agendado construído sobre este nó retorna a visão do proprietário em cada execução de Cron, enquanto um colega de time que o testa no editor vê a própria visão.

> **O acesso de escrita alcança execuções acionadas por trigger.** Qualquer pessoa com **Write** em um workflow pode colocar um Cron ou outro trigger na frente de um nó Heym. Essa execução pertence ao proprietário, então lê com o alcance do proprietário, e sua saída fica no histórico de execuções do workflow, que os colaboradores podem abrir. Dê **Read** a pessoas que não devem acessar o que você acessa; veja [Compartilhar Workflows](../reference/workflow-organization.md#sharing-workflows). Para manter os dados de execução de um workflow fora de todos os nós Heym, ative [Criptografar histórico de execuções](../reference/run-history-encryption.md): execuções criptografadas são contadas mas nunca listadas. Guarde segredos em credenciais em vez de colá-los em campos do nó, porque **Get Workflow** retorna a configuração do nó como foi salva.

Um workflow que você não pode acessar e um workflow que não existe produzem a mesma mensagem de erro, então o nó não pode ser usado para sondar IDs de workflows.

Operações de board usam permissões de board. O usuário da execução pode ler boards que possui ou que são compartilhados diretamente com ele ou por meio de um time. Colunas e cards herdam o acesso do board pai.

**Send Chat Message** segue a mesma regra: a mensagem vai para o Chat da pessoa que executou o workflow e, em uma execução de Cron, portal, evento ou outro trigger, para o Chat do proprietário do workflow. Um colaborador que executa um workflow compartilhado escreve no próprio Chat com o próprio modelo padrão, nunca no do proprietário. Como um colaborador com **Write** pode colocar um trigger na frente do nó, ele pode fazer o Chat do proprietário agir, incluindo construir workflows, da mesma forma que execuções acionadas por trigger usam as credenciais do proprietário. Compartilhe **Read** com quem não deve.

## Operações

### List Workflows

Retorna todos os workflows que o usuário da execução pode acessar, com os atualizados mais recentemente primeiro.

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

`total` é deliberadamente a contagem sem limite, de modo que `$inventory.total` ainda reporta o tamanho real quando você limita as linhas retornadas. Limpar o campo **Limit**, ou defini-lo como `0`, retorna todos os workflows — que é o padrão.

### Get Workflow

Retorna a identidade e a forma de um workflow.

| Expressão | Descrição |
|------------|-------------|
| `$nodeLabel.id`, `$nodeLabel.name`, `$nodeLabel.description` | Identidade do workflow |
| `$nodeLabel.active`, `$nodeLabel.folder_id`, `$nodeLabel.updated_at` | Metadados do workflow |
| `$nodeLabel.node_count` | Número de nós |
| `$nodeLabel.nodes` | Array de `{ id, type, label, position, data }` |
| `$nodeLabel.edges` | Array de `{ id, source, target, sourceHandle, targetHandle }` |

`data` é a **configuração completa do nó** — cada campo exatamente como foi salvo. É isso que torna a auditoria possível: você não consegue escanear um workflow em busca de uma API key que alguém colou em um campo se o nó se recusa a mostrar o campo.

Isso não concede nenhum acesso que o usuário da execução já não tivesse. O nó é limitado aos workflows que esse usuário já pode abrir no editor (o proprietário, em uma execução acionada por trigger), e os segredos de credenciais armazenados continuam ausentes: os dados do nó contêm apenas **ids** de credenciais, enquanto os segredos em si ficam armazenados de forma criptografada na tabela de credenciais.

### Escaneando em busca de segredos hardcoded

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

Forneça ao agent `$detail.nodes` e peça que ele sinalize qualquer valor em `data` que se pareça com uma key ou token ativo. Os campos que merecem atenção são os de texto livre — `curl` em nós HTTP, `userMessage` e `systemInstruction` em nós LLM e Agent, e corpos de ferramentas Python — porque um id de credencial é um UUID inofensivo, mas um `sk-…` colado não é.

### Obter Histórico de Execução

Retorna entradas do histórico de execução de um workflow, ou de todos os workflows que você pode acessar quando escolhe **All workflows**, dos mais recentes para os mais antigos.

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
| `$nodeLabel.executions[0].outputs` | A saída do workflow para aquela execução |
| `$nodeLabel.workflow_id`, `$nodeLabel.workflow_name` | O workflow ao qual o histórico pertence, ou `null` com **All workflows** |
| `$nodeLabel.executions[0].workflow_id`, `$nodeLabel.executions[0].workflow_name` | Com **All workflows**, o workflow ao qual cada execução pertence |
| `$nodeLabel.total` | Total de execuções correspondentes **antes** do limite |
| `$nodeLabel.by_status` | Contagens indexadas por status, por exemplo `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | Início da janela, ou `null` para o histórico completo |
| `$nodeLabel.encrypted_skipped` | Execuções deixadas de fora de `executions` porque seu workflow [criptografa o histórico de execuções](../reference/run-history-encryption.md) |

As entradas carregam tanto `inputs` quanto `outputs` — o que a execução recebeu e o que ela respondeu — mas nunca `node_results`: o trace por nó é a maior coluna da tabela e ofuscaria tudo o que vem depois. Busque uma única execução por meio da API quando precisar do trace completo.

`total` e `by_status` sempre descrevem o histórico correspondente **completo**, mesmo quando o **Limit** restringe as entradas retornadas — assim você pode obter as cinco execuções mais recentes e ainda reportar uma contagem precisa de falhas.

Deixe **Since (days)** vazio para abranger tudo, **Status filter** vazio para incluir todos os status, e **Limit** vazio ou `0` para retornar todas as entradas.

**All workflows** abrange o mesmo conjunto que [List Workflows](#list-workflows), e `total` e `by_status` passam a contar execuções em todo esse conjunto. Ele responde a perguntas da instância inteira em um único nó, como quantas execuções falharam no último dia, sem percorrer a lista de workflows primeiro.

### Leituras de Board

| Operação | Resultado |
|-----------|--------|
| **Get Board** (`getBoard`) | O `id`, `name`, `description`, `auto_advance` e `columns` do board, na ordem do board. Cada coluna tem `id`, `board_id`, `name`, `position` e `color`. |
| **Get Board Column** (`getBoardColumn`) | Os campos da coluna, `ai_instructions` e `cards`, na ordem da coluna. Cada card tem `id`, `board_id`, `column_id`, `title`, `position`, `run_status` e `path`. Uma coluna vazia retorna `cards: []`. |
| **Get Board Card by ID** (`getBoardCardId`) | Os campos do card mais `content`, `card_metadata`, `created_at` e `updated_at`. O objeto `fields` contém `assignee_user_id`, `priority`, `due_date` e `labels`. |

Por exemplo, defina **Board ID** como `$input.board_id` em um nó com o rótulo `board`. No próximo nó Heym, com o rótulo `column`, defina **Column ID** como `$board.columns[0].id`. Se a coluna tiver cards, passe `$column.cards[0].id` para **Get Board Card by ID**. Use o `path` retornado com seu endereço Heym para criar um link direto para o card.

Use `$board.columns[0].name` para o nome da coluna e `$column.cards[0].title` para o nome de exibição do card.

### Send Chat Message

Envia uma mensagem para o [Heym Chat](../tabs/chat-tab.md), o mesmo assistente da aba Chat, do MCP `heym_chat` e do A2A. Ele pode responder, usar suas ferramentas, executar workflows e construir: salvar, testar e concluir workflows, e criar skills. O turno usa o **Chat default model** do usuário a quem a execução pertence, então o nó não tem campo de modelo nem de credencial. Escolha esse modelo na aba Chat; sem um, o nó falha e informa isso.

| Interruptor | Desligado (padrão) | Ligado |
|--------|---------------|----|
| **Don't save chat history** | O turno é salvo como uma conversa na aba Chat, exibida com um ícone de workflow | O turno é executado em uma conversa temporária que nunca é listada e é excluída quando o turno termina |
| **Continue a conversation** | Uma nova conversa começa | A mensagem é escrita na conversa em **Conversation ID** |
| **Don't wait for the reply** | O nó aguarda a resposta | O nó retorna assim que a mensagem é aceita; o turno termina em segundo plano |

**Don't save chat history** e **Continue a conversation** não podem estar ambos ligados: uma conversa que é continuada é salva.

Com **Continue a conversation**, uma conversa que foi excluída, não existe ou pertence a outra pessoa faz o nó falhar com `Conversation not found or not accessible`. O nó nunca inicia uma nova conversa em vez disso. Uma conversa que ainda está em execução também faz o nó falhar. Com **Don't wait for the reply**, essas verificações ainda acontecem antes de o nó retornar.

**Saídas.** Enquanto o nó aguarda a resposta e salva o histórico de chat, ele tem duas saídas:

| O turno termina com | Saída | `status` |
|--------------------|--------|----------|
| Uma resposta | OUT | `completed` |
| Parar na aba Chat enquanto o nó aguarda | OUT | `canceled` |
| Uma pergunta de esclarecimento | QUESTION | `input_required` |
| Um formulário de credencial para preencher | QUESTION | `auth_required` |

A saída QUESTION não pausa a execução. Conecte-a a um nó que pergunta a uma pessoa, por exemplo Slack ou e-mail, e responda em uma execução posterior com **Continue a conversation** e o mesmo `conversation_id`.

Com **Don't wait for the reply**, a resposta nunca chega ao nó, e com **Don't save chat history** a conversa é excluída, então uma pergunta não poderia ser respondida depois. Nos dois casos o nó tem apenas OUT: ele dispara com `status: "started"` sem aguardar, e com todos os `status`, incluindo `input_required`, sem histórico. Ativar qualquer um dos interruptores remove as arestas que saíam de QUESTION.

| Expressão | Descrição |
|------------|-------------|
| `$nodeLabel.conversation_id` | A conversa para a qual a mensagem foi enviada, ou `null` sem histórico |
| `$nodeLabel.status` | `completed`, `canceled`, `input_required`, `auth_required` ou `started` |
| `$nodeLabel.reply` | A resposta do assistente |
| `$nodeLabel.questions` | Em QUESTION, as perguntas de esclarecimento feitas, cada uma com `id`, `text` (a própria pergunta) e `type`, mais `options` quando oferece escolhas; `[]` caso contrário |
| `$nodeLabel.tool_names` | As ferramentas que o turno usou |
| `$nodeLabel.verified` | `true` quando o turno salvou um workflow cuja última execução de teste passou |
| `$nodeLabel.workflow_links` | `{ name, url }` para cada workflow que o turno salvou |
| `$nodeLabel.eval_suite_links` | `{ name, url }` para cada suíte de avaliação que o turno salvou |
| `$nodeLabel.credential_form_urls` | Formulários de credencial a abrir no Heym, em `auth_required` |

Sem aguardar, a saída contém apenas `conversation_id` e `status: "started"`.

**Parada e timeouts.** Parar a execução, ou atingir o timeout do workflow, enquanto o nó aguarda também interrompe o turno de chat. Um turno iniciado com **Don't wait for the reply** continua executando depois que o workflow termina. Com o histórico de chat salvo, pare-o na aba Chat, onde a conversa aparece. Com **Don't save chat history** também ativo, a conversa nunca é listada, então o turno executa até o fim.

**Loops.** Um turno de chat pode executar um workflow que envia uma mensagem de chat novamente. Cada salto desses, e cada chamada de sub-workflow, conta para um limite de 5; a próxima mensagem falha com `Max Heym Chat call depth exceeded`.

**Clusters.** Um workflow com esta operação é executado na instância principal (main).

## Exemplo de Workflow

**Resumo diário de instâncias**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** `listWorkflows` rotulado como `inventory`
- **Loop** sobre `$inventory.workflows`
- **Heym** `getExecutionHistory` com `heymWorkflowId` definido como o `id` do item do loop, `heymSinceDays` de `1` e `heymLimit` de `5`
- **LLM** transforma as execuções coletadas e as contagens de status em um resumo legível

## Observações

- Nenhuma credencial é necessária; o nó lê o mesmo banco de dados no qual o Heym é executado. Send Chat Message usa o modelo padrão do Chat do usuário da execução.
- **Limit** é o mesmo campo para ambas as operações de listagem, e significa a mesma coisa em ambas: vazio ou `0` retorna tudo.
- O nó recebe uma entrada normal e pode ser anexado a um nó Agent como ferramenta, permitindo que um agente responda a perguntas sobre sua instância Heym — ou a audite.
- Os payloads de `getWorkflow` crescem com o workflow: prompts longos e corpos de ferramentas Python viajam dentro de `data`.
- Combine-o com o [Heym Trigger](./heym-trigger-node.md) para reagir a mudanças no workflow conforme elas acontecem, em vez de fazer polling em um agendamento.

## Relacionados

- [Heym Trigger](./heym-trigger-node.md) – Inicie um workflow a partir de eventos da plataforma
- [Execute](./execute-node.md) – Execute outro workflow em vez de descrevê-lo
- [Loop](./loop-node.md) – Itere sobre a lista de workflows retornada
