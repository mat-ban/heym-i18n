# Karta MCP / A2A / A2A

Karta **MCP** konfiguruje integráciu Model Context Protocol (MCP), a ako servery [Agent2Agent](https://github.com/google/A2A) (A2A 1.0), ktorým môžu iní agenti delegovať úlohy. MCP umožňuje AI klientom (Claude, ChatGPT, Gemini, Cursor a akýkoľvek nástroj kompatibilný s MCP) volať Vaše workflowy Heym ako nástroje.

Heym podporuje dva režimy: **predvolený server**, ktorý sprístupňuje všetky workflowy s povoleným MCP pod jedným endpointom, a **pomenované servery**, ktoré každú logickú skupinu workflowov sprístupňujú pod vlastnou vyhradenou URL a API kľúčom.

Oba režimy môžu sprístupniť dva druhy nástrojov: jednotlivé **workflowy** a **nástroj Heym chat** — celý engine [karty Chat](./chat-tab.md) za jediným nástrojom `heym_chat`.

<video src="/features/showcase/mcp.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/mcp.webm">▶ Pozrieť MCP demo</a></p>

## Predvolený MCP server

Predvolený server je vždy dostupný na adrese `{origin}/api/mcp (with backwards compatibility for existing connections at {origin}/api/mcp/sse)`. Všetky workflowy s povoleným MCP sa tu zobrazujú ako nástroje.

### MCP API kľúč

- Kľúče sa ukladajú ako SHA-256 digesty, takže Heym Vám nemôže zobraziť existujúci kľúč. Karta uvádza, či je kľúč nastavený, nie aký je.
- **Generate** / **Regenerate** – Nový kľúč sa zobrazí raz, hneď po jeho vytvorení. Skopírujte si ho vtedy; po opätovnom načítaní karty sa už natrvalo skryje.
- Tento kľúč použite pri pripájaní Claude Desktop, Cursor alebo iných MCP klientov k Heym
- Stratili ste kľúč? Vygenerujte ho znova. Predchádzajúci kľúč okamžite prestane fungovať.

### Spôsoby pripojenia

- **API Key** – MCP API kľúč použite na programové pripojenia. Karta dokáže skopírovať pripravenú JSON konfiguráciu a obsahuje tlačidlo **Add to Cursor** na jednoklikové nastavenie Cursor.
- **Claude** – Karta zobrazuje URL MCP servera a kroky nastavenia pre Claude. Polia OAuth Client ID a Secret nechajte prázdne; Claude sa zaregistruje automaticky a autentifikuje sa cez Heym OAuth.
- **ChatGPT** – Karta zobrazuje URL servera MCP a kroky nastavenia pre aplikáciu ChatGPT. Zapnite vývojársky režim, vytvorte aplikáciu s danou URL a zvoľte OAuth; ChatGPT sa zaregistruje automaticky.
- **Gemini** – Karta zobrazuje URL servera MCP a kroky nastavenia pre vlastnú aplikáciu Gemini: na gemini.google.com prejdite na **Settings → Connected Apps → Add a custom app**, vložte URL a sekciu **Advanced features** nechajte zatvorenú; Gemini sa automaticky zaregistruje a overí cez Heym OAuth. Po pripojení funguje Heym aj v mobilnej aplikácii Gemini.

### Prepínač MCP pre workflow

Každý workflow môže byť sprístupnený ako nástroj MCP:

- **Enable** – Nástroje workflowu sa stanú dostupnými všetkým klientom pripojeným k predvolenému serveru
- **Disable** – Workflow nie je sprístupnený

Karty workflowov zobrazujú popis a náhľad názvov vstupných polí, takže vidíte, čo každý nástroj očakáva, ešte pred jeho povolením.

Názov nástroja workflow je jeho názov malými písmenami, pričom medzery a pomlčky sa zmenia na podčiarkovníky a ostatná interpunkcia sa odstráni: „Invoice sync“ sa zmení na `invoice_sync`. Keď dva vystavené workflow skončia s rovnakým názvom, každý napriek tomu dostane vlastný nástroj: jeden si ponechá jednoduchý názov a ostatné dostanú `_2`, `_3` a tak ďalej. Vaše vlastné workflow majú prednosť pred workflow zdieľanými s vami (na pomenovanom serveri pred workflow vlastníka servera) a v rámci každej skupiny ide najstarší prvý. Workflow s vyšším poradím však môže jednoduchý názov prevziať: staršie vaše workflow premenované na tento názov alebo staršie zdieľané workflow, ak bol jednoduchý názov na inom zdieľanom. Workflow, ktorého názov sa zmení na jeden z vlastných nástrojov Heym, `heym_chat` alebo `heym_execution_status`, začína na `_2`. Dávajte vystaveným workflow odlišné názvy, ak ich klienti volajú podľa názvu.

### Spustenia v rade a heym_execution_status

Workflow s [limitom súbežnosti](../reference/webhooks.md#concurrency-limit-and-queued-runs) môže byť zaneprázdnený, keď ho klient zavolá. Volanie okamžite vráti výsledok, ktorý nie je chybou:

```json
{
  "status": "queued",
  "execution_id": "6f1c0c2e-...",
  "queue": { "position": 2, "size": 5, "running": 1, "limit": 1 },
  "next_step": "Call heym_execution_status with this execution_id every 5-10 seconds until status is success, error, cancelled or expired."
}
```

Klient dopytuje nástroj `heym_execution_status` s týmto `execution_id`. Vracia rovnaké telo ako [URL stavu](../reference/webhooks.md#status-url): `queued` s aktuálnou pozíciou, `running` a potom `success` alebo `error` s výstupmi. Pri workflow so [šifrovanou históriou spustení](../reference/run-history-encryption.md) obsahuje výsledok v rade aj `run_token`; odovzdajte ho `heym_execution_status` ako `run_token`, aby ste získali výstupy, ktoré sa inak vracajú ako `null` s `encrypted: true`. Nájde iba behy workflows, ktoré vystavuje rovnaký server. Nástroj je uvedený na predvolenom serveri a na každom pomenovanom serveri len vtedy, ak aspoň jeden z jeho workflows má limit súbežnosti. Keď je rad plný, volanie vráti chybu „Concurrency queue is full“.
## Heym Agent

Sekcia **Heym Capabilities** mení engine karty Chat na jediný nástroj MCP s názvom `heym_chat`. Povoľte ho na predvolenom serveri, na ktoromkoľvek pomenovanom serveri alebo na oboch — každé rozhranie si zachováva vlastný prepínač a výber modelu.

Keď je zapnutý, `heym_chat` sa zobrazuje v `tools/list` spolu s nástrojmi Vašich workflowov. MCP klient pošle jednu správu v prirodzenom jazyku a engine Heym sa postará o zvyšok, s rovnakými schopnosťami, aké má karta Chat:

- Vytvoriť workflow, otestovať ho so vzorovými vstupmi, opraviť ho a dokončiť, keď beh úspešne prejde (pozri [Režim vytvárania](#build-mode))
- Skúmať a spúšťať Vaše existujúce workflowy
- Podávať analytiku, nedávne spustenia a nadchádzajúce cron plány
- Vysvetlenie, kde workflow zlyhávajú a prečo sú pomalé: workflow s najvyšším počtom spustení, chýb a najdlhším trvaním, ako aj typy uzlov s najväčším časom, chybami a volaniami za posledné 1, 3 alebo 6 hodín, 24 hodín, 7 alebo 30 dní alebo za celé obdobie
- Podávať históriu behov jedného workflowu: koľkokrát bežal, počty stavov, kedy bežal, a na požiadanie vstupy, výstupy a chyby jednotlivých uzlov jedného behu
- Podávať, čo práve beží: koľko spustení je aktívnych, ich názvy workflowov, ako dlho každé beží, na ktorom uzle sa práve nachádza, a odkaz na živý beh
- Čítajte boards, stĺpce a podrobnosti kariet priamo pomocou nástrojov board a vytvárajte karty na požiadanie. Pozri [kartu Board](./board-tab.md).
- Zoznam dashboardov (stránok Heym Work) a ich widgetov, zistenie, na ktorom dashboarde sa workflow nachádza, pridanie nového widgetu a zostavenie jeho workflow, umiestnenie existujúceho workflow ako widgetu, premenovanie alebo odstránenie widgetov či usporiadanie rozloženia (pozri [Dashboard › Z Chatu a MCP](./dashboard-tab.md#from-chat-and-mcp))
- Kontrola dátových tabuliek a riadkov, vytváranie tabuliek, pridávanie alebo odstraňovanie stĺpcov, vkladanie, aktualizácia alebo mazanie riadkov a prepájanie tabuliek vo workflow
- Vypisujte svoje znalostné bázy ([vector stores](./vectorstores-tab.md)) a dokumenty v každej z nich a odpovedajte na otázky na základe ich obsahu so zdrojovými dokumentmi: keď názov alebo popis znalostnej bázy zodpovedá otázke, `heym_chat` ju prehľadá pred spustením workflow
- Vytváranie, úprava a spúšťanie evaluačných sád promptov a agentov ([Eval suites](./evals-tab.md#from-chat-and-mcp)), vrátane východiskového stavu agenta: nahláseného, zostaveného z behov alebo zadaného číselne. Výsledok uvádza odkaz Evals pre každú uloženú sadu.
- Vytvoriť alebo aktualizovať svoje prihlasovacie údaje na vyhradenej stránke Heym (pozrite si [Prihlasovacie údaje](#prihlasovacie-údaje))
- Čítať tímové a globálne premenné a prehľadávať dokumentáciu
- Keď je [Heym Work](../reference/heym-work.md) pripojený, odpovedajte z neho ako vy: kúty vášho sveta a ich dátové tabuľky, koľko máte flows a ako naposledy prebehli, vaše skills s počtami a podrobnosťami, vyhľadávania Discover a ich výsledky, spustenie nového vyhľadávania Discover a prehľadanie dokumentácie Heym Work (pozri [Chat › Otázky o Heym Work](./chat-tab.md#otázky-o-heym-work))
- Schvaľovať, upravovať alebo odmietať čakajúce human-in-the-loop kontroly

Schopnosti pridané do karty Chat neskôr sa prostredníctvom `heym_chat` sprístupnia automaticky — neexistuje žiadny prepínač pre jednotlivé schopnosti, ktorý by bolo potrebné udržiavať v synchronizácii.

Tieto funkcie bežia vo vnútri `heym_chat`: `tools/list` zobrazuje `heym_chat` a vaše nástroje workflow, nikdy interné nástroje chatu, ako sú tie pre evaluačné sady.

### Režim vytvárania

`heym_chat` vždy spúšťa engine Chatu v režime vytvárania (build mode). V jedinom volaní môže asistent uložiť nový workflow, spustiť ho s realistickými vzorovými vstupmi, prečítať správu o behu, opraviť to, čo zlyhalo, a spustiť ho znova – až päť testovacích behov na jedno volanie. Keď posledný beh posledného uloženia prejde, skončí jednovetovým zhrnutím a odpoveď sa končí textom `Verified: the latest test run of the saved workflow passed.`

Keď volanie vytvorí alebo upraví workflow, odpoveď uvedie každý z nich s úplným odkazom do editora, ako napríklad `https://heym.example.com/workflows/<id>`, a odkazy v odpovedi asistenta sú tiež úplné. Používajú vašu nakonfigurovanú adresu Heym (`FRONTEND_URL`) a otvoria sa používateľom prihláseným do Heym, ktorí majú k tomuto workflow prístup.

- Testovacie behy sú skutočné behy. Ich vedľajšie účinky nastanú a zobrazia sa v histórii behov workflowu ako akýkoľvek iný beh.
- Uloženia prebiehajú cestou editora: zmena grafu zachová predchádzajúci graf v histórii úprav (**Edit History**) workflowu.
- Ak chcete zmeniť workflow, ktorý vytvoril skôr, pokračujte vo vlákne s rovnakým `conversation_id`. Asistent tento workflow aktualizuje namiesto vytvorenia nového a mení iba workflowy, ktoré môžete upravovať.
- Keď sa vyčerpá päť testovacích behov, asistent sa zastaví a vysvetlí, čo stále zlyháva.

Dátové tabuľky sú iné. Tabuľka neobsahuje žiadne tajomstvo, takže `heym_chat` môže zoznamovať Vaše tabuľky, opýtať sa, ktorú má workflow použiť, a vytvoriť novú s jej stĺpcami. Nikdy nečíta ani nezapisuje riadky.

### Prihlasovacie údaje

`heym_chat` vidí prihlasovacie údaje, ktoré vlastníte, aj tie, ktoré s vami niekto zdieľa, podľa názvu a typu, rovnako ako karta Chat. Keď workflow, ktorý vytvára, potrebuje prihlasovacie údaje, opýta sa vo výsledku, ktoré použiť. Odpovedzte s rovnakým `conversation_id`.

Ak chcete pridať prihlasovacie údaje alebo aktualizovať vlastné, asistent otvorí formulár prihlasovacích údajov Heym na stránke Heym, `/credentials/setup/<id>`. Prihlásite sa tam do Heym, zadáte kľúč alebo prepojíte účet a uložíte. Hodnota putuje priamo do Heym: klient MCP a jeho model sa dozvedia iba názov a typ prihlasovacích údajov. Nevkladajte kľúče do klienta MCP; požiadajte namiesto toho o formulár.

| Klient | Čo sa stane |
|--------|-------------|
| Podporuje elicitáciu URL MCP | Klient vás vyzve na otvorenie stránky Heym. Volanie čaká na vyplnenie formulára (až desať minút) a potom pokračuje s novými údajmi. |
| Akýkoľvek iný | Výsledok obsahuje odkaz a žiada klienta, aby znova zavolal `heym_chat` s parametrom `wait_for_credential_form`. Toto volanie čaká až päť minút počas vypĺňania formulára a potom pokračuje v konverzácii. Ak klient nečaká, uložte formulár a odpovedzte s rovnakým `conversation_id`; ďalšie volanie vie, že formulár bol uložený a aké prihlasovacie údaje vytvoril. |

Stránka sa otvorí len pre účet Heym, ktorý požiadavku inicioval, takže preposlaný odkaz je pre kohokoľvek iného nepoužiteľný. Formulár zostáva otvorený 24 hodín a možno ho zo stránky odmietnuť. Po uložení alebo odmietnutí krok v konverzácii na karte Chat zobrazí výsledok.


### Pamäť agenta

Požiadajte `heym_chat`, aby pridal znalosti agentovi, napríklad: „Pridaj tieto produktové informácie do pamäte agenta podpory: …“. Text sa vloží do [grafu trvalej pamäte](../reference/agent-persistent-memory.md) daného agenta s jeho vlastnými prihlasovacími údajmi a modelom, rovnako ako **AI insert** v editore grafu, najviac 24 000 znakov na vloženie. Ak je trvalá pamäť agenta vypnutá, ten istý krok ju zapne ako bežné uloženie, ktoré zostane v Edit History workflow.

Ak vaša správa znalosti už obsahuje, vložia sa okamžite. Ak nie, napríklad „Zapni pamäť agenta podpory, chcem pridať niekoľko informácií“, Heym sa opýta, čo vložiť:

| Klient | Čo sa stane |
|--------|--------------|
| Podporuje MCP form elicitation | Klient zobrazí pole voľného textu s názvom workflow, agenta a informáciou, či sa pamäť zapne. Volanie čaká až päť minút; čokoľvek napíšete, sa vloží. Odmietnutie alebo ponechanie prázdneho poľa nič nemení. |
| Čokoľvek iné | Výsledok obsahuje otázku. Odpovedzte textom a rovnakým `conversation_id` a asistent ho vloží. |

Vloženie vyžaduje oprávnenie zápisu k workflow a agent potrebuje prihlasovací údaj a model.

### Prihlasovacie údaje a model

`heym_chat` spúšťa engine na Vašom účte Heym, takže potrebuje vlastné prihlasovacie údaje k LLM:

| Pole | Správanie |
|-------|----------|
| **Credential** | Vyberte ľubovoľné prihlasovacie údaje OpenAI, Google alebo Custom, ku ktorým máte prístup. Predvyplní sa z preferovaných prihlasovacích údajov v [Settings](../reference/user-settings.md), ak ste si žiadne nevybrali. |
| **Model** | Načíta sa z vybraných prihlasovacích údajov. Predvyplní sa z Vášho preferovaného modelu, ak sa prihlasovacie údaje zhodujú. |

Ak niektoré z nich chýba, nástroj sa stále zobrazuje v `tools/list`, ale každé volanie vráti chybu s výzvou dokončiť nastavenie na tejto karte.


Uzly LLM a Agent vo workflow vytvorenom cez `heym_chat` bežia na týchto prihlasovacích údajoch a modeli vrátane údajov zdieľaných s vami, takže testovacie behy fungujú bez ďalších krokov nastavenia. Keď `heym_chat` upravuje workflow, uzly LLM a Agent, ktoré už prihlasovacie údaje majú, si ich ponechajú spolu so svojím modelom.
### Argumenty a história

| Argument | Povinné | Popis |
|----------|----------|-------------|
| `message` | Áno | Inštrukcia alebo otázka v prirodzenom jazyku. |
| `conversation_id` | Nie | `conversation_id` z predchádzajúceho výsledku `heym_chat` na pokračovanie v danom vlákne. |
| `wait_for_credential_form` | Nie | S `conversation_id`: počkať, kým používateľ neuloží alebo neodmietne formulár prihlasovacích údajov otvorený vláknom, a potom odoslať `message`. |

Každé volanie sa zapíše do histórie Vašej [karty Chat](./chat-tab.md) ako bežná konverzácia, označená ikonou zástrčky v zozname konverzácií. Správy, karty nástrojov a pauzy na objasnenie vyzerajú presne ako konverzácia, ktorú ste začali sami, a vlákno môžete otvoriť a pokračovať v rozprávaní v prehliadači. Každý výsledok vracia svoj `conversation_id`, takže MCP klient môže pokračovať v tom istom vlákne namiesto otvárania nového pri každom volaní.

Keď asistent potrebuje objasnenie, pozastaví sa a oznámi to; odpovedzte s odpoveďami pomocou rovnakého `conversation_id`.
### Povoliť A2A

Keď je Heym Agent zapnutý, karta zobrazuje začiarkavacie políčko **Povoliť A2A**. Začiarknite ho a iní agenti budú môcť Heym Agentovi odosielať úlohy prostredníctvom protokolu Agent2Agent (A2A 1.0). Karta potom zobrazí adresu URL pre **Agent Card** a koncový bod **JSON-RPC endpoint**, každý s tlačidlom kopírovania, a príkaz `curl` na načítanie karty. A2A používa rovnaký kľúč a prihlásenie OAuth ako MCP. Vypnutím agenta sa vypne aj A2A. Pozrite si [A2A](../reference/a2a.md) pre metódy, stavy úloh a príklad.

### Priebeh

Dlhé volanie `heym_chat` hlási činnosť agenta ako priebeh MCP (`notifications/progress`), s rovnakými formuláciami, aké zobrazuje karta Chat, napríklad `Testovanie workflow · pokus 2/5`. Klienti, ktorí pri hlásení priebehu resetujú svoj časový limit, pokračujú v čakaní, kým agent pracuje.

## Pomenované MCP servery

Pomenované servery vám umožňujú segmentovať workflowy do izolovaných MCP endpointov. Každý server má vlastnú URL a API kľúč, takže rôzni AI klienti, tímy alebo prípady použitia sa môžu pripojiť presne k tým workflowom, ktoré potrebujú.

### Vytvorenie pomenovaného servera

1. Zadajte názov do vstupného poľa v spodnej časti karty MCP (napr. **CRM Tools**)
2. Kliknite na **Create** — okamžite sa zobrazí karta nového servera
3. Kliknutím na kartu ju rozbalíte

### Nastavenia jednotlivých serverov

Každá karta servera zobrazuje:

| Nastavenie | Popis |
|---------|-------------|
| **SSE Endpoint** | Jedinečná URL: `{origin}/api/mcp/servers/{uuid}/sse` |
| **API Key** | Nezávislý kľúč, zobrazený raz pri vygenerovaní alebo opätovnom vygenerovaní. Skopírujte ho okamžite; je uložený v hashovanej podobe a neskôr ho už nie je možné zobraziť |
| **How to connect** | **Copy JSON** skopíruje MCP konfiguráciu pripravenú na vloženie; **Add to Cursor** ju nainštaluje jedným kliknutím |
| **Heym Capabilities** | Prepnite Heym Agenta (`heym_chat`) pre tento server a vyberte jeho credential a model |
| **Povoliť A2A** | Vlastný prepínač A2A tohto servera s vlastnou Agent Card na `{origin}/api/a2a/servers/{uuid}/agent-card.json` |
| **Povoliť A2A** | Vlastný prepínač A2A tohto servera s vlastnou Agent Card na `{origin}/api/a2a/servers/{uuid}/agent-card.json` |
| **Assigned Workflows** | Prepnite, ktoré z vašich workflowov tento server sprístupňuje |

### Priradenie workflowov

Priradenie workflowov je na úrovni jednotlivých serverov a je nezávislé od prepínača predvoleného servera. Workflow môže byť povolený na predvolenom serveri a súčasne na viacerých pomenovaných serveroch, alebo na žiadnom.

Prepnutie workflowu ho presunie na začiatok zoznamu priradených, takže riadok, ktorý ste práve zmenili, zostane viditeľný a neodscrolluje sa preč.

### Autentifikácia

Pomenované servery podporujú rovnaké metódy autentifikácie ako predvolený server:

- **X-MCP-Key header** – Odovzdajte API kľúč servera priamo (API klienti, Cursor). Iba v headeri: kľúče nie sú akceptované ako query parameter `?key=`, pretože URL sa dostávajú do prístupových logov, logov proxy serverov a histórie prehliadača.
- **Claude, ChatGPT a Gemini OAuth** – Pridajte URL servera do konektorov alebo vlastných aplikácií klienta; ponechajte prihlasovacie údaje prázdne a klient sa zaregistruje automaticky cez OAuth. Bearer token musí byť prenášaný v headeri `Authorization`, nie ako `?token=`.
- **Session token** – Vydaný počas SSE handshake; je viazaný na konkrétny server, takže tokeny z jedného pomenovaného servera nemôžu pristupovať k inému. Tento krátkodobý parameter `?session=` nie je ovplyvnený.

### Odstránenie pomenovaného servera

Kliknite na ikonu **X** v hlavičke karty servera. Odstránením sa server a všetky jeho priradenia workflowov zrušia; samotné workflowy nie sú ovplyvnené.

## SSE Endpoint

| Server | Endpoint |
|--------|----------|
| Default | `{origin}/api/mcp (with backwards compatibility for existing connections at {origin}/api/mcp/sse)` |
| Named | `{origin}/api/mcp/servers/{server-uuid}/sse` |

Oba endpointy podporujú SSE transport (GET, MCP spec 2024-11-05) a Streamable HTTP transport (POST, MCP spec 2025-03-26). Claude, ChatGPT a Gemini používajú OAuth 2.1 / PKCE na zabezpečené prihlásenie v oboch prípadoch.

## Súvisiace

- [Why Heym](../getting-started/why-heym.md) – MCP ako prvotriedny prvok v Heym
- [Agent Node](../nodes/agent-node.md) – Uzol agenta s podporou MCP nástrojov
- [Agent Architecture](../reference/agent-architecture.md) – MCP klient, odosielanie nástrojov, orchestrátor
- [Triggers](../reference/triggers.md) – MCP ako vstupný bod workflowu
- [Chat Tab](./chat-tab.md) – Engine za nástrojom `heym_chat`
- [Workflows Tab](./workflows-tab.md) – Vytváranie a správa workflowov
- [Node Types](../reference/node-types.md) – Prehľad AI uzlov
- [Contextual Showcase](../reference/contextual-showcase.md) – Kompaktný sprievodca stránkou pre povrchy dashboardu

### Memory tools: get_user_memory and set_user_memory

The default server always lists two more tools, with or without `heym_chat`, so any MCP client shares one memory with Heym's Chat and Heym Work. The memory is your [User Rules](../reference/user-settings.md#user-rules-as-memory).

| Tool | Arguments | Returns |
|------|-----------|---------|
| `get_user_memory` | none | `content` (your User Rules), `revision`, `length`, `max_length` |
| `set_user_memory` | `mode` (`append` or `replace`), `content`, `revision` (required for `replace`) | `status` (`added`, `replaced`, `unchanged`, `conflict`, `refused`) and the memory after the write |

- `append` adds one line.
- `replace` rewrites the whole text and only lands when `revision` matches the stored text. On `conflict`, the result carries the current text and revision to merge and retry.
- Text that looks like an API key, token, password or other credential is refused, and nothing is saved.
- Named servers do not list these tools. A workflow named `get_user_memory` or `set_user_memory` is not listed on the default server.
