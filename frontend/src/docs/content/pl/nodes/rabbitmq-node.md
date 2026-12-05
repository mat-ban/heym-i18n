# RabbitMQ

Węzeł **RabbitMQ** wysyła lub odbiera wiadomości z kolejek i wymian RabbitMQ. Należy go używać w workflow sterowanych wiadomościami oraz do przetwarzania zdarzeń.

## Przegląd

| Właściwość | Wartość |
|----------|-------|
| Wejścia | 1 |
| Wyjścia | 1 |
| Wyjście | `$nodeLabel.status`, `$nodeLabel.message_id` (wysyłanie); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (odbieranie) |

## Parametry

| Parametr | Typ | Opis |
|-----------|------|-------------|
| `credentialId` | UUID | Dane logowania RabbitMQ z zakładki [Dane logowania](../tabs/credentials-tab.md) |
| `rabbitmqOperation` | `"send"` \| `"receive"` | Typ operacji |
| `rabbitmqExchange` | string | Nazwa wymiany (opcjonalna dla wysyłania) |
| `rabbitmqRoutingKey` | string | Klucz routingu (dla wysyłania) |
| `rabbitmqQueueName` | string | Nazwa kolejki (wymagana dla odbierania, opcjonalna dla wysyłania) |
| `rabbitmqMessageBody` | expression | Treść wiadomości dla wysyłania (obsługuje wyrażenia) |
| `rabbitmqDelayMs` | number | Nagłówek x-delay w ms (wtyczka opóźnionych wiadomości) |

## Operacje

### Wysyłanie

Publikuje wiadomość do kolejki lub wymiany.

| Pole | Wymagane | Opis |
|-------|----------|-------------|
| `rabbitmqMessageBody` | tak | Treść w formacie JSON lub string |
| `rabbitmqQueueName` | opcjonalne | Bezpośredni cel – kolejka |
| `rabbitmqExchange` | opcjonalne | Nazwa wymiany |
| `rabbitmqRoutingKey` | opcjonalne | Klucz routingu |
| `rabbitmqDelayMs` | opcjonalne | Opóźnienie w milisekundach |

**Wyjście:** `$nodeLabel.status` ("published"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### Odbieranie

Tryb trigger: workflow uruchamia się, gdy z skonfigurowanej kolejki przychodzi wiadomość. Gdy jest używany jako trigger, nie jest potrzebna krawędź wejściowa.

**Pola wyjściowe:**
- `$nodeLabel.body`: Payload wiadomości (przeanalizowana wartość JSON lub oryginalny tekst, jeśli JSON jest nieprawidłowy)
- `$nodeLabel.headers`: Słownik nagłówków wiadomości (wartości znormalizowane pod kątem zgodności z JSON)
- `$nodeLabel.message_id`: Identyfikator wiadomości jako ciąg lub `null`
- `$nodeLabel.routing_key`: Klucz routingu jako ciąg
- `$nodeLabel.exchange`: Nazwa exchange'a jako ciąg
- `$nodeLabel.timestamp`: Znacznik czasu wiadomości w formacie ciągu ISO 8601 lub `null`

#### Normalizacja nagłówków

Nagłówki RabbitMQ są normalizowane podczas dostarczania wiadomości, aby zapewnić pełną zgodność z JSON:
- **datetime / date**: Konwertowane na ciągi ISO 8601
- **bytes / bytearray**: Dekodowane jako tekst UTF-8 z zastąpieniem nieprawidłowych sekwencji bajtów
- **Decimal**: Konwertowane na ciągi, aby zachować dokładną precyzję liczbową bez zaokrągleń zmiennoprzecinkowych
- **Zagnieżdżone kontenery**: Słowniki, tablice i listy są konwertowane rekurencyjnie

#### Obsługa ponowień i dead-letter

Gdy wiadomości są kierowane z wymiany dead-letter (DLX) RabbitMQ, RabbitMQ dołącza tablicę `x-death` do nagłówków. Kolejne węzły (takie jak węzeł Condition) mogą sprawdzać liczniki ponowień lub metadane routingu za pomocą wyrażeń (gdzie `trigger` to etykieta węzła odbiorczego):

```javascript
$trigger.headers["x-death"][0].count > 3
```

## Przykład – wysyłanie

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

## Przykład – Odbiór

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

## Powiązane

- [Typy węzłów](../reference/node-types.md) – Przegląd wszystkich typów węzłów
- [Triggery](../reference/triggers.md) – RabbitMQ jako trigger workflow
- [Zakładka Dane logowania](../tabs/credentials-tab.md) – Dodawanie danych logowania RabbitMQ
- [Integracje zewnętrzne](../reference/integrations.md#rabbitmq) – Konfiguracja danych logowania RabbitMQ i szczegóły wtyczki opóźnień
