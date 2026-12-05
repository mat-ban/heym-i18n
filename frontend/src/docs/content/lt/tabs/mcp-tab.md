# MCP / A2A skirtukas

**MCP** skirtukas konfigūruoja Model Context Protocol (MCP) integraciją, ir kaip [Agent2Agent](https://github.com/google/A2A) (A2A 1.0) serverius, kuriems kiti agentai gali deleguoti užduotis. MCP leidžia AI klientams (Claude, ChatGPT, Gemini, Cursor ir bet kuriam MCP suderinamam įrankiui) skambinti Jūsų Heym workflows kaip įrankiams.

Heym palaiko du režimus: **numatytąjį serverį**, kuris atskleidžia visus MCP įgalintus workflows po vienu endpoint, ir **pavadintus serverius**, kurie suteikia kiekvienai loginei workflows grupei savo dedikuotą URL ir API raktą.

Abu režimai gali atskleisti du įrankių tipus: individualius **workflows** ir **Heym chat tool** — visą [Chat skirtuko](./chat-tab.md) variklį už vieno `heym_chat` įrankio.

<video src="/features/showcase/mcp.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/mcp.webm">▶ Žiūrėti MCP demonstraciją</a></p>

## Numatytoji MCP serveris

Numatytasis serveris visada prieinamas adresu `{origin}/api/mcp (with backwards compatibility for existing connections at {origin}/api/mcp/sse)`. Visi workflows, kuriems įjungtas MCP, čia pasirodo kaip įrankiai.

### MCP API raktas

- Raktai saugomi kaip SHA-256 santrumpos, todėl Heym negali parodyti Jums esamo rakto. Skirtukas praneša, ar raktas nustatytas, bet ne kas jis yra.
- **Generuoti** / **Regeneruoti** – Naujas raktas rodomas vieną kartą, iškart po jo sukūrimo. Nukopijuokite jį tada; perkrovus skirtuką, jis bus paslėptas visam laikui.
- Naudokite šį raktą, kai jungiate Claude Desktop, Cursor ar kitus MCP klientus prie Heym.
- Pametėte raktą? Regeneruokite jį. Ankstesnis raktas nustoja veikti iškart.

### Jungties metodai

- **API raktas** – Naudokite MCP API raktą programinėms jungtims. Skirtukas gali nukopijuoti paruoštą JSON konfigūraciją ir apima **Pridėti prie Cursor** mygtuką vieno paspaudimo Cursor nustatymui.
- **Claude** – Skirtukas rodo MCP serverio URL ir nustatymo žingsnius Claude. Palikite OAuth Kliento ID ir Slaptažodį tuščius; Claude registruojasi automatiškai ir autentifikuojasi per Heym OAuth.
- **ChatGPT** – Skirtuke rodomas MCP serverio URL ir „ChatGPT“ programos nustatymo veiksmai. Įjunkite kūrėjo režimą (Developer mode), sukurkite programą su URL ir pasirinkite OAuth; „ChatGPT“ užsiregistruoja automatiškai.
- **Gemini** – Skirtuke rodomas MCP serverio URL ir „Gemini“ tinkintos programos nustatymo veiksmai: adresu gemini.google.com pasirinkite **Settings → Connected Apps → Add a custom app**, įklijuokite URL ir palikite **Advanced features** uždarytą; „Gemini“ automatiškai užsiregistruoja ir autentifikuojasi per Heym OAuth. Prisijungus, Heym taip pat veikia „Gemini“ mobiliojoje programėlėje.

### Workflow MCP perjungimas

Kiekvienas workflow gali būti atskleistas kaip MCP įrankis:

- **Įjungti** – Workflow įrankiai tampa prieinami visiems klientams, prijungtiems prie numatytojo serverio.
- **Išjungti** – Workflow nėra atskleistas.

Workflow kortelės rodo aprašymą ir įvesties laukų pavadinimų peržiūrą, kad galėtumėte pamatyti, ko kiekvienas įrankis tikisi prieš jį įjungiant.

Workflow įrankio pavadinimas yra jo pavadinimas mažosiomis raidėmis, tarpai ir brūkšneliai paverčiami pabraukimais, o kita skyryba pašalinama: „Invoice sync“ tampa `invoice_sync`. Kai du paskelbti workflow gauna tą patį pavadinimą, kiekvienas vis tiek turi savo įrankį: vienas pasilieka paprastą pavadinimą, o kiti gauna `_2`, `_3` ir taip toliau. Tavo paties workflow eina prieš su tavimi bendrinamus (pavadintame serveryje – serverio savininko), o kiekvienoje grupėje pirmas eina seniausias. Aukštesnio rango workflow vis tiek gali perimti paprastą pavadinimą: senesnis tavo workflow, pervadintas tuo pavadinimu, arba senesnis bendrinamas, kai paprastas pavadinimas buvo kitame bendrinamame. Workflow, kurio pavadinimas tampa vienu iš paties Heym įrankių, `heym_chat` arba `heym_execution_status`, pradedamas nuo `_2`. Suteik paskelbtiems workflow skirtingus pavadinimus, kai klientai juos kviečia pagal pavadinimą.

### Paleidimai eilėje ir heym_execution_status

Workflow su [lygiagretumo riba](../reference/webhooks.md#concurrency-limit-and-queued-runs) gali būti užimtas, kai klientas jį iškviečia. Tada iškvietimas iškart grąžina rezultatą, kuris nėra klaida:

```json
{
  "status": "queued",
  "execution_id": "6f1c0c2e-...",
  "queue": { "position": 2, "size": 5, "running": 1, "limit": 1 },
  "next_step": "Call heym_execution_status with this execution_id every 5-10 seconds until status is success, error, cancelled or expired."
}
```

Klientas apklausia įrankį `heym_execution_status` su šiuo `execution_id`. Jis grąžina tą patį turinį kaip ir [būsenos URL](../reference/webhooks.md#status-url): `queued` su dabartine pozicija, `running`, tada `success` arba `error` su išvestimis. Workflow su [užšifruota vykdymo istorija](../reference/run-history-encryption.md) eilėje esantis rezultatas taip pat turi `run_token`; perduok jį `heym_execution_status` kaip `run_token`, kad gautum išvestis, kurios kitu atveju grįžta kaip `null` su `encrypted: true`. Jis randa tik tų workflows paleidimus, kuriuos pateikia tas pats serveris. Įrankis numatytajame serveryje ir kiekviename pavadintame serveryje rodomas tik tol, kol bent vienas iš jo workflows turi lygiagretumo ribą. Kai eilė pilna, iškvietimas grąžina klaidą „Concurrency queue is full“.
## „Heym“ agentas

**Heym galimybių** skyrius paverčia Chat skirtuko variklį į vieną MCP įrankį, pavadintą `heym_chat`. Įjunkite jį numatytajame serveryje, bet kuriame pavadintame serveryje arba abiejuose — kiekviena aplinka turi savo perjungimą ir modelio pasirinkimą.

Kai jis įjungtas, `heym_chat` pasirodo `tools/list` kartu su Jūsų workflow įrankiais. MCP klientas siunčia vieną natūralios kalbos žinutę, o Heym variklis ją apdoroja, turėdamas tas pačias galimybes, kurias turi Chat skirtukas:

- Sukurti workflow, išbandyti jį su pavyzdiniais įvesties duomenimis, pataisyti ir užbaigti, kai vykdymas pavyksta (žr. [Kūrimo režimas](#build-mode))
- Tikrinti ir vykdyti esamus workflows
- Pranešti apie analitiką, neseniai vykdytus vykdymus ir artėjančius cron tvarkaraščius.
- Paaiškina, kur darbo eigos stringa ir kodėl jos lėtos: dažniausiai vykdytas, dažniausiai nesėkmes patyrusias ir lėčiausias darbo eigas, taip pat mazgų tipus su daugiausia laiko, klaidų ir iškvietimų per pastarąsias 1, 3 ar 6 valandas, 24 valandas, 7 ar 30 dienų arba per visą laiką
- Pranešti apie vieno workflow vykdymo istoriją: kiek kartų jis buvo vykdytas, būsenos skaičius, kada jis buvo vykdytas, ir pagal užklausą įvestis, išvestis bei klaidos kiekviename mazge.
- Pranešti, kas šiuo metu vykdoma: kiek vykdymų yra aktyvių, jų workflow pavadinimai, kiek laiko kiekvienas veikia, kurį mazgą kiekvienas šiuo metu naudoja, ir nuorodą į gyvą vykdymą.
- Skaityk boardus, stulpelius ir kortelių detales tiesiogiai naudodamas board įrankius ir kurk korteles pagal užklausą. Žr. [Board skirtuką](./board-tab.md).
- Išvardija prietaisų skydelius („Heym Work“ puslapius) ir jų valdiklius, nustato, kuriame skydelyje yra darbo eiga, prideda naują valdiklį ir sukuria jo darbo eigą, patalpina esamą darbo eigą kaip valdiklį, pervadina ar ištrina valdiklius arba sutvarko išdėstymą (žr. [Dashboard › Iš Chat ir MCP](./dashboard-tab.md#from-chat-and-mcp))
- Tikrina duomenų lenteles ir eilutes, kuria lenteles, prideda ar pašalina stulpelius, įterpia, atnaujina ar ištrina eilutes bei susieja lenteles darbo eigose
- Išvardyk savo žinių bazes ([vector stores](./vectorstores-tab.md)) ir dokumentus kiekvienoje, ir atsakinėk į klausimus pagal jų turinį su šaltinio dokumentais: kai žinių bazės pavadinimas ar aprašymas atitinka klausimą, `heym_chat` jos ieško prieš paleisdamas workflow
- Kuria, redaguoja ir vykdo užklausų bei agentų vertinimo rinkinius ([Eval suites](./evals-tab.md#from-chat-and-mcp)), įskaitant agento bazinį lygį: pateiktą, sukurtą iš vykdymų arba nurodytą skaičiais. Rezultate nurodoma kiekvieno išsaugoto rinkinio „Evals“ nuoroda.
- Sukurkite arba atnaujinkite kredencialus Heym puslapyje (žr. [Kredencialai](#kredencialai))
- Skaityti komandas ir globalius kintamuosius, bei ieškoti dokumentacijoje.
- Kai [Heym Work](../reference/heym-work.md) prijungtas, atsakinėk iš jo kaip tu: tavo pasaulio kampai ir jų duomenų lentelės, kiek flows turi ir kaip jie paskutinį kartą veikė, tavo skills su skaičiais ir detalėmis, Discover paieškos ir jų rezultatai, naujos Discover paieškos paleidimas ir Heym Work dokumentacijos paieška (žr. [Chat › Klausimai apie Heym Work](./chat-tab.md#klausimai-apie-heym-work))
- Patvirtinti, redaguoti arba atmesti laukiančius žmogaus įsikišimo atsiliepimus.

Galimybės, pridėtos prie Chat skirtuko, vėliau automatiškai tampa prieinamos per `heym_chat` — nėra jokio per galimybę perjungimo, kad būtų galima sinchronizuoti.

Šios galimybės veikia `heym_chat` viduje: `tools/list` rodo `heym_chat` ir jūsų darbo eigos įrankius, niekada vidinių pokalbio įrankių, tokių kaip vertinimo rinkiniai.

### Kūrimo režimas

`heym_chat` visada vykdo Chat variklį kūrimo režimu (build mode). Vieno iškvietimo metu asistentas gali išsaugoti naują workflow, paleisti jį su tikroviškais pavyzdiniais įvesties duomenimis, perskaityti vykdymo ataskaitą, ištaisyti tai, kas nepavyko, ir paleisti jį dar kartą – iki penkių bandomųjų paleidimų per vieną iškvietimą. Kai paskutinio išsaugojimo naujausias paleidimas pavyksta, jis baigia vieno sakinio santrauka, o atsakymas baigiasi tekstu `Verified: the latest test run of the saved workflow passed.`

Kai iškvietimas sukuria arba redaguoja workflow, atsakyme pateikiamas kiekvieno iš jų visas redaktoriaus saitas, pvz., `https://heym.example.com/workflows/<id>`, o saitai asistento atsakyme taip pat yra visi saitai. Jie naudoja jūsų sukonfigūruotą Heym adresą (`FRONTEND_URL`) ir atveriami prie Heym prisijungusiems asmenims, turintiems prieigą prie to workflow.

- Bandomieji paleidimai yra tikri paleidimai. Jų šalutiniai poveikiai įvyksta ir jie rodomi workflow vykdymo istorijoje kaip ir bet kuris kitas paleidimas.
- Išsaugojimai vyksta redaktoriaus keliu: grafo pakeitimas išsaugo ankstesnį grafą workflow redagavimo istorijoje (**Edit History**).
- Norėdami pakeisti anksčiau sukurtą workflow, tęskite giją su tuo pačiu `conversation_id`. Asistentas atnaujina tą workflow, o ne kuria naują, ir keičia tik tuos workflows, kuriuos galite redaguoti.
- Kai išnaudojami visi penki bandomieji paleidimai, asistentas sustoja ir paaiškina, kas vis dar nepavyksta.

Duomenų lentelės yra kitokios. Lentelė neturi paslapčių, todėl `heym_chat` gali išvardyti Jūsų lenteles, paklausti, kurią workflow turėtų naudoti, ir sukurti naują su jos stulpeliais. Ji niekada neskaito ar nerašo eilučių.

### Kredencialai

`heym_chat` mato jūsų turimus ir su jumis bendrinamus kredencialus pagal pavadinimą ir tipą taip pat, kaip ir Chat skirtukas. Kai jo kuriamam workflow reikia kredencialo, jis pateikia klausimą rezultate, kurį naudoti. Atsakykite naudodami tą patį `conversation_id`.

Norėdami pridėti kredencialą arba atnaujinti turimą, asistentas atidaro Heym formą Heym puslapyje, `/credentials/setup/<id>`. Ten prisijungiate prie Heym, įvedate raktą arba prijungiate paskyrą ir išsaugote. Vertė keliauja tiesiai į Heym: MCP klientas ir jo modelis sužino tik kredencialo pavadinimą ir tipą. Neklijuokite raktų į MCP klientą; vietoj to paprašykite formos.

| Klientas | Kas nutinka |
|----------|-------------|
| Palaiko MCP URL gavimą | Klientas paprašo atidaryti Heym puslapį. Iškvietimas laukia, kol užpildysite formą (iki dešimties minučių), tada tęsia darbą su nauju kredencialu. |
| Bet kas kita | Rezultate pateikiama nuoroda ir prašoma kliento vėl iškviesti `heym_chat` su `wait_for_credential_form`. Tas iškvietimas laukia iki penkių minučių pildant formą, o tada tęsia pokalbį. Jei klientas nelaukia, išsaugokite formą ir atsakykite naudodami tą patį `conversation_id`; kitas iškvietimas žinos, kad forma išsaugota ir koks kredencialas sukurtas. |

Puslapis atveriamas tik tai Heym paskyrai, kuri pradėjo užklausą, todėl persiųsta nuoroda niekam kitam nenaudinga. Forma lieka atidaryta 24 valandas ir ją galima atmesti puslapyje. Išsaugojus arba atmetus, žingsnis Chat skirtuko pokalbyje parodo rezultatą.


### Agento atmintis

Paprašyk `heym_chat` pridėti žinių agentui, pavyzdžiui: „Pridėk šiuos produkto faktus prie pagalbos agento atminties: …“. Tekstas įterpiamas į to agento [nuolatinės atminties grafą](../reference/agent-persistent-memory.md) naudojant paties agento kredencialą ir modelį, taip pat kaip **AI insert** grafo redaktoriuje, ne daugiau kaip 24 000 simbolių vienam įterpimui. Kai agento nuolatinė atmintis išjungta, tas pats veiksmas ją įjungia kaip įprastą išsaugojimą, išsaugomą workflow Edit History.

Kai tavo žinutėje jau yra žinios, jos įterpiamos iš karto. Kai ne, pavyzdžiui, „Įjunk pagalbos agento atmintį, noriu pridėti keletą faktų“, Heym paklausia, ką įterpti:

| Klientas | Kas atsitinka |
|--------|--------------|
| Palaiko MCP formos elicitation | Klientas rodo laisvo teksto lauką, kuriame nurodytas workflow, agentas ir ar atmintis įjungiama. Kvietimas laukia iki penkių minučių; tai, ką įrašai, įterpiama. Atsisakymas arba palikimas tuščio nieko nekeičia. |
| Bet kas kita | Rezultate pateikiamas klausimas. Atsakyk tekstu ir tuo pačiu `conversation_id`, ir asistentas jį įterps. |

Įterpimui reikia rašymo prieigos prie workflow, o agentui reikia kredencialo ir modelio.

### Kredencialas ir modelis

`heym_chat` vykdo variklį Jūsų Heym paskyroje, todėl jam reikia savo LLM kredencialo:

| Laukas | Elgsena |
|--------|---------|
| **Kredencialas** | Pasirinkite bet kurį OpenAI, Google ar Custom kredencialą, prie kurio turite prieigą. Išankstinis užpildymas iš pageidaujamo kredencialo [Nustatymuose](../reference/user-settings.md), kai nesate pasirinkę jokio. |
| **Modelis** | Įkeltas iš pasirinkto kredencialo. Išankstinis užpildymas iš Jūsų pageidaujamo modelio, kai kredencialas atitinka. |

Jei kuris nors trūksta, įrankis vis tiek pasirodo `tools/list`, tačiau kiekvienas skambutis grąžina klaidą, pranešančią, kad turite užbaigti nustatymą šiame skirtuke.


LLM ir Agent mazgai `heym_chat` kuriamame workflow veikia su šiuo kredencialu ir modeliu, įskaitant kredencialą, kuriuo kažkas pasidalijo su jumis, todėl bandomieji paleidimai veikia be kito nustatymo veiksmo. Kai `heym_chat` redaguoja workflow, LLM ir Agent mazgai, kurie jau turi kredencialą, išlaiko jį kartu su savo modeliu.
### Argumentai ir istorija

| Argumentas | Privalomas | Aprašymas |
|------------|------------|-----------|
| `message` | Taip | Nurodymas arba klausimas, natūralia kalba. |
| `conversation_id` | Ne | `conversation_id` iš ankstesnio `heym_chat` rezultato, kad tęstumėte tą temą. |
| `wait_for_credential_form` | Ne | Su `conversation_id`: palaukti, kol naudotojas išsaugos arba atmes gijos atidarytą kredencialo formą, tada siųsti `message`. |

Kiekvienas skambutis įrašomas į Jūsų [Chat skirtuko](./chat-tab.md) istoriją kaip įprasta pokalbis, pažymėtas kištuko ikona pokalbių sąraše. Žinutės, įrankių kortelės ir paaiškinimo pertraukos atrodo lygiai taip pat kaip pokalbis, kurį pradėjote patys, ir galite atidaryti temą ir toliau kalbėtis naršyklėje. Kiekvienas rezultatas grąžina savo `conversation_id`, kad MCP klientas galėtų tęsti tą pačią temą, o ne atidaryti naują kiekviename skambutyje.

Kai asistentui reikia paaiškinimo, jis sustoja ir tai sako; atsakykite su atsakymais naudodami tą patį `conversation_id`.
### Įjungti A2A

Kai „Heym“ agentas yra įjungtas, kortelėje rodomas žymimasis langelis **Įjungti A2A**. Pažymėkite jį ir kiti agentai galės siųsti užduotis „Heym“ agentui per „Agent2Agent“ protokolą (A2A 1.0). Tada kortelėje pateikiamas **Agent Card** URL ir **JSON-RPC endpoint**, kiekvienas su kopijavimo mygtuku, bei `curl` komanda kortelei gauti. A2A naudoja tą patį raktą ir „OAuth“ prisijungimą kaip MCP. Išjungus agentą, išjungiamas ir A2A. Metodus, užduočių būsenas ir pavyzdį rasite skyriuje [A2A](../reference/a2a.md).

### Eiga

Ilgas `heym_chat` iškvietimas praneša apie agento veiksmus kaip MCP eigą (`notifications/progress`), tais pačiais žodžiais, kuriuos rodo skirtukas „Chat“, pavyzdžiui, `Tikrinama darbo eiga · 2/5 bandymas`. Klientai, kurie atnaujina laukimo skirtąjį laiką gavę eigos pranešimą, toliau laukia, kol agentas dirba.

## Pavadinti MCP Serveriai

Pavadinti serveriai leidžia segmentuoti workflows į izoliuotus MCP endpointus. Kiekvienas serveris turi savo URL ir API raktą, todėl skirtingi AI klientai, komandos ar naudojimo atvejai gali prisijungti prie būtent tų workflows, kurių jiems reikia.

### Pavadinto Serverio Sukūrimas

1. Įveskite pavadinimą į įvesties laukelį MCP skiltyje (pvz., **CRM Tools**)
2. Paspauskite **Create** — nauja serverio kortelė iš karto pasirodo
3. Paspauskite kortelę, kad ją išplėstumėte

### Serverio Nustatymai

Kiekviena serverio kortelė rodo:

| Nustatymas | Aprašymas |
|------------|-----------|
| **SSE Endpoint** | Unikalus URL: `{origin}/api/mcp/servers/{uuid}/sse` |
| **API Key** | Nepriklausomas raktas, rodomas vieną kartą, kai jis sugeneruojamas arba regeneruojamas. Nukopijuokite jį iš karto; jis saugomas užšifruotas ir vėliau negali būti atskleistas |
| **Kaip prisijungti** | **Copy JSON** nukopijuoja paruoštą MCP konfigūraciją; **Add to Cursor** įdiegia ją vienu paspaudimu |
| **Heym Capabilities** | Perjunkite „Heym“ agentą (`heym_chat`) šiam serveriui ir pasirinkite jo kredencialą bei modelį |
| **Įjungti A2A** | Šio serverio asmeninis A2A jungiklis su nuosava „Agent Card“ adresu `{origin}/api/a2a/servers/{uuid}/agent-card.json` |
| **Įjungti A2A** | Šio serverio asmeninis A2A jungiklis su nuosava „Agent Card“ adresu `{origin}/api/a2a/servers/{uuid}/agent-card.json` |
| **Priskirti Workflows** | Įjunkite, kurie iš jūsų workflows šis serveris atskleidžia |

### Workflow Priskyrimas

Workflow priskyrimas yra kiekvienam serveriui ir nepriklauso nuo numatyto serverio perjungimo. Workflow gali būti įjungtas numatytame serveryje ir keliuose pavadintuose serveriuose tuo pačiu metu arba nė viename.

Perjungus workflow, jis perkeltas į pradinę priskirtų sąrašą, todėl eilutė, kurią ką tik pakeitėte, lieka matoma, o ne nuslenka.

### Autentifikacija

Pavadinti serveriai palaiko tas pačias autentifikavimo metodikas kaip ir numatytas serveris:

- **X-MCP-Key header** – Tiesiogiai perduokite serverio API raktą (API klientai, Cursor). Tik antraštė: raktai nėra priimami kaip `?key=` užklausos parametras, nes URL patenka į prieigos žurnalus, proxy žurnalus ir naršyklės istoriją.
- **Claude, ChatGPT ir Gemini OAuth** – Pridėkite serverio URL prie kliento jungčių arba tinkintų programų; palikite kredencialus tuščius, o klientas automatiškai registruojasi per OAuth. Nešiklio tokenas turi keliauti `Authorization` antraštėje, o ne kaip `?token=`.
- **Sesijos tokenas** – Išduodamas SSE rankos paspaudimo metu; apribotas konkrečiam serveriui, todėl vieno pavadinto serverio tokenai negali pasiekti kito. Šis trumpalaikis `?session=` parametras nėra paveiktas.

### Pavadinto Serverio Ištrynimas

Paspauskite **X** piktogramą serverio kortelės antraštėje. Ištrynimas pašalina serverį ir visus jo workflow priskyrimus; patys workflows nėra paveikti.

## SSE Endpoint

| Serveris | Endpoint |
|----------|----------|
| Numatyta | `{origin}/api/mcp (with backwards compatibility for existing connections at {origin}/api/mcp/sse)` |
| Pavadinta | `{origin}/api/mcp/servers/{server-uuid}/sse` |

Abu endpointai palaiko SSE transportą (GET, MCP specifikacija 2024-11-05) ir Streamable HTTP transportą (POST, MCP specifikacija 2025-03-26). Claude, ChatGPT ir Gemini naudoja OAuth 2.1 / PKCE saugiam prisijungimui abiem atvejais.

## Susiję

- [Kodėl Heym](../getting-started/why-heym.md) – MCP kaip pirmos klasės primityvas Heym
- [Agent Node](../nodes/agent-node.md) – Agent node su MCP įrankių palaikymu
- [Agent Architektūra](../reference/agent-architecture.md) – MCP klientas, įrankių paskirstymas, orkestratorius
- [Triggeriai](../reference/triggers.md) – MCP kaip workflow įėjimo taškas
- [Chat Tab](./chat-tab.md) – Variklis už `heym_chat` įrankio
- [Workflows Tab](./workflows-tab.md) – Kurti ir valdyti workflows
- [Mazgų Tipai](../reference/node-types.md) – AI mazgų apžvalga
- [Kontekstinis Pavyzdys](../reference/contextual-showcase.md) – Kompaktiška puslapio instrukcija valdymo skydeliams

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
