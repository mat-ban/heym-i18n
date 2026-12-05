# MCP / A2A Zavihek

Zavihek **MCP** konfigurira integracijo Model Context Protocol (MCP), ter kot strežniki [Agent2Agent](https://github.com/google/A2A) (A2A 1.0), na katere lahko drugi agenti prenašajo naloge. MCP omogoča AI strankam (Claude, ChatGPT, Gemini, Cursor in katerikoli MCP-združljiv pripomoček), da kličete vaše Heym workflows kot pripomočke.

Heym podpira dva načina: **privzeti strežnik**, ki izpostavi vse workflows, omogočene za MCP, pod enim samim endpointom, in **imenovane strežnike**, ki vsaki logični skupini workflows dodelijo svojo lastno URL in API ključ.

Oba načina lahko izpostavita dve vrsti pripomočkov: posamezne **workflows** in **Heym chat pripomoček** — celoten [Chat zavihek](./chat-tab.md) motor za en `heym_chat` pripomoček.

<video src="/features/showcase/mcp.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/mcp.webm">▶ Oglejte si MCP predstavitev</a></p>

## Privzeti MCP Strežnik

Privzeti strežnik je vedno na voljo na `{origin}/api/mcp (with backwards compatibility for existing connections at {origin}/api/mcp/sse)`. Vse workflows, pri katerih je MCP vklopljen, se tukaj pojavijo kot pripomočki.

### MCP API Ključ

- Ključi so shranjeni kot SHA-256 digest, zato Heym ne more prikazati obstoječega ključa. Zavihek poroča, ali je ključ nastavljen, ne pa kaj je.
- **Ustvari** / **Ponovno ustvari** – Novi ključ se prikaže enkrat, takoj po njegovi ustvaritvi. Kopirajte ga takrat; ponovni nalaganje zavihka ga trajno skrije.
- Uporabite ta ključ pri povezovanju Claude Desktop, Cursor ali drugih MCP strank z Heym.
- Ste izgubili ključ? Ponovno ga ustvarite. Prejšnji ključ preneha delovati takoj.

### Metode Povezovanja

- **API Ključ** – Uporabite MCP API ključ za programatične povezave. Zavihek lahko kopira pripravljen JSON konfiguracijo in vključuje gumb **Dodaj v Cursor** za enostavno nastavitev Cursorja.
- **Claude** – Zavihek prikazuje URL MCP strežnika in korake za nastavitev za Claude. Pustite OAuth Client ID in Secret prazna; Claude se samodejno registrira in avtenticira preko Heym OAuth.
- **ChatGPT** – Zavihek prikazuje URL strežnika MCP in korake nastavitve za aplikacijo ChatGPT. Vklopite način za razvijalce (Developer mode), ustvarite aplikacijo z URL-jem in izberite OAuth; ChatGPT se samodejno registrira.
- **Gemini** – Zavihek prikazuje URL strežnika MCP in korake nastavitve za aplikacijo po meri Gemini: na gemini.google.com izberite **Settings → Connected Apps → Add a custom app**, prilepite URL in pustite **Advanced features** zaprto; Gemini se samodejno registrira in overi prek Heym OAuth. Ko je povezan, Heym deluje tudi v mobilni aplikaciji Gemini.

### MCP Preklop za Workflow

Vsak workflow se lahko izpostavi kot MCP pripomoček:

- **Omogoči** – Pripomočki workflow postanejo na voljo vsem strankam, povezanih s privzetim strežnikom.
- **Onemogoči** – Workflow ni izpostavljen.

Karte workflow prikazujejo opis in predogled imen vhodnih polj, tako da lahko vidite, kaj vsak pripomoček pričakuje pred omogočanjem.

Ime orodja workflowa je njegovo ime z malimi črkami, pri čemer se presledki in vezaji spremenijo v podčrtaje, druga ločila pa se odstranijo: „Invoice sync” postane `invoice_sync`. Ko imata dva izpostavljena workflowa isto ime, vsak vseeno dobi svoje orodje: eden obdrži preprosto ime, drugi pa dobijo `_2`, `_3` in tako naprej. Vaši lastni workflowi imajo prednost pred tistimi, ki so deljeni z vami (na imenovanem strežniku tistimi lastnika strežnika), znotraj vsake skupine pa je najprej najstarejši. Workflow z višjo uvrstitvijo lahko vseeno prevzame preprosto ime: starejši vaš workflow, preimenovan v to ime, ali starejši deljeni, ko je bilo preprosto ime na drugem deljenem. Workflow, katerega ime postane eno od Heymovih lastnih orodij, `heym_chat` ali `heym_execution_status`, se začne pri `_2`. Izpostavljenim workflowom dajte različna imena, ko jih odjemalci kličejo po imenu.

### Zagoni v čakalni vrsti in heym_execution_status

Workflow z [omejitvijo sočasnosti](../reference/webhooks.md#concurrency-limit-and-queued-runs) je lahko zaseden, ko ga odjemalec pokliče. Klic se takoj vrne z rezultatom, ki ni napaka:

```json
{
  "status": "queued",
  "execution_id": "6f1c0c2e-...",
  "queue": { "position": 2, "size": 5, "running": 1, "limit": 1 },
  "next_step": "Call heym_execution_status with this execution_id every 5-10 seconds until status is success, error, cancelled or expired."
}
```

Odjemalec poizveduje po orodju `heym_execution_status` s tem `execution_id`. Vrne isto telo kot [stanje URL](../reference/webhooks.md#status-url): `queued` s trenutnim položajem, `running`, nato `success` ali `error` z izhodi. Pri workflowu s [šifrirano zgodovino izvajanj](../reference/run-history-encryption.md) je v rezultatu v čakalni vrsti tudi `run_token`; posredujte ga `heym_execution_status` kot `run_token`, da dobite izhode, ki se sicer vrnejo kot `null` z `encrypted: true`. Najde le zagone tistih workflows, ki jih izpostavlja isti strežnik. Orodje je na privzetem strežniku in na vsakem imenovanem strežniku navedeno le, dokler ima vsaj eden od njegovih workflows omejitev sočasnosti. Ko je čakalna vrsta polna, klic vrne napako »Concurrency queue is full«.
## Heym Agent

Oddelek **Heym Zmožnosti** pretvori motor Chat zavihka v en sam MCP pripomoček z imenom `heym_chat`. Omogočite ga na privzetem strežniku, na katerem koli imenovanem strežniku ali na obeh — vsaka površina ima svoj preklop in izbiro modela.

Ko je vklopljen, se `heym_chat` prikaže v `tools/list` skupaj z vašimi workflow pripomočki. MCP stranka pošlje eno sporočilo v naravnem jeziku, Heym motor pa prevzame od tam, z enakimi zmožnostmi, kot jih ima Chat zavihek:

- Zgradite workflow, ga testno zaženite z vzorčnimi vhodi, ga popravite in zaključite, ko zagon uspe (glejte [Način gradnje](#build-mode))
- Pregledujte in zaganjajte svoje obstoječe workflowe
- Poročajte o analitiki, nedavnih izvajanjih in prihajajočih cron urnikih.
- Razloži, kje delovni tokovi odpovedo in zakaj so počasni: delovne tokove, ki so se največkrat izvajali, največkrat odpovedali in so najpočasnejši, ter vrste vozlišč z največ časa, napakami in klici v zadnjih 1, 3 ali 6 urah, 24 urah, 7 ali 30 dneh ali v celotnem obdobju
- Poročajte o zgodovini izvajanja enega workflow: kolikokrat je bil izveden, število statusov, kdaj je bil izveden, in na zahtevo vhodih, izhodih ter napakah po vozliščih enega izvajanja.
- Poročajte, kaj se trenutno izvaja: kolikšna števila izvajanj je aktivnih, imena njihovih workflow, kako dolgo se vsako izvaja, na katerem vozlišču se trenutno nahajajo, in povezavo do živega izvajanja.
- Berite boarde, stolpce in podrobnosti kartic neposredno z board orodji ter ustvarjajte kartice na zahtevo. Glejte [zavihek Board](./board-tab.md).
- Prikazuje vaše nadzorne plošče (strani Heym Work) in njihove gradnike, ugotovi, na kateri nadzorni plošči je delovni potek, doda nov gradnik in zgradi njegov potek, postavi obstoječi potek kot gradnik, preimenuje ali izbriše gradnike ter uredi postavitev (glejte [Dashboard › Iz Chata in MCP](./dashboard-tab.md#from-chat-and-mcp))
- Pregleduje podatkovne tabele in vrstice, ustvarja tabele, dodaja ali odstranjuje stolpce, vstavlja, posodablja ali briše vrstice ter povezuje tabele v delovne tokove
- Naštejte svoje baze znanja ([vector stores](./vectorstores-tab.md)) in dokumente v vsaki ter odgovarjajte na vprašanja na podlagi njihove vsebine z izvornimi dokumenti: ko se ime ali opis baze znanja ujema z vprašanjem, `heym_chat` jo preišče, preden zažene workflow
- Ustvarja, ureja in izvaja ocenjevalne zbirke pozivov in agentov ([Eval suites](./evals-tab.md#from-chat-and-mcp)), vključno z izhodiščem agenta: sporočenim, zgrajenim iz izvajanj ali navedenim s številkami. Rezultat navaja povezavo Evals za vsako shranjeno zbirko.
- Ustvarjanje ali posodabljanje poverilnic na namenski strani Heym (oglejte si [Poverilnice](#poverilnice))
- Preberite ekipe in globalne spremenljivke ter iščite dokumentacijo.
- Ko je [Heym Work](../reference/heym-work.md) povezan, odgovarjajte iz njega kot vi: kotički vašega sveta in njihove podatkovne tabele, koliko flows imate in kako so nazadnje delovali, vaše skills s števili in podrobnostmi, iskanja Discover in njihovi rezultati, začetek novega iskanja Discover in iskanje po dokumentaciji Heym Work (glejte [Chat › Vprašanja o Heym Work](./chat-tab.md#vprašanja-o-heym-work))
- Odobrite, uredite ali zavrnite čakajoče preglede človeka v zanki.

Zmožnosti, dodane v Chat zavihek, postanejo kasneje na voljo preko `heym_chat` samodejno — ni potrebnega preklopa za vsako zmožnost, da ostaneta sinhronizirana.

Te zmogljivosti tečejo znotraj `heym_chat`: `tools/list` prikazuje `heym_chat` in vaša orodja delovnih tokov, nikoli notranjih orodij klepeta, kot so tista za ocenjevalne zbirke.

### Način gradnje

`heym_chat` vedno izvaja pogon Chat v načinu gradnje (build mode). V enem klicu lahko pomočnik shrani nov workflow, ga zažene z realističnimi vzorčnimi vhodi, prebere poročilo o zagonu, popravi, kar ni uspelo, in ga znova zažene – do pet testnih zagonov na klic. Ko zadnji zagon zadnjega shranjevanja uspe, zaključi s povzetkom v enem stavku, odgovor pa se konča z `Verified: the latest test run of the saved workflow passed.`

Ko klic ustvari ali uredi workflow, odgovor navede vsakega z njegovo celotno povezavo do urejevalnika, kot je `https://heym.example.com/workflows/<id>`, povezave v odgovoru asistenta pa so prav tako popolne. Uporabljajo vaš konfigurirani naslov Heym (`FRONTEND_URL`) in se odprejo uporabnikom, prijavljenim v Heym, ki imajo dostop do tega workflowa.

- Testni zagoni so resnični zagoni. Njihovi stranski učinki se zgodijo in pojavijo se v zgodovini zagonov workflowa kot vsak drug zagon.
- Shranjevanja sledijo poti urejevalnika: sprememba grafa ohrani prejšnji graf v **Edit History** workflowa.
- Če želite spremeniti workflow, ki ga je zgradil prej, nadaljujte nit z istim `conversation_id`. Pomočnik posodobi ta workflow, namesto da bi ustvaril novega, in spreminja le workflowe, ki jih lahko urejate.
- Ko je porabljenih vseh pet testnih zagonov, se pomočnik ustavi in pojasni, kaj še vedno ne uspe.

`heym_chat` lahko pregleda vaše tabele in vrstice, ustvari tabele, doda ali odstrani stolpce ter vstavi, posodobi ali izbriše vrstice. Navedite ime tabele, UUID ali povezavo DataTable, na primer: „Dodaj dva stolpca z nizom, ime in priimek, v https://heym.example/?tab=datatable/<table-id>“. Neposredno spremeni tabelo in ohrani obstoječe stolpce in vrednosti ob dodajanju stolpcev.

`heym_chat` lahko pregleda vaše tabele in vrstice, ustvari tabele, doda ali odstrani stolpce ter vstavi, posodobi ali izbriše vrstice. Navedite ime tabele, UUID ali povezavo DataTable, na primer: „Dodaj dva stolpca z nizom, ime in priimek, v https://heym.example/?tab=datatable/<table-id>“. Neposredno spremeni tabelo in ohrani obstoječe stolpce in vrednosti ob dodajanju stolpcev.

Zapisovanje zahteva lastništvo ali pravico do **pisanja** prek neposredne ali skupinske skupne rabe. Dostop samo za branje omogoča pregled. Zapisovanje vrstic uporablja preverjanja vrste, privzete vrednosti, obveznosti in edinstvenosti zavihka DataTable; delni uvozi poročajo o zavrnjenih vrsticah. Odstranjevanje stolpcev izbriše njihove vrednosti iz vsake vrstice. Enako kot v zavihku DataTable odstranjevanje stolpcev in brisanje vseh vrstic najprej zahteva potrditev; za potrditev odgovorite z istim `conversation_id`. Brisanje izbrane vrstice ne zahteva dodatne potrditve.


### Poverilnice

`heym_chat` vidi poverilnice v vaši lasti in tiste, deljene z vami, po imenu in vrsti, enako kot zavihek Chat. Ko workflow, ki ga gradi, potrebuje poverilnico, vpraša, katero uporabiti, kot vprašanje v rezultatu. Odgovorite z istim `conversation_id`.

Če želite dodati poverilnico ali posodobiti tisto, ki jo imate v lasti, asistent odpre obrazec za poverilnice Heym na strani Heym, `/credentials/setup/<id>`. Tam se prijavite v Heym, vnesete ključ ali povežete račun in shranite. Vrednost gre neposredno v Heym: odjemalec MCP in njegov model izvesta le ime in vrsto poverilnice. Ne lepite ključev v odjemalca MCP; raje zahtevajte obrazec.

| Odjemalec | Kaj se zgodi |
|-----------|--------------|
| Podpira pridobivanje MCP URL | Odjemalec vas pozove, da odprete stran Heym. Klic čaka med izpolnjevanjem obrazca (do deset minut) in nato nadaljuje z novo poverilnico. |
| Vsi drugi | Rezultat nosi povezavo in pozove odjemalca, da znova pokliče `heym_chat` z `wait_for_credential_form`. Ta klic čaka do pet minut med izpolnjevanjem obrazca, nato pa nadaljuje pogovor. Če odjemalec ne čaka, shranite obrazec in odgovorite z istim `conversation_id`; naslednji klic bo vedel, da je bil obrazec shranjen in katero poverilnico je ustvaril. |

Stran se odpre samo za račun Heym, ki je sprožil zahtevo, zato je posredovana povezava neuporabna za kogar koli drugega. Obrazec ostane odprt 24 ur in ga lahko zavrnete s strani. Ko ga shranite ali zavrnete, korak v pogovoru zavihka Chat prikaže rezultat.


### Spomin agenta

Prosite `heym_chat`, da agentu doda znanje, na primer: „Dodaj ta dejstva o izdelku v spomin agenta za podporo: …“. Besedilo se vstavi v [graf trajnega spomina](../reference/agent-persistent-memory.md) tega agenta z njegovimi lastnimi poverilnicami in modelom, enako kot **AI insert** v urejevalniku grafov, največ 24.000 znakov na vstavljanje. Ko je trajni spomin agenta izklopljen, ga isti korak vklopi kot običajno shranjevanje, ohranjeno v Edit History workflowa.

Ko vaše sporočilo že vsebuje znanje, se vstavi takoj. Ko ne, na primer „Vklopi spomin agenta za podporo, želim dodati nekaj dejstev“, Heym vpraša, kaj naj vstavi:

| Odjemalec | Kaj se zgodi |
|--------|--------------|
| Podpira MCP form elicitation | Odjemalec prikaže polje prostega besedila z navedbo workflowa, agenta in ali se spomin vklopi. Klic čaka do pet minut; kar vnesete, se vstavi. Zavrnitev ali prazno polje ne spremeni ničesar. |
| Vse drugo | Rezultat vsebuje vprašanje. Odgovorite z besedilom in istim `conversation_id`, pomočnik pa ga vstavi. |

Vstavljanje zahteva pravico pisanja v workflow, agent pa potrebuje poverilnico in model.

### Poverilnica in model

`heym_chat` izvaja motor na vašem Heym računu, zato potrebuje svojo LLM poverilnico:

| Polje | Obnašanje |
|-------|----------|
| **Poverilnica** | Izberite katero koli OpenAI, Google ali Custom poverilnico, do katere imate dostop. Prednastavljeno iz prednostne poverilnice v [Nastavitvah](../reference/user-settings.md), ko je niste izbrali. |
| **Model** | Naložen iz izbrane poverilnice. Prednastavljeno iz vašega preferiranega modela, ko se poverilnica ujema. |

Če katerikoli manjkajo, se pripomoček še vedno prikaže v `tools/list`, vendar vsak klic vrne napako, ki vas obvešča, da dokončate nastavitev v tem zavihku.


Vozlišča LLM in Agent v workflowu, ki ga gradi `heym_chat`, se izvajajo s to poverilnico in modelom, vključno s poverilnico, deljeno z vami, tako da testni zagoni delujejo brez dodatnih nastavitvenih korakov. Ko `heym_chat` ureja workflow, vozlišča LLM in Agent, ki že imajo poverilnico, to ohranijo skupaj s svojim modelom.
### Argumenti in zgodovina

| Argument | Obvezno | Opis |
|----------|----------|-------------|
| `message` | Da | Navodilo ali vprašanje, v naravnem jeziku. |
| `conversation_id` | Ne | `conversation_id` iz prejšnjega rezultata `heym_chat`, za nadaljevanje te teme. |
| `wait_for_credential_form` | Ne | Z `conversation_id`: počakajte, da uporabnik shrani ali zavrne obrazec za poverilnico, ki ga je odprla nit, nato pošljite `message`. |

Vsak klic se zapiše v vašo [Chat zavihek](./chat-tab.md) zgodovino kot običajen pogovor, označen z ikono vtiča v seznamu pogovorov. Sporočila, kartice pripomočkov in pavze za pojasnilo izgledajo natanko tako kot pogovor, ki ste ga začeli sami, in lahko odprete nit ter nadaljujete pogovor v brskalniku. Vsak rezultat vrne svoj `conversation_id`, tako da lahko MCP stranka nadaljuje isto nit namesto da bi odprla novo pri vsakem klicu.

Ko asistent potrebuje pojasnilo, se ustavi in to pove; odgovorite z odgovori, ki uporabljajo isti `conversation_id`.
### Omogoči A2A

Ko je Heym Agent vklopljen, kartica prikazuje potrditveno polje **Omogoči A2A**. Označite ga in drugi agenti bodo lahko pošiljali naloge Heym Agentu prek protokola Agent2Agent (A2A 1.0). Kartica nato navede URL za **Agent Card** in končno točko **JSON-RPC endpoint**, vsaka z gumbom za kopiranje, ter ukaz `curl` za pridobitev kartice. A2A uporablja isti ključ in prijavo OAuth kot MCP. Če izklopite agenta, se izklopi tudi A2A. Za metode, stanja nalog in primer glejte [A2A](../reference/a2a.md).

### Napredek

Dolgotrajen klic `heym_chat` poroča o dejavnostih agenta kot napredek MCP (`notifications/progress`), z istimi besedami, kot jih prikazuje zavihek Chat, na primer `Preizkušanje delovnega toka · poskus 2/5`. Odjemalci, ki ob obvestilu o napredku ponastavijo svojo časovno omejitev, še naprej čakajo, medtem ko agent dela.

### Omogoči A2A

Ko je Heym Agent vklopljen, kartica prikazuje potrditveno polje **Omogoči A2A**. Označite ga in drugi agenti bodo lahko pošiljali naloge Heym Agentu prek protokola Agent2Agent (A2A 1.0). Kartica nato navede URL za **Agent Card** in končno točko **JSON-RPC endpoint**, vsaka z gumbom za kopiranje, ter ukaz `curl` za pridobitev kartice. A2A uporablja isti ključ in prijavo OAuth kot MCP. Če izklopite agenta, se izklopi tudi A2A. Za metode, stanja nalog in primer glejte [A2A](../reference/a2a.md).

### Napredek

Dolgotrajen klic `heym_chat` poroča o dejavnostih agenta kot napredek MCP (`notifications/progress`), z istimi besedami, kot jih prikazuje zavihek Chat, na primer `Preizkušanje delovnega toka · poskus 2/5`. Odjemalci, ki ob obvestilu o napredku ponastavijo svojo časovno omejitev, še naprej čakajo, medtem ko agent dela.

## Imenovani MCP strežniki

Imenovani strežniki vam omogočajo segmentacijo workflows v izolirane MCP endpoint-e. Vsak strežnik ima svojo URL povezavo in API ključ, tako da se lahko različni AI odjemalci, ekipe ali uporabe povežejo natančno na tiste workflows, ki jih potrebujejo.

### Ustvarjanje imenovanega strežnika

1. Vnesite ime v vhodno polje na dnu zavihka MCP (npr. **CRM Orodja**)
2. Kliknite **Ustvari** — nova kartica strežnika se takoj prikaže
3. Kliknite na kartico, da jo razširite

### Nastavitve po strežniku

Vsaka kartica strežnika prikazuje:

| Nastavitev | Opis |
|------------|------|
| **SSE Endpoint** | Edinstvena URL povezava: `{origin}/api/mcp/servers/{uuid}/sse` |
| **API ključ** | Neodvisen ključ, prikazan enkrat ob generiranju ali regeneriranju. Takoj ga kopirajte; shranjen je v hashirani obliki in ga kasneje ni mogoče razkriti |
| **Kako se povezati** | **Kopiraj JSON** kopira pripravljen MCP konfiguracijo za lepljenje; **Dodaj v Kazalec** ga namesti z enim klikom |
| **Heym Capabilities** | Preklopite Heym Agenta (`heym_chat`) za ta strežnik in izberite njegovo poverilnico ter model |
| **Omogoči A2A** | Lastno stikalo A2A tega strežnika z lastno Agent Card na `{origin}/api/a2a/servers/{uuid}/agent-card.json` |
| **Omogoči A2A** | Lastno stikalo A2A tega strežnika z lastno Agent Card na `{origin}/api/a2a/servers/{uuid}/agent-card.json` |
| **Dodeljeni Workflows** | Preklopite, kateri od vaših workflows ta strežnik izpostavi |

### Dodelitev Workflows

Dodelitev workflows je po strežniku in neodvisna od preklopa privzetega strežnika. Workflow je lahko omogočen na privzetem strežniku in na več imenovanih strežnikih hkrati, ali pa na nobenem.

Preklop workflow premakne na vrh dodeljenega seznama, tako da ostane vrstica, ki ste jo pravkar spremenili, vidna namesto da bi se pomaknila stran.

### Avtentikacija

Imenovani strežniki podpirajo iste metode avtentikacije kot privzeti strežnik:

- **X-MCP-Key header** – Posredujte API ključ strežnika neposredno (API odjemalci, Kazalec). Samo za glavo: ključi niso sprejeti kot `?key=` poizvedbeni parameter, ker URL-ji končajo v dnevnikih dostopa, dnevnikih proxy in zgodovini brskalnika.
- **Claude, ChatGPT in Gemini OAuth** – Dodajte URL strežnika v priključke ali aplikacije po meri odjemalca; pustite poverilnice prazne in odjemalec se samodejno registrira prek OAuth. Bearer token mora potovati v `Authorization` glavi, ne kot `?token=`.
- **Sejni token** – Izdaja se med SSE handshake; omejen je na določen strežnik, tako da tokeni iz enega imenovanega strežnika ne morejo dostopati do drugega. Ta kratkotrajni `?session=` parameter ni prizadet.

### Brisanje imenovanega strežnika

Kliknite ikono **X** na glavi kartice strežnika. Brisanje odstrani strežnik in vse njegove dodelitve workflows; sami workflows niso prizadeti.

## SSE Endpoint

| Strežnik | Endpoint |
|----------|----------|
| Privzeti | `{origin}/api/mcp (with backwards compatibility for existing connections at {origin}/api/mcp/sse)` |
| Imenovani | `{origin}/api/mcp/servers/{server-uuid}/sse` |

Oba endpoint-a podpirata SSE transport (GET, MCP specifikacija 2024-11-05) in Streamable HTTP transport (POST, MCP specifikacija 2025-03-26). Claude, ChatGPT in Gemini uporabljajo OAuth 2.1 / PKCE za varno prijavo na obeh.

## Sorodno

- [Zakaj Heym](../getting-started/why-heym.md) – MCP kot prvovrstna prvina v Heym
- [Agent Node](../nodes/agent-node.md) – Agent vozlišče s podporo za MCP orodja
- [Arhitektura agenta](../reference/agent-architecture.md) – MCP odjemalec, razporeditev orodij, orkestrator
- [Triggerji](../reference/triggers.md) – MCP kot vstopna točka za workflows
- [Chat Tab](./chat-tab.md) – Motor za orodje `heym_chat`
- [Workflows Tab](./workflows-tab.md) – Ustvarjanje in upravljanje workflows
- [Vrste vozlišč](../reference/node-types.md) – Pregled AI vozlišč
- [Kontekstni prikaz](../reference/contextual-showcase.md) – Kompaktni vodnik po površinah nadzorne plošče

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
