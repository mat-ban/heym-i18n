# Saída de Gráfico

O nó **Saída de Gráfico** é o nó terminal de um workflow de [widget de dashboard](../tabs/dashboard-tab.md). Ele recebe as linhas produzidas pelos nós anteriores e as transforma em um payload de gráfico padronizado que o dashboard renderiza.

## Visão geral

| Propriedade | Valor |
|----------|-------|
| Entradas | 1 |
| Saídas | 0 (terminal) |
| Saída | Payload de gráfico padronizado |

Posicione este nó **por último** em um workflow de widget de dashboard. Para relações de entidades, o nó anterior produz um objeto grafo (consulte [Entity relationships](#entity-relationships-db)). Outros gráficos orientados a dados usam um array de objetos de linha, por exemplo:

```json
[
  { "month": "Jan", "revenue": 120 },
  { "month": "Feb", "revenue": 150 }
]
```

Quando tiver apenas dados de exemplo/amostra (sem fonte real), produza essas linhas com um nó **Set** usando `$array(dict(...), dict(...))` — por exemplo `$array(dict(month="Jan", revenue=120), dict(month="Feb", revenue=150))`. **Não** utilize `${...}` nem literais de objeto `{...}` isolados; o Heym constrói objetos apenas com `dict(key=value)`.

## Parâmetros

| Parâmetro | Tipo | Descrição |
|-----------|------|-------------|
| `label` | string | Identificador do nó (camelCase) |
| `chartType` | string | `pie`, `bar`, `line`, `area`, `table`, `numeric`, `gauge`, `scatter`, `proportion`, `barGauge`, `gantt`, `erDiagram`, `text`, `html` ou `hitl` |
| `orientation` | string | `vertical` ou `horizontal` (apenas para gráficos de barras) |
| `dataPath` | string | Caminho com pontos até o array de linhas (ou objeto grafo para `erDiagram`) dentro da saída anterior (ex.: `data` ou `result.items`). Deixe vazio para detecção automática. |
| `labelField` | string | Chave da linha usada como rótulo de categoria (pie/bar/line) |
| `valueField` | string | Chave da linha usada como valor numérico (pie/bar/line/numeric/gauge) |
| `series` | array | Definição opcional de múltiplas séries `[{ "name": "Sent", "field": "sent" }]` para bar/line (substitui `valueField`) |
| `columns` | array | Lista opcional de colunas para `table` (o padrão são as chaves da primeira linha) |
| `statusColumn` | string | Coluna opcional de `table` apresentada como [etiquetas de estado](#status-chips) coloridas. Tem de ser uma das colunas apresentadas. |
| `statusTones` | object | Mapeamento opcional de um valor de estado para um tom (`success`, `attention`, `failure`, `waiting`, `neutral`) para valores não abrangidos pelas predefinições |
| `linkColumn` | string | Coluna `table` opcional cujas células contêm um URL, apresentada como [botão de ligação](#link-buttons) que o abre num novo separador. Tem de ser uma das colunas apresentadas. |
| `linkLabel` | string | Texto opcional do botão de ligação. Se ficar vazio, o botão mostra apenas um ícone de ligação. |
| `xField` / `yField` | string | Chaves das linhas para os eixos numéricos X e Y (scatter) |
| `min` / `max` | number | Intervalo numérico para `gauge` (padrão `0` / `100`) |
| `unit` | string | Unidade opcional exibida ao lado de um valor `numeric` ou `gauge` |
| `text` | string | Mensagem markdown estática para o tipo de gráfico `text` (sem expressões). Deixe vazio e defina `valueField` para renderizar uma mensagem dinâmica obtida dos dados anteriores. |
| `html` | string | Modelo HTML para o tipo de gráfico `html`. As expressões `$nodeLabel.field` são preenchidas como no [mapeador de saída HTML](./html-output-mapper-node.md). Deixe vazio e defina `valueField` para mostrar HTML produzido a montante. |
| `title` | string | Título opcional do gráfico |
| `hitlWorkflowId` | string | Apenas `hitl`. Mostra só as revisões deste workflow. Se ficar vazio, o widget mostra todas as revisões. |
| `hitlNodeId` | string | Apenas `hitl`. Restringe `hitlWorkflowId` a um passo: um Agent com revisão humana, ou um passo Slack de aprovação, botões ou formulário. |

### Expressões nas definições

`title`, `url`, `dataPath`, `labelField`, `valueField`, `xField`, `yField`, `min`, `max`, `unit`, `statusColumn`, `linkColumn` e `linkLabel` aceitam referências `$`, preenchidas quando o widget é executado, tal como `html`. Por exemplo `"title": "Orders for $page.record"` numa página de detalhes, ou um `max` de gauge de `$stats.target` de um nó Set a montante com o nome `stats`, que continua a ser lido como número. O texto que não é uma referência, como `$5` ou `$PATH`, permanece como está escrito.

`text` é a exceção: é uma mensagem markdown estática e não aceita expressões, porque as caixas de seleção de um widget de texto a editam. Para mostrar uma mensagem construída a montante, deixe `text` vazio e defina `valueField`.

## Tipos de gráfico

- **bar / line / area / pie** — gráficos categóricos controlados por `labelField` + `valueField` (ou `series` para bar/line/area com múltiplas séries). `area` é um gráfico de tendência preenchido.
- **table** — linhas brutas renderizadas como uma tabela rolável usando `columns`. Uma coluna pode ser apresentada como [etiquetas de estado](#status-chips) e as linhas podem abrir uma [página de detalhes](../tabs/dashboard-tab.md#detail-pages).
- **numeric** — um único valor de KPI da primeira linha, com uma `unit` opcional.
- **gauge** — um único valor exibido em um intervalo `min`–`max` (por exemplo, uma porcentagem). Usa `valueField`.
- **scatter** — pontos X/Y a partir de `xField` e `yField` para gráficos de correlação.
- **proportion** — uma única barra horizontal dividida em frações com uma legenda percentual (por exemplo, uma distribuição de idiomas). Usa `labelField` + `valueField`.
- **barGauge** — um medidor horizontal por linha com um gradiente de vermelho→verde e um valor (por exemplo, espaço livre em disco). Usa `labelField` + `valueField`, com `unit` e `max` opcionais (o padrão é o maior valor de linha).
- **gantt** — cronogramas de tarefas com datas, progresso e dependências; consulte [Cronogramas de Gantt](#gantt-schedules).
- **erDiagram** — entidades de base de dados, campos, chaves e relações; consulte [Entity relationships](#entity-relationships-db).
- **text** — uma mensagem em markdown (por exemplo, uma nota de status como "Última execução às 19:47"). Coloque o markdown em `text` para uma mensagem estática, ou deixe `text` vazio e defina `valueField` para renderizar uma string produzida anteriormente. Suporta títulos, negrito/itálico, [listas](../nodes/chart-output-node.md#interactive-task-lists), links e código embutido.
- **html**: o seu próprio HTML, CSS e JavaScript, renderizado numa moldura em sandbox; consulte [Widgets HTML](#html-widgets).
- **hitl** — um carrossel das suas revisões humanas pendentes. O cabeçalho exibe `1/n pending`; a seta esquerda fica desabilitada no primeiro cartão e a seta direita no último. O nome do workflow abre essa execução no canvas. **Approve**, **Request changes** e **Reject** a resolvem, e o ícone de histórico ao lado do título do widget abre essa execução no diálogo de histórico na mesma página. Este tipo de gráfico ignora as linhas anteriores, portanto o workflow do widget é apenas o nó Saída de Gráfico. Cada pessoa autenticada vê as revisões nos workflows que possui. Escolha um **Workflow** (e **Select agent** quando tiver vários passos de revisão) nas propriedades do nó ou nas definições do widget para mostrar em vez disso as revisões desse workflow, a todos os que o possam abrir; consulte [widgets HITL](../tabs/dashboard-tab.md#hitl-widgets).

### Cronogramas de Gantt

Escolha **Gantt** (`gantt`) para calendários de projetos e linhas temporais de tarefas. Defina `dataPath` para o array de tarefas, como `tasks`. As linhas usam nomes de campo fixos:

```json
{
  "tasks": [
    { "id": "design", "label": "Design", "start": "2026-10-01", "end": "2026-10-05", "progress": 100 },
    { "id": "build", "label": "Build", "start": "2026-10-05", "end": "2026-10-14", "progress": 40, "dependencies": ["design"] }
  ]
}
```

`start` e `end` aceitam datas ou carimbos de data/hora ISO. Valores sem fuso horário utilizam UTC; desvios de fuso horário são convertidos para UTC. `end` deve ser igual ou posterior a `start`. `progress` é opcional (0–100, predefinido 0); `dependencies` contém identificadores de tarefas existentes. Os identificadores têm de ser únicos. Passe o cursor sobre uma tarefa para ler datas completas, progresso e dependências. Gráficos extensos deslocam-se dentro do widget. É aceite um máximo de 500 tarefas.

Para dados de exemplo, um mapeamento Set com o nome `tasks` pode utilizar `$array(dict(id="design", label="Design", start="2026-10-01", end="2026-10-05", progress=60))`. Ligue-o ao Chart Output com `chartType: "gantt"` e `dataPath: "tasks"`. Mapeie as colunas de origem para estes nomes fixos através de um nó Set; `labelField` e `valueField` não são utilizados.

### Entity relationships (DB)

Escolha **Entity relationships (DB)** (`erDiagram`) para esquemas de base de dados e ligações de entidades. Defina `dataPath` para um **objeto** grafo, como `graph`, contendo ambos os arrays:

```json
{
  "graph": {
    "entities": [
      { "id": "customers", "label": "Customers", "fields": [{ "name": "id", "type": "uuid", "key": "PK" }] },
      { "id": "orders", "label": "Orders", "fields": [{ "name": "customer_id", "type": "uuid", "key": "FK" }] }
    ],
    "relations": [
      { "source": "customers", "target": "orders", "sourceField": "id", "targetField": "customer_id", "cardinality": "one-to-many", "label": "places" }
    ]
  }
}
```

Os campos têm um `name`, `type` opcional e `key` opcional (`PK`, `FK`, `PK/FK` ou vazio). As relações referenciam identificadores de entidades existentes; os campos opcionais `sourceField` e `targetField` ancoram a ligação a campos nomeados. `cardinality` aceita `one-to-one`, `one-to-many` (predefinido), `many-to-one` ou `many-to-many`. Os identificadores de entidades e os nomes de campo em cada entidade têm de ser únicos. É aceite um máximo de 100 entidades, 100 campos por entidade e 500 relações.

Com um nó Set, construa `graph` com `$dict(entities=array(dict(...)), relations=array(dict(...)))`; utilize `chartType: "erDiagram"` e `dataPath: "graph"`. Esta é uma visualização do esquema fornecido; não inspeciona automaticamente uma base de dados ativa.

Ambos os tipos surgem em **Adicionar widget** com pré-visualização e no seletor de tipo de gráfico do nó no ecrã. O Heym Work pode propor estes tipos ao descrever um cronograma ou esquema de base de dados, desenhando pré-visualizações das tarefas ou entidades propostas antes de criar a página.

### Listas de tarefas interativas

Utilize a sintaxe de lista de tarefas do markdown compatível com GitHub no campo estático `text`:

```markdown
- [x] Option 1
- [ ] Option 2
- [ ] Option 3
```

No [Dashboard](../tabs/dashboard-tab.md), as caixas de seleção são renderizadas como controlos clicáveis (compatíveis com modo escuro e claro). Alternar uma caixa de seleção atualiza o campo `text` do workflow do widget (numa página de detalhes, a checklist desse registo) e persiste entre atualizações.

**Edição em linha:** clique duas vezes no rótulo de um item de tarefa para editá-lo no local. Pressione Enter ou clique fora para salvar; pressione Escape para cancelar. Limpe o rótulo completamente para remover esse item da lista.

**Links em itens de tarefa:** quando um rótulo contém um link markdown (`[title](url)`), clicar no link abre a URL sem alternar a caixa de seleção. Clique em qualquer outro lugar da linha para alternar.

**Apenas texto estático:** a interatividade exige a sintaxe de lista de tarefas GFM (`- [ ]` / `- [x]`). Mensagens de estado dinâmicas simples, sem itens de tarefa, permanecem só de leitura. No dashboard aberto sem um registo, quando o markdown vem de `valueField`, a primeira alternância copia-o para o campo estático `text` para que as alterações persistam.

**Numa página de detalhes:** num dashboard aberto com um registo (consulte [Páginas de detalhes](#detail-pages-pagerecord)), os vistos e as edições são guardados apenas para esse registo. O primeiro visto num registo parte do que a sua página mostra, incluindo os vistos já guardados em `text`; depois disso, o registo mostra a sua própria checklist em vez do markdown calculado, quer este viesse de `text` ou de `valueField`. O `text` e o `valueField` do workflow não mudam, pelo que o dashboard sem registo e todos os outros registos mantêm o que mostram. Um registo que ninguém marcou ainda mostra o mesmo que antes.

O Heym guarda estas checklists no nó Chart Output como `recordData`, uma entrada por registo (`{"ACME-1": {"text": "- [x] Call"}}`). Apenas os vistos e as edições escrevem nele: um salvamento a partir do canvas, um ajuste fino por IA, uma reversão ou o Histórico de Edição mantêm o valor guardado, e o workflow que a IA lê deixa-o de fora.

### Listas numeradas

Os widgets de texto renderizam markdown com **números de linha explícitos preservados**. Prefixe cada linha com o número que deseja exibir (por exemplo, `9.`, `8.`, `7.`). O Heym não renumera as linhas por si.

**Por que números explícitos?** Listas ordenadas padrão de markdown (`1.`, `2.`, `3.`) tornam-se listas HTML `<ol>`, que só contam **para cima** a partir do primeiro número. Uma lista escrita como `9.` / `8.` / `7.` seria exibida como `9`, `10`, `11` em um renderizador de markdown comum. Prefixar cada linha com o número desejado evita isso.

**Listas decrescentes (por exemplo, mais recentes primeiro):** construa o markdown em um loop de workflow e calcule o número de exibição por item:

```
${loop.total - loop.index}. [${item.title}](https://example.com/watch?v=${item.id})
```

Padrão típico:

1. Busque ou construa um array de itens (por exemplo, HTTP → `body.videos`).
2. [Loop](./loop-node.md) sobre o array; dentro do corpo, use uma [Variable](./variable-node.md) com `.add()` para acrescentar uma linha numerada por iteração.
3. Após o branch **done** do loop, [Set](./set-node.md) `join("\n")` no array acumulado (ou equivalente) em uma única string markdown.
4. Aponte o `valueField` de **Chart Output** para essa string (ou defina o `text` estático).

Exemplo de expressão de linha dentro do loop (rótulo `processVideos`, itens com `title` e `id`):

```
$processVideos.total - $processVideos.index + ". [" + $processVideos.item.title + "](https://www.youtube.com/watch?v=" + $processVideos.item.id + ")"
```

Markdown resultante:

```markdown
9. [Latest video](https://www.youtube.com/watch?v=abc)
8. [Previous video](https://www.youtube.com/watch?v=def)
1. [Oldest video](https://www.youtube.com/watch?v=xyz)
```

Para uma lista crescente simples começando em 1, prefixe cada linha (`1.`, `2.`, `3.`) ou use um loop com `$loop.index + 1`. Use [listas com marcadores](#interactive-task-lists) (`- item`) quando não precisar de números.

## Widgets HTML

Escolha **HTML** (`html`) para um cartão que nenhum outro tipo de gráfico desenha. Coloque a marcação em `html`. As suas expressões `$nodeLabel.field` são resolvidas exatamente como num nó [mapeador de saída HTML](./html-output-mapper-node.md), pelo que um modelo se move inalterado entre uma página e um widget. Para mostrar HTML construído a montante, como a resposta de um nó [LLM](./llm-node.md), deixe `html` vazio e defina `valueField` (com `dataPath` quando as linhas estão aninhadas).

```json
{
  "type": "chartOutput",
  "data": {
    "label": "summaryCard",
    "chartType": "html",
    "html": "<style>.n{font-size:32px;font-weight:600}</style><div class=\"n\">$stats.open</div><div>open tickets</div>",
    "title": "Summary"
  }
}
```

### Saída de Action

A Chart Output HTML inicial tem uma ligação **Action** à direita. Ligue-a ao primeiro passo que deve ser executado quando alguém interage com o cartão. Os nós Chart Output alcançados por esse branch devem usar o tipo HTML e terminar os respetivos caminhos.

Para um cartão com o rótulo `colorChanger`, ligue **Action → Switch**. Ligue o caso `color_change` a **HTTP → Chart Output (HTML)** e o caso `redraw` diretamente à sua própria Chart Output HTML. No modelo HTML, envie o evento a partir do handler de clique do seu botão.

```html
<button id="change">Change color</button>
<script>
  const button = document.getElementById("change");
  button.addEventListener("click", async () => {
    button.disabled = true;
    try {
      await window.heym.action("color_change", { color: "blue", request: 1 });
    } finally {
      button.disabled = false;
    }
  });
</script>
```

- `message` é texto à sua escolha, até 1.024 caracteres. Coloque um **Switch** imediatamente após a ligação Action e utilize `$colorChanger.message` para encaminhar mensagens como `color_change` e `redraw` para os respetivos caminhos.
- `data` pode ser um objeto, array, string, número, booleano ou `null`. Leia-o como `$colorChanger.data`, ou utilize `$colorChanger.data.color` para uma propriedade. Chame `window.heym.action(null, data)` para enviar apenas dados. O servidor aceita até 64 KiB de dados JSON.
- O [nó HTTP](./http-node.md) executa o pedido no servidor com as credenciais do workflow. Uma Chart Output HTML pode mostrar a resposta com `$request.body` se o nó HTTP se chamar `request`. Os botões no HTML devolvido enviam eventos de volta para a ligação Action do gráfico inicial. Um branch que não devolve HTML deixa o cartão como estava.

Em JSON de workflow, defina `sourceHandle` na aresta que sai do nó HTML inicial.

```json
{
  "id": "color-action",
  "source": "colorChanger",
  "sourceHandle": "action",
  "target": "typeSwitch"
}
```

O branch Action só começa numa ação. Abrir ou atualizar o dashboard executa a renderização inicial. Cada ação inicia uma nova execução com o acesso ao workflow do proprietário do dashboard. A resposta da ação é mostrada ao visualizador que a enviou. Numa página de detalhes, o branch também recebe `$page.record`. Trate a mensagem e os dados como entrada do visualizador.

### Sandbox

O dashboard mostra o HTML num `<iframe sandbox="allow-scripts">` com a sua própria Content Security Policy. O conteúdo do widget pode vir de dados controlados por outra pessoa, como uma linha de tabela, uma resposta HTTP ou uma resposta de LLM, pelo que a moldura o mantém afastado da pessoa que vê o dashboard:

| Funciona | Bloqueado |
|-------|---------|
| `<style>`, `<script>` e SVG inline | Os cookies, localStorage e sessão do Heym: a moldura tem uma origem opaca |
| Estilos, scripts, imagens e tipos de letra através de URLs `https:` e `data:` | `fetch`, XHR, WebSocket, EventSource e beacons |
| Ligações, que abrem num novo separador (apenas URLs http(s) e caminhos dentro do Heym) | Formulários, pop-ups, diálogos, downloads e navegação do separador Heym |
| Animações e temporizadores | Molduras aninhadas, workers, plugins e `<base>` |

A moldura obtém os seus valores iniciais através de expressões como `$stats.open`. Um [branch Action](#action-output) pode fornecer HTML atualizado após uma interação no dashboard do Heym. A moldura segue o tema claro ou escuro do dashboard através de `color-scheme`, tem fundo transparente e desloca-se quando o conteúdo é mais alto do que o widget. As mesmas regras de sandbox aplicam-se em páginas do [Heym Work](../reference/heym-work.md).

## Etiquetas de estado

Uma `table` pode mostrar uma coluna como etiquetas coloridas. Defina **Status column** nas propriedades do nó (ou `statusColumn` na DSL) com o nome de uma coluna. Cada valor recebe um de cinco tons, e as palavras comuns recebem um sem configuração adicional:

| Tom | Palavras predefinidas |
|------|---------------|
| `success` | success, successful, succeeded, done, complete, completed, approved, active, ok, paid, passed, healthy, resolved, won, delivered, published |
| `attention` | warning, attention, review, needs review, at risk, partial, degraded, overdue, unpaid, expiring |
| `failure` | failed, failure, error, errored, rejected, declined, blocked, lost, expired |
| `waiting` | pending, waiting, queued, running, in progress, processing, scheduled, draft, new, open |
| `neutral` | qualquer outro valor |

A correspondência ignora maiúsculas/minúsculas, `_` e `-`, pelo que `IN_PROGRESS` e `in-progress` correspondem ambos a `waiting`. Adicione **Status tones** para outros valores; uma entrada substitui a predefinição para esse valor:

```json
{
  "type": "chartOutput",
  "data": {
    "label": "invoices",
    "chartType": "table",
    "dataPath": "rows",
    "columns": ["invoice", "customer", "state"],
    "statusColumn": "state",
    "statusTones": { "Disputed": "failure" }
  }
}
```

O servidor resolve cada valor para o respetivo tom, para que o Heym e o Heym Work apresentem as mesmas cores.

## Botões de ligação

Uma `table` pode transformar uma coluna em botões que abrem uma ligação. Defina **Link column** nas propriedades do nó (ou `linkColumn` no DSL) para uma coluna cujas células contenham um URL e, opcionalmente, **Link button text** (`linkLabel`). Cada célula torna-se um botão que abre o respetivo URL num novo separador. Sem texto do botão, este mostra apenas um ícone de ligação:

| Valor da célula | Abre |
| --------------- | ---- |
| `https://jira.example.com/browse/T-1` | Outro site, num novo separador |
| `/dashboards` | Uma página dentro do Heym, num novo separador |

Apenas os endereços `http://` e `https://` e os caminhos que começam por uma única `/` se tornam botões. Qualquer outro valor, como `javascript:` ou `//host`, permanece texto simples, e uma célula vazia não mostra nada.

```json
{
  "type": "chartOutput",
  "data": {
    "label": "tickets",
    "chartType": "table",
    "dataPath": "rows",
    "columns": ["ticket", "owner", "url"],
    "linkColumn": "url",
    "linkLabel": "Open ticket"
  }
}
```

O botão funciona junto de uma [ligação de linha](../tabs/dashboard-tab.md#detail-pages): clicar no botão abre a respetiva ligação num novo separador, e clicar em qualquer outro ponto da linha continua a abrir a página de detalhe.

## Páginas de detalhes: `$page.record`

Um painel aberto com `?record=<value>` executa cada Workflow de widget com esse valor como `$page.record`. Uma ligação numa linha da tabela abre essa página; consulte [Páginas de detalhes](../tabs/dashboard-tab.md#detail-pages). No painel aberto sem registo e na caixa de diálogo de expressões, `$page.record` é null. Um nó com a etiqueta `page` tem precedência sobre ele.

Utilize-o para obter o registo específico a que a página diz respeito, por exemplo num nó [HTTP](./http-node.md):

```
https://crm.example.com/api/customers?id=$page.record
```

`$page.record` é o próprio valor da linha clicada, como `V-1002`, e não um objeto com campos. Para encontrar esse registo numa [DataTable](./datatable-node.md), filtre a respetiva coluna de registo pelo valor: operação `find` com o filtro `{"vendor_id": "$page.record"}`. Um caminho como `$page.record.id` não devolve nada, pelo que um widget criado ou ajustado pela IA descarta esses campos e lê `$page.record`.

O valor provém de um URL que qualquer pessoa pode editar. O painel apenas aceita valores no formato de registo configurado (letras, dígitos, `-`, `_` e `.` por predefinição), mas trate-o ainda assim como uma entrada não fidedigna: passe-o onde o nó faz escape de valores, como num parâmetro de consulta HTTP ou num valor de filtro de [DataTable](./datatable-node.md) ou ClickHouse, e nunca construa texto de consulta concatenando strings com ele. Os widgets continuam a ser executados como o proprietário do painel, independentemente de quem abre a página.

## Como os dados são resolvidos

1. Se `dataPath` estiver definido, o nó segue esse caminho com pontos na saída a montante.
2. Caso contrário, ele procura um array: uma lista de nível superior, um array `data` ou o primeiro campo com valor de lista.
3. As linhas provenientes diretamente de um nó [Data Table](./datatable-node.md) (`{id, data, created_at}`) são lidas com as respetivas colunas no nível superior ao lado de `id`, pelo que `labelField`, `valueField` e `columns` indicam as próprias colunas da tabela.
4. Para `table`, cada linha se torna uma linha de tabela usando `columns` (ou as chaves da primeira linha). Com `statusColumn`, o Payload transporta também o tom de cada valor nessa coluna, e com `linkColumn` transporta a coluna de ligação e o texto do botão.
5. Para `numeric` e `gauge`, o valor vem de `valueField` na primeira linha (ou do primeiro campo numérico).
6. Para `scatter`, cada linha se torna um ponto `[xField, yField]`.
7. Para `text`, a mensagem é obtida de `valueField` na primeira linha quando definido; caso contrário, da configuração estática `text` (ou, ainda, do primeiro campo de string da primeira linha).
8. Para `html`, a marcação é o modelo `html` quando definido; caso contrário, `valueField` na primeira linha. Ao contrário de `text`, nunca recorre a outro campo de string.

## Exemplo

```json
{
  "type": "chartOutput",
  "data": {
    "label": "revenueChart",
    "chartType": "bar",
    "orientation": "vertical",
    "dataPath": "data",
    "labelField": "month",
    "valueField": "revenue",
    "title": "Monthly revenue"
  }
}
```

Gauge (valor único vs. um intervalo):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "cpuGauge",
    "chartType": "gauge",
    "dataPath": "rows",
    "valueField": "value",
    "min": 0,
    "max": 100,
    "unit": "%"
  }
}
```

Scatter (pontos X/Y):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "correlation",
    "chartType": "scatter",
    "dataPath": "rows",
    "xField": "x",
    "yField": "y"
  }
}
```

Proportion (uma barra dividida por proporção + legenda percentual):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "languages",
    "chartType": "proportion",
    "dataPath": "rows",
    "labelField": "name",
    "valueField": "value",
    "title": "Most Used Languages"
  }
}
```

Area (tendência preenchida com múltiplas séries):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "memCpu",
    "chartType": "area",
    "dataPath": "rows",
    "labelField": "time",
    "series": [
      { "name": "Memory", "field": "memory" },
      { "name": "CPU", "field": "cpu" }
    ],
    "title": "Memory / CPU"
  }
}
```

Bar gauge (gauge com gradiente por linha e valores):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "freeDisk",
    "chartType": "barGauge",
    "dataPath": "rows",
    "labelField": "name",
    "valueField": "value",
    "unit": "GB",
    "title": "Free disk space"
  }
}
```

Text (uma mensagem markdown estática — não requer linhas de entrada):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "statusNote",
    "chartType": "text",
    "text": "**Last execution** at `19:47` — all checks passed ✅",
    "title": "Status"
  }
}
```

Text (dinâmico — a string da mensagem é produzida a montante e obtida via `valueField`):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "lastRun",
    "chartType": "text",
    "dataPath": "rows",
    "valueField": "message"
  }
}
```

HTML (um cartão personalizado; os valores vêm de expressões a montante):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "releaseCard",
    "chartType": "html",
    "html": "<div style=\"padding:12px\"><h3 style=\"margin:0\">$release.name</h3><p>$release.passed of $release.total checks passed</p></div>"
  }
}
```

## Exemplos de prompts de IA

Ao gerar um widget com **IA**, prompts como estes mapeiam diretamente para cada tipo:

- **Bar** — "Mostre a receita mensal dos últimos 6 meses como um gráfico de barras verticais com dados de exemplo."
- **Line** — "Trace os utilizadores ativos diários dos últimos 14 dias como um gráfico de linhas."
- **Area** — "Mostre o uso de memória e CPU das últimas 24 horas como um gráfico de área com duas séries. Utilize dados de exemplo."
- **Pie** — "Divida o estado de execução (success, error, cancelled) num gráfico circular."
- **Table** — "Mostre os 10 principais workflows por contagem de execuções como uma tabela com deslocamento e colunas name e runs. Utilize dados de exemplo."
- **Numeric** — "Mostre o total de execuções de workflows de hoje como um único KPI com unidade 'runs'. Utilize dados de exemplo."
- **Gauge** — "Mostre o uso atual de CPU como um gauge de 0 a 100 por cento."
- **Scatter** — "Trace a latência dos pedidos em função do tamanho do payload como um gráfico de dispersão com dados de exemplo."
- **Proportion** — "Mostre as minhas linguagens mais utilizadas como uma barra de proporção: Kotlin 49,64%, JavaScript 23,73%, TypeScript 11,64%, Java 8,92%, Python 6,06%. Utilize dados de exemplo."
- **Bar gauge** — "Mostre o espaço livre em disco por volume (sda1 a sda7) como um bar gauge em GB. Utilize dados de exemplo."
- **HTML**: "Adicione um cartão HTML com um fundo em gradiente que mostre a preparação para a release como 86%, com uma barra de progresso e 12 de 14 verificações aprovadas. Utilize dados de exemplo."
- **Text** — "Adicione um widget de texto com uma checklist em markdown (um item marcado, dois não marcados), ou liste os 5 vídeos de tutorial mais recentes por ordem decrescente (5. até 1.) com ligações do YouTube — prefixe cada linha com um número explícito (`5. Title`, `4. Title`, …)."

## Relacionado

- [Guia Dashboard](../tabs/dashboard-tab.md) — crie e organize widgets
- [Nó Output](output-node.md) — nó terminal para Workflows regulares
