# Heym

**Heym** 노드는 Workflow, 실행 이력, [칸반 보드](../tabs/board-tab.md)를 읽고 [Heym Chat](../tabs/chat-tab.md)으로 메시지를 보냅니다. 인스턴스 인벤토리, 실행 다이제스트, 보드의 카드에 대한 보고서를 만들거나 Workflow에서 Heym 어시스턴트에 작업을 넘길 때 사용하십시오.

## 개요

| 속성 | 값 |
|----------|-------|
| 입력 | 1 |
| 출력 | 1 또는 Send Chat Message가 응답을 기다리고 Chat 기록을 저장하는 동안 2(OUT 및 QUESTION) |
| 작업 | `listWorkflows`, `getWorkflow`, `getExecutionHistory`, `getBoard`, `getBoardColumn`, `getBoardCardId`, `sendChatMessage` |
| Credential | 필요하지 않음 |

## 파라미터

| 파라미터 | 타입 | 설명 |
|-----------|------|-------------|
| `heymOperation` | Select | 수행할 읽기 작업 |
| `heymWorkflowId` | UUID | 대상 Workflow. `getWorkflow`와 `getExecutionHistory`에 필요합니다. `getExecutionHistory`에서 `all`로 설정하면 접근할 수 있는 모든 Workflow를 읽습니다. 표현식을 사용할 수 있습니다. |
| `heymLimit` | String | 반환할 최대 행 수. **비워 두거나 `0`을 입력하면 전부 반환합니다** — 이것이 기본값입니다. 표현식을 사용할 수 있습니다. |
| `heymStatus` | String | `getExecutionHistory`에 대한 선택적 상태 필터. 표현식을 사용할 수 있습니다. |
| `heymSinceDays` | String | `getExecutionHistory`에 대한 선택적 조회 기간(일 단위). 표현식을 사용할 수 있습니다. |
| `heymBoardId` | UUID | `getBoard`의 **Board ID**. Board 탭 URL에 있는 보드 UUID를 사용하십시오. |
| `heymBoardColumnId` | UUID | `getBoardColumn`의 **Column ID**. `getBoard`에서 얻은 열 UUID를 사용하십시오. |
| `heymBoardCardId` | UUID | `getBoardCardId`의 **Card ID**. `getBoardColumn`에서 얻은 카드 UUID 또는 카드 URL의 마지막 세그먼트를 사용하십시오. |
| `heymChatMessage` | String | `sendChatMessage`의 **Message**. 필수이며 최대 20,000자입니다. 표현식을 사용할 수 있습니다. |
| `heymChatNoHistory` | Boolean | **Chat 기록을 저장하지 않음**. 기본값은 꺼짐입니다. |
| `heymChatContinue` | Boolean | **대화 계속하기**. 기본값은 꺼짐입니다. **Chat 기록을 저장하지 않음**과 함께 켤 수 없습니다. |
| `heymChatConversationId` | UUID | 계속할 **Conversation ID**. **대화 계속하기**가 켜져 있을 때 표시됩니다. 표현식을 사용할 수 있습니다. |
| `heymChatFireAndForget` | Boolean | **응답을 기다리지 않음**. 기본값은 꺼짐입니다. |

Workflow 선택기는 접근할 수 있는 모든 Workflow를 나열하는 검색 가능한 드롭다운입니다. Get Execution History에서는 첫 번째 항목이 **All workflows**입니다.

검색 가능한 선택기를 사용하여 접근 가능한 보드를 이름으로 선택하십시오. 열이나 카드를 선택하려면 먼저 해당 보드를 선택한 다음, 열을 이름으로 또는 카드를 제목으로 선택하십시오. 선택 내용은 해당 ID 필드에 채워집니다. 해당 필드에 UUID나 표현식을 직접 입력할 수도 있습니다. Heym이 Agent 도구로 연결된 경우, ID 옆의 Agent 아이콘을 사용하여 런타임에 Agent가 값을 제공하도록 하십시오.

## 접근 범위

결과는 **실행이 속한 사용자**, 즉 해당 Credential과 전역 변수가 확인되는 동일한 사용자를 기준으로 범위가 지정됩니다:

- **누군가 Workflow를 실행하는 경우.** 캔버스, API, 실행 Token, Chat 또는 MCP에서 시작된 실행은 시작한 사람의 접근 범위로 읽습니다. 공유 Workflow를 실행한 협업자는 소유자의 Workflow가 아니라 자신이 열 수 있는 Workflow를 봅니다.
- **아무도 실행하지 않는 경우.** Cron, 포털, 플랫폼 이벤트, 익명 Webhook 및 기타 트리거 실행은 **Workflow 소유자**에게 속하므로, 노드는 소유자의 접근 범위로 읽습니다.

해당 사용자에게 표시되는 집합은 다음과 같습니다:

- 자신이 소유한 Workflow,
- 자신에게 직접 공유된 Workflow,
- 자신이 속한 팀에 공유된 Workflow,
- [인스턴스 관리자](../tabs/workflows-tab.md#instance-administration)인 경우 인스턴스의 모든 Workflow.

따라서 동일한 Workflow라도 실행하는 사람에 따라 다른 결과를 반환할 수 있습니다. 이 노드로 만든 예약 보고서는 Cron 실행마다 소유자의 뷰를 반환하지만, 편집기에서 테스트하는 팀원은 자신의 뷰를 봅니다.

> **Write 액세스는 트리거 실행에도 적용됩니다.** Workflow에 대한 **Write** 권한이 있는 사람은 누구나 Heym 노드 앞에 Cron 또는 다른 Trigger를 배치할 수 있습니다. 해당 실행은 소유자에게 속하므로 소유자의 접근 범위로 읽고, 그 출력은 협업자가 열 수 있는 Workflow의 실행 기록에 남습니다. 자신이 접근할 수 있는 범위에 두면 안 되는 사람에게는 **Read**를 부여하십시오. [Workflow 공유](../reference/workflow-organization.md#sharing-workflows)를 참조하십시오. Workflow의 실행 데이터를 모든 Heym 노드에서 제외하려면 [실행 기록 암호화](../reference/run-history-encryption.md)를 켜십시오. 암호화된 실행은 집계되지만 나열되지 않습니다. 비밀 정보는 노드 필드에 붙여 넣지 말고 Credential에 보관하십시오. **Get Workflow**는 저장 당시의 노드 구성을 반환하기 때문입니다.

접근할 수 없는 Workflow와 존재하지 않는 Workflow는 동일한 오류 메시지를 생성하므로, 이 노드를 사용해 Workflow id를 탐색할 수는 없습니다.

보드 작업은 보드 권한을 사용합니다. 실행의 사용자는 자신이 소유한 보드 또는 자신에게 직접 공유되거나 팀을 통해 공유된 보드를 읽을 수 있습니다. 열과 카드는 상위 보드의 액세스를 상속합니다.

**Send Chat Message**도 같은 규칙을 따릅니다. 메시지는 Workflow를 실행한 사람의 Chat으로 전달되며, Cron, 포털, 이벤트 또는 기타 트리거 실행에서는 Workflow 소유자의 Chat으로 전달됩니다. 공유 Workflow를 실행한 협업자는 소유자의 Chat이 아니라 자신의 기본 모델로 자신의 Chat에 씁니다. **Write** 협업자는 노드 앞에 Trigger를 배치할 수 있으므로, 트리거 실행이 소유자의 Credential을 사용하는 것과 같은 방식으로 소유자의 Chat이 Workflow 구축을 포함한 작업을 수행하게 할 수 있습니다. 원하지 않는 사람에게는 **Read**를 공유하십시오.

## 작업

### List Workflows

실행의 사용자가 접근할 수 있는 모든 Workflow를 최근 업데이트 순으로 반환합니다.

| 표현식 | 설명 |
|------------|-------------|
| `$nodeLabel.workflows` | Workflow 요약의 배열 |
| `$nodeLabel.workflows[0].id` | Workflow UUID |
| `$nodeLabel.workflows[0].name` | Workflow 이름 |
| `$nodeLabel.workflows[0].description` | 설명 또는 `null` |
| `$nodeLabel.workflows[0].active` | Workflow의 활성화 여부 |
| `$nodeLabel.workflows[0].folder_id` | 폴더 UUID 또는 `null` |
| `$nodeLabel.workflows[0].updated_at` | 마지막 저장 시각의 ISO 타임스탬프 |
| `$nodeLabel.workflows[0].node_count` | Workflow에 포함된 노드 수 |
| `$nodeLabel.total` | 제한이 적용되기 **전**의 전체 접근 가능 개수 |

`total`은 의도적으로 제한 없는 개수이므로, 반환되는 행 수를 제한하더라도 `$inventory.total`은 여전히 실제 크기를 보고합니다. **Limit**을 비우거나 `0`으로 설정하면 모든 Workflow를 반환합니다 — 이것이 기본값입니다.

### Get Workflow

하나의 Workflow의 식별 정보와 구조를 반환합니다.

| 표현식 | 설명 |
|------------|-------------|
| `$nodeLabel.id`, `$nodeLabel.name`, `$nodeLabel.description` | Workflow 식별 정보 |
| `$nodeLabel.active`, `$nodeLabel.folder_id`, `$nodeLabel.updated_at` | Workflow 메타데이터 |
| `$nodeLabel.node_count` | 노드 수 |
| `$nodeLabel.nodes` | `{ id, type, label, position, data }`의 배열 |
| `$nodeLabel.edges` | `{ id, source, target, sourceHandle, targetHandle }`의 배열 |

`data`는 **전체 노드 구성**입니다 — 저장된 그대로의 모든 필드입니다. 이것이 감사를 가능하게 합니다: 노드가 필드를 표시하지 않는다면 누군가 필드에 붙여 넣은 API key를 Workflow에서 스캔할 수 없습니다.

이것은 실행의 사용자가 이미 가지고 있지 않은 접근 권한을 부여하지 않습니다. 이 노드는 해당 사용자가 어차피 에디터에서 열 수 있는 Workflow(트리거 실행에서는 소유자)로 범위가 지정되며, 저장된 Credential 비밀 정보는 여전히 포함되지 않습니다: 노드 데이터에는 Credential **id**만 담기고, 비밀 정보 자체는 Credential 테이블에 암호화되어 저장됩니다.

### 하드코딩된 비밀 정보 스캔

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

에이전트에 `$detail.nodes`를 제공하고, 실제 key나 Token처럼 보이는 `data` 값을 표시하도록 요청하십시오. 주의해야 할 필드는 자유 텍스트 필드입니다 — HTTP 노드의 `curl`, LLM 및 Agent 노드의 `userMessage`와 `systemInstruction`, 그리고 Python 도구 본문 — Credential id는 무해한 UUID이지만, 붙여 넣은 `sk-…`는 그렇지 않기 때문입니다.

### Get Execution History

하나의 Workflow에 대한 실행 기록 항목을 반환하며, **All workflows**를 선택하면 접근할 수 있는 모든 Workflow에 대해 최신순으로 반환합니다.

| 표현식 | 설명 |
|------------|-------------|
| `$nodeLabel.executions` | 기록 항목의 배열 |
| `$nodeLabel.executions[0].id` | 실행 UUID |
| `$nodeLabel.executions[0].status` | `success`, `error` 등 |
| `$nodeLabel.executions[0].started_at` | ISO 타임스탬프 |
| `$nodeLabel.executions[0].execution_time_ms` | 실제 경과 시간 |
| `$nodeLabel.executions[0].trigger_source` | 실행을 시작한 원인, 예를 들어 `cron` 또는 `heym_event` |
| `$nodeLabel.executions[0].recovered` | 크래시 이후 실행이 복구되었는지 여부 |
| `$nodeLabel.executions[0].inputs` | 실행이 받은 것 - Trigger Payload 또는 호출자의 입력 |
| `$nodeLabel.executions[0].outputs` | 해당 실행에 대한 Workflow의 출력 |
| `$nodeLabel.workflow_id`, `$nodeLabel.workflow_name` | 기록이 속한 Workflow. **All workflows**인 경우 `null` |
| `$nodeLabel.executions[0].workflow_id`, `$nodeLabel.executions[0].workflow_name` | **All workflows**인 경우 각 실행이 속한 Workflow |
| `$nodeLabel.total` | 제한 **이전**의 일치하는 총 실행 수 |
| `$nodeLabel.by_status` | 상태별로 집계된 개수, 예를 들어 `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | 조회 기간의 시작, 전체 기록인 경우 `null` |
| `$nodeLabel.encrypted_skipped` | Workflow가 [실행 기록을 암호화](../reference/run-history-encryption.md)하기 때문에 `executions`에서 제외된 실행 |

항목에는 실행이 받은 것과 응답한 것, 즉 `inputs`와 `outputs`가 모두 포함되지만 `node_results`는 절대 포함되지 않습니다. 노드별 추적은 테이블에서 가장 큰 컬럼이며 다운스트림의 모든 것을 압도할 수 있기 때문입니다. 전체 추적이 필요할 때는 API를 통해 단일 실행을 가져오십시오.

`total`과 `by_status`는 **Limit**이 반환되는 항목 수를 제한하더라도 항상 일치하는 **전체** 기록을 나타냅니다. 따라서 가장 최근 실행 다섯 개를 가져오면서도 정확한 실패 횟수를 보고할 수 있습니다.

**Since (days)** 를 비워 두면 모든 기간을 포함하고, **Status filter** 를 비워 두면 모든 상태를 포함하며, **Limit** 을 비워 두거나 `0`으로 설정하면 모든 항목을 반환합니다.

**All workflows**는 [List Workflows](#list-workflows)와 동일한 집합을 대상으로 하며, `total`과 `by_status`는 해당 전체에 걸친 실행을 집계합니다. Workflow 목록을 먼저 순회하지 않고도 지난 하루 동안 실패한 실행 수와 같은 인스턴스 전체 질문에 단일 노드로 답할 수 있습니다.

### 보드 읽기

| 작업 | 결과 |
|-----------|--------|
| **Get Board**(`getBoard`) | 보드의 `id`, `name`, `description`, `auto_advance` 및 보드 순서대로 정렬된 `columns`. 각 열에는 `id`, `board_id`, `name`, `position`, `color`가 있습니다. |
| **Get Board Column**(`getBoardColumn`) | 열의 필드, `ai_instructions` 및 열 순서대로 정렬된 `cards`. 각 카드에는 `id`, `board_id`, `column_id`, `title`, `position`, `run_status`, `path`가 있습니다. 빈 열은 `cards: []`를 반환합니다. |
| **Get Board Card by ID**(`getBoardCardId`) | 카드의 필드와 함께 `content`, `card_metadata`, `created_at`, `updated_at`. `fields` 객체에는 `assignee_user_id`, `priority`, `due_date`, `labels`가 포함됩니다. |

예를 들어 `board`라는 레이블의 노드에서 **Board ID**를 `$input.board_id`로 설정하십시오. 다음 Heym 노드(`column` 레이블)에서 **Column ID**를 `$board.columns[0].id`로 설정하십시오. 열에 카드가 있으면 `$column.cards[0].id`를 **Get Board Card by ID**에 전달하십시오. 반환된 `path`를 Heym 주소와 함께 사용하여 카드로 직접 연결하십시오.

열 이름에는 `$board.columns[0].name`을, 카드의 표시 이름에는 `$column.cards[0].title`을 사용하십시오.

### Send Chat Message

[Heym Chat](../tabs/chat-tab.md)에 메시지 하나를 보냅니다. 이는 Chat 탭, MCP `heym_chat`, A2A와 동일한 어시스턴트입니다. 답변하고, 도구를 사용하고, Workflow를 실행하고 구축할 수 있습니다. 즉, Workflow를 저장·테스트·완료하고 스킬을 생성할 수 있습니다. 턴은 실행이 속한 사용자의 **Chat default model**을 사용하므로 노드에는 모델이나 Credential 필드가 없습니다. 해당 모델은 Chat 탭에서 선택하십시오. 모델이 없으면 노드가 실패하고 그 이유를 알려 줍니다.

| 스위치 | 꺼짐(기본값) | 켜짐 |
|--------|---------------|----|
| **Chat 기록을 저장하지 않음** | 턴이 Chat 탭의 대화로 저장되며 Workflow 아이콘과 함께 표시됩니다 | 턴이 임시 대화에서 실행되며, 이 대화는 나열되지 않고 턴이 끝나면 삭제됩니다 |
| **대화 계속하기** | 새 대화가 시작됩니다 | 메시지가 **Conversation ID**의 대화에 기록됩니다 |
| **응답을 기다리지 않음** | 노드가 응답을 기다립니다 | 노드는 메시지가 접수되는 즉시 반환되며, 턴은 백그라운드에서 완료됩니다 |

**Chat 기록을 저장하지 않음**과 **대화 계속하기**는 동시에 켤 수 없습니다. 계속되는 대화는 저장되기 때문입니다.

**대화 계속하기**를 사용할 때 삭제되었거나, 존재하지 않거나, 다른 사람에게 속한 대화를 지정하면 노드는 `Conversation not found or not accessible` 오류로 실패합니다. 노드가 대신 새 대화를 시작하는 일은 없습니다. 아직 실행 중인 대화도 노드를 실패시킵니다. **응답을 기다리지 않음**을 사용해도 이러한 검사는 노드가 반환되기 전에 수행됩니다.

**출력.** 노드가 응답을 기다리고 Chat 기록을 저장하는 동안에는 두 개의 출력이 있습니다:

| 턴이 끝나는 방식 | 출력 | `status` |
|--------------------|--------|----------|
| 응답 | OUT | `completed` |
| 노드가 기다리는 동안 Chat 탭에서 중지 | OUT | `canceled` |
| 명확화 질문 | QUESTION | `input_required` |
| 작성해야 할 Credential 양식 | QUESTION | `auth_required` |

QUESTION 출력은 실행을 일시 중지하지 않습니다. 이를 Slack이나 이메일처럼 사람에게 질문하는 노드에 연결하고, 이후 실행에서 **대화 계속하기**와 동일한 `conversation_id`로 답하십시오.

**응답을 기다리지 않음**을 사용하면 응답이 노드에 도달하지 않고, **Chat 기록을 저장하지 않음**을 사용하면 대화가 삭제되므로 질문에 나중에 답할 수 없습니다. 두 경우 모두 노드에는 OUT만 있습니다. 기다리지 않을 때는 `status: "started"`로, 기록이 없을 때는 `input_required`를 포함한 모든 `status`로 실행됩니다. 둘 중 하나의 스위치를 켜면 QUESTION에서 나가던 엣지가 제거됩니다.

| 표현식 | 설명 |
|------------|-------------|
| `$nodeLabel.conversation_id` | 메시지가 전달된 대화. 기록이 없으면 `null` |
| `$nodeLabel.status` | `completed`, `canceled`, `input_required`, `auth_required` 또는 `started` |
| `$nodeLabel.reply` | 어시스턴트의 응답 |
| `$nodeLabel.questions` | QUESTION일 때 어시스턴트가 한 명확화 질문으로, 각 항목에는 `id`, `text`(질문 자체), `type`이 있고 선택지를 제시하면 `options`도 포함됩니다. 그 외에는 `[]` |
| `$nodeLabel.tool_names` | 턴에서 사용한 도구 |
| `$nodeLabel.verified` | 턴이 저장한 Workflow의 최신 테스트 실행이 통과한 경우 `true` |
| `$nodeLabel.workflow_links` | 턴이 저장한 각 Workflow의 `{ name, url }` |
| `$nodeLabel.eval_suite_links` | 턴이 저장한 각 eval suite의 `{ name, url }` |
| `$nodeLabel.credential_form_urls` | `auth_required`일 때 Heym에서 열 Credential 양식 |

기다리지 않으면 출력은 `conversation_id`와 `status: "started"`뿐입니다.

**중지 및 시간 초과.** 노드가 기다리는 동안 실행을 중지하거나 Workflow 시간 초과에 도달하면 Chat 턴도 중지됩니다. **응답을 기다리지 않음**으로 시작된 턴은 Workflow가 끝난 후에도 계속 실행됩니다. Chat 기록이 저장된 경우 Chat 탭에서 중지하십시오. 해당 대화가 거기에 표시됩니다. **Chat 기록을 저장하지 않음**도 켜져 있으면 대화가 나열되지 않으므로 턴은 끝까지 실행됩니다.

**루프.** Chat 턴은 다시 Chat 메시지를 보내는 Workflow를 실행할 수 있습니다. 이러한 홉마다, 그리고 각 하위 Workflow 호출마다 한도 5에 포함되며, 다음 메시지는 `Max Heym Chat call depth exceeded` 오류로 실패합니다.

**클러스터.** 이 작업이 포함된 Workflow는 메인 인스턴스에서 실행됩니다.

## 예제 Workflow

**일일 인스턴스 다이제스트**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** `listWorkflows`에 `inventory` 라벨 지정
- `$inventory.workflows`에 대한 **Loop**
- **Heym** `getExecutionHistory`에 `heymWorkflowId`를 루프 항목의 `id`로, `heymSinceDays`를 `1`로, `heymLimit`을 `5`로 설정
- **LLM**이 수집된 실행과 상태 개수를 읽기 쉬운 요약으로 변환

## 참고 사항

- Credential은 필요하지 않습니다. 이 노드는 Heym이 실행되는 동일한 데이터베이스를 읽습니다. Send Chat Message는 실행 사용자의 Chat 기본 모델을 사용합니다.
- **Limit**은 두 목록 작업 모두에서 동일한 필드이며, 두 경우 모두 같은 의미입니다. 비워 두거나 `0`이면 모든 항목을 반환합니다.
- 이 노드는 일반 입력을 받으며 Agent 노드에 도구로 연결할 수 있으므로, 에이전트가 Heym 인스턴스에 대한 질문에 답하거나 감사할 수 있습니다.
- `getWorkflow` Payload는 Workflow가 커질수록 함께 커집니다. 긴 Prompt와 Python 도구 본문이 모두 `data` 안에 포함되어 전달됩니다.
- 일정에 따라 폴링하는 대신 Workflow 변경이 발생할 때 반응하려면 [Heym Trigger](./heym-trigger-node.md)와 함께 사용하십시오.

## 관련 항목

- [Heym Trigger](./heym-trigger-node.md) – 플랫폼 이벤트로부터 Workflow 시작
- [Execute](./execute-node.md) – Workflow를 설명하는 대신 실행
- [Loop](./loop-node.md) – 반환된 Workflow 목록을 순회
