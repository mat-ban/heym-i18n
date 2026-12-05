# Szyfrowanie historii wykonań

Szyfrowanie historii wykonań przechowuje wejścia, wyjścia i wyniki węzłów uruchomień workflow zaszyfrowane w spoczynku. Domyślnie nikt ich nie widzi, łącznie z właścicielem workflow i administratorami instancji. Gdy ktoś potrzebuje uruchomienia, odblokowuje je w [Historii wykonań](./execution-history.md), serwer odszyfrowuje je na czas tego jednego żądania, a odblokowanie jest zapisywane w [dzienniku audytu](./audit.md).

## Kiedy tego używać

Używaj tego w produkcyjnych workflow, których uruchomienia zawierają dane, których ludzie nie powinni przeglądać: dane osobowe z formularzy, czatów i skrzynek odbiorczych, kroki HR i płac, dane pacjentów lub klientów, szczegóły płatności. Workflow nadal działa i zachowuje historię; zapieczętowana jest tylko treść, a jej otwarcie jest rejestrowaną decyzją, a nie kliknięciem dostępnym dla każdego.

Raport [Analiza Workflow](./workflow-analysis.md) sugeruje włączenie tej opcji, gdy workflow wydaje się przetwarzać dane osobowe lub jest udostępniany innym osobom.

## Włączanie

Otwórz workflow, odznacz wszystkie węzły i włącz **Encrypt run history** w panelu **Properties** na poziomie workflow. Tylko właściciel workflow może to zmienić; współpracownicy widzą stan. Każda zmiana jest rejestrowana w audycie jako `workflow.run_history_encryption` z `enabled=true` lub `enabled=false`.

Ustawienie obowiązuje od tego momentu:

- Uruchomienia zapisane, gdy jest włączone, są szyfrowane, niezależnie od tego, co je rozpoczęło: webhooki, triggery, cron, MCP, Portal, tablice, widżety dashboardu i testowe uruchomienia z edytora na canvasie.
- Uruchomienia pod-workflowów rozpoczęte przez zaszyfrowane uruchomienie również są szyfrowane.
- Wyłączenie nie odszyfrowuje niczego. Uruchomienia zapisane, gdy opcja była włączona, pozostają zaszyfrowane.

## Co jest przechowywane

| Część uruchomienia | Przechowywane jako |
|-----------------|-----------|
| Wejścia, wyjścia | Zaszyfrowane |
| Wyjścia węzłów, błędy, wywołania narzędzi, szczegóły przeglądu | Zaszyfrowane |
| Które węzły zostały uruchomione, ich status i czas trwania | Jawnie, aby osie czasu, analityka i alerty działały dalej |
| Status, czas rozpoczęcia, czas trwania, trigger, instancja | Jawnie, jak w przypadku każdego uruchomienia |

Gdy uruchomienie trwa, wiersz rejestru, z którego odczytują je inne instancje, przechowuje jego wejścia i wyniki węzłów zapieczętowane w ten sam sposób.

Uruchomienie, które czeka w [kolejce współbieżności](./webhooks.md#concurrency-limit-and-queued-runs) lub przechodzi przez [Rozkład obciążenia](./cluster.md), również pozostawia wiersz kolejki. Jego wejścia i część wyjściowa wyniku są zapieczętowane tym samym kluczem, a instancja, która je wykonuje, odszyfrowuje je w pamięci.

Ustawienie obejmuje historię wykonań. Wywołania LLM i Agent są również rejestrowane jako [Traces](../tabs/traces-tab.md), które są przechowywane osobno od historii wykonań.

Szyfrowanie to AES-256-GCM. Każde uruchomienie jest pieczętowane kluczem należącym do właściciela workflow, wyprowadzonym z losowego sekretu przechowywanego dla tego użytkownika. Sekret jest opakowany kluczem `ENCRYPTION_KEY` serwera, nigdy nie jest zwracany przez żadne API i jest ponownie szyfrowany podczas [rotacji klucza](./security.md#rotating-the-key), podobnie jak dane logowania. Każdy szyfrogram jest powiązany z własnym uruchomieniem, więc nie można go skopiować do innego.

## Odblokowywanie uruchomienia

Zaszyfrowane uruchomienia pokazują ikonę kłódki w obu oknach dialogowych historii. Po wybraniu takiego uruchomienia w miejscu jego danych pojawia się **Encrypted run**.

1. Kliknij **Unlock**.
2. Potwierdź w oknie dialogowym. Informuje ono, że konto, workflow, uruchomienie i czas zostaną zapisane w dzienniku audytu.
3. Uruchomienie otwiera się z wejściami, wyjściami i wynikami węzłów do końca sesji.

Okna dialogowe historii nigdy nie otrzymują danych zaszyfrowanego uruchomienia przed jego odblokowaniem, więc dane nie są wcześniej przesyłane przez sieć. Odblokowanie wymaga co najmniej dostępu do odczytu workflow i jest rejestrowane jako `workflow.history_unlock` zarówno dla właścicieli, współpracowników, jak i administratorów, z polami `permission` i `owned`. Odmowa odblokowania jest rejestrowana z `outcome=denied`.

Zablokowanego uruchomienia nie można przenieść na canvas, ani przez **Bring to Canvas**, ani przez dwukrotne kliknięcie, dopóki nie zostanie odblokowane. Link do wykonania prowadzący do zablokowanego uruchomienia najpierw pyta **Open this encrypted run?**, a potwierdzenie jest tym samym rejestrowanym odblokowaniem.

Wyszukiwanie w historii działa na serwerze, który dopasowuje zaszyfrowane uruchomienie tylko po workflow, statusie i triggerze. Uruchomienia odblokowane w tej sesji są również dopasowywane po treści, w przeglądarce, w obu oknach dialogowych historii.

## Obserwowanie trwającego uruchomienia

Gdy canvas podłącza się do trwającego lub czekającego na [przegląd](./human-in-the-loop.md) uruchomienia takiego workflow przez **Open live**, link do wykonania lub śledzenie innej osoby, najpierw pyta **Watch this encrypted run?** (lub **Open this encrypted run?** dla wstrzymanego uruchomienia). Uruchomienie rozpoczęte w edytorze, które wstrzymuje się w celu przeglądu, również pyta, zanim canvas będzie je dalej śledzić. Nic nie jest przesyłane strumieniowo, dopóki nie zostanie potwierdzone. Potwierdzenie jest rejestrowane jako `workflow.live_run_unlock`, a uruchomienie jest następnie przesyłane z wejściami, wynikami węzłów i wynikiem końcowym. Osoba, która rozpoczęła uruchomienie w edytorze, obserwuje je bezpośrednio.

[Heym Work](./heym-work.md) pokazuje zaszyfrowane uruchomienia w ten sam sposób w sekcji Aktywność i w panelu Szybki Panel oraz odblokowuje je przez ten sam rejestrowany krok.

## Co pomija zaszyfrowane uruchomienia

Wszystko inne, co odczytuje treść uruchomień, pomija zaszyfrowane uruchomienia i informuje, ile ich pominięto:

| Czytelnik | Zachowanie |
|--------|----------|
| Chat `get_workflow_run_history` (także `heym_chat` przez MCP) | Wyświetla uruchomienia bez zaszyfrowanych, dodaje `encrypted_runs_skipped`; odmawia szczegółów zaszyfrowanego uruchomienia |
| Chat `get_recent_executions` | Pomija zaszyfrowane uruchomienia, dodaje `encrypted_runs_skipped` |
| [Węzeł Heym](../nodes/heym-node.md) **Get Execution History** | Pomija zaszyfrowane uruchomienia w `executions`, dodaje `encrypted_skipped` |
| URL statusu uruchomienia i MCP `heym_execution_status` | Zwracają wyjścia tylko wywołującemu, który rozpoczął uruchomienie, wraz z `status_token` (MCP: `run_token`) zwróconym w odpowiedzi z kolejki; wszyscy inni otrzymują status z `encrypted: true` i bez wyjść |
| Przykładowe wejścia [Evals](../tabs/evals-tab.md) | Używa najnowszego uruchomienia, które nie jest zaszyfrowane |
| Wyszukiwanie w historii | Dopasowuje nazwę workflow, status i trigger zaszyfrowanych uruchomień, nigdy ich treść |

Liczniki i czasy trwania nadal obejmują zaszyfrowane uruchomienia, więc [Analytics](../tabs/analytics-tab.md), [Alerts](../tabs/alerts-tab.md) i zestawienia statusów pozostają bez zmian. Prace kontynuujące wstrzymane uruchomienie, takie jak wznowienie [Human-in-the-Loop](./human-in-the-loop.md) lub łańcuch [Board](../tabs/board-tab.md), odszyfrowują dane na serwerze, aby kontynuować, i nigdy ich nie pokazują.

## Powiązane

- [Historia wykonań](./execution-history.md)
- [Rejestrowanie audytu](./audit.md)
- [Bezpieczeństwo](./security.md)
- [Analiza Workflow](./workflow-analysis.md)
