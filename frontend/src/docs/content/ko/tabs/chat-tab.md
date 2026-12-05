# Chat 탭

**Chat** 탭은 직접적인 LLM 채팅 인터페이스를 제공합니다. 이를 사용하여 모델을 테스트하거나, 질문을 하거나, 기존 Workflow를 실행하거나, 자연어 요청으로 새 Workflow를 생성할 수 있습니다.

<video src="/features/showcase/chat.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/chat.webm">▶ Chat 데모 시청</a></p>

## 설정

1. [credential](./credentials-tab.md)을 선택합니다(OpenAI, Google 등의 API key).
2. 드롭다운에서 모델을 선택합니다(모델은 선택한 credential에서 로드됩니다).
3. 메시지를 입력하여 전송을 시작합니다.

[Workflows 탭](./workflows-tab.md)의 채팅 상자에서도 대화를 시작할 수 있습니다. 첫 메시지를 전송하고, 답변이 이미 스트리밍되는 상태로 이곳에서 새 대화가 열립니다.

## 기능

- **전역 변수 컨텍스트** – [전역 변수](../reference/global-variables.md)를 LLM이 사용할 수 있으므로, 저장된 값을 질문하거나 참조할 수 있습니다.
- **워크스페이스 템플릿 컨텍스트** – 워크스페이스에 공유된 Workflow 및 노드 템플릿이 컨텍스트로 포함되므로, Chat이 사용 가능한 템플릿에 대한 질문에 답변할 수 있습니다.
- **장시간 실행 에이전트** – 브라우저를 닫아도 Chat이 백엔드에서 계속 작동하므로, 다른 기기에서 돌아와 동일한 대화를 이어갈 수 있습니다.
- **Workflow 생성** – Chat에 Workflow 생성을 요청하면, 편집기 어시스턴트와 동일한 Workflow AI Builder 엔진을 사용하여 Workflow를 생성하고 저장합니다.
- **Kanban 작업 생성** – 자연스럽게 작업 추가 또는 카드 생성을 요청합니다. Chat은 요청한 보드의 첫 번째 열에 이를 추가합니다. 여러 보드가 있고 특정 보드를 지정하지 않은 경우, Chat은 카드를 생성하기 전에 보드 선택기를 표시합니다.
- **대기열에 추가된 후속 메시지** – 답변이 스트리밍되는 동안에도 메시지를 더 보낼 수 있습니다. 대기열에 추가된 메시지는 영구 저장되며, 시작되기 전에 편집하거나 삭제할 수 있고, 활성 응답 이후 순서대로 실행됩니다.
- **Kanban boards** – Ask naturally to add, assign, move, update or comment on a task, list your overdue tasks or what waits for a review, or create and arrange boards and columns. When you have multiple boards and do not name one, Chat presents a board picker before creating a card. See [Board › From Chat and MCP](./board-tab.md#from-chat-and-mcp)
- **Send now** – Click **Send now** beside a queued message to stop the active reply and send that message immediately. The partial reply stays in the conversation, followed by your message and the new answer. The message keeps its files and chosen model; the other queued messages remain and resume in order afterward
- **Changing direction** – After **Send now**, your latest message controls the task. A cancelled question stays as context and is not another pending job. Interrupted requests appear as **cancelled** in Traces and run history, including ones stopped before the model answers
- **계획 일시 중지** – Chat이 계획 세부 정보를 필요로 할 때, 명확화 질문을 하고 답변할 때까지 대기열에 추가된 후속 메시지를 일시 중지합니다. 계획 답변이 완료되면 대기열에 추가된 메시지가 재개됩니다.
- **Credentials** – Chat이 생성하거나 편집하는 Workflow에 credential이 필요할 때, Chat은 사용할 credential을 묻거나, 대화 중에 새로 생성할 것을 제안하거나, 없이 계속 진행할 수 있게 합니다. 또한 Chat에 credential 생성을 요청하거나 소유한 credential 업데이트를 요청할 수 있으며, 대화 중에 credential 양식이 열립니다. 모델은 credential의 이름과 유형만 보며, 값은 절대 보지 않습니다(사용자 소유의 credential 및 공유받은 credential 모두 해당). Chat이 추가하는 LLM 및 Agent 노드는 공유 credential을 포함하여 해당 채팅에 선택된 credential과 모델에서 실행됩니다. Chat이 Workflow를 편집할 때 기존 LLM 및 Agent 노드는 기존의 credential과 모델을 그대로 유지합니다. [AI Assistant › Credentials](../reference/ai-assistant.md#credentials)를 참조하십시오.
- **Dashboards** – 어떤 [Dashboards](./dashboard-tab.md)가 있는지, 특정 대시보드에 무엇이 있는지, 또는 Workflow가 어느 대시보드에 있는지 질문하세요. Chat에 대시보드에 새 위젯을 추가하도록 요청하거나(빈 위젯을 배치한 후 해당 Workflow를 빌드하고 테스트함), 기존 Workflow를 대시보드에 위젯으로 배치하거나, 위젯 이름을 바꾸거나 삭제하거나, 대시보드 레이아웃을 정리하도록 요청할 수 있습니다. Heym Work는 이러한 대시보드를 해당 페이지로 표시합니다. [Dashboard › Chat 및 MCP에서](./dashboard-tab.md#chat-및-mcp에서)를 참조하세요.
- **데이터 테이블** – Chat이 생성하거나 편집하는 Workflow가 레코드를 저장할 때 Chat은 사용할 [데이터 테이블](./datatable-tab.md)을 묻거나 필요한 열이 있는 새 테이블 생성을 제안합니다. 또한 행을 검사하고 열을 추가하거나 제거할 수 있으며, 본인이 소유하거나 편집할 수 있는 테이블에서 행을 직접 삽입, 업데이트 또는 삭제할 수 있습니다. 테이블 이름이나 DataTable 링크를 제공하세요. 열 제거 및 모든 행 지우기는 확인을 요청합니다. 열 추가는 기존 데이터를 유지합니다. [AI 어시스턴트 › 데이터 테이블](../reference/ai-assistant.md#data-tables)을 참조하세요.
- **Agent 메모리** – Chat에 agent의 메모리에 노트, 사실 또는 문서를 추가하도록 요청하세요. 예: "이 제품 사실을 지원 agent의 메모리에 추가해 줘". Agent 자체 모델이 엔터티와 관계를 [영구 메모리 그래프](../reference/agent-persistent-memory.md#chat-및-mcp에서)로 추출하며, 삽입당 최대 24,000자입니다. 텍스트를 제공하지 않고 요청하면 Chat이 자유 텍스트 질문으로 묻습니다. Agent의 영구 메모리가 꺼져 있으면 삽입이 일반 저장처럼 이를 켭니다
- **지식 베이스** – 문서가 답할 수 있는 질문을 하세요. 예: "디지털 상품에 대한 환불 정책은 어떻게 되나요?". 그러면 Chat은 Workflow를 실행하기 전에 이름이나 설명이 맞는 [vector store](./vectorstores-tab.md#chat-및-mcp에서)를 검색하고, 일치하는 구절에서 답하며 사용한 문서를 밝힙니다. 소유한 store와 직접 또는 팀을 통해 공유된 store를 Vector Stores 탭의 검색과 같은 방식으로 검색합니다. 어떤 지식 베이스가 있는지 또는 한 지식 베이스에 어떤 문서가 있는지도 물을 수 있습니다. 각 store의 좋은 설명은 Chat이 올바른 store를 선택하는 데 도움이 됩니다. [Vector Stores › Chat 및 MCP에서](./vectorstores-tab.md#chat-및-mcp에서)를 참고하세요
- **스트리밍 응답** – 모델의 출력이 스트리밍되는 것을 확인합니다.
- **응답 중지** – 현재 스트리밍 중인 답변을 언제든지 중단합니다. 중지하면 해당 대화의 대기열에 추가된 메시지도 지워집니다.
- **Markdown 렌더링** – 응답은 인라인 이미지를 포함한 markdown 서식을 지원합니다.
- **이미지 표시** – 응답에 포함된 이미지(예: LLM 이미지 생성 결과)가 인라인으로 표시됩니다. 이미지를 클릭하면 전체 화면으로 볼 수 있습니다. 전체 화면 보기를 닫으려면 **Esc** 키 또는 뒤로 가기 버튼(모바일)을 누르십시오.
- **메시지 시간** – 각 메시지 아래에 보낸 시간 또는 답변이 도착한 시간이 브라우저의 시간대와 언어로 표시됩니다. 예: `14:32`, `어제 14:32`, `11월 27일 14:32`. 답변에는 메시지 이후 걸린 시간도 표시됩니다. 예: `14:33 · 48s`. 시간 위에 마우스를 올리면 초와 시간대를 포함한 전체 날짜를 볼 수 있습니다. Heym Work의 Chat도 같은 시간을 표시합니다
- **메시지 복사** – 모든 메시지를 클립보드에 복사합니다.
- **채팅 지우기** – 새 대화를 시작합니다.
- **음성 입력** – 마이크 버튼을 사용하여 음성을 텍스트로 변환합니다(브라우저 지원). 녹음이 중지되면 Heym이 전송 전에 텍스트를 가볍게 정리할 수 있습니다.
- **예약된 Workflow** – cron Workflow가 언제 실행되는지(오늘, 이번 주, 이번 달 또는 사용자 지정 날짜 범위) 질문합니다. 어시스턴트는 [Scheduled](./scheduled-tab.md) 탭과 동일한 일정 데이터를 사용하며, 소유한 Workflow로 결과를 제한하거나 공유받은 Workflow를 포함할 수 있습니다.
- **Workflow 실행 기록** – 하나의 Workflow에 대해 질문합니다("일일 보고서가 몇 번 실행되었나요?", "실패했나요?", "마지막으로 언제 실행되었나요?"). Chat은 ID로 Workflow를 조회하고 실행 횟수, 상태 분석, 첫 번째 및 마지막 실행 시간, 평균 소요 시간을 바탕으로 답변합니다. 실행이 실패한 이유나 반환된 내용을 질문하면, Chat은 해당 단일 실행을 열어 입력, 출력 및 노드별 오류를 읽습니다.
- **실행 실패 위치 및 속도 저하 이유** – Workflow가 어디에서 실패하는지 또는 왜 느린지 질문하면 Chat은 가장 많이 실행되고 가장 많이 실패하며 가장 느린 Workflow와 가장 많은 시간이 소요되고(호출당 평균 및 총계) 가장 많이 실패하며 가장 많이 실행되는 노드 유형을 설명합니다. 이는 [Analytics](./analytics-tab.md) 탭과 동일한 수치입니다. 노드 유형은 노드 분석이 추가된 릴리스 이후의 실행에 대해 계산됩니다. 지난 1시간, 3시간 또는 6시간, 24시간, 7일 또는 30일, 또는 전체 기간에 대해 질문할 수 있습니다. 시간 윈도우는 정각에 시작되므로 15:20 기준 "지난 1시간"은 14:00부터 지금까지를 포함합니다.
- **실시간 실행 상태** – 현재 실행 중인 항목을 질문하면, Chat은 개수, Workflow 이름, 각 실행이 얼마나 오래 진행되었는지, 어느 노드에 있는지, 그리고 실시간 실행으로 바로 이동하는 링크와 함께 답변합니다.

- **실행 컨텍스트 칩** – [Execution History](../reference/execution-history.md#ask-ai)의 **AI에게 질문**을 클릭하면 선택한 Workflow 실행이 칩으로 첨부된 새 대화가 열립니다. [실행에 대해 묻기](#sil-haeng-e-dae-hae-mud-gi)를 참조하세요

## MCP 클라이언트에서 Chat 사용하기

Chat 엔진은 브라우저 외부에서도 접근할 수 있습니다. [MCP / A2A 탭](./mcp-tab.md)에서 **Heym Agent**를 켜면 MCP 클라이언트(Claude, Cursor 및 MCP를 지원하는 기타 모든 도구)가 동일한 엔진을 모든 기능과 함께 실행하는 단일 `heym_chat` 도구를 갖게 됩니다. **A2A 활성화**도 선택하면 다른 에이전트가 [A2A](../reference/a2a.md)를 통해 작업을 보낼 수 있으며, 이러한 대화는 목록에 네트워크 아이콘으로 표시됩니다. Workflow는 [Heym 노드](../nodes/heym-node.md)의 **Send Chat Message** 작업을 통해 이 엔진에 메시지를 보낼 수도 있습니다. 해당 대화에는 workflow 아이콘이 표시됩니다.

이러한 대화는 이 탭의 기록에 저장되며, 대화 목록에서 플러그 아이콘으로 표시됩니다. 대화를 열면 클라이언트가 무엇을 요청했는지 확인하고, Trigger된 도구 카드를 살펴보고, 스레드를 직접 이어갈 수 있습니다. 명확화 질문에 답하는 방식은 이 탭에서 시작된 턴이든 MCP 클라이언트에서 시작된 턴이든 동일하게 작동합니다.

MCP를 통해서는 Chat이 자격 증명을 나열하거나 선택하거나 생성하지 않습니다. Chat이 빌드하는 Workflow는 자격 증명 필드를 비워 두며, 응답에서 자격 증명이 필요한 노드를 명시하므로 편집기에서 설정할 수 있습니다.

데이터 테이블은 MCP를 통해서도 작동합니다. Chat은 열과 행을 직접 편집하고 테이블을 생성하여 Workflow에 연결할 수 있습니다. 테이블 질문 및 삭제 확인은 결과에 텍스트로 표시되므로 동일한 `conversation_id`로 응답하세요.

지식 베이스는 MCP를 통해서도 작동합니다. `heym_chat`에 문서가 답할 수 있는 질문을 하면 일치하는 지식 베이스를 검색하고 답변과 소스 문서를 함께 반환합니다.

Agent 메모리는 MCP를 통해서도 작동합니다. 삽입할 텍스트가 없으면 MCP 양식 elicitation을 지원하는 클라이언트는 자유 텍스트 필드에서 이를 요청합니다. 다른 클라이언트는 결과에서 질문을 받습니다. [MCP 탭 › Agent 메모리](./mcp-tab.md#agent-메모리)를 참고하세요.

## 컨텍스트 제한

Chat은 최근 메시지를 최대 25개까지 컨텍스트에 유지합니다. 오래된 메시지는 모델 제한 내에서 유지되도록 잘라냅니다.

## Workflow 생성하기

Chat에 Workflow를 생성, 빌드, 생성 또는 설정해 달라고 요청하면, 생성된 이름과 설명이 포함된 새 Workflow를 저장합니다. 응답에는 생성된 노드와 엣지의 읽기 전용 캔버스 미리보기와 새 브라우저 탭에서 Workflow 편집기를 여는 **Open workflow** 링크가 포함됩니다. Workflow를 실행하려면 미리보기 카드의 **Run** 버튼을 사용하십시오.

같은 Chat에서 이어지는 피드백은 새 Workflow를 생성하는 대신 해당 Workflow를 편집합니다. 예를 들어 Chat이 Workflow를 생성한 후 "승인 단계를 추가해 줘", "출력 형식을 변경해 줘" 또는 "şöyle yap"이라고 말하면 Chat이 저장된 Workflow를 업데이트하고 미리보기를 새로 고칩니다.

이는 일회성 답변이 아니라 재사용 가능한 자동화로 작업을 수행하고자 하는 요청에 가장 적합합니다.

## Kanban 작업 생성하기

"Fix login bug라는 작업을 추가해 줘" 또는 "Launch 보드에 Update documentation이라는 새 카드를 만들어 줘"와 같이 일상적인 언어로 Chat에 요청하십시오. 같은 요청에 설명을 포함할 수도 있습니다. Chat은 항상 선택된 보드의 첫 번째 열에 카드를 생성합니다.

워크스페이스에 여러 보드가 있고 특정 보드를 지정하지 않으면, Chat이 단일 선택 보드 선택기와 함께 일시 중지합니다. 보드를 선택하면 카드 생성이 완료됩니다. 슬래시 명령이나 특별한 메시지 형식은 필요하지 않습니다.

## Heym Work에 대해 질문하기

[Heym Work](../reference/heym-work.md)가 연결되어 있으면 Chat이 귀하로서 그곳에서 답할 수 있습니다. 일상적인 언어로 질문하세요. 예: "flow가 몇 개이고 마지막으로 어떻게 실행되었나요?", "내 world의 Orders 코너에는 무엇이 있나요?", "skill이 몇 개이고 어떤 것이 나와 공유되나요?", "마지막 Discover 검색에서 무엇을 찾았나요?", "송장을 읽는 skill에 대한 Discover 검색을 시작해 줘".

| 질문 대상 | Chat의 답변 |
|---------------|-------------------|
| **World** | 업계 world의 코너와 각 코너 뒤의 데이터 테이블 또는 workflow입니다. 코너 테이블의 행을 읽기 위해 Chat은 Heym의 해당 [데이터 테이블](./datatable-tab.md)을 읽으므로 Heym이 귀하의 접근 권한을 다시 확인합니다. |
| **Flows** | flow 수(각 trigger가 활성이므로 모두 활성으로 계산됨), 각 flow의 trigger, 단계 및 마지막 실행입니다. 지금 실행 중인 flow에 대해서는 Chat이 [실행 중인 항목](#실행-중인-항목-묻기)을 묻습니다. |
| **Skills** | skill 수, 본인 소유 및 공유된 수, 폴더별 수, 한 skill의 세부 정보(`SKILL.md`, 파일, Discover의 평가)입니다. |
| **Discover** | 최근 검색과 각 검색이 찾은 내용, 그리고 링크나 설명에서 시작한 새 검색입니다. 검색은 Heym Work에서 백그라운드로 실행됩니다. 결과를 읽으려면 다시 질문하고, Heym Work의 Discover 화면에서 결과를 가져오세요. |
| **Documentation** | Heym Work 자체 문서와 Heym Work로의 링크입니다. |

Heym Work는 화면에서와 동일하게 귀하의 Heym Work 역할을 적용합니다. Viewer는 world와 문서에 대해 질문할 수 있고, Flows, Skills, Discover에는 Editor 또는 Owner가 필요합니다. Heym Work 구성원이 아닌 사람이나 라이선스가 활성화되지 않은 설치에서는 Heym Work 문서만 검색할 수 있습니다. 비활성화된 Heym 계정은 아무것도 받지 못합니다. Heym Work가 답하지 않으면 Chat은 추측하지 않고 그렇다고 말합니다.

## 실행 중인 항목 묻기

"무엇이 실행 중이야?", "지금 몇 개의 Workflow가 활성 상태야?", "야간 보고서는 어느 노드에 있어?"와 같이 일상적인 언어로 질문하면 Chat이 실시간 현황을 보고합니다.

- **몇 개**의 실행이 진행 중인지, 실행 중과 사람 검토 대기로 구분하여 표시
- **어떤 Workflow**에 속하는지 이름으로 표시
- **얼마나 오래** 각 실행이 진행되었는지 (예: `1m 35s`, `3h 25m`)
- **어느 노드**가 현재 실행 중인지 캔버스 레이블로 표시하고, 마지막으로 완료된 노드도 함께 표시
- **각 실시간 실행에 대한 링크**로, 해당 실행이 재생되는 캔버스를 엽니다

[Human-in-the-Loop](../reference/human-in-the-loop.md) 또는 Codex 검토를 위해 일시 중지된 실행은 실행 중이 아니라 사용자의 응답을 기다리는 것으로 보고됩니다. 이는 헤더의 활성 실행 배지와 동일한 데이터이므로, Chat과 배지가 서로 다르게 표시되는 일은 없습니다. 이미 완료된 실행에 대해서는 대신 최근 실행을 요청하십시오. 이는 [Execution History](../reference/execution-history.md)를 읽습니다.

## 실행에 대해 묻기

에디터 또는 All History의 [Execution History](../reference/execution-history.md#ask-ai)에서 Workflow 실행을 선택하고 대화상자 제목 옆의 **AI에게 질문**을 클릭합니다. Chat은 메시지 상자 위에 두 개의 칩이 표시된 새 대화를 엽니다:

- **Workflow:** Workflow 이름
- **Execution:** 선택한 실행 ID의 첫 몇 글자

제외하려면 **×**를 클릭하여 칩을 삭제합니다. 그런 다음 “왜 이 실행에 이렇게 오랜 시간이 걸렸나요?”, “여기서 무엇이 실패했나요?” 또는 “이 문제를 해결할 수 있나요?”와 같은 질문을 입력합니다. 나머지 칩은 전체 ID와 함께 해당 메시지에 첨부되므로 Chat은 Workflow를 검색하는 대신 실행의 입력, 출력 및 노드별 추적을 직접 읽습니다. Workflow를 수정하기 위해 Chat은 [Workflow 생성](#workflow-saeng-seong)에 설명된 대로 변경 사항을 저장, 테스트 실행 및 확인합니다.

전송된 메시지에는 질문 아래에 칩이 표시됩니다. 칩은 해당 메시지에만 속하며, 동일한 대화 내의 후속 질문은 기록의 컨텍스트를 유지합니다.

## 알림에 대해 묻기

Chat은 정의한 [알림](./alerts-tab.md)에 관한 질문에 답할 수 있습니다.

- **무엇이 존재하는지** — "내 알림이 뭐가 있어?", "invoice workflow에 알림이 있어?", "지금 어떤 알림이 발동 중이야?"
- **어떻게 설정되었는지** — "비용 알림의 임계값이 얼마야?", "그건 어떻게 구성되어 있어?"
- **왜 그리고 언제 발동했는지** — "비용 알림이 왜 발동했어?", "이게 마지막으로 언제 Trigger됐어?"

"왜 발동했는지" 질문에 대해 Chat은 발동 기록을 읽고 실제 관측값, 임계값, 평가된 정확한 기간을 인용하며, 추가 세부 정보도 함께 제공합니다. 오류 알림의 경우 실패한 실행 ID와 오류 메시지, 비용 알림의 경우 모델별 지출, 실행 횟수 알림의 경우 Trigger 소스별 분석을 제공합니다. Chat은 알림이 발동했을 당시의 사실을 보고하며 기간을 다시 계산하지 않습니다. 기간이 이미 지났고 새로 계산하면 다른 결과가 나올 수 있기 때문입니다.

## User Rules

(설정에서 구성하는) [User Rules](../reference/user-settings.md)는 모든 Chat 대화에 시스템 수준 지침으로 자동 주입됩니다. 한 번 설정하면 모든 Chat 요청에 지속적인 기본 설정이 적용됩니다.


## Evals 작업

Chat은 프롬프트 스위트와 에이전트 스위트 모두에 대해 [Evals](./evals-tab.md)의 스위트를 생성, 변경 및 실행할 수 있습니다.

- **프롬프트 스위트**: "8개의 테스트 케이스로 내 지원 답변 프롬프트용 프롬프트 스위트를 만들고 gpt-4o와 gpt-4.1-mini를 비교해 줘". Chat은 예상 답변과 함께 테스트 케이스를 작성하고 평가 방법을 선택한 후 스위트를 저장합니다.
  - 스위트를 생성하기 전에 사용할 LLM 자격 증명과 모델을 결정합니다. LLM 자격 증명이 하나만 있는 경우 해당 자격 증명을 사용하고 이를 알리며, 그렇지 않으면 질문합니다.
  - LLM-as-Judge 채점의 경우 별도의 심사위원이 답변을 채점해야 하는지도 질문합니다.
- **에이전트 스위트**: "내 지원 에이전트가 항상 문서를 검색하고 이메일을 보내지 않는지 확인해 줘". Chat은 에이전트를 찾고 도구 검사 및 임계값을 저장합니다. 요청 시 Workflow를 실행하여 각 실행마다 다른 입력을 생성합니다.
  - 에이전트 스위트 실행은 실제 Workflow 실행이므로 부작용이 실제로 발생합니다. Chat은 시작하는 실행 횟수를 알려줍니다.
- **Baseline**: Chat은 에이전트의 기준선(baseline)을 세 가지 방식으로 다룰 수 있습니다.
  - 에이전트의 최신 실행 기록에서 보고합니다.
  - 시작한 실행 기록을 바탕으로 구축합니다("5번 실행하고 이를 baseline으로 사용해 줘").
  - 사용자가 제공한 수치를 저장합니다("baseline을 3초 p95 및 실행당 $0.01로 설정해 줘").
- **실행**: Chat은 실행을 최대 1분 동안 기다린 후 결과를 보고합니다.
  - 프롬프트 스위트의 경우: 각 모델의 통과 횟수와 실패한 케이스.
  - 에이전트 스위트의 경우: 통과율, 실패한 검사 및 기준선과의 편차.
  - 더 오래 걸리는 실행은 Evals에서 계속 진행되므로 Chat에 다시 확인하도록 요청하세요.

Chat이 스위트를 생성하거나 변경한 후 응답에는 저장된 Workflow 카드와 마찬가지로 스위트 이름, 유형 및 **Evals에서 열기** 버튼이 있는 카드가 표시됩니다. MCP를 통해 `heym_chat` 결과에는 해당 호출에서 저장된 모든 스위트의 링크가 나열됩니다.

동일한 작업이 `heym_chat`을 통해 MCP 클라이언트에서도 작동합니다([MCP 클라이언트에서 Chat 사용](#mcp-클라이언트에서-chat-사용) 참조). 평가 도구는 `heym_chat` 내부에 유지되며 MCP 클라이언트는 이를 별도의 도구로 보지 않습니다.

에디터의 AI 어시스턴트는 스위트를 생성하지 않습니다.

## 관련 문서

- [MCP / A2A Tab](./mcp-tab.md) – 이 엔진을 `heym_chat` 도구로 MCP 클라이언트에 노출합니다
- [Settings](../reference/user-settings.md) – 모든 채팅 요청에 적용되는 User Rules를 설정합니다
- [Credentials Tab](./credentials-tab.md) – API 키를 추가하고 관리합니다
- [Variables Tab](./global-variables-tab.md) – Chat에서 사용할 수 있는 전역 변수입니다
- [Node Types](../reference/node-types.md) – Workflow용 LLM 및 Agent 노드입니다
- [Agent Node](../nodes/agent-node.md) – 도구 호출 기능이 있는 AI Agent입니다
- [AI Assistant](../reference/ai-assistant.md) – 동일한 workflow builder DSL을 기반으로 하는 편집기 어시스턴트입니다
- [Execution History](../reference/execution-history.md) – 과거 실행 기록을 확인합니다 (헤더의 History 버튼)
- [Scheduled Tab](./scheduled-tab.md) – 예정된 Cron 실행 캘린더입니다 (Chat이 요약할 수 있는 동일한 데이터)
- [Alerts Tab](./alerts-tab.md) – Chat이 나열하고 설명할 수 있는 임계값 알림입니다
- [Contextual Showcase](../reference/contextual-showcase.md) – 이 페이지에 대한 간결한 인앱 안내입니다
- [Chat Voice (TTS & STT)](../reference/chat-voice.md) – 메시지를 소리 내어 읽고 ElevenLabs로 핸즈프리 대화를 진행합니다

## 도구 호출 및 컨텍스트 크기

어시스턴트가 도구를 호출할 때마다(Workflow 실행, 실행 목록 조회, 새 Workflow 생성) 대화에 접을 수 있는 카드가 나타납니다. 카드는 도구가 실행되는 동안 자동으로 펼쳐져 정확한 인수를 표시합니다. 도구가 완료되면 카드는 경과 시간과 함께 한 줄 요약으로 접힙니다. 아무 카드나 클릭하면 인수와 응답 요약을 다시 펼칠 수 있습니다.

입력란 아래의 작은 링 배지는 모델 윈도우 대비 현재 컨텍스트 사용량을 백분율로 표시합니다(예: `12% · ~9.2k`). 배지에 마우스를 올리면 시스템 Prompt, AGENTS.md, workflows 블록, 사용자 규칙, 기록, 작성 중인 입력의 내역을 확인할 수 있습니다. 사용량이 80%를 넘으면 링이 호박색으로, 95%가 되면 빨간색으로 바뀝니다.

사용량이 한계에 가까워지면 Heym은 Agent 노드가 사용하는 것과 동일한 메커니즘으로 이전 메시지를 짧은 요약으로 자동 압축합니다. "Context compressed" 카드가 인라인으로 나타나 어떤 일이 발생했는지 보여줍니다.
