# Slack Trigger

Węzeł **Slack Trigger** to punkt wejściowy bez danych wejściowych, który odbiera webhooki Slack Events API i automatycznie uruchamia workflow. Obsługuje wyzwanie weryfikacji URL Slacka oraz weryfikuje sygnatury żądań za pomocą signing secret.

## Przegląd

| Właściwość | Wartość |
|----------|-------|
| Wejścia | 0 |
| Wyjścia | 1 |
| Wyjście | `$nodeLabel.event`, `$nodeLabel.headers` |

## Parametry

| Parametr | Typ | Opis |
|-----------|------|-------------|
| `credentialId` | UUID | Poświadczenie `slack_trigger` lub poświadczenie `slack_bot` z signing secret |
| `slackEventScope` | string | Co uruchamia przebieg: `all` (domyślnie, każde zdarzenie), `messages` (wiadomość osoby w kanale lub DM), `directMessages` (DM do bota), `mentions` (bot jest wspomniany), `channel` (wiadomości w jednym kanale) |
| `slackEventChannel` | string | ID kanału dla zakresu `channel`, np. `C0123ABCD` |
| `slackEventFilesOnly` | boolean | **Tylko wiadomości z plikami**: przebieg uruchamia się tylko wtedy, gdy wiadomość zawiera pliki. Dodaj za triggerem węzeł [Slack](./slack-node.md) z **Download files**, aby zapisać je w Heym Drive. |

## Jedna aplikacja Slack, wiele workflow

Aplikacja Slack ma jeden adres Request URL w Event Subscriptions. Użyj adresu zdarzeń poświadczenia, `<Heym URL>/api/slack/events/<credential id>`, widocznego w panelu węzła i w oknie poświadczenia Slack Bot. Każdy Slack Trigger używający tego poświadczenia odbiera zdarzenia aplikacji, a każdy uruchamia się tylko dla własnego zakresu: jeden workflow może odpowiadać na DM, podczas gdy inny obserwuje `#support`. Własny adres webhook węzła nadal działa, gdy aplikację ma odbierać tylko ten jeden workflow.

## Wiadomości bezpośrednie

Aby uruchamiać się na DM, aplikacja potrzebuje zakresu `im:history`, zdarzenia bota `message.im` i włączonej karty **Messages Tab** z opcją „Allow users to send Slash commands and messages from the messages tab”. Manifest z poświadczenia Slack Bot ustawia wszystkie trzy. DM przychodzi z `$nodeLabel.event.channel_type` ustawionym na `im`, a odpowiedź na `$nodeLabel.event.channel` odpowiada w tej samej DM.

## Przewodnik konfiguracji

### 1. Utwórz dane logowania `slack_trigger`

1. Przejdź do **Settings → Credentials → New Credential**
2. Wybierz typ **Slack Trigger (Signing Secret)**
3. Wklej **Signing Secret** z aplikacji Slack:
   - W Slacku: **App settings → Basic Information → App Credentials → Signing Secret**
4. Zapisz dane logowania

### 2. Dodaj węzeł do workflow

1. Otwórz canvas workflow
2. Przeciągnij **Slack Trigger** z panelu węzłów na canvas
3. Kliknij węzeł, aby otworzyć panel właściwości
4. Wybierz swoje dane logowania `slack_trigger`
5. Skopiuj **Webhook URL** wyświetlony w panelu

### 3. Skonfiguruj aplikację Slack

1. W ustawieniach aplikacji Slack przejdź do **Event Subscriptions**
2. Włącz opcję **Enable Events**
3. Wklej Webhook URL w polu **Request URL**
4. Slack wysyła wyzwanie weryfikacji URL — Heym odpowiada automatycznie w ciągu milisekund
5. Pole zmienia kolor na zielony: ✓ Verified
6. Zasubskrybuj potrzebne **Bot Events** (np. `message.channels`, `reaction_added`)
7. Zapisz zmiany i w razie potrzeby ponownie zainstaluj aplikację w swoim workspace

## Pola wyjściowe

Po uruchomieniu węzła kolejne węzły mogą uzyskać dostęp do:

| Wyrażenie | Opis |
|------------|-------------|
| `$nodeLabel.event` | Pełny obiekt zdarzenia Slack |
| `$nodeLabel.event.type` | Typ zdarzenia (np. `"message"`, `"reaction_added"`) |
| `$nodeLabel.event.text` | Treść wiadomości (jeśli dotyczy) |
| `$nodeLabel.event.user` | ID użytkownika Slack, który wywołał zdarzenie |
| `$nodeLabel.event.channel` | ID kanału |
| `$nodeLabel.event.ts` | Znacznik czasu zdarzenia |
| `$nodeLabel.event.files` | Pliki udostępnione w wiadomości, jeśli są |
| `$nodeLabel.headers` | Oczyszczone nagłówki HTTP ze Slacka |

## Przykładowy workflow

**Wiadomość Slack → odpowiedź LLM → wysyłka Slack:**

```
slackTrigger → llm → slack
```

- Etykieta **slackTrigger**: `slackEvent`
- Wiadomość użytkownika **LLM**: `"Reply to this Slack message: $slackEvent.event.text"`
- Wiadomość **Slack**: `$llm.text`

## Bezpieczeństwo

- Żądania są weryfikowane za pomocą **HMAC-SHA256** z użyciem signing secret
- Znaczniki czasu starsze niż **5 minut** są odrzucane (zapobieganie atakom replay)
- Wrażliwe nagłówki (`x-slack-signature`, `authorization` itp.) są usuwane, zanim dotrą do kolejnych węzłów
- Jeśli nie ustawiono danych logowania, węzeł działa bez weryfikacji — zalecane wyłącznie do testów lokalnych

## Uwagi

- Heym odpowiada natychmiast `200 OK` i uruchamia workflow w tle — spełnia to wymóg 3-sekundowej odpowiedzi Slacka
- Webhook URL jest wyprowadzany z ID węzła i nigdy się nie zmienia, nawet po zmianie nazwy workflow
- Wystarczy jeden węzeł `slackTrigger` na workflow; do routowania różnych typów zdarzeń należy użyć węzłów **Switch** lub **Condition** w dalszej części workflow
