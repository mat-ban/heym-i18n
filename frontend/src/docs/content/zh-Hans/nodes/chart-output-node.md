# 图表输出

**Chart Output** 节点是 [dashboard widget](../tabs/dashboard-tab.md) workflow 的终端节点。它接收上游节点生成的行数据，并将其转换为 dashboard 渲染所用的标准化 chart payload。

## 概述

| 属性 | 值 |
|----------|-------|
| 输入 | 1 |
| 输出 | 0（终端） |
| 输出 | 标准化 chart payload |

将此节点放在 dashboard-widget workflow 的**最后**。对于实体关系，其前一个节点生成一个图对象（参见 [Entity relationships](#entity-relationships-db)）。其他数据驱动的图表使用行对象数组，例如：

```json
[
  { "month": "Jan", "revenue": 120 },
  { "month": "Feb", "revenue": 150 }
]
```

当你只有示例/样本数据（没有真实数据源）时，使用 **Set** 节点通过 `$array(dict(...), dict(...))` 生成这些行——例如 `$array(dict(month="Jan", revenue=120), dict(month="Feb", revenue=150))`。**不要**使用 `${...}` 或裸 `{...}` 对象字面量；Heym 仅通过 `dict(key=value)` 构建对象。

## 参数

| 参数 | 类型 | 描述 |
|-----------|------|-------------|
| `label` | string | 节点标识符（camelCase） |
| `chartType` | string | `pie`、`bar`、`line`、`area`、`table`、`numeric`、`gauge`、`scatter`、`proportion`、`barGauge`、`gantt`、`erDiagram`、`text`、`html` 或 `hitl` |
| `orientation` | string | `vertical` 或 `horizontal`（仅限 bar 图表） |
| `dataPath` | string | 上游输出中行数组（或 `erDiagram` 的图对象）的点路径（例如 `data` 或 `result.items`）。留空则自动检测。 |
| `labelField` | string | 用作类别标签的行键（pie/bar/line） |
| `valueField` | string | 用作数值的行键（pie/bar/line/numeric/gauge） |
| `series` | array | 可选的多系列定义 `[{ "name": "Sent", "field": "sent" }]`，用于 bar/line（覆盖 `valueField`） |
| `columns` | array | 可选的 `table` 列列表（默认为第一行的键） |
| `statusColumn` | string | 可选的 `table` 列，渲染为彩色[状态标签](#status-chips)。必须是所显示列之一。 |
| `statusTones` | object | 可选映射，将默认未涵盖的状态值映射为色调（`success`、`attention`、`failure`、`waiting`、`neutral`） |
| `linkColumn` | string | 可选的 `table` 列，其单元格包含 URL，显示为在新标签页中打开该 URL 的[链接按钮](#link-buttons)。必须是所显示列之一。 |
| `linkLabel` | string | 链接按钮的可选文本。留空时，按钮只显示链接图标。 |
| `xField` / `yField` | string | 用于 X 和 Y 数值轴的行键（scatter） |
| `min` / `max` | number | `gauge` 的数值范围（默认 `0` / `100`） |
| `unit` | string | 可选单位，显示在 `numeric` 或 `gauge` 值旁边 |
| `text` | string | `text` chart 类型的静态 markdown 消息（不使用表达式）。留空并设置 `valueField` 以渲染从上游数据拉取的动态消息。 |
| `html` | string | `html` chart 类型的 HTML 模板。`$nodeLabel.field` 表达式会像在 [HTML output mapper](./html-output-mapper-node.md) 中一样被填充。留空并设置 `valueField` 以显示上游生成的 HTML。 |
| `title` | string | 可选的图表标题 |
| `hitlWorkflowId` | string | 仅适用于 `hitl`。仅显示此 Workflow 的评审。留空时，小组件显示所有评审。 |
| `hitlNodeId` | string | 仅适用于 `hitl`。将 `hitlWorkflowId` 缩小到某一步骤：带人工评审的 Agent，或 Slack 审批、按钮或表单步骤。 |

### 设置中的表达式

`title`、`url`、`dataPath`、`labelField`、`valueField`、`xField`、`yField`、`min`、`max`、`unit`、`statusColumn`、`linkColumn` 和 `linkLabel` 接受 `$` 引用，在 widget 运行时填充，与 `html` 相同。例如详情页上的 `"title": "Orders for $page.record"`，或来自名为 `stats` 的上游 Set 节点的 gauge `max` 值 `$stats.target`（仍按数字读取）。不是引用的文本，例如 `$5` 或 `$PATH`，保持原样。

`text` 是例外：它是静态 markdown 消息，不接受表达式，因为文本 widget 的复选框会编辑它。要显示在上游构建的消息，请留空 `text` 并设置 `valueField`。

## Chart 类型

- **bar / line / area / pie** — 由 `labelField` + `valueField` 驱动的分类图表（或多系列 bar/line/area 使用 `series`）。`area` 是填充趋势图。
- **table** — 使用 `columns` 将原始行渲染为可滚动表格。其中一列可以渲染为[状态标签](#status-chips)，并且点击行可以打开[详情页](../tabs/dashboard-tab.md#detail-pages)。
- **numeric** — 来自第一行的单个 KPI 值，可带 `unit`。
- **gauge** — 在 `min`–`max` 范围内显示的单个值（例如百分比）。使用 `valueField`。
- **scatter** — 来自 `xField` 和 `yField` 的 X/Y 点，用于相关性图。
- **proportion** — 单个水平条，按份额分割并带百分比图例（例如语言分布）。使用 `labelField` + `valueField`。
- **barGauge** — 每行一个水平 gauge，带红→绿渐变和一个值（例如可用磁盘空间）。使用 `labelField` + `valueField`，可选 `unit` 和 `max`（默认为最大行值）。
- **gantt** — 包含日期、进度和依赖关系的任务计划；参见 [甘特图计划](#gantt-schedules)。
- **erDiagram** — 数据库实体、字段、主键/外键及关联；参见 [Entity relationships](#entity-relationships-db)。
- **text** — 一条 markdown 消息（例如状态备注，如 "Last execution at 19:47"）。将 markdown 放入 `text` 以显示静态消息，或留空 `text` 并设置 `valueField` 以渲染上游生成的字符串。支持标题、粗体/斜体、[列表](../nodes/chart-output-node.md#interactive-task-lists)、链接和行内代码。
- **html**：你自己的 HTML、CSS 和 JavaScript，在沙盒 frame 中渲染；参见 [HTML widget](#html-widgets)。
- **hitl** — 你待处理的人工审核的轮播。标题显示 `1/n pending`；左箭头在第一张卡片上禁用，右箭头在最后一张卡片上禁用。workflow 名称会在画布上打开该运行。**Approve**、**Request changes** 和 **Reject** 会解决它，widget 标题旁的历史图标会在同一页面的历史对话框中打开该运行。此 chart 类型忽略上游行，因此 widget workflow 仅为 Chart Output 节点。每个已登录用户会看到其拥有的 workflow 上的审核。在节点属性或小组件设置中选择一个 **Workflow**（当它有多个评审步骤时，还需选择 **Select agent**），即可改为向所有能打开该 Workflow 的人显示其评审；参见 [HITL 小组件](../tabs/dashboard-tab.md#hitl-widgets)。

### 甘特图计划

选择 **Gantt**（`gantt`）用于项目进度计划与任务时间线。将 `dataPath` 设置为任务数组，例如 `tasks`。行使用固定的字段名称：

```json
{
  "tasks": [
    { "id": "design", "label": "Design", "start": "2026-10-01", "end": "2026-10-05", "progress": 100 },
    { "id": "build", "label": "Build", "start": "2026-10-05", "end": "2026-10-14", "progress": 40, "dependencies": ["design"] }
  ]
}
```

`start` 和 `end` 接受 ISO 日期或日期时间。无时区的值使用 UTC；时区偏移量将转换为 UTC。`end` 必须等于或晚于 `start`。`progress` 为可选（0–100，默认 0）；`dependencies` 包含现有任务 ID。ID 必须唯一。悬停在任务上可查看完整日期、进度与依赖关系。大型图表可在 widget 内滚动。最多接受 500 个任务。

对于示例数据，名为 `tasks` 的 Set 映射可以使用 `$array(dict(id="design", label="Design", start="2026-10-01", end="2026-10-05", progress=60))`。将其连接到 Chart Output，并设置 `chartType: "gantt"` 和 `dataPath: "tasks"`。使用 Set 节点将源列映射到这些固定名称；不使用 `labelField` 和 `valueField`。

### Entity relationships (DB)

选择 **Entity relationships (DB)**（`erDiagram`）用于数据库架构与实体连接。将 `dataPath` 设置为包含两个数组的图**对象**，例如 `graph`：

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

字段具有 `name`、可选的 `type` 和可选的 `key`（`PK`、`FK`、`PK/FK` 或留空）。关系引用现有的实体 ID；可选的 `sourceField` 和 `targetField` 将连接定位到指定字段。`cardinality` 接受 `one-to-one`、`one-to-many`（默认）、`many-to-one` 或 `many-to-many`。实体 ID 以及每个实体内的字段名称必须唯一。最多接受 100 个实体、每个实体 100 个字段以及 500 个关系。

使用 Set 节点通过 `$dict(entities=array(dict(...)), relations=array(dict(...)))` 构建 `graph`；设置 `chartType: "erDiagram"` 和 `dataPath: "graph"`。这是所提供架构的可视化展示；它不会自动检查实时数据库。

这两种类型都会带有预览显示在 **添加 widget** 中，并出现在画布节点的图表类型选择器中。当您描述进度计划或数据库架构时，Heym Work 可以建议这些类型，在构建页面之前绘制建议的任务或实体预览。

### 交互式任务列表

在静态 `text` 字段中使用 GitHub 风格 markdown 任务列表语法：

```markdown
- [x] Option 1
- [ ] Option 2
- [ ] Option 3
```

在 [Dashboard](../tabs/dashboard-tab.md) 上，复选框渲染为可点击控件（兼容深色和浅色模式）。切换复选框会更新 widget workflow 的 `text` 字段（在详情页上，则是该记录的清单），并在刷新后保持。

**行内编辑：** 双击任务项的标签以就地编辑。按 Enter 或点击别处保存；按 Escape 取消。完全清除标签以从列表中移除该项。

**任务项中的链接：** 当标签包含 markdown 链接（`[title](url)`）时，点击链接会打开 URL 而不切换复选框。点击该行的其他位置以切换。

**仅限静态文本：** 交互性需要 GFM 任务列表语法（`- [ ]` / `- [x]`）。没有任务项的纯动态状态消息保持只读。在未带记录打开的仪表盘上，当 markdown 来自 `valueField` 时，首次切换会将其复制到静态 `text` 字段，以便更改持久化。

**在详情页上：** 在带记录打开的仪表盘上（参见[详情页](#detail-pages-pagerecord)），勾选和编辑仅针对该记录保存。记录上的第一次勾选从页面显示的内容开始，包括已保存在 `text` 中的勾选；此后该记录显示自己的清单，而不是计算出的 markdown，无论它来自 `text` 还是 `valueField`。Workflow 的 `text` 和 `valueField` 不会改变，因此不带记录的仪表盘和其他每条记录都保持它们所显示的内容。尚无人勾选过的记录显示与之前相同。

Heym 将这些清单作为 `recordData` 保存在 Chart Output 节点上，每条记录一个条目（`{"ACME-1": {"text": "- [x] Call"}}`）。只有复选框勾选和编辑会写入它：从画布保存、AI 微调、还原或 Edit History 都会保留已存储的值，AI 读取的 Workflow 会忽略它。

### 编号列表

Text 组件渲染 markdown 时会**保留显式行号**。在每一行前加上你希望显示的数字（例如 `9.`、`8.`、`7.`）。Heym 不会为你重新编号。

**为什么要使用显式编号？** 标准 markdown 有序列表（`1.`、`2.`、`3.`）会转换为 HTML `<ol>` 列表，而该列表只会从第一个数字开始**向上**计数。若将列表写为 `9.` / `8.` / `7.`，在普通 markdown 渲染器中会显示为 `9`、`10`、`11`。为每一行加上预期的数字即可避免此问题。

**降序列表（例如最新在前）：** 在 Workflow 循环中构建 markdown，并为每个条目计算显示编号：

```
${loop.total - loop.index}. [${item.title}](https://example.com/watch?v=${item.id})
```

典型模式：

1. 获取或构建一个条目数组（例如 HTTP → `body.videos`）。
2. 对该数组进行 [Loop](./loop-node.md)；在循环体内，使用 [Variable](./variable-node.md) 的 `.add()` 在每次迭代中追加一行带编号的行。
3. 在循环的 **done** 分支之后，对累积的数组（或等效内容）执行 [Set](./set-node.md) `join("\n")`，合并为单个 markdown 字符串。
4. 将 **Chart Output** 的 `valueField` 指向该字符串（或设置静态 `text`）。

循环内的示例行表达式（label 为 `processVideos`，条目包含 `title` 和 `id`）：

```
$processVideos.total - $processVideos.index + ". [" + $processVideos.item.title + "](https://www.youtube.com/watch?v=" + $processVideos.item.id + ")"
```

生成的 markdown：

```markdown
9. [Latest video](https://www.youtube.com/watch?v=abc)
8. [Previous video](https://www.youtube.com/watch?v=def)
1. [Oldest video](https://www.youtube.com/watch?v=xyz)
```

对于从 1 开始的简单升序列表，可以为每一行加上前缀（`1.`、`2.`、`3.`），或使用带 `$loop.index + 1` 的循环。当你不需要编号时，请使用[项目符号列表](#interactive-task-lists)（`- item`）。

## HTML widget

选择 **HTML**（`html`）用于其他 chart 类型无法绘制的卡片。将标记放入 `html`。其中的 `$nodeLabel.field` 表达式会像在 [HTML output mapper](./html-output-mapper-node.md) 节点中一样精确解析，因此模板可以在页面和 widget 之间原样迁移。要显示在上游构建的 HTML，例如 [LLM](./llm-node.md) 节点的回答，请留空 `html` 并设置 `valueField`（当行数据嵌套时还要设置 `dataPath`）。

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

### Action 输出

初始 HTML Chart Output 在右侧有一个 **Action** 连接。将它连接到用户与卡片交互时应运行的第一个步骤。通过该分支到达的 Chart Output 节点必须使用 HTML 类型并结束其路径。

对于标记为 `colorChanger` 的卡片，连接 **Action → Switch**。将 `color_change` 分支连接到 **HTTP → Chart Output (HTML)**，将 `redraw` 分支直接连接到它自己的 HTML Chart Output。在 HTML 模板中，从按钮的点击处理程序发送事件。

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

- `message` 是你选择的文本，最多 1,024 个字符。在 Action 连接之后立即放置一个 **Switch**，并使用 `$colorChanger.message` 将 `color_change` 和 `redraw` 等消息路由到各自的路径。
- `data` 可以是对象、数组、字符串、数字、布尔值或 `null`。以 `$colorChanger.data` 读取它，或使用 `$colorChanger.data.color` 读取某个属性。调用 `window.heym.action(null, data)` 仅发送 data。服务器接受最多 64 KiB 的 JSON 数据。
- [HTTP 节点](./http-node.md)使用 Workflow 的凭证在服务器上运行请求。如果 HTTP 节点名为 `request`，HTML Chart Output 可以使用 `$request.body` 显示响应。返回的 HTML 中的按钮会将事件发送回初始 chart 的 Action 连接。不返回 HTML 的分支会让卡片保持原样。

在 Workflow JSON 中，设置离开初始 HTML 节点的边上的 `sourceHandle`。

```json
{
  "id": "color-action",
  "source": "colorChanger",
  "sourceHandle": "action",
  "target": "typeSwitch"
}
```

Action 分支仅在发生 action 时启动。打开或刷新仪表盘会运行初始渲染。每个 action 都会使用仪表盘所有者的 Workflow 访问权限启动新的运行。action 响应会显示给发送它的查看者。在详情页上，该分支还会获得 `$page.record`。请将 message 和 data 视为查看者的输入。

### 沙盒

仪表盘在一个带有自己的 Content Security Policy 的 `<iframe sandbox="allow-scripts">` 中显示 HTML。Widget 内容可能来自他人控制的数据，例如表格行、HTTP 响应或 LLM 回答，因此 frame 会将其与查看仪表盘的人隔离：

| 可用 | 被阻止 |
|-------|---------|
| 内联 `<style>`、`<script>` 和 SVG | Heym 的 cookie、localStorage 和 session：frame 具有不透明来源 |
| 通过 `https:` 和 `data:` URL 加载的样式、脚本、图片和字体 | `fetch`、XHR、WebSocket、EventSource 和 beacon |
| 链接，在新标签页中打开（仅限 http(s) URL 和 Heym 内部路径） | 表单、弹窗、对话框、下载以及在 Heym 标签页中导航 |
| 动画和计时器 | 嵌套 frame、worker、插件和 `<base>` |

frame 通过 `$stats.open` 等表达式获取初始值。在 Heym 仪表盘上进行交互后，[Action 分支](#action-output)可以提供更新后的 HTML。frame 通过 `color-scheme` 跟随仪表盘的浅色或深色主题，背景透明，并在内容高于 widget 时滚动。相同的沙盒规则适用于 [Heym Work](../reference/heym-work.md) 页面。

## 状态标签

`table` 可以将某一列显示为彩色标签（chips）。在节点属性中将 **Status column**（或 DSL 中的 `statusColumn`）设置为列名。每个值都会获得五种色调之一，常见词汇无需配置即可自动匹配色调：

| 色调 | 默认词汇 |
|------|---------------|
| `success` | success, successful, succeeded, done, complete, completed, approved, active, ok, paid, passed, healthy, resolved, won, delivered, published |
| `attention` | warning, attention, review, needs review, at risk, partial, degraded, overdue, unpaid, expiring |
| `failure` | failed, failure, error, errored, rejected, declined, blocked, lost, expired |
| `waiting` | pending, waiting, queued, running, in progress, processing, scheduled, draft, new, open |
| `neutral` | 其他所有值 |

匹配时忽略大小写、`_` 和 `-`，因此 `IN_PROGRESS` 和 `in-progress` 都会归为 `waiting`。可为其他值添加 **Status tones**；添加的条目会覆盖该值的默认色调：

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

服务端会将每个值解析为对应色调，因此 Heym 与 Heym Work 显示相同的颜色。

## 链接按钮

`table` 可以把一列变成打开链接的按钮。请在节点属性中将 **Link column**（或 DSL 中的 `linkColumn`）设置为单元格包含 URL 的列，并可选设置 **Link button text**（`linkLabel`）。每个单元格都会变成一个在新标签页中打开其 URL 的按钮。没有按钮文本时，按钮只显示链接图标：

| 单元格值 | 打开 |
|------------|-------|
| `https://jira.example.com/browse/T-1` | 另一个网站（在新标签页中） |
| `/dashboards` | Heym 内部页面（在新标签页中） |

只有 `http://` 和 `https://` 地址以及以单个 `/` 开头的路径才会变成按钮。其他任何值，例如 `javascript:` 或 `//host`，仍显示为纯文本，空单元格不显示任何内容。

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

该按钮可与[行链接](../tabs/dashboard-tab.md#detail-pages)并存：点击按钮会在新标签页中打开其链接，点击行内其他任何位置仍会打开详情页。

## 详情页：`$page.record`

以 `?record=<value>` 打开的仪表盘会将该值作为 `$page.record` 运行每个组件的 Workflow。表格行链接可打开此类页面；参见[详情页](../tabs/dashboard-tab.md#detail-pages)。在未带记录打开的仪表盘以及表达式对话框中，`$page.record` 为 null。标签为 `page` 的节点优先级高于它。

可用它来获取该页面所针对的那条记录，例如在 [HTTP](./http-node.md) 节点中：

```
https://crm.example.com/api/customers?id=$page.record
```

`$page.record` 是所点击行的原始值本身（如 `V-1002`），而不是包含字段的对象。若要在 [DataTable](./datatable-node.md) 中查找该记录，请按该值筛选其记录列：使用 `find` 操作并设置筛选条件 `{"vendor_id": "$page.record"}`。像 `$page.record.id` 这样的路径不会解析出任何内容，因此由 AI 构建或微调的组件会去掉这些字段，直接读取 `$page.record`。

该值来自任何人都可以修改的 URL。仪表盘仅接受符合其记录格式的值（默认为字母、数字、`-`、`_` 和 `.`），但仍应将其视为不可信输入：请将其传递到节点会对值进行转义的位置，例如 HTTP 查询参数、[DataTable](./datatable-node.md) 或 ClickHouse 筛选值，切勿通过字符串拼接与它构造查询文本。无论谁打开页面，组件始终以仪表盘所有者的身份运行。

## 数据如何解析

1. 如果设置了 `dataPath`，节点会沿该点路径进入上游输出。
2. 否则它会查找数组：顶层列表、`data` 数组，或第一个值为列表的字段。
3. 直接来自 [Data Table](./datatable-node.md) 节点的行（`{id, data, created_at}`）在读取时会将各列置于顶层并与 `id` 并列，因此 `labelField`、`valueField` 和 `columns` 直接使用表自身的列名。
4. 对于 `table`，每一行使用 `columns`（或第一行的键）成为一行表格。设置了 `statusColumn` 时，Payload 还会携带该列中每个值的色调；设置了 `linkColumn` 时，还会携带链接列和按钮文本。
5. 对于 `numeric` 和 `gauge`，值来自第一行的 `valueField`（或第一个数值字段）。
6. 对于 `scatter`，每一行成为一个 `[xField, yField]` 点。
7. 对于 `text`，设置后消息取自第一行的 `valueField`，否则取自静态 `text` 配置（再否则取第一行的第一个字符串字段）。
8. 对于 `html`，当设置了模板时，标记就是 `html` 模板，否则取第一行的 `valueField`。与 `text` 不同，它绝不会回退到其他字符串字段。

## 示例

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

Gauge（单值 vs. 范围）：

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

Scatter（X/Y 点）：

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

Proportion（按占比拆分的单个条形 + 百分比图例）：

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

Area（填充式多系列趋势）：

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

Bar gauge（带数值的逐行渐变仪表）：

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

Text（静态 markdown 消息 — 无需上游行数据）：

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

Text（动态 — 消息字符串由上游生成，并通过 `valueField` 拉取）：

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

HTML（自定义卡片；值来自上游表达式）：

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

## AI Prompt 示例

使用 **AI** 生成 widget 时，类似以下的 Prompt 可以清晰地对应到每种类型：

- **Bar** — “以垂直柱状图展示最近 6 个月的月度收入，使用示例数据。”
- **Line** — “以折线图绘制最近 14 天的每日活跃用户数。”
- **Area** — “以面积图展示最近 24 小时的内存和 CPU 使用率，包含两个系列。使用示例数据。”
- **Pie** — “以饼图分解执行状态（success、error、cancelled）。”
- **Table** — “以可滚动表格展示执行次数排名前 10 的 Workflow，包含 name 和 runs 列。使用示例数据。”
- **Numeric** — “以单个 KPI 展示今日 Workflow 执行总数，单位为 'runs'。使用示例数据。”
- **Gauge** — “以仪表盘展示当前 CPU 使用率，范围 0 到 100 百分比。”
- **Scatter** — “以散点图绘制请求延迟与 Payload 大小的关系，使用示例数据。”
- **Proportion** — “以比例条展示我最常用的语言：Kotlin 49.64%、JavaScript 23.73%、TypeScript 11.64%、Java 8.92%、Python 6.06%。使用示例数据。”
- **Bar gauge** — “以条形仪表盘展示各卷（sda1 到 sda7）的可用磁盘空间，单位为 GB。使用示例数据。”
- **HTML**：“添加一个带渐变背景的 HTML 卡片，用进度条展示 86% 的发布就绪度，以及 14 项检查中 12 项通过。使用示例数据。”
- **Text** — “添加一个文本 widget，包含 markdown 清单（一项已勾选，两项未勾选），或按降序列出 5 个最新教程视频（5. 到 1.），附带 YouTube 链接——每行以显式编号开头（`5. Title`、`4. Title`、……）。”

## 相关

- [Dashboard tab](../tabs/dashboard-tab.md) — 构建和排列 widget
- [Output 节点](output-node.md) — 常规 Workflow 的终端节点
