# 차트 출력

**Chart Output** 노드는 [dashboard widget](../tabs/dashboard-tab.md) Workflow의 종단 노드입니다. 상위 노드에서 생성된 행(row)을 받아 dashboard가 렌더링하는 표준화된 차트 Payload로 변환합니다.

## 개요

| 속성 | 값 |
|----------|-------|
| 입력 | 1 |
| 출력 | 0 (종단) |
| Output | 표준화된 차트 Payload |

이 노드는 dashboard-widget Workflow에서 **마지막**에 배치하십시오. 엔티티 관계의 경우 바로 앞 노드는 그래프 객체를 생성합니다([Entity relationships](#entity-relationships-db) 참조). 기타 데이터 기반 차트는 다음과 같이 행 객체의 배열을 사용합니다.

```json
[
  { "month": "Jan", "revenue": 120 },
  { "month": "Feb", "revenue": 150 }
]
```

예제/샘플 데이터만 있고 실제 소스가 없는 경우, **Set** 노드에서 `$array(dict(...), dict(...))`를 사용하여 이 행들을 생성하십시오. 예를 들어 `$array(dict(month="Jan", revenue=120), dict(month="Feb", revenue=150))`와 같습니다. `${...}` 또는 순수 `{...}` 객체 리터럴은 사용하지 **마십시오**. Heym은 `dict(key=value)`로만 객체를 생성합니다.

## 파라미터

| 파라미터 | 타입 | 설명 |
|-----------|------|-------------|
| `label` | string | 노드 식별자 (camelCase) |
| `chartType` | string | `pie`, `bar`, `line`, `area`, `table`, `numeric`, `gauge`, `scatter`, `proportion`, `barGauge`, `gantt`, `erDiagram`, `text`, `html` 또는 `hitl` |
| `orientation` | string | `vertical` 또는 `horizontal` (bar 차트 전용) |
| `dataPath` | string | 상위 출력 내부의 행 배열(또는 `erDiagram`용 그래프 객체)에 대한 점 표기법 경로 (예: `data` 또는 `result.items`). 비워 두면 자동 감지합니다. |
| `labelField` | string | 카테고리 레이블로 사용되는 행 키 (pie/bar/line) |
| `valueField` | string | 숫자 값으로 사용되는 행 키 (pie/bar/line/numeric/gauge) |
| `series` | array | bar/line용 선택적 다중 시리즈 정의 `[{ "name": "Sent", "field": "sent" }]` (`valueField`를 재정의함) |
| `columns` | array | `table`용 선택적 열 목록 (기본값은 첫 번째 행의 키) |
| `statusColumn` | string | 색상이 지정된 [상태 칩](#status-chips)으로 렌더링되는 선택적 `table` 열입니다. 표시된 열 중 하나여야 합니다. |
| `statusTones` | object | 기본값으로 처리되지 않는 값에 대해 상태 값을 톤(`success`, `attention`, `failure`, `waiting`, `neutral`)에 매핑하는 선택적 객체 |
| `linkColumn` | string | 셀에 URL이 들어 있는 선택적 `table` 열로, 새 탭에서 여는 [링크 버튼](#link-buttons)으로 표시됩니다. 표시되는 열 중 하나여야 합니다. |
| `linkLabel` | string | 링크 버튼의 선택적 텍스트입니다. 비워 두면 버튼에 링크 아이콘만 표시됩니다. |
| `xField` / `yField` | string | X 및 Y 숫자 축에 대한 행 키 (scatter) |
| `min` / `max` | number | `gauge`의 숫자 범위 (기본값 `0` / `100`) |
| `unit` | string | `numeric` 또는 `gauge` 값 옆에 표시되는 선택적 단위 |
| `text` | string | `text` 차트 타입용 정적 markdown 메시지입니다(표현식 미사용). 비워 두고 `valueField`를 설정하면 상위 데이터에서 가져온 동적 메시지를 렌더링합니다. |
| `html` | string | `html` 차트 타입용 HTML 템플릿입니다. `$nodeLabel.field` 표현식은 [HTML 출력 매퍼](./html-output-mapper-node.md)에서와 같이 채워집니다. 비워 두고 `valueField`를 설정하면 상위에서 생성된 HTML을 표시합니다. |
| `title` | string | 선택적 차트 제목 |
| `hitlWorkflowId` | string | `hitl` 전용입니다. 이 Workflow의 리뷰만 표시합니다. 비워 두면 위젯이 모든 리뷰를 표시합니다. |
| `hitlNodeId` | string | `hitl` 전용입니다. `hitlWorkflowId`를 하나의 단계로 좁힙니다. 사람 리뷰가 있는 Agent 또는 Slack 승인, 버튼, 양식 단계입니다. |

### 설정의 표현식

`title`, `url`, `dataPath`, `labelField`, `valueField`, `xField`, `yField`, `min`, `max`, `unit`, `statusColumn`, `linkColumn`, `linkLabel`은 `$` 참조를 허용하며, 위젯이 실행될 때 `html`과 마찬가지로 채워집니다. 예를 들어 상세 페이지의 `"title": "Orders for $page.record"`, 또는 `stats`라는 이름의 상위 Set 노드에서 가져온 게이지 `max` 값 `$stats.target`은 여전히 숫자로 읽힙니다. `$5`나 `$PATH`처럼 참조가 아닌 텍스트는 작성된 그대로 유지됩니다.

`text`는 예외입니다. 정적 markdown 메시지이며 텍스트 위젯의 체크박스가 이를 편집하므로 표현식을 받지 않습니다. 상위에서 생성된 메시지를 표시하려면 `text`를 비워 두고 `valueField`를 설정하십시오.

## 차트 타입

- **bar / line / area / pie** — `labelField` + `valueField` (또는 다중 시리즈 bar/line/area의 경우 `series`)로 구동되는 카테고리형 차트입니다. `area`는 채워진 추세 차트입니다.
- **table** — `columns`를 사용하여 스크롤 가능한 테이블로 렌더링되는 원시 행입니다. 하나의 열을 [상태 칩](#status-chips)으로 렌더링할 수 있으며, 행을 클릭해 [상세 페이지](../tabs/dashboard-tab.md#detail-pages)를 열 수 있습니다.
- **numeric** — 첫 번째 행에서 가져온 단일 KPI 값이며, 선택적 `unit`을 포함합니다.
- **gauge** — `min`–`max` 범위에 대해 표시되는 단일 값입니다 (예: 백분율). `valueField`를 사용합니다.
- **scatter** — 상관관계 플롯을 위한 `xField` 및 `yField`의 X/Y 포인트입니다.
- **proportion** — 백분율 범례와 함께 지분으로 분할된 단일 수평 막대입니다 (예: 언어별 분포). `labelField` + `valueField`를 사용합니다.
- **barGauge** — 빨강→초록 그라디언트와 값을 가진 행당 하나의 수평 게이지입니다 (예: 여유 디스크 공간). `labelField` + `valueField`를 사용하며, 선택적 `unit` 및 `max` (기본값은 가장 큰 행 값)를 지원합니다.
- **gantt** — 날짜, 진행 상황 및 종속성이 포함된 작업 일정. [Gantt 일정](#gantt-schedules) 참조.
- **erDiagram** — 데이터베이스 엔티티, 필드, 키 및 관계. [Entity relationships](#entity-relationships-db) 참조.
- **text** — markdown 메시지입니다 (예: "Last execution at 19:47"과 같은 상태 메모). 정적 메시지의 경우 `text`에 markdown을 넣거나, `text`를 비워 두고 `valueField`를 설정하여 상위에서 생성된 문자열을 렌더링합니다. 제목, 굵게/기울임, [목록](../nodes/chart-output-node.md#interactive-task-lists), 링크, 인라인 코드를 지원합니다.
- **html**: 직접 작성한 HTML, CSS, JavaScript를 샌드박스 처리된 프레임에서 렌더링합니다. [HTML 위젯](#html-widgets) 참조.
- **hitl** — 대기 중인 사람의 리뷰를 보여주는 캐러셀입니다. 헤더에는 `1/n pending`이 표시되며, 첫 번째 카드에서는 왼쪽 화살표가, 마지막 카드에서는 오른쪽 화살표가 비활성화됩니다. Workflow 이름을 클릭하면 캔버스에서 해당 실행이 열립니다. **Approve**, **Request changes**, **Reject**로 리뷰를 처리할 수 있으며, 위젯 제목 옆의 기록 아이콘을 클릭하면 같은 페이지의 기록 대화상자에서 해당 실행이 열립니다. 이 차트 타입은 상위 행을 무시하므로, 위젯 Workflow는 Chart Output 노드만으로 구성됩니다. 로그인한 각 사용자는 자신이 소유한 Workflow의 리뷰를 봅니다. 노드 속성 또는 위젯 설정에서 **Workflow**(리뷰 단계가 여러 개이면 **Select agent**도)를 선택하면, 대신 해당 Workflow의 리뷰가 그 Workflow를 열 수 있는 모든 사용자에게 표시됩니다. [HITL 위젯](../tabs/dashboard-tab.md#hitl-widgets)을 참조하세요.

### Gantt 일정

프로젝트 일정 및 작업 타임라인에는 **Gantt**(`gantt`)를 선택하십시오. `dataPath`를 `tasks`와 같은 작업 배열로 설정합니다. 행은 고정된 필드 이름을 사용합니다.

```json
{
  "tasks": [
    { "id": "design", "label": "Design", "start": "2026-10-01", "end": "2026-10-05", "progress": 100 },
    { "id": "build", "label": "Build", "start": "2026-10-05", "end": "2026-10-14", "progress": 40, "dependencies": ["design"] }
  ]
}
```

`start` 및 `end`는 ISO 날짜 또는 datetime을 허용합니다. 표준 시간대가 없는 값은 UTC를 사용하며 표준 시간대 오프셋은 UTC로 변환됩니다. `end`는 `start`와 같거나 이후여야 합니다. `progress`는 선택 사항입니다(0–100, 기본값 0). `dependencies`에는 기존 작업 ID가 포함됩니다. ID는 고유해야 합니다. 작업 위로 마우스를 가져가면 전체 날짜, 진행 상황 및 종속성을 확인할 수 있습니다. 큰 차트는 위젯 내부에서 스크롤됩니다. 최대 500개의 작업이 허용됩니다.

샘플 데이터의 경우 `tasks`라는 Set 매핑에서 `$array(dict(id="design", label="Design", start="2026-10-01", end="2026-10-05", progress=60))`를 사용할 수 있습니다. 이를 `chartType: "gantt"` 및 `dataPath: "tasks"`로 Chart Output에 연결합니다. Set 노드를 사용하여 소스 열을 이러한 고정된 이름으로 매핑합니다. `labelField` 및 `valueField`는 사용되지 않습니다.

### Entity relationships (DB)

데이터베이스 스키마 및 엔티티 연결에는 **Entity relationships (DB)**(`erDiagram`)를 선택하십시오. `dataPath`를 두 배열이 모두 포함된 `graph`와 같은 그래프 **객체**로 설정합니다.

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

필드에는 `name`, 선택적 `type` 및 선택적 `key`(`PK`, `FK`, `PK/FK` 또는 빈 값)가 있습니다. 관계는 기존 엔티티 ID를 참조하며 선택적 `sourceField` 및 `targetField`가 명명된 필드에 연결을 고정합니다. `cardinality`는 `one-to-one`, `one-to-many`(기본값), `many-to-one` 또는 `many-to-many`를 허용합니다. 엔티티 ID 및 각 엔티티 내의 필드 이름은 고유해야 합니다. 최대 100개의 엔티티, 엔티티당 100개의 필드 및 500개의 관계가 허용됩니다.

Set 노드를 사용하여 `$dict(entities=array(dict(...)), relations=array(dict(...)))`로 `graph`를 구성합니다. `chartType: "erDiagram"` 및 `dataPath: "graph"`를 사용하십시오. 이는 제공된 스키마의 시각화이며 라이브 데이터베이스를 자동으로 검사하지 않습니다.

두 유형 모두 미리보기와 함께 **위젯 추가** 및 캔버스 노드의 차트 유형 선택기에 나타납니다. Heym Work는 일정이나 데이터베이스 스키마를 설명할 때 이러한 유형을 제안하고 페이지를 작성하기 전에 제안된 작업이나 엔티티의 미리보기를 그릴 수 있습니다.

### 대화형 작업 목록

정적 `text` 필드에서 GitHub-flavored markdown 작업 목록 구문을 사용하십시오.

```markdown
- [x] Option 1
- [ ] Option 2
- [ ] Option 3
```

[Dashboard](../tabs/dashboard-tab.md)에서 체크박스는 클릭 가능한 컨트롤로 렌더링됩니다 (다크 및 라이트 모드 모두 지원). 체크박스를 토글하면 위젯 Workflow의 `text` 필드(상세 페이지에서는 해당 레코드의 체크리스트)가 업데이트되며 새로고침 후에도 유지됩니다.

**인라인 편집:** 작업 항목의 레이블을 더블클릭하면 해당 위치에서 편집할 수 있습니다. Enter를 누르거나 다른 곳을 클릭하면 저장되고, Escape를 누르면 취소됩니다. 레이블을 완전히 지우면 목록에서 해당 항목이 제거됩니다.

**작업 항목 내 링크:** 레이블에 markdown 링크(`[title](url)`)가 포함된 경우, 링크를 클릭하면 체크박스를 토글하지 않고 URL이 열립니다. 행의 다른 곳을 클릭하면 토글됩니다.

**정적 텍스트 전용:** 대화형 기능을 사용하려면 GFM 작업 목록 구문(`- [ ]` / `- [x]`)이 필요합니다. 작업 항목이 없는 일반 동적 상태 메시지는 읽기 전용으로 유지됩니다. 레코드 없이 연 dashboard에서 markdown이 `valueField`에서 오는 경우, 첫 번째 토글 시 해당 내용이 정적 `text` 필드로 복사되어 변경 사항이 유지됩니다.

**상세 페이지에서:** 레코드와 함께 연 dashboard에서는([상세 페이지](#detail-pages-pagerecord) 참조) 체크와 편집이 해당 레코드에만 저장됩니다. 레코드에 대한 첫 번째 체크는 `text`에 이미 저장된 체크를 포함하여 해당 페이지가 표시하는 내용에서 시작됩니다. 그 후에는 `text` 또는 `valueField` 중 어디에서 왔든 계산된 markdown 대신 레코드 자체의 체크리스트가 표시됩니다. Workflow의 `text`와 `valueField`는 변경되지 않으므로, 레코드 없이 연 dashboard와 다른 모든 레코드는 표시 내용을 유지합니다. 아직 아무도 체크하지 않은 레코드는 이전과 동일하게 표시됩니다.

Heym은 이러한 체크리스트를 Chart Output 노드에 `recordData`로 보관하며, 레코드마다 항목이 하나입니다(`{"ACME-1": {"text": "- [x] Call"}}`). 체크박스 체크와 편집만 이를 기록합니다. 캔버스에서의 저장, AI 미세 조정, 되돌리기 또는 편집 기록은 저장된 값을 유지하며, AI가 읽는 Workflow에서는 이를 제외합니다.

### 번호 매기기 목록

텍스트 위젯은 **명시적 줄 번호가 보존된** 상태로 markdown을 렌더링합니다. 표시하려는 번호를 각 줄 앞에 붙이십시오(예: `9.`, `8.`, `7.`). Heym은 줄 번호를 자동으로 다시 매기지 않습니다.

**왜 명시적 번호를 사용해야 합니까?** 표준 markdown 순서 목록(`1.`, `2.`, `3.`)은 HTML `<ol>` 목록으로 변환되며, 이는 첫 번째 번호부터 **오름차순**으로만 카운트합니다. `9.` / `8.` / `7.`로 작성된 목록은 일반적인 markdown 렌더러에서 `9`, `10`, `11`로 표시됩니다. 각 줄 앞에 의도한 번호를 붙이면 이러한 문제를 피할 수 있습니다.

**내림차순 목록(예: 최신순):** Workflow Loop에서 markdown을 생성하고 항목별로 표시 번호를 계산하십시오:

```
${loop.total - loop.index}. [${item.title}](https://example.com/watch?v=${item.id})
```

일반적인 패턴:

1. 항목 배열을 가져오거나 생성합니다(예: HTTP → `body.videos`).
2. 배열에 대해 [Loop](./loop-node.md)를 실행하고, body 내부에서 [Variable](./variable-node.md)과 `.add()`를 사용하여 반복마다 번호가 매겨진 줄을 하나씩 추가합니다.
3. Loop의 **done** 분기 이후, 누적된 배열에 `join("\n")`을 적용하여(또는 동등한 방법으로) 단일 markdown 문자열로 [Set](./set-node.md)합니다.
4. **Chart Output**의 `valueField`를 해당 문자열로 지정합니다(또는 정적 `text`를 설정합니다).

Loop 내부의 예시 줄 표현식(레이블 `processVideos`, `title`과 `id`를 가진 항목):

```
$processVideos.total - $processVideos.index + ". [" + $processVideos.item.title + "](https://www.youtube.com/watch?v=" + $processVideos.item.id + ")"
```

결과 markdown:

```markdown
9. [Latest video](https://www.youtube.com/watch?v=abc)
8. [Previous video](https://www.youtube.com/watch?v=def)
1. [Oldest video](https://www.youtube.com/watch?v=xyz)
```

1부터 시작하는 단순 오름차순 목록의 경우, 각 줄 앞에 번호를 붙이거나(`1.`, `2.`, `3.`) `$loop.index + 1`을 사용하는 Loop를 사용하십시오. 번호가 필요하지 않은 경우 [글머리 기호 목록](#interactive-task-lists)(`- item`)을 사용하십시오.

## HTML 위젯

다른 차트 타입으로는 그릴 수 없는 카드에는 **HTML**(`html`)을 선택하십시오. 마크업을 `html`에 넣습니다. 여기의 `$nodeLabel.field` 표현식은 [HTML 출력 매퍼](./html-output-mapper-node.md) 노드와 정확히 동일하게 해석되므로, 템플릿은 페이지와 위젯 사이에서 변경 없이 이동할 수 있습니다. [LLM](./llm-node.md) 노드의 답변처럼 상위에서 생성된 HTML을 표시하려면 `html`을 비워 두고 `valueField`를 설정하십시오(행이 중첩된 경우 `dataPath`도 설정).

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

### Action 출력

초기 HTML Chart Output에는 오른쪽에 하나의 **Action** 연결이 있습니다. 누군가 카드와 상호작용할 때 실행되어야 하는 첫 번째 단계에 연결하십시오. 해당 분기를 통해 도달하는 Chart Output 노드는 HTML 타입을 사용해야 하며, 경로를 끝내야 합니다.

`colorChanger`라는 레이블의 카드에서는 **Action → Switch**를 연결합니다. `color_change` 케이스는 **HTTP → Chart Output (HTML)**에, `redraw` 케이스는 자체 HTML Chart Output에 직접 연결합니다. HTML 템플릿에서는 버튼의 클릭 핸들러에서 이벤트를 보냅니다.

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

- `message`는 직접 선택하는 텍스트이며 최대 1,024자입니다. **Switch**를 Action 연결 바로 뒤에 배치하고 `$colorChanger.message`를 사용하여 `color_change` 및 `redraw` 같은 메시지를 각자의 경로로 라우팅하십시오.
- `data`는 객체, 배열, 문자열, 숫자, 불리언 또는 `null`일 수 있습니다. `$colorChanger.data`로 읽거나, 속성에는 `$colorChanger.data.color`를 사용하십시오. 데이터만 보내려면 `window.heym.action(null, data)`를 호출하십시오. 서버는 최대 64 KiB의 JSON 데이터를 허용합니다.
- [HTTP 노드](./http-node.md)는 Workflow의 Credential을 사용하여 서버에서 요청을 실행합니다. HTTP 노드의 이름이 `request`이면 HTML Chart Output은 `$request.body`를 사용하여 응답을 표시할 수 있습니다. 반환된 HTML의 버튼은 이벤트를 초기 차트의 Action 연결로 다시 보냅니다. HTML을 반환하지 않는 분기는 카드를 그대로 둡니다.

Workflow JSON에서는 초기 HTML 노드에서 나가는 엣지에 `sourceHandle`을 설정합니다.

```json
{
  "id": "color-action",
  "source": "colorChanger",
  "sourceHandle": "action",
  "target": "typeSwitch"
}
```

Action 분기는 액션에 의해서만 시작됩니다. dashboard를 열거나 새로고침하면 초기 렌더링이 실행됩니다. 각 액션은 dashboard 소유자의 Workflow 액세스를 사용하여 새 실행을 시작합니다. 액션 응답은 액션을 보낸 뷰어에게 표시됩니다. 상세 페이지에서는 분기가 `$page.record`도 받습니다. 메시지와 데이터는 뷰어 입력으로 취급하십시오.

### 샌드박스

Dashboard는 자체 Content Security Policy를 가진 `<iframe sandbox="allow-scripts">`에 HTML을 표시합니다. 위젯 콘텐츠는 테이블 행, HTTP 응답 또는 LLM 답변처럼 다른 사람이 제어하는 데이터에서 올 수 있으므로, 프레임은 dashboard를 보는 사람으로부터 이를 격리합니다:

| 작동함 | 차단됨 |
|-------|---------|
| 인라인 `<style>`, `<script>` 및 SVG | Heym의 쿠키, localStorage 및 session: 프레임은 불투명한 출처를 가집니다 |
| `https:` 및 `data:` URL을 통한 스타일, 스크립트, 이미지 및 글꼴 | `fetch`, XHR, WebSocket, EventSource 및 beacon |
| 새 탭에서 열리는 링크(http(s) URL 및 Heym 내부 경로만) | 양식, 팝업, 대화상자, 다운로드 및 Heym 탭 탐색 |
| 애니메이션 및 타이머 | 중첩 프레임, 워커, 플러그인 및 `<base>` |

프레임은 `$stats.open` 같은 표현식을 통해 초기 값을 받습니다. [Action 분기](#action-output)는 Heym dashboard에서 상호작용한 후 업데이트된 HTML을 제공할 수 있습니다. 프레임은 `color-scheme`을 통해 dashboard의 라이트 또는 다크 테마를 따르며, 투명한 배경을 가지고, 콘텐츠가 위젯보다 길면 스크롤합니다. 동일한 샌드박스 규칙이 [Heym Work](../reference/heym-work.md) 페이지에도 적용됩니다.

## 상태 칩

`table`은 한 열을 색상이 있는 칩으로 표시할 수 있습니다. 노드 속성의 **Status column**(또는 DSL의 `statusColumn`)을 열 이름으로 설정하십시오. 각 값은 다섯 가지 톤 중 하나를 받으며, 자주 쓰이는 단어는 별도 설정 없이 자동으로 매핑됩니다:

| 톤 | 기본 단어 |
|------|---------------|
| `success` | success, successful, succeeded, done, complete, completed, approved, active, ok, paid, passed, healthy, resolved, won, delivered, published |
| `attention` | warning, attention, review, needs review, at risk, partial, degraded, overdue, unpaid, expiring |
| `failure` | failed, failure, error, errored, rejected, declined, blocked, lost, expired |
| `waiting` | pending, waiting, queued, running, in progress, processing, scheduled, draft, new, open |
| `neutral` | 그 외 모든 값 |

일치 여부는 대소문자, `_`, `-`를 구분하지 않으므로 `IN_PROGRESS`와 `in-progress`는 모두 `waiting`이 됩니다. 다른 값에 대해서는 **Status tones**를 추가하십시오. 추가된 항목은 해당 값의 기본값을 재정의합니다:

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

서버가 각 값을 해당 톤으로 해석하므로 Heym과 Heym Work에서 동일한 색상이 표시됩니다.

## 링크 버튼

`table`은 한 열을 링크를 여는 버튼으로 바꿀 수 있습니다. 노드 속성에서 **Link column**(DSL에서는 `linkColumn`)을 셀에 URL이 들어 있는 열로 설정하고, 필요하면 **Link button text**(`linkLabel`)도 설정하세요. 각 셀은 해당 URL을 새 탭에서 여는 버튼이 됩니다. 버튼 텍스트가 없으면 버튼에는 링크 아이콘만 표시됩니다:

| 셀 값 | 여는 대상 |
|------------|-------|
| `https://jira.example.com/browse/T-1` | 다른 사이트(새 탭) |
| `/dashboards` | Heym 내부 페이지(새 탭) |

`http://` 및 `https://` 주소와 단일 `/`로 시작하는 경로만 버튼이 됩니다. `javascript:`나 `//host` 같은 다른 값은 일반 텍스트로 유지되며, 빈 셀에는 아무것도 표시되지 않습니다.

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

이 버튼은 [행 링크](../tabs/dashboard-tab.md#detail-pages)와 함께 사용할 수 있습니다. 버튼을 클릭하면 해당 링크가 새 탭에서 열리고, 행의 다른 곳을 클릭하면 기존처럼 상세 페이지가 열립니다.

## 상세 페이지: `$page.record`

`?record=<value>`로 열린 대시보드는 해당 값을 `$page.record`로 하여 모든 위젯 Workflow를 실행합니다. 테이블 행 링크는 이러한 페이지를 엽니다([상세 페이지](../tabs/dashboard-tab.md#detail-pages) 참조). 레코드 없이 열린 대시보드와 표현식 대화상자에서 `$page.record`는 null입니다. `page`라는 레이블이 지정된 노드가 이보다 우선합니다.

예를 들어 [HTTP](./http-node.md) 노드에서 페이지가 다루는 단일 레코드를 가져오는 데 사용합니다:

```
https://crm.example.com/api/customers?id=$page.record
```

`$page.record`는 필드를 가진 객체가 아니라 클릭된 행의 값 자체(예: `V-1002`)입니다. [DataTable](./datatable-node.md)에서 해당 레코드를 찾으려면 레코드 열을 해당 값으로 필터링하십시오(`{"vendor_id": "$page.record"}` 필터를 사용한 `find` 작업). `$page.record.id`와 같은 경로는 아무 값으로도 해석되지 않으므로, AI가 생성하거나 미세 조정한 위젯은 그러한 하위 필드를 제거하고 대신 `$page.record`를 읽습니다.

이 값은 누구나 수정할 수 있는 URL에서 전달됩니다. 대시보드는 지정된 레코드 형식(기본적으로 문자, 숫자, `-`, `_`, `.`)에 맞는 값만 허용하지만, 그럼에도 신뢰할 수 없는 입력으로 취급해야 합니다. HTTP 쿼리 매개변수나 [DataTable](./datatable-node.md) 또는 ClickHouse 필터 값처럼 노드가 값을 이스케이프 처리하는 위치에 전달하고, 문자열 연결로 쿼리 텍스트를 직접 조합하지 마십시오. 누가 페이지를 열든 위젯은 항상 대시보드 소유자 권한으로 실행됩니다.

## 데이터가 해석되는 방식

1. `dataPath`가 설정된 경우, 노드는 해당 점 경로를 따라 상위 출력으로 진입합니다.
2. 그렇지 않으면 배열을 찾습니다: 최상위 목록, `data` 배열, 또는 첫 번째 목록 값 필드입니다.
3. [Data Table](./datatable-node.md) 노드에서 직접 전달된 행(`{id, data, created_at}`)은 해당 열들이 `id` 옆의 최상위 수준에서 읽히므로, `labelField`, `valueField`, `columns`는 테이블 자체의 열 이름을 그대로 가리킵니다.
4. `table`의 경우, 각 행은 `columns`(또는 첫 번째 행의 키)를 사용하여 테이블 행이 됩니다. `statusColumn`이 설정된 경우, Payload는 해당 열에 있는 각 값의 톤도 함께 전달하며, `linkColumn`이 설정된 경우 링크 열과 버튼 텍스트도 전달합니다.
5. `numeric`과 `gauge`의 경우, 값은 첫 번째 행의 `valueField`에서 가져옵니다(또는 첫 번째 숫자 필드).
6. `scatter`의 경우, 각 행은 `[xField, yField]` 포인트가 됩니다.
7. `text`의 경우, 메시지는 설정된 경우 첫 번째 행의 `valueField`에서 가져오고, 그렇지 않으면 정적 `text` config에서 가져옵니다(그것도 없으면 첫 번째 행의 첫 번째 문자열 필드).
8. `html`의 경우, 마크업은 설정된 경우 `html` 템플릿에서 가져오고, 그렇지 않으면 첫 번째 행의 `valueField`에서 가져옵니다. `text`와 달리 다른 문자열 필드로 대체되지 않습니다.

## 예시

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

Gauge(단일 값 대 범위):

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

Scatter(X/Y 포인트):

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

Proportion(비율로 분할된 단일 막대 + 백분율 범례):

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

Area(채워진 다중 시리즈 추세):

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

Bar gauge(값이 있는 행별 그라데이션 게이지):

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

Text(정적 markdown 메시지 — 상위 행이 필요하지 않음):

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

Text(동적 — 메시지 문자열이 상위에서 생성되어 `valueField`를 통해 가져옴):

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

HTML(사용자 정의 카드. 값은 상위 표현식에서 가져옴):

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

## AI 프롬프트 예시

**AI**로 위젯을 생성할 때, 다음과 같은 프롬프트가 각 유형에 명확하게 대응됩니다:

- **Bar** — "지난 6개월간의 월별 매출을 예시 데이터를 사용하여 세로 막대 차트로 표시해 주세요."
- **Line** — "지난 14일간의 일일 활성 사용자를 꺾은선 차트로 그려 주세요."
- **Area** — "지난 24시간 동안의 메모리 및 CPU 사용량을 두 개의 시리즈로 된 영역 차트로 표시해 주세요. 예시 데이터를 사용하세요."
- **Pie** — "실행 상태(성공, 오류, 취소됨)를 원형 차트로 분석해 주세요."
- **Table** — "실행 횟수 기준 상위 10개 Workflow를 name 및 runs 열이 있는 스크롤 가능한 테이블로 표시해 주세요. 예시 데이터를 사용하세요."
- **Numeric** — "오늘의 총 Workflow 실행 횟수를 단위 'runs'의 단일 KPI로 표시해 주세요. 예시 데이터를 사용하세요."
- **Gauge** — "현재 CPU 사용량을 0에서 100퍼센트까지의 게이지로 표시해 주세요."
- **Scatter** — "요청 지연 시간 대비 Payload 크기를 예시 데이터를 사용하여 산점도로 그려 주세요."
- **Proportion** — "가장 많이 사용한 언어를 비율 막대로 표시해 주세요: Kotlin 49.64%, JavaScript 23.73%, TypeScript 11.64%, Java 8.92%, Python 6.06%. 예시 데이터를 사용하세요."
- **Bar gauge** — "볼륨별(sda1~sda7) 여유 디스크 공간을 GB 단위의 막대 게이지로 표시해 주세요. 예시 데이터를 사용하세요."
- **HTML**: "그라디언트 배경의 HTML 카드를 추가하고 릴리스 준비 상태를 86%, 진행률 표시줄, 14개 중 12개 검사 통과로 표시해 주세요. 예시 데이터를 사용하세요."
- **Text** — "markdown 체크리스트(체크된 항목 하나, 체크되지 않은 항목 둘)가 있는 텍스트 위젯을 추가하거나, 최신 튜토리얼 동영상 5개를 내림차순(5.부터 1.까지)으로 YouTube 링크와 함께 나열해 주세요 — 각 줄 앞에 명시적인 번호를 붙이세요(`5. Title`, `4. Title`, …)."

## 관련 항목

- [Dashboard 탭](../tabs/dashboard-tab.md) — 위젯 구성 및 배치
- [Output 노드](output-node.md) — 일반 Workflow용 터미널 노드
