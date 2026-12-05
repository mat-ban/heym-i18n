# Chart Output

**Chart Output** node е терминалният node на workflow за [dashboard widget](../tabs/dashboard-tab.md). Той взема редовете, произведени от upstream nodes, и ги превръща в стандартизиран chart payload, който dashboard-ът рендира.

## Преглед

| Свойство | Стойност |
|----------|-------|
| Входове | 1 |
| Изходи | 0 (терминален) |
| Изход | Стандартизиран chart payload |

Поставете този node **последен** в workflow за dashboard widget. За entity relationships node-ът преди него произвежда графов обект (вижте [Entity relationships](#entity-relationships-db)). Другите управлявани от данни диаграми използват масив от row objects, например:

```json
[
  { "month": "Jan", "revenue": 120 },
  { "month": "Feb", "revenue": 150 }
]
```

Когато разполагате само с примерни/демонстрационни данни (без реален източник), произведете тези редове с **Set** node, използвайки `$array(dict(...), dict(...))` — например `$array(dict(month="Jan", revenue=120), dict(month="Feb", revenue=150))`. **Не** използвайте `${...}` или чисти `{...}` object literals; Heym създава обекти само с `dict(key=value)`.

## Параметри

| Параметър | Тип | Описание |
|-----------|------|-------------|
| `label` | string | Идентификатор на node (camelCase) |
| `chartType` | string | `pie`, `bar`, `line`, `area`, `table`, `numeric`, `gauge`, `scatter`, `proportion`, `barGauge`, `gantt`, `erDiagram`, `text`, `html` или `hitl` |
| `orientation` | string | `vertical` или `horizontal` (само за bar charts) |
| `dataPath` | string | Dot path до масива с редове (или графов обект за `erDiagram`) във upstream изхода (напр. `data` или `result.items`). Оставете празно за автоматично откриване. |
| `labelField` | string | Ключ на ред, използван като категориен етикет (pie/bar/line) |
| `valueField` | string | Ключ на ред, използван като числова стойност (pie/bar/line/numeric/gauge) |
| `series` | array | Опционална дефиниция за multi-series `[{ "name": "Sent", "field": "sent" }]` за bar/line (замества `valueField`) |
| `columns` | array | Опционален списък с колони за `table` (по подразбиране — ключовете на първия ред) |
| `statusColumn` | string | Незадължителна колона за `table`, рендирана като цветни [чипове за статус](#status-chips). Трябва да е една от показаните колони. |
| `statusTones` | object | Незадължително съпоставяне от стойност на статус към тон (`success`, `attention`, `failure`, `waiting`, `neutral`) за стойности, които не са обхванати по подразбиране |
| `linkColumn` | string | Незадължителна колона на `table`, чиито клетки съдържат URL и се показват като [бутон за връзка](#link-buttons), който го отваря в нов раздел. Трябва да е една от показаните колони. |
| `linkLabel` | string | Незадължителен текст на бутона за връзка. Ако остане празно, бутонът показва само икона на връзка. |
| `xField` / `yField` | string | Ключове на ред за X и Y числовите оси (scatter) |
| `min` / `max` | number | Числов диапазон за `gauge` (по подразбиране `0` / `100`) |
| `unit` | string | Опционална единица, показвана до стойност на `numeric` или `gauge` |
| `text` | string | Статично markdown съобщение за `text` chart type (без изрази). Оставете празно и задайте `valueField`, за да рендирате динамично съобщение, извлечено от upstream данни. |
| `html` | string | HTML шаблон за `html` chart type. Изразите `$nodeLabel.field` се попълват както в [HTML output mapper](./html-output-mapper-node.md). Оставете празно и задайте `valueField`, за да покажете HTML, произведен upstream. |
| `title` | string | Опционално заглавие на chart |
| `hitlWorkflowId` | string | Само за `hitl`. Показва само прегледите на този Workflow. Ако остане празно, уиджетът показва всички прегледи. |
| `hitlNodeId` | string | Само за `hitl`. Ограничава `hitlWorkflowId` до една стъпка: Agent с човешки преглед или стъпка в Slack за одобрение, бутони или формуляр. |

### Изрази в настройките

`title`, `url`, `dataPath`, `labelField`, `valueField`, `xField`, `yField`, `min`, `max`, `unit`, `statusColumn`, `linkColumn` и `linkLabel` приемат `$` препратки, попълвани при изпълнение на widget-а, както и `html`. Например `"title": "Orders for $page.record"` на страница с детайли или `max` на gauge със стойност `$stats.target` от upstream Set node с име `stats`, който все още се чете като число. Текст, който не е препратка, като `$5` или `$PATH`, остава както е написан.

`text` е изключението: това е статично markdown съобщение и не приема изрази, защото чекбоксовете на text widget редактират него. За да покажете съобщение, изградено upstream, оставете `text` празно и задайте `valueField`.

## Типове диаграми

- **bar / line / area / pie** — категорийни charts, управлявани от `labelField` + `valueField` (или `series` за multi-series bar/line/area). `area` е запълнен trend chart.
- **table** — сурови редове, рендирани като scrollable таблица чрез `columns`. Една колона може да се рендира като [чипове за статус](#status-chips), а редовете могат да отварят [страница с детайли](../tabs/dashboard-tab.md#detail-pages).
- **numeric** — единична KPI стойност от първия ред, с опционална `unit`.
- **gauge** — единична стойност, показана спрямо диапазон `min`–`max` (напр. процент). Използва `valueField`.
- **scatter** — X/Y точки от `xField` и `yField` за correlation plots.
- **proportion** — единична хоризонтална лента, разделена на дялове с процентна легенда (напр. разбивка по езици). Използва `labelField` + `valueField`.
- **barGauge** — един хоризонтален gauge на ред с градиент от червено към зелено и стойност (напр. свободно дисково пространство). Използва `labelField` + `valueField`, опционални `unit` и `max` (по подразбиране — най-голямата стойност в реда).
- **gantt** — графици на задачи с дати, напредък и зависимости; вижте [Gantt графици](#gantt-schedules).
- **erDiagram** — обекти на база данни, полета, ключове и връзки; вижте [Entity relationships](#entity-relationships-db).
- **text** — markdown съобщение (напр. статусна бележка като "Last execution at 19:47"). Поставете markdown-а в `text` за статично съобщение или оставете `text` празно и задайте `valueField`, за да рендирате низ, произведен upstream. Поддържа заглавия, bold/italic, [списъци](../nodes/chart-output-node.md#interactive-task-lists), връзки и inline code.
- **html**: Ваш собствен HTML, CSS и JavaScript, рендирани в sandboxed frame; вижте [HTML уиджети](#html-widgets).
- **hitl** — карусел с Вашите чакащи human reviews. Хедърът показва `1/n pending`; лявата стрелка е деактивирана на първата карта, а дясната — на последната. Името на workflow-а отваря това изпълнение на canvas-а. **Approve**, **Request changes** и **Reject** го разрешават, а иконата за история до заглавието на widget-а отваря това изпълнение в history dialog-а на същата страница. Този chart type игнорира upstream редовете, така че workflow-ът на widget-а е само Chart Output node. Всеки влязъл в профила си човек вижда reviews по workflow-ите, които притежава. Изберете **Workflow** (и **Select agent**, когато има няколко стъпки за преглед) в свойствата на възела или в настройките на уиджета, за да се показват вместо това прегледите на този Workflow, на всеки, който може да го отвори; вижте [HITL уиджети](../tabs/dashboard-tab.md#hitl-widgets).

### Gantt графици

Изберете **Gantt** (`gantt`) за графици на проекти и времеви линии на задачи. Задайте `dataPath` към масива със задачи, като например `tasks`. Редовете използват фиксирани имена на полета:

```json
{
  "tasks": [
    { "id": "design", "label": "Design", "start": "2026-10-01", "end": "2026-10-05", "progress": 100 },
    { "id": "build", "label": "Build", "start": "2026-10-05", "end": "2026-10-14", "progress": 40, "dependencies": ["design"] }
  ]
}
```

`start` и `end` приемат ISO дати или datetimes. Стойности без часова зона използват UTC; отместванията на часовата зона се преобразуват в UTC. `end` трябва да бъде на или след `start`. `progress` е незадължителен (0–100, по подразбиране 0); `dependencies` съдържа идентификатори на съществуващи задачи. Идентификаторите трябва да са уникални. Задръжте курсора над задача, за да видите пълните дати, напредъка и зависимостите. Големите диаграми се превъртат вътре в widget-а. Приемат се най-много 500 задачи.

За примерни данни Set съпоставяне с име `tasks` може да използва `$array(dict(id="design", label="Design", start="2026-10-01", end="2026-10-05", progress=60))`. Свържете го към Chart Output с `chartType: "gantt"` и `dataPath: "tasks"`. Съпоставете изходните колони към тези фиксирани имена чрез Set node; `labelField` и `valueField` не се използват.

### Entity relationships (DB)

Изберете **Entity relationships (DB)** (`erDiagram`) за схеми на бази данни и връзки между същности. Задайте `dataPath` към графов **обект**, като например `graph`, съдържащ и двата масива:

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

Полетата имат `name`, незадължителен `type` и незадължителен `key` (`PK`, `FK`, `PK/FK` или празно). Релациите реферират съществуващи идентификатори на същности; незадължителните `sourceField` и `targetField` закотвят връзката към посочените полета. `cardinality` приема `one-to-one`, `one-to-many` (по подразбиране), `many-to-one` или `many-to-many`. Идентификаторите на същности и имената на полета във всяка същност трябва да са уникални. Приемат се най-много 100 същности, 100 полета на същност и 500 релации.

С помощта на Set node конструирайте `graph` чрез `$dict(entities=array(dict(...)), relations=array(dict(...)))`; използвайте `chartType: "erDiagram"` и `dataPath: "graph"`. Това е визуализация на предоставената схема; тя не проверява автоматично активна база данни.

И двата типа се появяват в **Добавяне на widget** с предварителен преглед и в селектора на тип диаграма на node-а върху платното. Heym Work може да предложи тези типове, когато описвате график или схема на база данни, чертаейки визуализации на предложените задачи или същности, преди да създадете страницата.

### Интерактивни списъци със задачи

Използвайте GitHub-flavored markdown синтаксис за task list в статичното поле `text`:

```markdown
- [x] Option 1
- [ ] Option 2
- [ ] Option 3
```

В [Dashboard](../tabs/dashboard-tab.md) чекбоксовете се рендират като кликаеми контроли (съвместими с тъмен и светъл режим). Превключването на чекбокс обновява полето `text` на workflow-а на widget-а (на страница с детайли — контролния списък на този запис) и се запазва след презареждане.

**Inline редактиране:** щракнете двукратно върху етикета на task item, за да го редактирате на място. Натиснете Enter или щракнете извън него, за да запазите; натиснете Escape, за да отмените. Изчистете етикета напълно, за да премахнете този item от списъка.

**Връзки в task items:** когато етикетът съдържа markdown връзка (`[title](url)`), щракването върху връзката отваря URL-а, без да превключва чекбокса. Щракнете другаде върху реда, за да превключите.

**Само статичен текст:** интерактивността изисква GFM task list синтаксис (`- [ ]` / `- [x]`). Обикновените динамични статусни съобщения без task items остават read-only. На dashboard-а, отворен без запис, когато markdown-ът идва от `valueField`, първото превключване го копира в статичното поле `text`, така че промените да се запазят.

**На страница с детайли:** на dashboard, отворен със запис (вижте [Страници с детайли](#detail-pages-pagerecord)), отметките и редакциите се запазват само за този запис. Първата отметка за запис започва от това, което страницата му показва, включително отметките, вече запазени в `text`; след това записът показва собствения си контролен списък вместо изчисления markdown, независимо дали той е идвал от `text`, или от `valueField`. Полетата `text` и `valueField` на workflow-а не се променят, така че dashboard-ът без запис и всеки друг запис запазват това, което показват. Запис, който никой още не е отметнал, показва същото като преди.

Heym пази тези контролни списъци на Chart Output node като `recordData`, по един запис на запис (`{"ACME-1": {"text": "- [x] Call"}}`). Само отметките и редакциите на чекбоксове го записват: запазване от canvas, AI fine-tune, revert или Edit History запазват съхранената стойност, а workflow-ът, който AI чете, го пропуска.

### Номерирани списъци

Text widgets визуализират markdown с **запазени изрични номера на редове**. Поставете префикс на всеки ред с номера, който искате да бъде показан (напр. `9.`, `8.`, `7.`). Heym не преномерира редовете вместо Вас.

**Защо изрични номера?** Стандартните markdown подредени списъци (`1.`, `2.`, `3.`) се превръщат в HTML `<ol>` списъци, които броят само **нагоре** от първото число. Списък, написан като `9.` / `8.` / `7.`, ще се покаже като `9`, `10`, `11` в обикновен markdown renderer. Поставянето на префикс с желания номер на всеки ред предотвратява това.

**Низходящи списъци (напр. най-новите първи):** изградете markdown в workflow цикъл и изчислете номера за показване за всеки елемент:

```
${loop.total - loop.index}. [${item.title}](https://example.com/watch?v=${item.id})
```

Типичен модел:

1. Извлечете или изградете масив от елементи (напр. HTTP → `body.videos`).
2. [Loop](./loop-node.md) върху масива; вътре в тялото използвайте [Variable](./variable-node.md) с `.add()`, за да добавите един номериран ред за всяка итерация.
3. След **done** клона на цикъла, [Set](./set-node.md) `join("\n")` върху натрупания масив (или еквивалент) в единен markdown низ.
4. Насочете **Chart Output** `valueField` към този низ (или задайте статичен `text`).

Примерен израз за ред вътре в цикъла (етикет `processVideos`, елементи с `title` и `id`):

```
$processVideos.total - $processVideos.index + ". [" + $processVideos.item.title + "](https://www.youtube.com/watch?v=" + $processVideos.item.id + ")"
```

Получен markdown:

```markdown
9. [Latest video](https://www.youtube.com/watch?v=abc)
8. [Previous video](https://www.youtube.com/watch?v=def)
1. [Oldest video](https://www.youtube.com/watch?v=xyz)
```

За прост възходящ списък, започващ от 1, или поставете префикс на всеки ред (`1.`, `2.`, `3.`), или използвайте цикъл с `$loop.index + 1`. Използвайте [bullet lists](#interactive-task-lists) (`- item`), когато не се нуждаете от номера.

## HTML уиджети

Изберете **HTML** (`html`) за карта, която не се рисува от друг chart type. Поставете разметката в `html`. Изразите `$nodeLabel.field` в нея се разрешават точно както в node [HTML output mapper](./html-output-mapper-node.md), така че шаблонът се премества между страница и widget без промени. За да покажете HTML, изграден upstream, като отговора на [LLM](./llm-node.md) node, оставете `html` празно и задайте `valueField` (с `dataPath`, когато редовете са вложени).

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

### Action output

Първоначалният HTML Chart Output има една **Action** връзка отдясно. Свържете я с първата стъпка, която трябва да се изпълни, когато някой взаимодейства с картата. Chart Output nodes, достигнати през този клон, трябва да използват HTML типа и да завършват пътищата си.

За карта с етикет `colorChanger` свържете **Action → Switch**. Свържете случая `color_change` с **HTTP → Chart Output (HTML)**, а случая `redraw` директно със собствения му HTML Chart Output. В HTML шаблона изпратете събитието от click handler-а на бутона си.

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

- `message` е текст по Ваш избор, до 1 024 знака. Поставете **Switch** веднага след Action връзката и използвайте `$colorChanger.message`, за да насочвате съобщения като `color_change` и `redraw` по собствените им пътища.
- `data` може да бъде обект, масив, низ, число, boolean или `null`. Четете го като `$colorChanger.data` или използвайте `$colorChanger.data.color` за свойство. Извикайте `window.heym.action(null, data)`, за да изпратите само данни. Сървърът приема до 64 KiB JSON данни.
- Node [HTTP](./http-node.md) изпълнява заявката на сървъра с удостоверенията на workflow. HTML Chart Output може да покаже отговора чрез `$request.body`, ако HTTP node е с име `request`. Бутоните във върнатия HTML изпращат събития обратно към Action връзката на първоначалния chart. Клон, който не връща HTML, оставя картата както е била.

В JSON на workflow задайте `sourceHandle` на реброто, излизащо от първоначалния HTML node.

```json
{
  "id": "color-action",
  "source": "colorChanger",
  "sourceHandle": "action",
  "target": "typeSwitch"
}
```

Action клонът стартира само при действие. Отварянето или презареждането на dashboard-а изпълнява първоначалния render. Всяко действие стартира ново изпълнение, използвайки достъпа до workflow на собственика на dashboard-а. Отговорът на действието се показва на зрителя, който го е изпратил. На страница с детайли клонът получава и `$page.record`. Третирайте съобщението и данните като вход от зрителя.

### Sandbox

Dashboard-ът показва HTML в `<iframe sandbox="allow-scripts">` със собствен Content Security Policy. Съдържанието на widget-а може да идва от данни, контролирани от някой друг, като ред от таблица, HTTP отговор или отговор на LLM, така че frame-ът го държи далеч от човека, който разглежда dashboard-а:

| Работи | Блокирано |
|-------|---------|
| Inline `<style>`, `<script>` и SVG | Бисквитките, localStorage и сесията на Heym: frame-ът има непрозрачен origin |
| Стилове, скриптове, изображения и шрифтове чрез `https:` и `data:` URL адреси | `fetch`, XHR, WebSocket, EventSource и beacons |
| Връзки, които се отварят в нов раздел (само http(s) URL адреси и пътища в Heym) | Формуляри, popups, диалози, изтегляния и навигация в раздела на Heym |
| Анимации и таймери | Вложени frames, workers, plugins и `<base>` |

Frame-ът получава началните си стойности чрез изрази като `$stats.open`. [Action клон](#action-output) може да предостави обновен HTML след взаимодействие в Heym dashboard-а. Frame-ът следва светлата или тъмната тема на dashboard-а чрез `color-scheme`, има прозрачен фон и се превърта, когато съдържанието е по-високо от widget-а. Същите sandbox правила се прилагат и на страниците на [Heym Work](../reference/heym-work.md).

## Чипове за статус

Една `table` може да показва една колона като цветни чипове. Задайте **Status column** в свойствата на възела (или `statusColumn` в DSL) на име на колона. Всяка стойност получава един от пет тона, а често срещаните думи получават тон без допълнителна конфигурация:

| Тон | Думи по подразбиране |
|------|---------------|
| `success` | success, successful, succeeded, done, complete, completed, approved, active, ok, paid, passed, healthy, resolved, won, delivered, published |
| `attention` | warning, attention, review, needs review, at risk, partial, degraded, overdue, unpaid, expiring |
| `failure` | failed, failure, error, errored, rejected, declined, blocked, lost, expired |
| `waiting` | pending, waiting, queued, running, in progress, processing, scheduled, draft, new, open |
| `neutral` | всичко останало |

Сравняването игнорира главни/малки букви, `_` и `-`, така че `IN_PROGRESS` и `in-progress` са `waiting`. Добавете **Status tones** за други стойности; записът презаписва стойността по подразбиране за тази стойност:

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

Сървърът преобразува всяка стойност до нейния тон, така че Heym и Heym Work показват едни и същи цветове.

## Бутони за връзки

Една `table` може да превърне колона в бутони, които отварят връзка. Задайте **Link column** в свойствата на възела (или `linkColumn` в DSL) на колона, чиито клетки съдържат URL, и по желание **Link button text** (`linkLabel`). Всяка клетка се превръща в бутон, който отваря своя URL в нов раздел. Без текст на бутона той показва само икона на връзка:

| Стойност на клетката | Отваря |
|------------|-------|
| `https://jira.example.com/browse/T-1` | Друг сайт, в нов раздел |
| `/dashboards` | Страница в Heym, в нов раздел |

Само адресите с `http://` и `https://` и пътищата, започващи с единичен `/`, стават бутони. Всяка друга стойност, например `javascript:` или `//host`, остава обикновен текст, а празна клетка не показва нищо.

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

Бутонът работи заедно с [връзка на ред](../tabs/dashboard-tab.md#detail-pages): щракването върху бутона отваря връзката му в нов раздел, а щракването другаде по реда продължава да отваря страницата с подробности.

## Страници с детайли: `$page.record`

Табло, отворено с `?record=<value>`, изпълнява всеки Workflow на уиджет с тази стойност като `$page.record`. Връзка в ред от таблица отваря такава страница; вижте [Страници с детайли](../tabs/dashboard-tab.md#detail-pages). В табло, отворено без запис, както и в диалога за изрази, `$page.record` е null. Възел с етикет `page` има предимство пред него.

Използвайте го, за да извлечете конкретния запис, за който се отнася страницата, например във възел [HTTP](./http-node.md):

```
https://crm.example.com/api/customers?id=$page.record
```

`$page.record` е самата стойност на щракнатия ред, като `V-1002`, а не обект с полета. За да намерите този запис в [DataTable](./datatable-node.md), филтрирайте колоната за запис по стойността: операция `find` с филтър `{"vendor_id": "$page.record"}`. Път като `$page.record.id` не връща нищо, така че уиджет, създаден или настроен от AI, премахва тези полета и вместо това чете `$page.record`.

Стойността идва от URL адрес, който всеки може да редактира. Таблото приема само стойности във формата за запис (букви, цифри, `-`, `_` и `.` по подразбиране), но въпреки това я третирайте като ненадежден вход: подавайте я там, където възелът ескейпва стойностите, като HTTP query параметър или стойност на филтър в [DataTable](./datatable-node.md) или ClickHouse, и никога не сглобявайте текст на заявка чрез конкатенация на низове с нея. Уиджетите все така се изпълняват от името на собственика на таблото, независимо кой отваря страницата.

## Как се разрешават данните

1. Ако `dataPath` е зададен, node следва този dot path в upstream изхода.
2. В противен случай търси масив: списък на най-горно ниво, масив `data` или първото поле със стойност списък.
3. Редове директно от възел [Data Table](./datatable-node.md) (`{id, data, created_at}`) се четат с техните колони на най-горно ниво до `id`, така че `labelField`, `valueField` и `columns` назовават собствените колони на таблицата.
4. За `table`, всеки ред става ред в таблицата, използвайки `columns` (или ключовете на първия ред). Със `statusColumn` Payload-ът пренася и тона на всяка стойност в тази колона, а с `linkColumn` носи колоната за връзка и текста на бутона.
5. За `numeric` и `gauge`, стойността идва от `valueField` на първия ред (или първото числово поле).
6. За `scatter`, всеки ред става точка `[xField, yField]`.
7. За `text`, съобщението се взема от `valueField` на първия ред, когато е зададено, в противен случай от статичната конфигурация `text` (в противен случай първото поле от тип низ на първия ред).
8. За `html`, разметката е шаблонът `html`, когато е зададен, в противен случай `valueField` на първия ред. За разлика от `text`, той никога не се връща към друго поле от тип низ.

## Пример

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

Gauge (единична стойност спрямо диапазон):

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

Scatter (X/Y точки):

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

Proportion (една лента, разделена по дял + легенда с проценти):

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

Area (запълнена тенденция с множество серии):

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

Bar gauge (gradient gauge за всеки ред със стойности):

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

Text (статично markdown съобщение — не са необходими upstream редове):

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

Text (динамично — низът на съобщението се създава upstream и се извлича чрез `valueField`):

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

HTML (персонализирана карта; стойностите идват от upstream изрази):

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

## Примерни AI prompt-ове

Когато генерирате widget с **AI**, prompt-ове като тези съответстват точно на всеки тип:

- **Bar** — „Покажи месечния приход за последните 6 месеца като вертикална bar диаграма с примерни данни."
- **Line** — „Начертай дневно активните потребители за последните 14 дни като line диаграма."
- **Area** — „Покажи използването на памет и CPU за последните 24 часа като area диаграма с две серии. Използвай примерни данни."
- **Pie** — „Разбий статуса на изпълнение (success, error, cancelled) като pie диаграма."
- **Table** — „Покажи топ 10 workflows по брой изпълнения като таблица с възможност за скролване с колони name и runs. Използвай примерни данни."
- **Numeric** — „Покажи общия брой изпълнения на workflows за днес като единичен KPI с единица 'runs'. Използвай примерни данни."
- **Gauge** — „Покажи текущото използване на CPU като gauge от 0 до 100 процента."
- **Scatter** — „Начертай латентността на заявките спрямо размера на payload като scatter диаграма с примерни данни."
- **Proportion** — „Покажи най-използваните ми езици като proportion bar: Kotlin 49.64%, JavaScript 23.73%, TypeScript 11.64%, Java 8.92%, Python 6.06%. Използвай примерни данни."
- **Bar gauge** — „Покажи свободното дисково пространство за всеки том (sda1 до sda7) като bar gauge в GB. Използвай примерни данни."
- **HTML**: „Добави HTML карта с градиентен фон, която показва готовността за release като 86% с лента за напредък и 12 от 14 успешни проверки. Използвай примерни данни."
- **Text** — „Добави text widget с markdown checklist (един отметнат елемент, два неотметнати) или изброй 5-те най-нови tutorial видеа в низходящ ред (от 5. към 1.) с YouTube връзки — постави явен номер в началото на всеки ред (`5. Title`, `4. Title`, …)."

## Свързани

- [Dashboard tab](../tabs/dashboard-tab.md) — създаване и подреждане на widgets
- [Output node](output-node.md) — терминален node за обикновени workflows
