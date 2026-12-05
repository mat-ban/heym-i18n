# Heym

Węzeł **Heym** odczytuje workflows, historię wykonań i [tablice kanban](../tabs/board-tab.md), a także wysyła wiadomości do [Heym Chat](../tabs/chat-tab.md). Użyj go do budowania inwentaryzacji instancji, zestawień wykonań lub raportów o kartach na tablicy albo do przekazywania zadania asystentowi Heym z poziomu workflow.

## Przegląd

| Właściwość | Wartość |
|----------|-------|
| Wejścia | 1 |
| Wyjścia | 1 lub 2 (OUT i QUESTION) z Send Chat Message, gdy czeka na odpowiedź i zapisuje historię czatu |
| Operacje | `listWorkflows`, `getWorkflow`, `getExecutionHistory`, `getBoard`, `getBoardColumn`, `getBoardCardId`, `sendChatMessage` |
| Dane logowania | Brak wymaganych |

## Parametry

| Parametr | Typ | Opis |
|-----------|------|-------------|
| `heymOperation` | Select | Który odczyt ma zostać wykonany |
| `heymWorkflowId` | UUID | Docelowy workflow. Wymagane dla `getWorkflow` i `getExecutionHistory`. Ustaw je na `all` w `getExecutionHistory`, aby odczytać każdy workflow, do którego masz dostęp. Obsługuje wyrażenia. |
| `heymLimit` | String | Maksymalna liczba zwracanych wierszy. **Pozostaw puste lub wpisz `0`, aby zwrócić wszystko** — to jest wartość domyślna. Obsługuje wyrażenia. |
| `heymStatus` | String | Opcjonalny filtr statusu dla `getExecutionHistory`. Obsługuje wyrażenia. |
| `heymSinceDays` | String | Opcjonalny zakres wsteczny w dniach dla `getExecutionHistory`. Obsługuje wyrażenia. |
| `heymBoardId` | UUID | **Board ID** dla `getBoard`. Użyj UUID tablicy z adresu URL karty Tablica. |
| `heymBoardColumnId` | UUID | **Column ID** dla `getBoardColumn`. Użyj UUID kolumny z `getBoard`. |
| `heymBoardCardId` | UUID | **Card ID** dla `getBoardCardId`. Użyj UUID karty z `getBoardColumn` lub ostatniego segmentu adresu URL karty. |
| `heymChatMessage` | String | **Message** dla `sendChatMessage`. Wymagane, maksymalnie 20 000 znaków. Obsługuje wyrażenia. |
| `heymChatNoHistory` | Boolean | **Don't save chat history**. Domyślnie wyłączone. |
| `heymChatContinue` | Boolean | **Continue a conversation**. Domyślnie wyłączone. Nie można włączyć jednocześnie z **Don't save chat history**. |
| `heymChatConversationId` | UUID | **Conversation ID** do kontynuacji. Wyświetlane, gdy włączone jest **Continue a conversation**. Obsługuje wyrażenia. |
| `heymChatFireAndForget` | Boolean | **Don't wait for the reply**. Domyślnie wyłączone. |

Selektor workflow to przeszukiwalna lista rozwijana zawierająca wszystkie workflows, do których masz dostęp. W Get Execution History jej pierwszy element to **All workflows**.

Użyj przeszukiwalnego selektora, aby wybrać dostępną tablicę według nazwy. Dla kolumny lub karty najpierw wybierz jej tablicę, a następnie wybierz kolumnę według nazwy albo kartę według tytułu. Wybór wypełnia odpowiednie pole ID. Możesz też wpisać UUID lub wyrażenie bezpośrednio w tym polu. Gdy Heym jest podłączony jako narzędzie Agent, użyj ikony Agent obok ID, aby agent mógł dostarczyć je w czasie wykonania.

## Zakres dostępu

Wyniki są ograniczone do **użytkownika, do którego należy wykonanie** — tego samego użytkownika, dla którego rozwiązują się jego dane logowania i zmienne globalne:

- **Ktoś uruchamia workflow.** Wykonanie rozpoczęte z canvasu, API, tokenu wykonania, Chat lub MCP czyta z zasięgiem osoby, która je rozpoczęła. Współpracownik uruchamiający udostępniony workflow widzi workflows, które sam może otworzyć, a nie workflows właściciela.
- **Nikt go nie uruchamia.** Wykonania z Cron, portalu, zdarzeń platformy, anonimowych webhooków i inne wykonania wyzwalane należą do **właściciela workflow**, więc węzeł czyta z zasięgiem właściciela.

Dla tego użytkownika widoczny zbiór obejmuje:

- workflows, których jest właścicielem,
- workflows udostępnione mu bezpośrednio,
- workflows udostępnione zespołowi, do którego należy,
- każdy workflow w instancji, gdy jest [administratorem instancji](../tabs/workflows-tab.md#instance-administration).

Ten sam workflow może więc zwracać różne wyniki w zależności od tego, kto go uruchamia. Zaplanowany raport zbudowany na tym węźle zwraca widok właściciela przy każdym uruchomieniu Cron, a współpracownik testujący go z edytora widzi własny.

> **Uprawnienia zapisu sięgają wykonań wyzwalanych.** Każdy z uprawnieniem **Write** do workflow może umieścić Cron lub inny trigger przed węzłem Heym. Takie wykonanie należy do właściciela, więc czyta z jego zasięgiem, a jego wyjście trafia do historii wykonań workflow, którą współpracownicy mogą otworzyć. Przyznaj **Read** osobom, które nie powinny mieć dostępu do tego, co ty; zobacz [Sharing Workflows](../reference/workflow-organization.md#sharing-workflows). Aby trzymać dane wykonań workflow z dala od każdego węzła Heym, włącz [Encrypt run history](../reference/run-history-encryption.md): zaszyfrowane wykonania są liczone, ale nigdy nie są wyświetlane. Trzymaj sekrety w danych logowania, zamiast wklejać je w pola węzła, ponieważ **Get Workflow** zwraca konfigurację węzła w postaci, w jakiej została zapisana.

Workflow, do którego nie masz dostępu, i workflow, który nie istnieje, dają ten sam komunikat błędu, więc węzła nie można użyć do sondowania identyfikatorów workflow.

Operacje tablicy korzystają z uprawnień tablicy. Użytkownik wykonania może odczytywać tablice, których jest właścicielem lub które są mu udostępnione bezpośrednio albo przez zespół. Kolumny i karty dziedziczą dostęp po tablicy nadrzędnej.

**Send Chat Message** podlega tej samej zasadzie: wiadomość trafia do Chat osoby, która uruchomiła workflow, a przy wykonaniu Cron, portalu, zdarzenia lub innym wyzwalanym — do Chat właściciela workflow. Współpracownik uruchamiający udostępniony workflow pisze do własnego Chat z własnym modelem domyślnym, nigdy do właściciela. Ponieważ współpracownik z **Write** może umieścić trigger przed węzłem, może sprawić, że Chat właściciela podejmie działania, w tym budowanie workflow, tak samo jak wykonania wyzwalane korzystają z danych logowania właściciela. Udostępniaj **Read** osobom, które nie powinny tego robić.

## Operacje

### List Workflows

Zwraca każdy workflow, do którego użytkownik wykonania ma dostęp, od najświeżej zaktualizowanego.

| Wyrażenie | Opis |
|------------|-------------|
| `$nodeLabel.workflows` | Tablica podsumowań workflows |
| `$nodeLabel.workflows[0].id` | UUID workflow |
| `$nodeLabel.workflows[0].name` | Nazwa workflow |
| `$nodeLabel.workflows[0].description` | Opis lub `null` |
| `$nodeLabel.workflows[0].active` | Czy workflow jest aktywny |
| `$nodeLabel.workflows[0].folder_id` | UUID folderu lub `null` |
| `$nodeLabel.workflows[0].updated_at` | Znacznik czasu ISO ostatniego zapisu |
| `$nodeLabel.workflows[0].node_count` | Liczba węzłów w workflow |
| `$nodeLabel.total` | Pełna liczba dostępnych pozycji **przed** zastosowaniem limitu |

`total` celowo oznacza liczbę bez limitu, dzięki czemu `$inventory.total` nadal podaje rzeczywisty rozmiar, gdy liczba zwracanych wierszy jest ograniczona. Wyczyszczenie pola **Limit** lub ustawienie go na `0` zwraca wszystkie workflows — i jest to wartość domyślna.

### Get Workflow

Zwraca tożsamość i kształt jednego workflow.

| Wyrażenie | Opis |
|------------|-------------|
| `$nodeLabel.id`, `$nodeLabel.name`, `$nodeLabel.description` | Tożsamość workflow |
| `$nodeLabel.active`, `$nodeLabel.folder_id`, `$nodeLabel.updated_at` | Metadane workflow |
| `$nodeLabel.node_count` | Liczba węzłów |
| `$nodeLabel.nodes` | Tablica `{ id, type, label, position, data }` |
| `$nodeLabel.edges` | Tablica `{ id, source, target, sourceHandle, targetHandle }` |

`data` to **pełna konfiguracja węzła** — każde pole w postaci, w jakiej zostało zapisane. Właśnie to umożliwia audyt: nie można przeskanować workflow w poszukiwaniu klucza API, który ktoś wkleił w pole, jeśli węzeł odmawia pokazania tego pola.

Nie przyznaje to żadnego dostępu, którego użytkownik wykonania już nie miał. Węzeł jest ograniczony do workflows, które ten użytkownik i tak może otworzyć w edytorze (właściciel przy wykonaniu wyzwalanym), a zapisane sekrety danych logowania nadal tu nie trafiają: dane węzła zawierają wyłącznie **identyfikatory** danych logowania, podczas gdy same sekrety są przechowywane w formie zaszyfrowanej w tabeli danych logowania.

### Skanowanie w poszukiwaniu zakodowanych na stałe sekretów

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

Przekaż agentowi `$detail.nodes` i poproś go o oznaczenie każdej wartości `data`, która wygląda jak aktywny klucz lub token. Pola warte uwagi to te z wolnym tekstem — `curl` w węzłach HTTP, `userMessage` i `systemInstruction` w węzłach LLM i Agent oraz treści narzędzi Pythona — ponieważ identyfikator danych logowania to nieszkodliwy UUID, ale wklejony `sk-…` już nie.

### Pobieranie historii wykonań

Zwraca wpisy historii wykonań dla jednego workflow lub, gdy wybierzesz **All workflows**, dla każdego workflow, do którego masz dostęp — od najnowszych.

| Wyrażenie | Opis |
|------------|-------------|
| `$nodeLabel.executions` | Tablica wpisów historii |
| `$nodeLabel.executions[0].id` | UUID wykonania |
| `$nodeLabel.executions[0].status` | `success`, `error` itd. |
| `$nodeLabel.executions[0].started_at` | Znacznik czasu ISO |
| `$nodeLabel.executions[0].execution_time_ms` | Czas trwania rzeczywisty |
| `$nodeLabel.executions[0].trigger_source` | Co uruchomiło wykonanie, na przykład `cron` lub `heym_event` |
| `$nodeLabel.executions[0].recovered` | Czy wykonanie zostało odzyskane po awarii |
| `$nodeLabel.executions[0].inputs` | Co otrzymało wykonanie — payload triggera lub dane wejściowe wywołującego |
| `$nodeLabel.executions[0].outputs` | Dane wyjściowe workflow dla tego wykonania |
| `$nodeLabel.workflow_id`, `$nodeLabel.workflow_name` | Workflow, do którego należy historia, lub `null` przy **All workflows** |
| `$nodeLabel.executions[0].workflow_id`, `$nodeLabel.executions[0].workflow_name` | Przy **All workflows**, workflow, do którego należy każde uruchomienie |
| `$nodeLabel.total` | Łączna liczba pasujących wykonań **przed** zastosowaniem limitu |
| `$nodeLabel.by_status` | Liczby kluczowane według statusu, na przykład `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | Początek okna czasowego lub `null` dla pełnej historii |
| `$nodeLabel.encrypted_skipped` | Wykonania pominięte w `executions`, ponieważ ich workflow [szyfruje historię wykonań](../reference/run-history-encryption.md) |

Wpisy zawierają zarówno `inputs`, jak i `outputs` — co wykonanie otrzymało i co zwróciło — ale nigdy `node_results`: ślad poszczególnych węzłów to największa kolumna w tabeli i przyćmiłaby wszystko poniżej. Aby uzyskać pełny ślad, należy pobrać pojedyncze wykonanie przez API.

`total` i `by_status` zawsze opisują **całą** pasującą historię, nawet gdy **Limit** ogranicza zwracane wpisy — dzięki temu można pobrać pięć najnowszych wykonań i nadal podać dokładną liczbę błędów.

Pozostaw **Since (days)** puste, aby objąć wszystko, **Status filter** puste, aby uwzględnić każdy status, a **Limit** puste lub `0`, aby zwrócić każdy wpis.

**All workflows** obejmuje ten sam zbiór co [List Workflows](#list-workflows), a `total` i `by_status` liczą wtedy wykonania w całym tym zbiorze. Odpowiada na pytania dotyczące całej instancji w jednym węźle, na przykład ile wykonań nie powiodło się w ciągu ostatniego dnia, bez wcześniejszego iterowania po liście workflows.

### Odczyt tablic

| Operacja | Wynik |
|-----------|--------|
| **Get Board** (`getBoard`) | `id`, `name`, `description`, `auto_advance` i `columns` tablicy w kolejności tablicy. Każda kolumna ma `id`, `board_id`, `name`, `position` i `color`. |
| **Get Board Column** (`getBoardColumn`) | Pola kolumny, `ai_instructions` oraz `cards` w kolejności kolumny. Każda karta ma `id`, `board_id`, `column_id`, `title`, `position`, `run_status` i `path`. Pusta kolumna zwraca `cards: []`. |
| **Get Board Card by ID** (`getBoardCardId`) | Pola karty oraz `content`, `card_metadata`, `created_at` i `updated_at`. Obiekt `fields` zawiera `assignee_user_id`, `priority`, `due_date` i `labels`. |

Na przykład ustaw **Board ID** na `$input.board_id` w węźle o etykiecie `board`. W następnym węźle Heym o etykiecie `column` ustaw **Column ID** na `$board.columns[0].id`. Jeśli kolumna ma karty, przekaż `$column.cards[0].id` do **Get Board Card by ID**. Użyj zwróconego `path` wraz z adresem Heym, aby połączyć bezpośrednio z kartą.

Użyj `$board.columns[0].name` jako nazwy kolumny i `$column.cards[0].title` jako nazwy wyświetlanej karty.

### Send Chat Message

Wysyła jedną wiadomość do [Heym Chat](../tabs/chat-tab.md), tego samego asystenta co karta Chat, MCP `heym_chat` i A2A. Potrafi odpowiadać, korzystać ze swoich narzędzi, uruchamiać workflows i budować: zapisywać, testować i kończyć workflows oraz tworzyć umiejętności. Tura używa **Chat default model** użytkownika, do którego należy wykonanie, więc węzeł nie ma pola modelu ani danych logowania. Wybierz ten model na karcie Chat; bez niego węzeł kończy się niepowodzeniem i informuje o tym.

| Przełącznik | Wyłączony (domyślnie) | Włączony |
|--------|---------------|----|
| **Don't save chat history** | Tura jest zapisywana jako rozmowa na karcie Chat i wyświetlana z ikoną workflow | Tura działa w tymczasowej rozmowie, która nigdy nie jest wyświetlana i jest usuwana po zakończeniu tury |
| **Continue a conversation** | Rozpoczyna się nowa rozmowa | Wiadomość jest zapisywana w rozmowie o podanym **Conversation ID** |
| **Don't wait for the reply** | Węzeł czeka na odpowiedź | Węzeł zwraca wynik, gdy tylko wiadomość zostanie przyjęta; tura kończy się w tle |

**Don't save chat history** i **Continue a conversation** nie mogą być włączone jednocześnie: rozmowa, która jest kontynuowana, jest zapisywana.

Przy włączonym **Continue a conversation** rozmowa, która została usunięta, nie istnieje lub należy do kogoś innego, powoduje błąd węzła `Conversation not found or not accessible`. Węzeł nigdy nie rozpoczyna wtedy nowej rozmowy. Rozmowa, która nadal trwa, również powoduje błąd węzła. Przy **Don't wait for the reply** te sprawdzenia nadal odbywają się przed zwróceniem wyniku przez węzeł.

**Wyjścia.** Gdy węzeł czeka na odpowiedź i zapisuje historię czatu, ma dwa wyjścia:

| Tura kończy się | Wyjście | `status` |
|--------------------|--------|----------|
| Odpowiedzią | OUT | `completed` |
| Zatrzymaniem na karcie Chat, gdy węzeł czeka | OUT | `canceled` |
| Pytaniem doprecyzowującym | QUESTION | `input_required` |
| Formularzem danych logowania do wypełnienia | QUESTION | `auth_required` |

Wyjście QUESTION nie wstrzymuje wykonania. Połącz je z węzłem, który pyta osobę, na przykład Slack lub e-mail, i odpowiedz w późniejszym wykonaniu, używając **Continue a conversation** i tego samego `conversation_id`.

Przy **Don't wait for the reply** odpowiedź nigdy nie dociera do węzła, a przy **Don't save chat history** rozmowa jest usuwana, więc na pytanie nie można odpowiedzieć później. W obu przypadkach węzeł ma tylko OUT: uruchamia się ze `status: "started"` bez czekania oraz z każdym `status`, w tym `input_required`, bez historii. Włączenie któregokolwiek przełącznika usuwa krawędzie wychodzące z QUESTION.

| Wyrażenie | Opis |
|------------|-------------|
| `$nodeLabel.conversation_id` | Rozmowa, do której trafiła wiadomość, lub `null` bez historii |
| `$nodeLabel.status` | `completed`, `canceled`, `input_required`, `auth_required` lub `started` |
| `$nodeLabel.reply` | Odpowiedź asystenta |
| `$nodeLabel.questions` | Przy QUESTION pytania doprecyzowujące, które zadał, każde z `id`, `text` (treść pytania) i `type`, oraz `options`, gdy oferuje wybór; w przeciwnym razie `[]` |
| `$nodeLabel.tool_names` | Narzędzia, których użyła tura |
| `$nodeLabel.verified` | `true`, gdy tura zapisała workflow, którego najnowsze wykonanie testowe przeszło |
| `$nodeLabel.workflow_links` | `{ name, url }` dla każdego workflow zapisanego w turze |
| `$nodeLabel.eval_suite_links` | `{ name, url }` dla każdego pakietu ewaluacji zapisanego w turze |
| `$nodeLabel.credential_form_urls` | Formularze danych logowania do otwarcia w Heym, przy `auth_required` |

Bez czekania wyjście zawiera tylko `conversation_id` i `status: "started"`.

**Zatrzymywanie i limity czasu.** Zatrzymanie wykonania lub osiągnięcie limitu czasu workflow, gdy węzeł czeka, również zatrzymuje turę czatu. Tura rozpoczęta z **Don't wait for the reply** działa dalej po zakończeniu workflow. Przy zapisanej historii czatu zatrzymaj ją na karcie Chat, gdzie pojawia się jej rozmowa. Gdy dodatkowo włączone jest **Don't save chat history**, rozmowa nigdy nie jest wyświetlana, więc tura działa do końca.

**Pętle.** Tura czatu może uruchomić workflow, który ponownie wysyła wiadomość czatu. Każdy taki skok i każde wywołanie pod-workflow liczą się do limitu 5; następna wiadomość kończy się błędem `Max Heym Chat call depth exceeded`.

**Klastry.** Workflow z tą operacją działa na głównej instancji.

## Przykładowy workflow

**Dzienny digest instancji**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** `listWorkflows` z etykietą `inventory`
- **Loop** po `$inventory.workflows`
- **Heym** `getExecutionHistory` z `heymWorkflowId` ustawionym na `id` elementu pętli, `heymSinceDays` równym `1` i `heymLimit` równym `5`
- **LLM** zamienia zebrane wykonania i liczby statusów na czytelne podsumowanie

## Uwagi

- Dane logowania nie są wymagane; węzeł odczytuje tę samą bazę danych, na której działa Heym. Send Chat Message używa domyślnego modelu Chat użytkownika wykonania.
- **Limit** to to samo pole dla obu operacji listowania i oznacza to samo w obu przypadkach: puste lub `0` zwraca wszystko.
- Węzeł przyjmuje standardowe dane wejściowe i można go podłączyć do węzła Agent jako narzędzie, dzięki czemu agent może odpowiadać na pytania dotyczące instancji Heym — lub ją audytować.
- Payloady `getWorkflow` rosną wraz z workflow: długie prompty i treści narzędzi Python podróżują wewnątrz `data`.
- Połącz go z [Heym Trigger](./heym-trigger-node.md), aby reagować na zmiany workflow na bieżąco, zamiast odpytywać według harmonogramu.

## Powiązane

- [Heym Trigger](./heym-trigger-node.md) – Uruchamianie workflow na podstawie zdarzeń platformy
- [Execute](./execute-node.md) – Uruchomienie innego workflow zamiast jego opisywania
- [Loop](./loop-node.md) – Iteracja po zwróconej liście workflow
