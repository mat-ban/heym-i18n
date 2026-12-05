# Dashboard

A aba **Dashboard** é um espaço no estilo Grafana onde você constrói grades de widgets de gráficos. Cada widget é renderizado a partir da saída de seu próprio Workflow Heym oculto, então qualquer dado que você possa produzir em um Workflow — consultas a banco de dados, chamadas de API, buscas RAG, saída de LLM — pode se tornar um gráfico. Você pode manter vários dashboards e compartilhar cada um com pessoas ou equipes.

<video src="/features/showcase/dashboard.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/dashboard.webm">▶ Watch Dashboard demo</a></p>

## Dashboards

Todos começam com um dashboard, criado na primeira vez que abrem a aba. Use o seletor de dashboards no topo da aba para alternar entre dashboards, e o **+** ao lado dele para criar um novo. O seletor lista primeiro os seus próprios dashboards, depois os compartilhados com você, rotulados com o nome da pessoa que os compartilhou.

A aba reabre o dashboard que você usou por último, e a barra de endereços carrega o dashboard aberto (`?tab=dashboard&dashboard=<id>`), então um link abre exatamente aquele dashboard para qualquer pessoa que tenha acesso a ele.

O botão de configurações (apenas para proprietários) renomeia o dashboard, define quais registros ele aceita como [página de detalhes](#detail-pages), gerencia o compartilhamento e o exclui. Excluir um dashboard remove seus widgets e seus Workflows. Você sempre mantém pelo menos um dashboard próprio, então o último não pode ser excluído.

## Widgets

Um widget é um único gráfico na grade. Tipos de gráfico suportados:

- **Bar** (vertical ou horizontal)
- **Line**
- **Area** (tendência preenchida, suporta múltiplas séries)
- **Pie**
- **Table** (com rolagem; clique no cabeçalho de uma coluna para ordenar de forma crescente e clique novamente para ordenar de forma decrescente. Uma coluna pode ser exibida como [chips de status](../nodes/chart-output-node.md#status-chips), uma coluna pode conter [botões de link](../nodes/chart-output-node.md#link-buttons) que abrem uma URL em uma nova aba, e as linhas podem abrir uma [página de detalhes](#paginas-de-detalhes))
- **Numeric** (um único valor de KPI com uma unidade opcional)
- **Gauge** (um único valor em relação a um intervalo mín–máx, por exemplo, uma porcentagem)
- **Scatter** (pontos X/Y para gráficos de correlação)
- **Proportion** (uma barra dividida em fatias com uma legenda de porcentagem, por exemplo, uma divisão por idioma)
- **Gantt** (datas de tarefas, conclusão e dependências)
- **Entity relationships (DB)** (tabelas, campos, chaves PK/FK e conexões)
- **Bar gauge** (um medidor horizontal por linha com um gradiente de vermelho→verde e um valor, por exemplo, espaço livre em disco)
- **Text** (uma mensagem markdown, por exemplo, uma nota de status como "Última execução às 19:47"; suporta [checkboxes interativos](../nodes/chart-output-node.md#interactive-task-lists) quando o markdown é estático, e [listas numeradas explícitas](../nodes/chart-output-node.md#numbered-lists) para numeração personalizada ou decrescente)
- **HTML** (seu próprio HTML, CSS e JavaScript em um frame isolado (sandbox). Use a [saída Action](../nodes/chart-output-node.md#action-output) para enviar um clique de botão e dados JSON ao Workflow e atualizar o cartão com o resultado.)
- **HITL** (suas revisões humanas pendentes. O cabeçalho mostra `1/n pending`. O nome do Workflow abre aquela execução no canvas. **Approve**, **Request changes** e **Reject** a resolvem. O ícone de histórico ao lado do título do widget abre aquela execução no diálogo de histórico nesta página. O widget não usa linhas upstream, e cada pessoa vê sua própria fila. Ele pode, em vez disso, mostrar as revisões de um único Workflow, para todos que puderem abrir esse Workflow; veja [Widgets HITL](#widgets-hitl))

Além dos gráficos, um widget **Run a workflow** executa um dos seus Workflows a partir do dashboard: em um arquivo solto, com seus campos de entrada ou com um botão Run; veja [Widgets de execução](#run-widgets).

Cada widget carrega seus dados de forma assíncrona quando você abre a aba, então a página permanece responsiva enquanto os gráficos são preenchidos.

## Adicionando um widget

1. Clique em **Add widget**, dê um título a ele e escolha um tipo de gráfico. Abaixo do seletor, o diálogo desenha um exemplo daquele tipo de gráfico com dados de amostra e nomeia as linhas que ele espera, para que você possa comparar tipos antes de construir qualquer coisa.
2. O widget abre no editor de Workflow com um grafo inicial: um Nó [Set](../nodes/set-node.md) que produz as linhas, conectado a um Nó [Chart Output](../nodes/chart-output-node.md). Substitua o Nó Set por qualquer fonte de dados. Um widget **HITL** é apenas o Nó Chart Output; ele lê suas revisões pendentes e não precisa de uma fonte de dados.
3. Construa o Workflow de modo que o Nó que alimenta o **Chart Output** produza um array de linhas, depois configure o mapeamento de campos do Nó Chart Output (campo de rótulo, campo de valor, etc.).
4. Salve, retorne à aba Dashboard, e o widget é renderizado.

Para um widget **Run a workflow**, escolha em vez disso o Workflow que ele executa; o seletor informa como o widget executará cada um. O widget é adicionado diretamente à grade; não há um novo Workflow para construir.

Dê um duplo clique em um widget (ou use seu botão de edição) para reabrir seu Workflow a qualquer momento. Use **Clone
widget** no cabeçalho do widget para duplicar tanto o widget quanto seu Workflow completo. A cópia é
colocada abaixo do original e rotulada com **(Copy)** para que você possa editá-la de forma independente.

## Widgets HITL

Um novo widget HITL mostra todas as revisões esperando na sua própria fila. Para mostrar apenas as de um Workflow, abra as **Configurações** do widget:

1. Em **Workflow**, escolha o Workflow. A lista contém os Workflows que você pode abrir, seus ou compartilhados com você ou sua equipe, que têm uma etapa aguardando uma pessoa: um Agent com revisão humana, ou uma etapa do Slack de aprovação, botões ou formulário. O ícone ao lado abre esse Workflow em uma nova aba.
2. Se o Workflow tiver uma única etapa desse tipo, ela é selecionada automaticamente. Se tiver várias, **Select agent** as lista pelo nome do nó, com **All agents** primeiro; as etapas do Slack são marcadas com **(Slack)**.
3. Salve. O `1/n pending` do cabeçalho conta apenas essas revisões. Escolha **Todos os workflows** para mostrar sua própria fila novamente.

A mesma opção existe no canvas, nas propriedades do nó Chart Output. **Ajustar com IA** pode fazer isso («mostrar apenas as aprovações de faturas»), assim como descrever um novo widget que mencione o Workflow. Cada alteração é uma edição do Workflow, portanto aparece no Edit History.

- **Quem vê as revisões.** Um widget filtrado em um Workflow mostra as revisões desse Workflow para todos que podem abrir o Workflow, e eles podem aprovar, solicitar alterações ou rejeitar a partir dele, assim como poderiam executar o Workflow. Um widget não filtrado mostra a cada pessoa sua própria fila.
- **Quem vê o widget.** Quem não pode abrir o Workflow escolhido não vê o widget de forma alguma, mesmo em um dashboard compartilhado com essa pessoa. Quando o proprietário do dashboard perde o acesso ao Workflow, ou ele é excluído, o proprietário vê «You no longer have access to the workflow this widget shows» e pode escolher outro nas **Configurações**.
- **Apenas escolhas acessíveis.** Um Workflow que você não pode abrir é recusado quando o widget é salvo, seja a partir das configurações, do canvas ou da IA.

## Páginas de detalhes

Um widget de tabela pode vincular suas linhas a outro dashboard, que então funciona como uma página de detalhes: um único dashboard que atende cada cliente, fatura ou ticket.

1. Abra as **Settings** do widget de tabela e escolha o dashboard em **Row link**.
2. Insira a **Record column**, a coluna cujo valor identifica a linha (por exemplo `id`), e opcionalmente uma **Label column** que a nomeia (por exemplo `name`).
3. Salve. Clicar em uma linha (ou focá-la e pressionar Enter) abre o dashboard vinculado com `?record=<value>&label=<name>`.

No dashboard de detalhes, cada Workflow de widget lê o valor como `$page.record` (veja [Chart Output](../nodes/chart-output-node.md#detail-pages-pagerecord)), e a página mostra `Dashboard / <label>` acima da grade com um botão para limpar o registro. Voltar retorna para a tabela de onde você veio.

- **Quem pode abrir.** As linhas só são clicáveis para visualizadores que podem abrir o dashboard vinculado. Outros veem a mesma tabela sem links.
- **Formato do registro.** O registro vem da URL, então o dashboard de detalhes decide o que aceita. Em suas configurações, **Detail page records** é um dos seguintes: IDs (letras, dígitos, `-`, `_` e `.`, até 128 caracteres; o padrão), números, UUIDs ou endereços de e-mail. Qualquer outro valor é recusado antes que um widget seja executado, e os widgets mostram "This page does not accept that record".
- **Ainda é a execução do proprietário.** Os widgets também são executados como o proprietário do dashboard em uma página de detalhes. Os criadores devem passar `$page.record` apenas onde um nó faça o escape dele, nunca diretamente no texto da consulta.
- **Cache.** Cada widget armazena em cache seu gráfico por registro, pelo mesmo tempo de vida (TTL) do widget, e mantém os 50 registros usados mais recentemente.
- **Listas de verificação.** Marcar uma caixa de seleção de um widget de texto em uma página de detalhes a salva apenas para esse registro; os outros registros e o dashboard sem registro mantêm a sua (consulte [Listas de tarefas interativas](../nodes/chart-output-node.md#interactive-task-lists)).

## Widgets de execução

Um widget **Run a workflow** executa um dos seus Workflows e mostra o resultado: status, tempo de execução e saídas. O que ele mostra depende do que o Workflow recebe:

- **Um arquivo.** Para um Workflow que começa com um [File Upload Trigger](../nodes/file-upload-trigger-node.md), solte um arquivo nele (ou clique para escolher um) e o widget fará o upload por meio do link de upload de uso único do trigger. O widget mostra os tipos e o tamanho de arquivo que o trigger aceita e recusa outros antes do upload. Quando o Workflow também começa com um nó Text Input, o widget mostra seus campos ao lado da área de soltar: escolha um arquivo, preencha os campos e **Run** envia ambos. Os valores trafegam com o link de upload gerado pelo widget, de modo que um link de upload compartilhado não pode defini-los.
- **Campos de entrada.** Para um Workflow que começa com um nó Text Input, o widget mostra seus campos com os padrões; **Run** executa o Workflow com seus valores. Valores para campos que o Workflow não possui são descartados.
- **Nada.** Um Workflow sem entradas recebe um botão **Run**.

O botão **Wrap** do resultado quebra linhas longas de saída dentro da caixa; desative-o para ler o layout JSON da saída.

- Qualquer pessoa que possa abrir o dashboard pode executar o widget, assim como qualquer pessoa pode atualizar um gráfico. O acesso ao Workflow é do proprietário do dashboard: adicionar o widget requer um Workflow que tanto você quanto o proprietário possam executar, e a execução em si usa as credenciais do proprietário do Workflow, como qualquer link de upload.
- O resultado permanece na sua tela até que você saia da página; outros visualizadores não veem seus arquivos, valores ou resultados. A execução aparece no histórico de execuções com o trigger `dashboard`.
- Um compartilhamento de dashboard nunca concede acesso ao Workflow em si. **Edit workflow** o abre para pessoas que já têm acesso, e **Fine-tune with AI** não é oferecido.
- Execuções com arquivo são processadas na instância principal, onde os arquivos enviados são armazenados, como toda execução de File Upload Trigger.

## Gerando um widget com IA

Clique em **AI**, descreva a métrica que você deseja (por exemplo, "taxa de sucesso de Workflow nos últimos 30 dias como um gráfico de barras") e escolha uma credencial de LLM e um modelo. O Heym gera um Workflow de widget completo terminando em um Nó Chart Output e o adiciona à grade. Consulte [Chart Output](../nodes/chart-output-node.md#example-ai-prompts) para exemplos de prompts por tipo de gráfico.

O widget recebe um título curto de uma ou duas palavras no idioma de sua solicitação, como «Casos abertos». Um título nunca carrega o id de uma tabela de dados; quando o modelo nomeia o widget com uma frase, o Heym mantém as primeiras palavras.

A API de widgets também pode criar um **cartão de contagem** sem IA: um widget `text` em uma tabela de dados (`data_table_id`) com `count_column` e `count_value` mostra quantas linhas têm esse valor; o título do widget informa o valor. O Heym Work inicia páginas criadas a partir de uma tabela de dados com um cartão de contagem por status.

Use o botão **Fine-tune with AI** de um widget para revisar um widget existente com uma nova instrução. Cada ajuste fino por IA cria um snapshot do Workflow anterior no **Edit History** do widget, para que você possa revisar ou reverter alterações a partir do editor de Workflow.

## A partir do Chat e MCP

O [Chat](./chat-tab.md), e os clientes MCP por meio da ferramenta [`heym_chat`](./mcp-tab.md), podem ler seus dashboards, adicionar widgets, renomear ou excluir widgets e organizar o layout de um dashboard. O Heym Work exibe cada dashboard como uma página, de modo que as mesmas respostas cobrem suas páginas.

- **Quais dashboards existem e o que contêm.** Pergunte "quais dashboards eu tenho?", "o que está no dashboard de Vendas?" ou "em qual dashboard está o workflow de receita?". O Chat lista seus próprios dashboards e os compartilhados com você, com suas permissões de acesso e um link para cada um, além de todos os widgets neles: título, tipo de gráfico e o workflow subjacente. Um [widget HITL](#hitl-widgets) filtrado em um workflow que você não pode abrir permanece oculto, exatamente como no próprio dashboard.
- **Um novo widget.** Peça "adicione um gráfico de casos abertos por status ao dashboard de Vendas". O Chat coloca primeiro um widget vazio no dashboard, escreve o workflow próprio do widget, faz execuções de teste e corrige erros até que uma execução seja bem-sucedida, da mesma forma que [cria workflows](./chat-tab.md#criando-workflows). Nenhum workflow separado é deixado para trás e cada salvamento aparece no Edit History do widget. O título e o tipo de gráfico do widget seguem o que o Chat salvar.
- **Um workflow existente.** Peça "coloque o workflow de receita no dashboard de Vendas". Um workflow que termina em um nó Chart Output torna-se um widget de gráfico com sua própria cópia do workflow, de modo que alterações posteriores no widget nunca alteram o original. Um workflow com um nó trigger ou input não pode se tornar um widget de gráfico. Qualquer outro workflow torna-se um [widget de execução](#run-widgets), que também requer um workflow que o proprietário do dashboard possa executar.
- **Renomear ou excluir um widget.** Peça "renomeie o widget Receita para Vendas" ou "exclua o widget Casos abertos". O workflow de um widget de gráfico assume também o novo nome; o workflow de um widget de execução mantém o seu. A exclusão de um widget de gráfico exclui seu workflow junto, assim como faz o botão de exclusão do widget; o workflow de um widget de execução é mantido. O Chat exclui apenas o widget solicitado e pergunta primeiro caso suas palavras correspondam a vários.
- **Organizar.** Peça "organize o dashboard de Vendas" ou "adicione estes três widgets e organize". O Chat organiza os widgets visíveis em sua ordem, assim como faz o botão **Organizar**: linhas aleatórias de dois ou três, de modo que pedir novamente gera outra disposição. Peça um número por linha ("três por linha") para obter linhas desse tamanho. Isso organiza o dashboard no Heym; o Heym Work mantém sua própria disposição em uma página, que o botão **Organizar** próprio da página altera.

Novos widgets vão abaixo dos widgets existentes do dashboard e, como qualquer widget, são executados no contexto do proprietário do dashboard. Adicionar, renomear, excluir e organizar exigem acesso de gravação ao dashboard. A criação de um novo widget requer um chat capaz de criar workflows: a aba Chat, o Chat para editores do Heym Work e o `heym_chat`.

## Editando o layout

Ative **Edit** para entrar no modo de edição, onde você pode arrastar widgets e redimensioná-los em uma grade de 12 colunas. As alterações de layout são salvas automaticamente. Os títulos dos widgets são editáveis inline a partir do cabeçalho do widget.

## Cache e atualização

Cada widget armazena em cache seus últimos dados computados no servidor por um tempo de vida (TTL) configurável. Enquanto o cache estiver válido, reabrir o dashboard serve o resultado armazenado em vez de executar o Workflow novamente. O cache é substituído no local toda vez que os dados são recalculados (um cache por widget, mais um por registro em uma [página de detalhes](#detail-pages)), e é automaticamente invalidado quando você edita o Workflow do widget.

Use o botão **Refresh** de um widget (ou **Refresh** na barra de ferramentas) para ignorar o cache e recalcular imediatamente.
## Compartilhamento

Os proprietários compartilham um dashboard a partir de suas configurações, com usuários individuais (por email) ou com qualquer [equipe](teams-tab.md) à qual pertençam. Cada compartilhamento é **Leitura** ou **Escrita**; quando alguém possui tanto um compartilhamento pessoal quanto um de equipe, o mais forte prevalece.

| Ação | Proprietário | Escrita | Leitura |
|--------|:-----:|:-----:|:----:|
| Visualizar widgets, atualizá-los, usar atualização automática | ✓ | ✓ | ✓ |
| Abrir páginas de detalhes, executar widgets de execução | ✓ | ✓ | ✓ |
| Adicionar, clonar, excluir, renomear e redimensionar widgets; gerar e ajustar com IA; marcar itens de checklist | ✓ | ✓ | |
| Abrir o workflow de um widget no editor | ✓ | ✓ | |
| Renomear ou excluir o dashboard, definir seu formato de registro, gerenciar o compartilhamento | ✓ | | |

**Os widgets sempre são executados como o proprietário do dashboard.** Independentemente de quem esteja visualizando, um widget usa as credenciais e variáveis globais do proprietário, e suas execuções aparecem no histórico de execuções e traces do proprietário. Dessa forma, os colegas de equipe veem os mesmos dados sem acesso às contas por trás deles, e cada visualizador compartilha o mesmo resultado em cache por widget. Os widgets que um colaborador com permissão de escrita adiciona ou clona também pertencem ao proprietário.

Por isso, **Escrita** carrega a mesma confiança que compartilhar um workflow para edição: um colaborador com acesso de escrita pode alterar o que é executado com suas credenciais. Conceda isso apenas a pessoas que você permitiria editar seus workflows. Uma execução de teste que um colaborador inicia a partir do editor de workflow usa as próprias credenciais dele, como em qualquer workflow compartilhado; apenas o dashboard em si é executado como o proprietário. **Leitura** não concede acesso aos workflows dos widgets, e visualizadores somente leitura recebem o gráfico em si, mas não os detalhes de execução por Nó por trás dele.

Remover um compartilhamento, ou reduzi-lo de escrita para leitura, tem efeito imediato.

## Relacionados

- [Nó Chart Output](../nodes/chart-output-node.md)
- [Aba Analytics](analytics-tab.md) — métricas de execução integradas (distintas dos dashboards criados pelo usuário)

## Cronogramas e diagramas de banco de dados

Escolha **Gantt** em Adicionar widget para exibir tarefas ao longo do tempo com links de conclusão e dependência, ou **Entity relationships (DB)** para mapear tabelas, campos e seus relacionamentos. Ambos os tipos usam o [nó Chart Output](../nodes/chart-output-node.md#gantt-schedules) e também estão disponíveis nas páginas do Heym Work. Quando o Work sugere widgets para um cronograma ou esquema de banco de dados, desenha prévias a partir das tarefas ou entidades propostas.

After a fine-tune, or a change Chat made, the widget shows **Revert previous** (an undo arrow). It puts the widget back as it was before that change. The button stays until you reload the page, revert, or the widget changes again. When the widget's workflow was saved after the change, Heym refuses the revert and says so, so a later edit is never overwritten; restore an older version from the workflow's Edit History instead.
