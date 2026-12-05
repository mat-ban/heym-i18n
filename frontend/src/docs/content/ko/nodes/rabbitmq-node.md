# RabbitMQ

**RabbitMQ** 노드는 RabbitMQ 큐 및 익스체인지와 메시지를 주고받습니다. 메시지 기반 Workflow와 이벤트 처리에 사용하십시오.

## 개요

| 속성 | 값 |
|----------|-------|
| 입력 | 1 |
| 출력 | 1 |
| 출력 | `$nodeLabel.status`, `$nodeLabel.message_id`(전송); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp`(수신) |

## 파라미터

| 파라미터 | 타입 | 설명 |
|-----------|------|-------------|
| `credentialId` | UUID | [Credentials](../tabs/credentials-tab.md)의 RabbitMQ credential |
| `rabbitmqOperation` | `"send"` \| `"receive"` | 작업 유형 |
| `rabbitmqExchange` | string | 익스체인지 이름 (송신 시 선택 사항) |
| `rabbitmqRoutingKey` | string | 라우팅 키 (송신 시) |
| `rabbitmqQueueName` | string | 큐 이름 (수신 시 필수, 송신 시 선택 사항) |
| `rabbitmqMessageBody` | expression | 송신용 메시지 본문 (표현식 지원) |
| `rabbitmqDelayMs` | number | x-delay 헤더 (밀리초, 지연 메시지 플러그인) |

## 작업

### 송신

큐 또는 익스체인지에 메시지를 발행합니다.

| 필드 | 필수 | 설명 |
|-------|----------|-------------|
| `rabbitmqMessageBody` | 예 | JSON 또는 문자열 본문 |
| `rabbitmqQueueName` | 선택 사항 | 직접 큐 대상 |
| `rabbitmqExchange` | 선택 사항 | 익스체인지 이름 |
| `rabbitmqRoutingKey` | 선택 사항 | 라우팅 키 |
| `rabbitmqDelayMs` | 선택 사항 | 지연 시간 (밀리초) |

**출력:** `$nodeLabel.status` ("published"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### 수신

트리거 모드: 구성된 큐에서 메시지가 도착하면 workflow가 시작됩니다. 트리거로 사용할 때는 수신 엣지가 필요하지 않습니다.

**출력 필드:**
- `$nodeLabel.body`: 메시지 payload(파싱된 JSON 값 또는 JSON이 유효하지 않은 경우 원시 텍스트)
- `$nodeLabel.headers`: 메시지 헤더 딕셔너리(JSON 호환성을 위해 정규화된 값)
- `$nodeLabel.message_id`: 메시지 ID 문자열 또는 `null`
- `$nodeLabel.routing_key`: Routing key 문자열
- `$nodeLabel.exchange`: Exchange 이름 문자열
- `$nodeLabel.timestamp`: ISO 8601 문자열로 형식화된 메시지 타임스탬프 또는 `null`

#### 헤더 정규화

RabbitMQ 헤더는 완전한 JSON 호환성을 보장하기 위해 메시지 전달 중에 정규화됩니다:
- **datetime / date**: ISO 8601 문자열로 변환됩니다
- **bytes / bytearray**: 유효하지 않은 바이트 시퀀스가 대체된 UTF-8 텍스트로 디코딩됩니다
- **Decimal**: 부동 소수점 반올림 없이 정확한 숫자 정밀도를 유지하기 위해 문자열로 변환됩니다
- **중첩 컨테이너**: 딕셔너리, 배열, 리스트가 재귀적으로 변환됩니다

#### 재시도 및 데드 레터 처리

메시지가 RabbitMQ 데드 레터 익스체인지(DLX)에서 라우팅되면 RabbitMQ는 헤더에 `x-death` 배열을 첨부합니다. 다운스트림 노드(예: Condition 노드)는 표현식을 사용하여 재시도 횟수나 라우팅 메타데이터를 검사할 수 있습니다(`trigger`는 수신 노드의 레이블입니다):

```javascript
$trigger.headers["x-death"][0].count > 3
```

## 예제 – 송신

```json
{
  "type": "rabbitmq",
  "data": {
    "label": "publishMessage",
    "credentialId": "rabbitmq-credential-uuid",
    "rabbitmqOperation": "send",
    "rabbitmqQueueName": "tasks",
    "rabbitmqMessageBody": "$userInput.body"
  }
}
```

## 예시 – 수신

```json
{
  "type": "rabbitmq",
  "data": {
    "label": "incomingTask",
    "credentialId": "rabbitmq-credential-uuid",
    "rabbitmqOperation": "receive",
    "rabbitmqQueueName": "tasks"
  }
}
```

## 관련 항목

- [Node Types](../reference/node-types.md) – 모든 노드 유형 개요
- [Triggers](../reference/triggers.md) – Workflow Trigger로서의 RabbitMQ
- [Credentials Tab](../tabs/credentials-tab.md) – RabbitMQ credential 추가
- [Third-Party Integrations](../reference/integrations.md#rabbitmq) – RabbitMQ credential 설정 및 지연 플러그인 세부 정보
