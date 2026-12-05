# Saída de Gráfico

O nó **Saída de Gráfico** é o nó terminal de um workflow de [widget de dashboard](../tabs/dashboard-tab.md). Ele pega as linhas produzidas pelos nós anteriores e as transforma em um payload de gráfico padronizado que o dashboard renderiza.

## Visão geral

| Propriedade | Valor |
|----------|-------|
| Entradas | 1 |
| Saídas | 0 (terminal) |
| Saída | Payload de gráfico padronizado |

Posicione este nó **por último** em um workflow de widget de dashboard. Para relações de entidades, o nó anterior produz um objeto de grafo (consulte [Entity relationships](#entity-relationships-db)). Outros gráficos orientados a dados usam um array de objetos de linha, por exemplo:

```json
[
  { "month": "Jan", "revenue": 120 },
  { "month": "Feb", "revenue": 150 }
]
```

Quando você tiver apenas dados de exemplo/amostra (sem fonte real), produza essas linhas com um nó **Set** usando `$array(dict(...), dict(...))` — por exemplo `$array(dict(month="Jan", revenue=120), dict(month="Feb", revenue=150))`. **Não** use `${...}` nem literais de objeto `{...}` isolados; o Heym constrói objetos apenas com `dict(key=value)`.

## Parâmetros

| Parâmetro | Tipo | Descrição |
|-----------|------|-------------|
| `label` | string | Identificador do nó (camelCase) |
| `chartType` | string | `pie`, `bar`, `line`, `area`, `table`, `numeric`, `gauge`, `scatter`, `proportion`, `barGauge`, `gantt`, `erDiagram`, `text`, `html` ou `hitl` |
| `orientation` | string | `vertical` ou `horizontal` (apenas para gráficos de barras) |
| `dataPath` | string | Caminho com pontos até o array de linhas (ou objeto de grafo para `erDiagram`) dentro da saída anterior (ex.: `data` ou `result.items`). Deixe vazio para detectar automaticamente. |
| `labelField` | string | Chave da linha usada como rótulo de categoria (pie/bar/line) |
| `valueField` | string | Chave da linha usada como valor numérico (pie/bar/line/numeric/gauge) |
| `series` | array | Definição opcional de múltiplas séries `[{ "name": "Sent", "field": "sent" }]` para bar/line (substitui `valueField`) |
| `columns` | array | Lista opcional de colunas para `table` (o padrão são as chaves da primeira linha) |
| `statusColumn` | string | Coluna opcional de `table` renderizada como [chips de status](#status-chips) coloridos. Deve ser uma das colunas exibidas. |
| `statusTones` | object | Mapeamento opcional de um valor de status para um tom (`success`, `attention`, `failure`, `waiting`, `neutral`) para valores não cobertos pelos padrões |
| `linkColumn` | string | Coluna `table` opcional cujas células contêm uma URL, exibida como [botão de link](#link-buttons) que a abre em uma nova aba. Deve ser uma das colunas exibidas. |
| `linkLabel` | string | Texto opcional do botão de link. Se ficar vazio, o botão mostra apenas um ícone de link. |
| `xField` / `yField` | string | Chaves das linhas para os eixos numéricos X e Y (scatter) |
| `min` / `max` | number | Intervalo numérico para `gauge` (padrão `0` / `100`) |
| `unit` | string | Unidade opcional exibida ao lado de um valor `numeric` ou `gauge` |
| `text` | string | Mensagem markdown estática para o tipo de gráfico `text` (sem expressões). Deixe vazio e defina `valueField` para renderizar uma mensagem dinâmica obtida dos dados anteriores. |
| `html` | string | Modelo HTML para o tipo de gráfico `html`. As expressões `$nodeLabel.field` são preenchidas como no [mapeador de saída HTML](./html-output-mapper-node.md). Deixe vazio e defina `valueField` para mostrar HTML produzido anteriormente. |
| `title` | string | Título opcional do gráfico |
| `hitlWorkflowId` | string | Apenas `hitl`. Mostra somente as revisões deste workflow. Se ficar vazio, o widget mostra todas as revisões. |
| `hitlNodeId` | string | Apenas `hitl`. Restringe `hitlWorkflowId` a uma etapa: um Agent com revisão humana, ou uma etapa Slack de aprovação, botões ou formulário. |

### Expressões nas configurações

`title`, `url`, `dataPath`, `labelField`, `valueField`, `xField`, `yField`, `min`, `max`, `unit`, `statusColumn`, `linkColumn` e `linkLabel` aceitam referências `$`, preenchidas quando o widget é executado, assim como `html`. Por exemplo `"title": "Orders for $page.record"` em uma página de detalhes, ou um `max` de gauge de `$stats.target` de um nó Set anterior com o nome `stats`, que continua sendo lido como número. Texto que não é uma referência, como `$5` ou `$PATH`, permanece como está escrito.

`text` é a exceção: é uma mensagem markdown estática e não aceita expressões, porque as caixas de seleção de um widget de texto a editam. Para mostrar uma mensagem construída anteriormente, deixe `text` vazio e defina `valueField`.

## Tipos de gráfico

- **bar / line / area / pie** — gráficos categóricos controlados por `labelField` + `valueField` (ou `series` para bar/line/area com múltiplas séries). `area` é um gráfico de tendência preenchido.
- **table** — linhas brutas renderizadas como uma tabela rolável usando `columns`. Uma coluna pode ser renderizada como [chips de status](#status-chips), e as linhas podem abrir uma [página de detalhes](../tabs/dashboard-tab.md#detail-pages).
- **numeric** — um único valor de KPI da primeira linha, com uma `unit` opcional.
- **gauge** — um único valor exibido em um intervalo `min`–`max` (por exemplo, uma porcentagem). Usa `valueField`.
- **scatter** — pontos X/Y a partir de `xField` e `yField` para gráficos de correlação.
- **proportion** — uma única barra horizontal dividida em frações com uma legenda percentual (por exemplo, uma distribuição de idiomas). Usa `labelField` + `valueField`.
- **barGauge** — um medidor horizontal por linha com um gradiente de vermelho→verde e um valor (por exemplo, espaço livre em disco). Usa `labelField` + `valueField`, com `unit` e `max` opcionais (o padrão é o maior valor de linha).
- **gantt** — cronogramas de tarefas com datas, progresso e dependências; consulte [Cronogramas de Gantt](#gantt-schedules).
- **erDiagram** — entidades de banco de dados, campos, chaves e relações; consulte [Entity relationships](#entity-relationships-db).
- **text** — uma mensagem em markdown (por exemplo, uma nota de status como "Última execução às 19:47"). Coloque o markdown em `text` para uma mensagem estática, ou deixe `text` vazio e defina `valueField` para renderizar uma string produzida anteriormente. Suporta títulos, negrito/itálico, [listas](../nodes/chart-output-node.md#interactive-task-lists), links e código embutido.
- **html**: seu próprio HTML, CSS e JavaScript, renderizado em um frame em sandbox; consulte [Widgets HTML](#html-widgets).
- **hitl** — um carrossel das suas revisões humanas pendentes. O cabeçalho exibe `1/n pending`; a seta esquerda fica desabilitada no primeiro card e a seta direita no último. O nome do workflow abre essa execução no canvas. **Approve**, **Request changes** e **Reject** a resolvem, e o ícone de histórico ao lado do título do widget abre essa execução no diálogo de histórico na mesma página. Esse tipo de gráfico ignora as linhas anteriores, portanto o workflow do widget é apenas o nó Saída de Gráfico. Cada pessoa autenticada vê as revisões nos workflows que possui. Escolha um **Workflow** (e **Select agent** quando houver várias etapas de revisão) nas propriedades do nó ou nas configurações do widget para mostrar em vez disso as revisões desse workflow, para todos que consigam abri-lo; consulte [widgets HITL](../tabs/dashboard-tab.md#hitl-widgets).

### Cronogramas de Gantt

Escolha **Gantt** (`gantt`) para cronogramas de projetos e linhas do tempo de tarefas. Defina `dataPath` para o array de tarefas, como `tasks`. As linhas usam nomes de campo fixos:

```json
{
  "tasks": [
    { "id": "design", "label": "Design", "start": "2026-10-01", "end": "2026-10-05", "progress": 100 },
    { "id": "build", "label": "Build", "start": "2026-10-05", "end": "2026-10-14", "progress": 40, "dependencies": ["design"] }
  ]
}
```

`start` e `end` aceitam datas ou timestamps ISO. Valores sem fuso horário usam UTC; deslocamentos de fuso horário são convertidos para UTC. `end` deve ser igual ou posterior a `start`. `progress` é opcional (0–100, padrão 0); `dependencies` contém ids de tarefas existentes. Os ids devem ser únicos. Passe o mouse sobre uma tarefa para ler as datas completas, o progresso e as dependências. Gráficos extensos rolam dentro do widget. São aceitas no máximo 500 tarefas.

Para dados de exemplo, um mapeamento Set com o nome `tasks` pode usar `$array(dict(id="design", label="Design", start="2026-10-01", end="2026-10-05", progress=60))`. Conecte-o ao Chart Output com `chartType: "gantt"` e `dataPath: "tasks"`. Mapeie as colunas de origem para esses nomes fixos por meio de um nó Set; `labelField` e `valueField` não são usados.

### Entity relationships (DB)

Escolha **Entity relationships (DB)** (`erDiagram`) para esquemas de banco de dados e conexões de entidades. Defina `dataPath` para um **objeto** de grafo, como `graph`, contendo os dois arrays:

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

Os campos têm um `name`, um `type` opcional e um `key` opcional (`PK`, `FK`, `PK/FK` ou vazio). As relações referenciam ids de entidades existentes; os campos opcionais `sourceField` e `targetField` ancoram a conexão a campos nomeados. `cardinality` aceita `one-to-one`, `one-to-many` (padrão), `many-to-one` ou `many-to-many`. Os ids de entidades e os nomes de campo em cada entidade devem ser únicos. São aceitos no máximo 100 entidades, 100 campos por entidade e 500 relações.

Com um nó Set, construa `graph` com `$dict(entities=array(dict(...)), relations=array(dict(...)))`; use `chartType: "erDiagram"` e `dataPath: "graph"`. Esta é uma visualização do esquema fornecido; ela não inspeciona automaticamente um banco de dados ativo.

Ambos os tipos aparecem em **Adicionar widget** com uma pré-visualização e no seletor de tipo de gráfico do nó na tela. O Heym Work pode propor esses tipos quando você descreve um cronograma ou esquema de banco de dados, desenhando pré-visualizações das tarefas ou entidades propostas antes de criar a página.

### Listas de tarefas interativas

Use a sintaxe de lista de tarefas do markdown compatível com GitHub no campo estático `text`:

```markdown
- [x] Option 1
- [ ] Option 2
- [ ] Option 3
```

No [Dashboard](../tabs/dashboard-tab.md), as caixas de seleção são renderizadas como controles clicáveis (compatíveis com os modos escuro e claro). Alternar uma caixa de seleção atualiza o campo `text` do workflow do widget (em uma página de detalhes, a checklist desse registro) e persiste entre atualizações.

**Edição em linha:** clique duas vezes no rótulo de um item de tarefa para editá-lo no local. Pressione Enter ou clique fora para salvar; pressione Escape para cancelar. Limpe o rótulo completamente para remover esse item da lista.

**Links em itens de tarefa:** quando um rótulo contém um link markdown (`[title](url)`), clicar no link abre a URL sem alternar a caixa de seleção. Clique em qualquer outro lugar da linha para alternar.

**Apenas texto estático:** a interatividade exige a sintaxe de lista de tarefas GFM (`- [ ]` / `- [x]`). Mensagens de status dinâmicas simples, sem itens de tarefa, permanecem somente leitura. No dashboard aberto sem um registro, quando o markdown vem de `valueField`, a primeira alternância copia-o para o campo estático `text` para que as alterações persistam.

**Em uma página de detalhes:** em um dashboard aberto com um registro (consulte [Páginas de detalhes](#detail-pages-pagerecord)), as marcações e edições são salvas apenas para esse registro. A primeira marcação em um registro parte do que a página mostra, incluindo as marcações já salvas em `text`; depois disso, o registro mostra a própria checklist em vez do markdown calculado, seja ele vindo de `text` ou de `valueField`. O `text` e o `valueField` do workflow não mudam, então o dashboard sem registro e todos os outros registros mantêm o que mostram. Um registro que ninguém marcou ainda mostra o mesmo que antes.

O Heym guarda essas checklists no nó Chart Output como `recordData`, uma entrada por registro (`{"ACME-1": {"text": "- [x] Call"}}`). Apenas marcações e edições de caixas de seleção escrevem nele: um salvamento a partir do canvas, um ajuste fino por IA, uma reversão ou o Histórico de Edição mantêm o valor armazenado, e o workflow que a IA lê deixa isso de fora.

### Listas numeradas

Os widgets de texto renderizam markdown com **números de linha explícitos preservados**. Prefixe cada linha com o número que você deseja exibir (por exemplo, `9.`, `8.`, `7.`). O Heym não renumera as linhas para você.

**Por que números explícitos?** Listas ordenadas padrão de markdown (`1.`, `2.`, `3.`) se tornam listas HTML `<ol>`, que só contam **para cima** a partir do primeiro número. Uma lista escrita como `9.` / `8.` / `7.` seria exibida como `9`, `10`, `11` em um renderizador de markdown comum. Prefixar cada linha com o número desejado evita isso.

**Listas decrescentes (por exemplo, mais recentes primeiro):** construa o markdown em um loop de workflow e calcule o número de exibição por item:

```
${loop.total - loop.index}. [${item.title}](https://example.com/watch?v=${item.id})
```

Padrão típico:

1. Busque ou construa um array de itens (por exemplo, HTTP → `body.videos`).
2. [Loop](./loop-node.md) sobre o array; dentro do corpo, use uma [Variable](./variable-node.md) com `.add()` para acrescentar uma linha numerada por iteração.
3. Após o branch **done** do loop, [Set](./set-node.md) `join("\n")` no array acumulado (ou equivalente) em uma única string markdown.
4. Aponte o `valueField` do **Chart Output** para essa string (ou defina o `text` estático).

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

Escolha **HTML** (`html`) para um card que nenhum outro tipo de gráfico desenha. Coloque a marcação em `html`. Suas expressões `$nodeLabel.field` são resolvidas exatamente como em um nó [mapeador de saída HTML](./html-output-mapper-node.md), então um modelo se move inalterado entre uma página e um widget. Para mostrar HTML construído anteriormente, como a resposta de um nó [LLM](./llm-node.md), deixe `html` vazio e defina `valueField` (com `dataPath` quando as linhas estiverem aninhadas).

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

O Chart Output HTML inicial tem um link **Action** à direita. Conecte-o à primeira etapa que deve ser executada quando alguém interage com o card. Os nós Chart Output alcançados por esse branch devem usar o tipo HTML e encerrar os respectivos caminhos.

Para um card com o rótulo `colorChanger`, conecte **Action → Switch**. Conecte o caso `color_change` a **HTTP → Chart Output (HTML)** e o caso `redraw` diretamente à sua própria Chart Output HTML. No modelo HTML, envie o evento a partir do handler de clique do seu botão.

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

- `message` é um texto à sua escolha, de até 1.024 caracteres. Coloque um **Switch** imediatamente após o link Action e use `$colorChanger.message` para encaminhar mensagens como `color_change` e `redraw` para os respectivos caminhos.
- `data` pode ser um objeto, array, string, número, booleano ou `null`. Leia-o como `$colorChanger.data`, ou use `$colorChanger.data.color` para uma propriedade. Chame `window.heym.action(null, data)` para enviar apenas dados. O servidor aceita até 64 KiB de dados JSON.
- O [nó HTTP](./http-node.md) executa a requisição no servidor com as credenciais do workflow. Um Chart Output HTML pode mostrar a resposta com `$request.body` se o nó HTTP se chamar `request`. Os botões no HTML retornado enviam eventos de volta para o link Action do gráfico inicial. Um branch que não retorna HTML deixa o card como estava.

Em JSON de workflow, defina `sourceHandle` na aresta que sai do nó HTML inicial.

```json
{
  "id": "color-action",
  "source": "colorChanger",
  "sourceHandle": "action",
  "target": "typeSwitch"
}
```

O branch Action só começa em uma ação. Abrir ou atualizar o dashboard executa a renderização inicial. Cada ação inicia uma nova execução com o acesso ao workflow do proprietário do dashboard. A resposta da ação é mostrada a quem visualiza o dashboard e a enviou. Em uma página de detalhes, o branch também recebe `$page.record`. Trate a mensagem e os dados como entrada de quem visualiza.

### Sandbox

O dashboard mostra o HTML em um `<iframe sandbox="allow-scripts">` com a própria Content Security Policy. O conteúdo do widget pode vir de dados controlados por outra pessoa, como uma linha de tabela, uma resposta HTTP ou uma resposta de LLM, então o frame o mantém afastado da pessoa que vê o dashboard:

| Funciona | Bloqueado |
|-------|---------|
| `<style>`, `<script>` e SVG inline | Os cookies, o localStorage e a sessão do Heym: o frame tem uma origem opaca |
| Estilos, scripts, imagens e fontes por meio de URLs `https:` e `data:` | `fetch`, XHR, WebSocket, EventSource e beacons |
| Links, que abrem em uma nova aba (apenas URLs http(s) e caminhos dentro do Heym) | Formulários, pop-ups, diálogos, downloads e navegação da aba do Heym |
| Animações e timers | Frames aninhados, workers, plugins e `<base>` |

O frame obtém os valores iniciais por meio de expressões como `$stats.open`. Um [branch Action](#action-output) pode fornecer HTML atualizado após uma interação no dashboard do Heym. O frame segue o tema claro ou escuro do dashboard por meio de `color-scheme`, tem fundo transparente e rola quando o conteúdo é mais alto do que o widget. As mesmas regras de sandbox se aplicam em páginas do [Heym Work](../reference/heym-work.md).

## Chips de status

Uma `table` pode mostrar uma coluna como chips coloridos. Defina **Status column** nas propriedades do nó (ou `statusColumn` na DSL) com o nome de uma coluna. Cada valor recebe um de cinco tons, e palavras comuns recebem um sem configuração adicional:

| Tom | Palavras padrão |
|------|---------------|
| `success` | success, successful, succeeded, done, complete, completed, approved, active, ok, paid, passed, healthy, resolved, won, delivered, published |
| `attention` | warning, attention, review, needs review, at risk, partial, degraded, overdue, unpaid, expiring |
| `failure` | failed, failure, error, errored, rejected, declined, blocked, lost, expired |
| `waiting` | pending, waiting, queued, running, in progress, processing, scheduled, draft, new, open |
| `neutral` | qualquer outro valor |

A correspondência ignora maiúsculas/minúsculas, `_` e `-`, então `IN_PROGRESS` e `in-progress` correspondem ambos a `waiting`. Adicione **Status tones** para outros valores; uma entrada substitui o padrão para esse valor:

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

O servidor resolve cada valor para o respectivo tom, para que o Heym e o Heym Work mostrem as mesmas cores.

## Botões de link

Uma `table` pode transformar uma coluna em botões que abrem um link. Defina **Link column** nas propriedades do nó (ou `linkColumn` na DSL) para uma coluna cujas células contenham uma URL e, opcionalmente, **Link button text** (`linkLabel`). Cada célula se torna um botão que abre a respectiva URL em uma nova aba. Sem texto do botão, ele mostra apenas um ícone de link:

| Valor da célula | Abre |
| --------------- | ---- |
| `https://jira.example.com/browse/T-1` | Outro site, em uma nova aba |
| `/dashboards` | Uma página dentro do Heym, em uma nova aba |

Apenas os endereços `http://` e `https://` e os caminhos que começam com uma única `/` se tornam botões. Qualquer outro valor, como `javascript:` ou `//host`, permanece texto simples, e uma célula vazia não mostra nada.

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

O botão funciona junto de um [link de linha](../tabs/dashboard-tab.md#detail-pages): clicar no botão abre o respectivo link em uma nova aba, e clicar em qualquer outro ponto da linha continua a abrir a página de detalhes.

## Páginas de detalhes: `$page.record`

Um dashboard aberto com `?record=<value>` executa cada workflow de widget com esse valor como `$page.record`. Um link de linha da tabela abre essa página; consulte [Páginas de detalhes](../tabs/dashboard-tab.md#detail-pages). No dashboard aberto sem registro e no diálogo de expressões, `$page.record` é null. Um nó com o rótulo `page` tem precedência sobre ele.

Use-o para obter o registro específico a que a página se refere, por exemplo em um nó [HTTP](./http-node.md):

```
https://crm.example.com/api/customers?id=$page.record
```

`$page.record` é o próprio valor da linha clicada, como `V-1002`, e não um objeto com campos. Para encontrar esse registro em uma [DataTable](./datatable-node.md), filtre a respectiva coluna de registro pelo valor: operação `find` com o filtro `{"vendor_id": "$page.record"}`. Um caminho como `$page.record.id` não retorna nada, então um widget criado ou ajustado pela IA descarta esses campos e lê `$page.record`.

O valor vem de uma URL que qualquer pessoa pode editar. O dashboard só aceita valores no formato de registro configurado (letras, dígitos, `-`, `_` e `.` por padrão), mas trate-o ainda assim como uma entrada não confiável: passe-o onde o nó faz escape de valores, como em um parâmetro de consulta HTTP ou em um valor de filtro de [DataTable](./datatable-node.md) ou ClickHouse, e nunca construa texto de consulta concatenando strings com ele. Os widgets continuam sendo executados como o proprietário do dashboard, independentemente de quem abre a página.

## Como os dados são resolvidos

1. Se `dataPath` estiver definido, o nó segue esse caminho com pontos na saída anterior.
2. Caso contrário, ele procura um array: uma lista de nível superior, um array `data` ou o primeiro campo com valor de lista.
3. As linhas provenientes diretamente de um nó [Data Table](./datatable-node.md) (`{id, data, created_at}`) são lidas com as respectivas colunas no nível superior ao lado de `id`, então `labelField`, `valueField` e `columns` indicam as próprias colunas da tabela.
4. Para `table`, cada linha se torna uma linha de tabela usando `columns` (ou as chaves da primeira linha). Com `statusColumn`, o payload também carrega o tom de cada valor nessa coluna, e com `linkColumn` carrega a coluna de link e o texto do botão.
5. Para `numeric` e `gauge`, o valor vem de `valueField` na primeira linha (ou do primeiro campo numérico).
6. Para `scatter`, cada linha se torna um ponto `[xField, yField]`.
7. Para `text`, a mensagem é obtida de `valueField` na primeira linha quando definido; caso contrário, da configuração estática `text` (ou, ainda, do primeiro campo de string da primeira linha).
8. Para `html`, a marcação é o modelo `html` quando definido; caso contrário, `valueField` na primeira linha. Diferentemente de `text`, ele nunca recorre a outro campo de string.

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

Text (uma mensagem markdown estática — não requer linhas anteriores):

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

Text (dinâmico — a string da mensagem é produzida anteriormente e obtida via `valueField`):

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

HTML (um card personalizado; os valores vêm de expressões anteriores):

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
- **Line** — "Trace os usuários ativos diários dos últimos 14 dias como um gráfico de linhas."
- **Area** — "Mostre o uso de memória e CPU das últimas 24 horas como um gráfico de área com duas séries. Use dados de exemplo."
- **Pie** — "Divida o status de execução (success, error, cancelled) em um gráfico de pizza."
- **Table** — "Mostre os 10 principais workflows por contagem de execuções como uma tabela com rolagem e colunas name e runs. Use dados de exemplo."
- **Numeric** — "Mostre o total de execuções de workflows de hoje como um único KPI com unidade 'runs'. Use dados de exemplo."
- **Gauge** — "Mostre o uso atual de CPU como um gauge de 0 a 100 por cento."
- **Scatter** — "Trace a latência das requisições em função do tamanho do payload como um gráfico de dispersão com dados de exemplo."
- **Proportion** — "Mostre minhas linguagens mais usadas como uma barra de proporção: Kotlin 49,64%, JavaScript 23,73%, TypeScript 11,64%, Java 8,92%, Python 6,06%. Use dados de exemplo."
- **Bar gauge** — "Mostre o espaço livre em disco por volume (sda1 a sda7) como um bar gauge em GB. Use dados de exemplo."
- **HTML**: "Adicione um card HTML com um fundo em gradiente que mostre a preparação para a release como 86%, com uma barra de progresso e 12 de 14 verificações aprovadas. Use dados de exemplo."
- **Text** — "Adicione um widget de texto com uma checklist em markdown (um item marcado, dois não marcados), ou liste os 5 vídeos de tutorial mais recentes em ordem decrescente (5. até 1.) com links do YouTube — prefixe cada linha com um número explícito (`5. Title`, `4. Title`, …)."

## Relacionados

- [Guia Dashboard](../tabs/dashboard-tab.md) — crie e organize widgets
- [Nó Output](output-node.md) — nó terminal para workflows regulares
