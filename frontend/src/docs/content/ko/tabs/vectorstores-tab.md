# Vectorstores 탭

**Vectorstores** 탭은 [RAG](../nodes/rag-node.md) 노드에서 사용하는 벡터 스토어를 관리합니다. 스토어를 생성하고, 문서를 업로드하며, 팀과 공유하십시오.

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ Vectorstores 데모 시청</a></p>

## 벡터 스토어 생성

1. **New Vector Store**를 클릭합니다
2. 이름과 선택적 설명을 입력합니다
3. 벡터 스토어 **credential**을 선택합니다 – *RAG: Qdrant + OpenAI*(외부 Qdrant 서버), *RAG: Psql + OpenAI*(pgvector를 통한 Heym 자체 Postgres 데이터베이스), 또는 *RAG: Custom Embeddings*(OpenAI 호환 임베딩 Endpoint, 두 백엔드 중 하나를 대상으로 함). credential이 스토어의 백엔드를 결정합니다.
4. 선택적으로 사용자 지정 컬렉션 이름을 설정합니다(기본값은 자동 생성됨)
5. 저장합니다

> 스토어의 백엔드는 생성 시점에 credential에 의해 고정됩니다. RAG 노드에서 **Database** 드롭다운은 일치하는 백엔드로 스토어를 필터링합니다.

## 문서 업로드

- **Upload files** – Drag and drop or pick several files. A store takes:
  - **Documents** – PDF, Word (DOCX), Excel (XLSX), Markdown, text, CSV and JSON
  - **Images** – PNG, JPEG, TIFF, WebP and BMP, read with the same Tesseract OCR as the
    [Converter](../nodes/converter-node.md) node, language detected automatically
  - **Audio** – mp3, wav, ogg, opus (WhatsApp voice notes) and flac, transcribed with the Converter's Whisper model on your
    own instance; each chunk keeps where it starts and ends in the recording
    (`start_seconds`, `end_seconds`)
  - **Any other plain-text file** – a file such as `notes` or `README` is read as text when
    it is valid UTF-8
- **Word 문서** – 본문을 순서대로 읽습니다: 단락, 표 행, 콘텐츠 컨트롤, 텍스트 상자. 변경 내용 추적은 수락된 것으로 간주됩니다. 머리글, 바닥글, 각주, 메모는 제외됩니다
- **Excel 통합 문서** – 모든 워크시트를 읽습니다. 첫 번째 비어 있지 않은 행이 열 이름이 되고, 그 이후의 각 행이 CSV 행처럼 하나의 chunk(`Column: value | Column: value`)가 됩니다. 각 chunk는 Excel에 표시되는 `sheet`와 `row` 번호를 유지합니다. 이름이 없는 열은 해당 열 문자로 지칭되며, 수식은 Excel이 마지막으로 저장한 값으로 읽힙니다
- **Scanned PDFs** – pages without a text layer are read with OCR, up to 200 such pages per file
- **Background uploads** – audio and PDFs with scanned pages take minutes, so Heym reads them in
  the background. They show at the top of the store's items as *Transcribing* or *Reading scanned
  pages* and turn into a normal source when their chunks are in. A failed one shows why and can
  be dismissed. With **Override existing files**, the old version stays searchable until the new
  one is ready
- **중복 처리** – 중복 파일명을 덮어쓸지 건너뛸지 선택합니다
- **진행 상황** – 수집 중 업로드 진행 상황이 표시됩니다

읽을 수 있는 텍스트가 없는 이미지, 텍스트가 없는 Word 문서 또는 Excel 통합 문서, 음성이 없는 오디오 파일, 다른 유형의 바이너리 파일은 메시지와 함께 거부됩니다.

## 콘텐츠 관리

- **항목 보기** – 스토어별 소스 그룹과 문서 수를 확인합니다. 업로드된 파일은
  파일명 아래에 그룹화되며, 자체 `source`가 없는 상태로 [RAG 노드](../nodes/rag-node.md)가
  저장한 문서는 **Added workflow: _name_** 아래에 그룹화되어 해당 문서를 기록한
  Workflow의 이름을 표시합니다
- **소스 삭제** – 특정 파일 또는 소스 그룹을 스토어에서 제거합니다. 하나의 Workflow가
  추가한 모든 항목도 포함됩니다
- **스토어 편집** – 이름, 설명 또는 credential을 변경합니다
- **검색** – `query`(및 1~20 범위의 `limit`, 기본값 5)와 함께 `POST /api/vector-stores/{id}/search`를 호출하면 RAG 노드의 검색이 반환할 청크들을 가장 잘 일치하는 순서대로 각각의 점수 및 소스와 함께 반환합니다. Heym Work의 RAG 화면은 이를 사용해 검색(retrieval)을 테스트합니다

## 공유

소유자는 이메일 또는 팀과 store를 공유하며 각 공유에 대해 권한을 선택합니다:

| 권한 | 사용자가 할 수 있는 작업 |
|------------|----------------------|
| **Read** | store와 해당 문서를 보고, 검색하고, RAG `search` 작업에서 사용 |
| **Write** | Read가 허용하는 모든 작업과 문서 업로드, 문서 및 chunk 삭제, 실패한 백그라운드 업로드 무시, RAG `insert`, `upsert`, `delete` 작업 실행 |

대화 상자의 드롭다운에서 공유 권한을 변경하거나 공유를 제거합니다
store 이름 바꾸기, 삭제 및 공유는 소유자에게만 있습니다
권한 기능이 생기기 전에 생성된 공유는 **Read**입니다
여러 공유를 통해 store에 접근하는 사용자는 가장 강한 권한을 받습니다
공유된 store는 카드에 권한을 표시합니다(**Shared · Read** 또는 **Shared · Write**)
`POST /api/vector-stores/{id}/shares` 및 `/team-shares`는 `permission`(`read` 또는 `write`, 기본값 `read`)을 받습니다. 기존 사용자나 팀을 다시 게시하면 해당 권한이 업데이트됩니다

## Chat 및 MCP에서

[Chat](./chat-tab.md), Heym Work의 Chat, `heym_chat` [MCP 도구](./mcp-tab.md) 및 [A2A](../reference/a2a.md)는 vector store를 지식 베이스로 취급합니다:

- **질문하기** – store의 이름이나 설명이 질문과 맞으면, 예를 들어 "디지털 상품에 대한 환불 정책은 어떻게 되나요?"와 같으면 Chat은 Workflow를 실행하기 전에 해당 store를 검색하고 일치하는 chunk에서 답변하며 사용한 문서를 명시합니다. 한 단계에서 최대 5개의 store를 검색할 수 있으며, 어느 것도 질문을 다루지 못하면 그렇게 알려 줍니다
- **store 및 문서 나열** – 어떤 지식 베이스가 있는지, 또는 한 지식 베이스에 어떤 문서가 있는지 물어보세요. Chat은 각 문서를 chunk 수와 함께 나열합니다
- **접근** – Chat은 사용자가 소유한 store와 직접 또는 팀을 통해 공유된 store에 접근하며, Heym Work와 동일한 search endpoint를 통해 검색합니다
- **설명이 중요합니다** – 매 턴마다 Chat에는 최대 50개 store의 이름과 설명 첫 200자가 표시됩니다(나머지는 요청 시 나열). 따라서 store에 무엇이 있는지 간단히 설명하면 올바른 store를 선택하는 데 도움이 됩니다

## Workflow에서 사용

[RAG 노드](../nodes/rag-node.md)에서 이름으로 벡터 스토어를 선택합니다. 노드는 관련 청크를 검색하여 LLM 컨텍스트를 보강합니다.

## 관련 항목

- [Credentials 탭](./credentials-tab.md) – 벡터 스토어 credential 설정(Qdrant, Postgres 또는 사용자 지정 임베딩)
- [RAG 노드](../nodes/rag-node.md) – 노드 레퍼런스
- [Workflows 탭](./workflows-tab.md) – RAG를 사용하는 Workflow 생성
- [Contextual Showcase](../reference/contextual-showcase.md) – 대시보드 화면을 위한 간략한 페이지 가이드
