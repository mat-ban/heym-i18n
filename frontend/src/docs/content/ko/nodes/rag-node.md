# RAG / 벡터 저장소

**RAG / Vector Store** 노드는 Retrieval Augmented Generation(RAG)을 위해 벡터 스토어에 문서를 삽입, upsert, 삭제, 검색합니다. 이를 사용하여 LLM 컨텍스트를 관련 문서로 보강하고, 해당 컨텍스트를 문서의 출처 시스템과 동기화 상태로 유지할 수 있습니다.

이 노드에는 백엔드를 선택하는 **Database** 드롭다운이 있습니다:

- **Qdrant** – 외부 Qdrant 서버에 벡터를 저장합니다(*RAG: Qdrant + OpenAI* credential 필요).
- **Postgres (pgvector)** – Heym 자체 Postgres 데이터베이스 내부에 벡터를 저장하며, 외부 서비스가 필요하지 않습니다(*RAG: Psql + OpenAI* credential 필요).

기본값은 하위 호환성을 위해 **Qdrant**입니다. Database를 변경하면 **Vector Store** 목록이 해당 데이터베이스가 지원하는 스토어로 필터링됩니다. 두 백엔드 모두 동일한 작업, 메타데이터 필터링, 하이브리드(벡터 + BM25) 검색, Cohere reranking을 지원합니다.

두 백엔드 모두 *RAG: Custom Embeddings* credential을 통해 접근할 수도 있습니다. 이 credential은 OpenAI를 OpenAI 호환 임베딩 endpoint로 대체하고 자체 벡터 스토어를 지정합니다. 이러한 credential로 생성된 스토어는 대상으로 하는 Database 아래에 나타납니다. [Custom Embeddings](../reference/integrations.md#custom-embeddings-rag)를 참조하십시오.

## Overview

| Property | Value |
|----------|-------|
| Inputs | 1 |
| Outputs | 1 |
| Output | `$nodeLabel.results` / `$nodeLabel.reranked` / `$nodeLabel.hybrid` / `$nodeLabel.count` (search), `$nodeLabel.point_id` (insert, upsert), `$nodeLabel.deleted` (delete) |

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `dbType` | `"qdrant"` \| `"pgvector"` | Vector store backend (default: `"qdrant"`) |
| `vectorStoreId` | UUID | Vector store from [Vectorstores](../tabs/vectorstores-tab.md) tab |
| `ragOperation` | `"insert"` \| `"upsert"` \| `"delete"` \| `"search"` | Operation type (also `operation`) |
| `documentContent` | expression | Document text to store (insert, upsert) |
| `documentMetadata` | JSON string | 저장된 문서의 메타데이터(insert, upsert). 값은 표현식을 지원하거나 전체 필드가 `$start.meta`와 같은 하나의 표현식일 수 있습니다. 유효한 JSON이 아닌 텍스트 또는 객체가 아닌 값은 메타데이터 없이 문서를 저장하는 대신 노드를 실패시킵니다 |
| `documentIdField` | string | Payload field holding the unique id (upsert, delete; default `doc_id`) |
| `documentId` | expression | Value of the unique id (upsert, delete) |
| `queryText` | expression | Search query (search only) |
| `searchLimit` | number | Max results (default: 5) |
| `metadataFilters` | JSON string | 검색용 메타데이터 필터(값은 표현식을 지원하거나 전체 필드가 `$start.filter`와 같은 하나의 표현식일 수 있습니다). 유효한 JSON이 아닌 텍스트 또는 객체가 아닌 값은 필터 없이 검색하는 대신 노드를 실패시킵니다 |
| `hybridSearch` | boolean | 벡터 검색과 BM25 키워드 검색 결합 (search 전용; 기본값: 꺼짐) |
| `enableReranker` | boolean | Use Cohere to rerank search results |
| `rerankerCredentialId` | UUID | Cohere or Decision Model credential for reranking |
| `rerankerTopN` | number | Number of top results to keep after reranking |

## Operations

나와 공유된 저장소에서 **Search**에는 읽기 공유가 필요합니다. **Insert**, **Upsert**, **Delete**에는 쓰기 공유가 필요합니다. 읽기 공유만 있으면 노드는 „Write access required for this operation“ 오류로 실패합니다. [Vectorstores › Sharing](../tabs/vectorstores-tab.md#sharing)을 참조하세요.

### Insert

벡터 스토어에 문서를 추가합니다.

| Field | Required | Description |
|-------|----------|-------------|
| `documentContent` | yes | Text to embed and store |
| `documentMetadata` | no | JSON object, e.g. `{"source": "user", "category": "general"}` |

**Output:** `$nodeLabel.success`, `$nodeLabel.point_id` (저장된 포인트 ID)

### Metadata expressions

메타데이터 값은 표현식을 허용하므로, 문서를 실행 컨텍스트와 함께 저장할 수 있습니다:

```json
{ "url": "$start.url", "category": "faq" }
```

표현식은 JSON이 파싱된 후에 해석되며, 텍스트로 치환되는 방식이 아닙니다. 따라서 따옴표나 줄바꿈이 포함된 값이 객체를 깨뜨릴 수 없습니다. 하나의 완전한 표현식인 값은 해석된 타입을 유지합니다 — `{"count": "$start.count"}`는 `"7"`이 아닌 숫자를 저장합니다 — 이는 검색 `metadataFilters`가 정확한 타입으로 매칭되기 때문에 중요합니다. `"page $start.count"`와 같은 혼합 텍스트는 문자열로 해석되며, 중첩된 객체와 배열도 순회됩니다.

동일한 규칙이 `upsert`와 검색의 `metadataFilters`에도 적용됩니다. 먼저 파싱되고 그 값이 이후에 동일한 규칙으로 해석됩니다. 따라서 `{"count": "$start.count"}`로 작성된 필터는 문자열 `"7"`이 아닌, insert가 저장한 숫자와 매칭됩니다.

전체 필드는 `$start.meta`와 같은 하나의 표현식이 되어 실행에서 객체를 가져올 수도 있습니다. 표현식은 한 번만 확인됩니다. 객체 또는 JSON 객체를 포함한 텍스트는 그대로 사용됩니다. 값은 이미 실행에서 비롯되므로 값 안의 `$`는 텍스트로 유지되고 숫자는 숫자로 유지됩니다.

비어 있음, `{}`, `null`은 자체 메타데이터를 저장하지 않습니다(그리고 필터 없이 검색합니다). JSON 객체가 아닌 다른 모든 것은 노드를 실패시킵니다. 유효한 JSON이 아닌 텍스트, 배열 또는 값, 그리고 객체로 확인되지 않는 표현식입니다. 문서를 메타데이터 없이 저장하면 해당 메타데이터로 필터링되는 모든 검색에서 문서가 제외됩니다.

### Which workflow stored a document

자체 `source` 없이 저장된 문서에는 이를 저장한 Workflow가 `source: "workflow:<workflow name>"`으로 각인됩니다. [Vectorstores](../tabs/vectorstores-tab.md) 탭은 이를 **Added workflow: _name_** 아래에 그룹화하므로, 스토어의 내용이 각 문서의 출처를 나타내며, 하나의 Workflow의 문서를 그룹으로 삭제할 수 있습니다. `documentMetadata`에서 `source`를 직접 설정하면 항상 각인보다 우선합니다.

### Upsert

문서를 삽입하거나, 동일한 고유 id로 이미 저장된 문서를 교체합니다.

id는 스토어의 내부 point id가 아닌 **payload 내부**의 필드이므로, 문서는 자체 시스템이 이미 사용하는 식별자 — CRM 레코드 id, SKU, 페이지 slug — 를 유지합니다. `documentIdField`는 해당 필드의 이름을 지정하고 `documentId`는 그 값을 전달합니다.

| Field | Required | Description |
|-------|----------|-------------|
| `documentId` | yes | Unique id of the document (supports expressions) |
| `documentContent` | yes | Text to embed and store |
| `documentIdField` | no | Payload field the id lives in (default `doc_id`) |
| `documentMetadata` | no | JSON object, e.g. `{"source": "crm", "url": "$start.url"}` (values support expressions) |

id 필드가 일치하는 모든 point가 먼저 제거되므로, 이전에 여러 청크로 저장된 문서는 중복되지 않고 전체로 교체됩니다. id 필드는 payload에 자동으로 기록되며, point id는 동일 문서의 upsert 전반에 걸쳐 안정적으로 유지됩니다.

**Output:** `$nodeLabel.point_id`, `$nodeLabel.document_id`, `$nodeLabel.replaced` (boolean —
whether an existing version was replaced), `$nodeLabel.replaced_count`
### Delete

동일한 고유 id로 문서를 제거합니다.

| Field | Required | Description |
|-------|----------|-------------|
| `documentId` | yes | 문서의 고유 id (표현식 지원) |
| `documentIdField` | no | id가 위치한 Payload 필드 (기본값 `doc_id`) |

**Output:** `$nodeLabel.deleted` – 하나 이상의 point가 일치하면 `true`, id가 저장소에 없으면 `false`입니다. `$nodeLabel.deleted_count`는 제거된 point 수를 나타냅니다.

존재하지 않는 id를 삭제하는 것은 오류가 아닙니다. 노드는 `deleted: false`와 함께 성공하므로, 정리 분기 앞에 가드를 둘 필요가 없습니다.

### Search

유사 문서에 대한 시맨틱 검색입니다.

| Field | Required | Description |
|-------|----------|-------------|
| `queryText` | yes | 검색 쿼리 |
| `searchLimit` | no | 최대 결과 수 (기본값: 5) |
| `metadataFilters` | no | 메타데이터로 필터링 (정확히 일치하는 JSON 객체, 값은 표현식 지원) |
| `hybridSearch` | no | 벡터 유사도와 BM25 키워드 일치 융합 ([하이브리드 검색](#하이브리드-검색) 참조) |
| `enableReranker` | no | 더 나은 관련성을 위해 Cohere reranking 활성화 |
| `rerankerCredentialId` | when reranking | Cohere credential |
| `rerankerTopN` | no | reranking 후 최종 결과 수 |

**Output:** `$nodeLabel.results` – `{ id, text, score, metadata }`의 배열

reranking이 활성화된 경우:

- `$nodeLabel.reranked`가 `true`가 됩니다
- 각 결과에 `relevance_score`도 포함됩니다
- `score`는 원래의 벡터 유사도 점수로 유지됩니다
- `relevance_score`는 Cohere reranker 점수입니다


#### 하이브리드 검색

벡터 검색은 쿼리와 동일한 의미를 가진 텍스트를 찾습니다. 정확한 단어만 포함된 텍스트는 제품 코드, 티켓 번호, 사람 이름, `ERR-4021`과 같은 오류 등 순위가 낮아질 수 있습니다. **하이브리드 검색**을 켜면 노드가 벡터 검색과 함께 키워드 검색을 실행하고 두 목록을 병합하므로 하나의 쿼리로 두 가지 유형의 일치 항목을 모두 찾을 수 있습니다.

1. 벡터 검색은 하이브리드 검색 없이 수행하는 것처럼 최상의 일치 항목을 반환합니다.
2. 키워드 검색은 드문 단어, 반복되는 단어, 짧은 문서에 가중치를 부여하는 **BM25**를 통해 쿼리 단어에 대해 저장된 텍스트의 점수를 매깁니다.
3. 순위가 매겨진 두 목록은 **reciprocal rank fusion**을 통해 병합됩니다. 두 목록의 상위권에 있는 문서가 1위를 차지하며, 한 목록에서만 발견된 문서도 계속 나타납니다.

메타데이터 필터는 두 검색 모두에 적용되며, Cohere reranker가 활성화되면 병합된 목록에서 실행됩니다.

각 결과에는 두 검색의 점수가 모두 포함됩니다:

| 필드 | 의미 |
|---|---|
| `score` | 0에서 1 사이의 융합 점수. `1`은 문서가 두 검색 모두에서 1위를 차지했음을 의미합니다. |
| `vector_score` | 벡터 유사도(0 ~ 1). 키워드 검색에서만 문서를 찾은 경우 `null`. |
| `keyword_score` | BM25 점수. 쿼리 단어 중 어느 것도 문서에 나타나지 않는 경우 `null`. |

하이브리드 검색이 실행된 경우 `$nodeLabel.hybrid`는 `true`입니다.

참고 사항:

- 융합된 `score`는 결과의 상대적 순위를 매깁니다. 이는 벡터 유사도가 아니므로 일반 검색에 맞춰진 임계값이 직접 적용되지 않습니다.
- 쿼리 단어는 소문자로 변환되고 공백 및 구두점으로 분할되므로 `ERR-4021`은 `err` 및 `4021`로 검색됩니다. 키워드 검색은 쿼리의 고유한 단어를 최대 16개까지 사용합니다.
- Qdrant: 컬렉션에 대한 첫 번째 하이브리드 검색은 `text` 페이로드 필드에 전체 텍스트 인덱스를 빌드하며, 여기에는 쓰기 권한이 있는 Qdrant 키가 필요합니다. 대규모 컬렉션의 경우 처음에 한 번 약간의 시간이 걸리며, 이후 검색에서는 인덱스를 재사용합니다.
- Postgres (pgvector): 데이터베이스 마이그레이션 `142_vsi_text_search_index`가 전체 텍스트 인덱스를 추가합니다. 업데이트 후 `alembic upgrade head`를 실행하세요. 하이브리드 검색은 인덱스 없이도 작동하지만 대형 스토어에서는 속도가 느려집니다.
- 키워드 검색은 모든 쿼리에 대해 가장 큰 가중치를 갖는 가장 드문 쿼리 단어부터 시작하여 최대 200개의 일치하는 문서를 읽습니다.
## Accessing Results

- `$ragNode.results.first().text` – 최상위 결과 내용
- `$ragNode.results.first().score` – 유사도 점수 (0–1), 또는 하이브리드 검색 시 융합 점수
- `$ragNode.results.first().keyword_score` – BM25 점수 (하이브리드 검색)
- `$ragNode.results.first().vector_score` – 벡터 유사도 (하이브리드 검색)
- `$ragNode.results.first().metadata.source` – 최상위 결과 메타데이터
- `$ragNode.results.map("item.text").join("\n\n")` – LLM 컨텍스트를 위해 연결
- `$ragNode.reranked` – reranking 적용 여부
- `$ragNode.hybrid` – 하이브리드 검색 적용 여부
- `$ragNode.count` – 반환된 결과 수
- `$ragNode.replaced` – upsert가 기존 문서를 대체했는지 여부
- `$ragNode.deleted` – delete가 무언가를 제거했는지 여부

## Example – Search

```json
{
  "type": "rag",
  "data": {
    "label": "searchDocs",
    "vectorStoreId": "vector-store-uuid",
    "ragOperation": "search",
    "queryText": "$userInput.body.text",
    "searchLimit": 5,
    "metadataFilters": "{\"category\": \"faq\"}",
    "enableReranker": true,
    "rerankerCredentialId": "cohere-credential-uuid",
    "rerankerTopN": 5
  }
}
```

## Example – 하이브리드 검색

```json
{
  "type": "rag",
  "data": {
    "label": "findTicket",
    "vectorStoreId": "vector-store-uuid",
    "ragOperation": "search",
    "queryText": "$userInput.body.text",
    "searchLimit": 5,
    "hybridSearch": true
  }
}
```

## Example – Insert

```json
{
  "type": "rag",
  "data": {
    "label": "insertDoc",
    "vectorStoreId": "vector-store-uuid",
    "ragOperation": "insert",
    "documentContent": "$userInput.body.text",
    "documentMetadata": "{\"source\": \"user_input\"}"
  }
}
```

## Example – Upsert

```json
{
  "type": "rag",
  "data": {
    "label": "syncDoc",
    "vectorStoreId": "vector-store-uuid",
    "ragOperation": "upsert",
    "documentIdField": "doc_id",
    "documentId": "$userInput.body.id",
    "documentContent": "$userInput.body.text",
    "documentMetadata": "{\"source\": \"crm\"}"
  }
}
```

## Example – Delete

```json
{
  "type": "rag",
  "data": {
    "label": "removeDoc",
    "vectorStoreId": "vector-store-uuid",
    "ragOperation": "delete",
    "documentIdField": "doc_id",
    "documentId": "$userInput.body.id"
  }
}
```

## Related

- [Why Heym](../getting-started/why-heym.md) – 에이전트 런타임의 일부로서의 내장 RAG
- [Node Types](../reference/node-types.md) – 모든 노드 유형 개요
- [Vectorstores Tab](../tabs/vectorstores-tab.md) – 벡터 스토어 생성 및 관리
- [Third-Party Integrations](../reference/integrations.md#qdrant) – Qdrant 및 Postgres (pgvector) credential 설정
- [Agent Node](./agent-node.md) – RAG 결과를 에이전트 컨텍스트로 사용
- [LLM Node](./llm-node.md) – RAG 결과를 LLM 시스템 Prompt에 공급

Set **Reranker Credential** (`rerankerCredentialId`) to a Cohere or Decision Model credential to rerank retrieved chunks against the query before returning them to context.
