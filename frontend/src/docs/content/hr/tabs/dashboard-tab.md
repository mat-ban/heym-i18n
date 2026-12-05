# Nadzorna ploča

Zavičajna kartica **Nadzorna ploča** je prostor u stilu Grafane gdje gradite mreže widgeta s grafikonima. Svaki widget se prikazuje iz izlaza vlastitog skrivenog Heym workflow-a, tako da svi podaci koje možete proizvesti u workflow-u — upiti prema bazi podataka, API pozivi, RAG pretraživanja, LLM izlazi — mogu postati grafikon. Možete zadržati nekoliko nadzornih ploča i dijeliti svaku s osobama ili timovima.

<video src="/features/showcase/dashboard.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/dashboard.webm">▶ Watch Dashboard demo</a></p>

## Nadzorne ploče

Svi započinju s jednom nadzornom pločom, koja se stvara prvi put kada otvorite karticu. Koristite odabir nadzorne ploče na vrhu kartice za prebacivanje između nadzornih ploča, a **+** pored njega za stvaranje nove. Odabir prvo prikazuje vaše vlastite nadzorne ploče, a zatim one koje su s vama dijeljene, označene imenom osobe koja ih je podijelila.

Kartica ponovno otvara nadzornu ploču koju ste posljednji put koristili, a adresa u adresnoj traci nosi otvorenu nadzornu ploču (`?tab=dashboard&dashboard=<id>`), tako da poveznica otvara tu točnu nadzornu ploču za svakoga tko ima pristup.

Gumb za postavke (samo za vlasnike) preimenuje nadzornu ploču, postavlja koje zapise prihvaća kao [stranica s pojedinostima](#detail-pages), upravlja dijeljenjem i briše je. Brisanje nadzorne ploče uklanja njezine widgete i njihove workflow-e. Uvijek zadržavate barem jednu vlastitu nadzornu ploču, tako da se posljednja ne može izbrisati.

## Widgeti

Widget je jedan grafikon na mreži. Podržani tipovi grafikona:

- **Bar** (vertikalni ili horizontalni)
- **Line**
- **Area** (ispunjeni trend, podržava više serija)
- **Pie**
- **Table** (s mogućnošću pomicanja; kliknite na zaglavlje stupca za uzlazno sortiranje i ponovno kliknite za silazno. Jedan stupac može se prikazati kao [čipovi statusa](../nodes/chart-output-node.md#status-chips), jedan stupac može sadržavati [gumbe veze](../nodes/chart-output-node.md#link-buttons) koji otvaraju URL u novoj kartici, a redovi mogu otvoriti [stranicu s pojedinostima](#stranice-s-pojedinostima))
- **Numeric** (jedna KPI vrijednost s opcionalnom jedinicom)
- **Gauge** (jedna vrijednost u odnosu na min–max raspon, npr. postotak)
- **Scatter** (X/Y točke za korelacijske grafikone)
- **Proportion** (jedna traka podijeljena na dijelove s postotnom legendom, npr. raspodjela jezika)
- **Gantt** (datumi zadataka, dovršenost i ovisnosti)
- **Entity relationships (DB)** (tablice, polja, PK/FK ključevi i veze)
- **Bar gauge** (jedan horizontalni mjerač po redu s crvenom→zelenom gradijentom i vrijednošću, npr. slobodni prostor na disku)
- **Text** (markdown poruka, npr. statusna napomena poput "Posljednje izvršavanje u 19:47"; podržava [interaktivne potvrdne okvire](../nodes/chart-output-node.md#interactive-task-lists) kada je markdown statičan, i [izričite numerirane popise](../nodes/chart-output-node.md#numbered-lists) za prilagođeno ili silazno numeriranje)
- **HTML** (vlastiti HTML, CSS i JavaScript u sandbox okviru. Upotrijebite [Action izlaz](../nodes/chart-output-node.md#action-output) za slanje klika gumba i JSON podataka u workflow i ažuriranje kartice rezultatom.)
- **HITL** (vaši neodgovoreni ljudski pregledi. Naslov prikazuje `1/n pending`. Ime workflow-a otvara tu izvedbu na platnu. **Odobri**, **Zatraži promjene** i **Odbij** rješavaju to. Ikona povijesti pored naslova widgeta otvara tu izvedbu u dijalogu povijesti na ovoj stranici. Widget ne koristi uzvodne redove, a svaka osoba vidi svoju vlastitu čekajuću listu. Umjesto toga može prikazati provjere jednog Workflowa, za svakoga tko može otvoriti taj Workflow; pogledajte [HITL widgeti](#hitl-widgeti))

Osim grafikona, widget **Run a workflow** pokreće jedan od vaših workflowa s nadzorne ploče: na ispuštenoj datoteci, sa svojim poljima za unos ili pomoću gumba Run; pogledajte [Widgeti za pokretanje](#run-widgets).

Svaki widget učitava svoje podatke asinkrono kada otvorite karticu, tako da stranica ostaje responzivna dok se grafikoni popunjavaju.

## Dodavanje widgeta

1. Kliknite **Dodaj widget**, dajte mu naslov i odaberite tip grafikona. Ispod odabira, dijalog prikazuje primjer tog tipa grafikona s uzorkom podataka i imenuje redove koje očekuje, tako da možete usporediti tipove prije nego što izradite bilo što.
2. Widget se otvara u uređivaču workflow-a s početnim grafom: [Set](../nodes/set-node.md) čvor koji proizvodi redove, povezan s [Chart Output](../nodes/chart-output-node.md) čvorom. Zamijenite Set čvor s bilo kojim izvorom podataka. **HITL** widget je samo Chart Output čvor; čita vaše neodgovorene preglede i ne treba izvor podataka.
3. Izradite workflow tako da čvor koji napaja **Chart Output** proizvodi niz redova, a zatim konfigurirajte mapiranje polja Chart Output čvora (polje oznake, polje vrijednosti itd.).
4. Spremite, vratite se na karticu Nadzorna ploča, i widget se prikazuje.

Za widget **Run a workflow** umjesto toga odaberite workflow koji on pokreće; izbornik navodi kako će widget pokrenuti svaki od njih. Widget se dodaje izravno u mrežu; nema novog workflowa za izgradnju.

Dvaput kliknite na widget (ili koristite njegov gumb za uređivanje) kako biste ponovno otvorili njegov workflow u bilo kojem trenutku. Koristite **Kloniraj widget** u zaglavlju widgeta za dupliciranje i widgeta i njegovog kompletnog workflow-a. Kopija se postavlja ispod originala i označena je s **(Kopija)** kako biste je mogli neovisno uređivati.

## HITL widgeti

Novi HITL widget prikazuje svaku provjeru koja čeka u vašem vlastitom redu čekanja. Da biste prikazali samo provjere jednog Workflowa, otvorite **Postavke** widgeta:

1. Pod **Workflow** odaberite Workflow. Popis sadrži Workflowe koje možete otvoriti – vaše ili podijeljene s vama ili vašim timom –, koji imaju korak koji čeka osobu: Agent s ljudskom provjerom ili Slack korak odobrenja, gumba ili obrasca. Ikona pored otvara taj Workflow u novoj kartici.
2. Ako Workflow ima samo jedan takav korak, automatski se odabire. Ako ih ima više, **Select agent** ih navodi prema nazivu čvora, s **All agents** na prvom mjestu; Slack koraci označeni su s **(Slack)**.
3. Spremite. Oznaka `1/n pending` u zaglavlju broji samo te provjere. Odaberite **Svi Workflows** da biste ponovno prikazali vlastiti red čekanja.

Isti izbor postoji na platnu, u svojstvima čvora Chart Output. **Fino podesi s AI** može to napraviti („prikaži samo odobrenja računa“), kao i opis novog widgeta koji imenuje Workflow. Svaka promjena je uređivanje Workflowa, pa se pojavljuje u Edit History.

- **Tko vidi provjere.** Widget filtriran po Workflowu prikazuje provjere tog Workflowa svima koji mogu otvoriti taj Workflow, i oni mogu odobriti, zatražiti promjene ili odbiti iz njega, kao što bi mogli pokrenuti Workflow. Nefiltrirani widget svakoj osobi prikazuje njezin vlastiti red čekanja.
- **Tko vidi widget.** Tko ne može otvoriti odabrani Workflow uopće ne vidi widget, čak ni na nadzornoj ploči podijeljenoj s njim. Kada vlasnik nadzorne ploče izgubi pristup Workflowu ili se on izbriše, vlasnik vidi „You no longer have access to the workflow this widget shows“ i može odabrati drugi u **Postavkama**.
- **Samo dostupni izbori.** Workflow koji ne možete otvoriti odbija se prilikom spremanja widgeta, bilo iz postavki, s platna ili putem AI-ja.

## Stranice s pojedinostima

Tablični widget može povezati svoje retke s drugom nadzornom pločom, koja tada radi kao stranica s pojedinostima: jedna nadzorna ploča koja služi svakom kupcu, računu ili zahtjevu (ticketu).

1. Otvorite **Settings** tabličnog widgeta i odaberite nadzornu ploču pod **Row link**.
2. Unesite **Record column**, stupac čija vrijednost identificira redak (na primjer `id`), i opcionalno **Label column** koji ga imenuje (na primjer `name`).
3. Spremite. Klikom na redak (ili fokusiranjem i pritiskom na Enter) otvara se povezana nadzorna ploča s `?record=<value>&label=<name>`.

Na nadzornoj ploči s pojedinostima svaki workflow widgeta čita vrijednost kao `$page.record` (pogledajte [Chart Output](../nodes/chart-output-node.md#detail-pages-pagerecord)), a stranica prikazuje `Dashboard / <label>` iznad mreže s gumbom za brisanje zapisa. Natrag vraća na tablicu s koje ste došli.

- **Tko je može otvoriti.** Redci su klikabilni samo za gledatelje koji mogu otvoriti povezanu nadzornu ploču. Ostali vide istu tablicu bez poveznica.
- **Format zapisa.** Zapis dolazi iz URL-a, pa nadzorna ploča s pojedinostima odlučuje što prihvaća. U njezinim postavkama **Detail page records** je jedno od sljedećeg: ID-ovi (slova, znamenke, `-`, `_` i `.`, do 128 znakova; zadano), brojevi, UUID-ovi ili adrese e-pošte. Svaka druga vrijednost odbija se prije pokretanja widgeta, a widgeti prikazuju "This page does not accept that record".
- **I dalje se izvršava kao vlasnik.** Widgeti se i na stranici s pojedinostima izvršavaju kao vlasnik nadzorne ploče. Graditelji bi trebali prosljeđivati `$page.record` samo tamo gdje ga čvor escapa, nikada izravno u tekst upita.
- **Keširanje.** Svaki widget kešira svoj grafikon po zapisu, za isto vrijeme trajanja (TTL) kao i sam widget, te čuva 50 najčešće korištenih zapisa.
- **Popisi za provjeru.** Označavanje potvrdnog okvira u tekstualnom widgetu na stranici pojedinosti sprema se samo za taj zapis; ostali zapisi i nadzorna ploča bez zapisa zadržavaju svoj (vidi [Interaktivni popisi zadataka](../nodes/chart-output-node.md#interactive-task-lists)).

## Widgeti za pokretanje

Widget **Run a workflow** pokreće jedan od vaših workflowa i prikazuje rezultat: status, vrijeme izvođenja i izlaze. Što prikazuje ovisi o tome što workflow prima:

- **Datoteka.** Za workflow koji počinje čvorom [File Upload Trigger](../nodes/file-upload-trigger-node.md), ispustite datoteku na njega (ili kliknite za odabir) i widget je prenosi putem jednokratne poveznice za prijenos tog triggera. Widget prikazuje vrste i veličinu datoteka koje trigger prihvaća te odbija ostale prije prijenosa. Kada workflow također počinje čvorom Text Input, widget prikazuje njegova polja pokraj zone za ispuštanje: odaberite datoteku, ispunite polja i **Run** šalje oboje. Vrijednosti putuju s poveznicom za prijenos koju widget generira, tako da ih dijeljena poveznica za prijenos ne može postaviti.
- **Polja za unos.** Za workflow koji počinje čvorom Text Input, widget prikazuje njegova polja sa zadanim vrijednostima; **Run** pokreće workflow s vašim vrijednostima. Vrijednosti za polja koja workflow nema se odbacuju.
- **Ništa.** Workflow bez ulaza dobiva gumb **Run**.

Gumb **Wrap** u rezultatu prelama duge retke izlaza unutar okvira; isključite ga za čitanje JSON rasporeda izlaza.

- Svatko tko može otvoriti nadzornu ploču može pokrenuti widget, baš kao što svatko može osvježiti grafikon. Pristup workflowu pripada vlasniku nadzorne ploče: dodavanje widgeta zahtijeva workflow koji i vi i vlasnik možete pokrenuti, a samo izvođenje koristi vjerodajnice vlasnika workflowa, kao i svaka poveznica za prijenos.
- Rezultat ostaje na vašem zaslonu dok ne napustite stranicu; drugi gledatelji ne vide vaše datoteke, vrijednosti ni rezultate. Izvođenje se pojavljuje u povijesti izvršavanja s triggerom `dashboard`.
- Dijeljenje nadzorne ploče nikada ne daje pristup samom workflowu. **Edit workflow** ga otvara osobama koje već imaju pristup, a **Fine-tune with AI** se ne nudi.
- Izvođenja s datotekama izvršavaju se na glavnoj instanci, gdje se pohranjuju prenesene datoteke, kao i svako izvođenje File Upload Triggera.

## Generiranje widgeta s AI

Kliknite **AI**, opišite metrik koji želite (na primjer, "stopa uspješnosti workflow-a u posljednjih 30 dana kao bar grafikon"), i odaberite LLM vjerodajnicu i model. Heym generira potpuni workflow widgeta koji završava u Chart Output čvoru i dodaje ga u mrežu. Pogledajte [Chart Output](../nodes/chart-output-node.md#example-ai-prompts) za primjere upita po tipu grafikona.

Widget dobiva kratki naslov od jedne ili dvije riječi na jeziku vašeg zahtjeva, poput „Otvoreni slučajevi“. Naslov nikada ne sadrži identifikator tablice podataka; kada model imenuje widget rečenicom, Heym zadržava njezine prve riječi.

API widgeta također može stvoriti **karticu brojača** bez AI-ja: widget `text` na tablici podataka (`data_table_id`) s `count_column` i `count_value` prikazuje koliko redaka ima tu vrijednost; naslov widgeta navodi vrijednost. Heym Work stranice stvorene iz tablice podataka započinje jednom karticom brojača po statusu.

Koristite gumb **Fino podešavanje s AI** widgeta za reviziju postojećeg widgeta s novom instrukcijom. Svako AI fino podešavanje snima prethodni workflow u **Povijesti uređivanja** widgeta, tako da možete pregledati ili vratiti promjene iz uređivača workflow-a.

## Iz Chat i MCP

[Chat](./chat-tab.md) i MCP klijenti putem alata [`heym_chat`](./mcp-tab.md) mogu čitati vaše nadzorne ploče, dodavati widgete na njih, preimenovati ih ili brisati te urediti izgled nadzorne ploče. Heym Work prikazuje svaku nadzornu ploču kao stranicu, pa isti odgovori pokrivaju i njezine stranice.

- **Koje nadzorne ploče postoje i što je na njima.** Pitajte "koje nadzorne ploče imam?", "što se nalazi na ploči Prodaja?" ili "na kojoj se ploči nalazi workflow prihoda?". Chat navodi vaše vlastite nadzorne ploče i one podijeljene s vama, s vašom razinom pristupa i poveznicom na svaku, te svaki widget na njima: naslov, vrstu grafikona i workflow iza njega. [HITL widget](#hitl-widgets) filtriran prema workflowu koji ne možete otvoriti ostaje skriven, baš kao i na samoj nadzornoj ploči.
- **Novi widget.** Zatražite "dodaj grafikon otvorenih slučajeva po statusu na ploču Prodaja". Chat prvo postavlja prazan widget na nadzornu ploču, zatim piše vlastiti workflow widgeta, pokreće testne vožnje i ispravlja pogreške dok izvođenje ne uspije, na isti način na koji [gradi workflowe](./chat-tab.md#izrada-workflowa). Ne ostaje nikakav zaseban workflow i svako spremanje pojavljuje se u Edit History widgeta. Naslov i vrsta grafikona widgeta prate ono što Chat spremi.
- **Postojeći workflow.** Zatražite "postavi workflow prihoda na ploču Prodaja". Workflow koji završava čvorom Chart Output postaje widget grafikona s vlastitom kopijom workflowa, tako da kasnije promjene na widgetu nikada ne utječu na original. Workflow s čvorom trigger ili input ne može postati widget grafikona. Bilo koji drugi workflow postaje [widget za pokretanje](#run-widgets), koji također zahtijeva workflow koji vlasnik nadzorne ploče može pokrenuti.
- **Preimenovanje ili brisanje widgeta.** Zatražite "preimenuj widget Prihodi u Prodaja" ili "izbriši widget Otvoreni slučajevi". Workflow widgeta grafikona također preuzima novi naziv; workflow widgeta za pokretanje zadržava svoj. Brisanje widgeta grafikona briše i njegov workflow, baš kao što to čini gumb za brisanje widgeta; workflow widgeta za pokretanje ostaje. Chat briše samo widget koji ste izričito zatražili i prvo pita za pojašnjenje ako vaše riječi odgovaraju nekolicini.
- **Uređivanje.** Zatražite "uredi ploču Prodaja" ili "dodaj ova tri widgeta i uredi". Chat raspoređuje vidljive widgete prema njihovom redoslijedu, baš kao što to čini gumb **Uredi**: nasumični redovi od dva ili tri, tako da ponovni upit daje drugačiji raspored. Zatražite određeni broj po redu ("tri po redu") kako biste dobili redove te veličine. Time se nadzorna ploča uređuje u Heym-u; Heym Work zadržava vlastiti raspored stranice, koji mijenja vlastiti gumb **Uredi** na stranici.

Novi widgeti idu ispod postojećih widgeta nadzorne ploče i, kao i svaki widget, izvode se u kontekstu vlasnika nadzorne ploče. Dodavanje, preimenovanje, brisanje i uređivanje zahtijevaju pristup za pisanje na nadzornoj ploči. Izrada novog widgeta zahtijeva chat koji može graditi workflowe: karticu Chat, Heym Work Chat za urednike i `heym_chat`.

## Uređivanje izgleda

Prebacite se na **Uredi** kako biste ušli u način uređivanja, gdje možete povlačiti widgete i mijenjati njihovu veličinu na mreži od 12 kolona. Promjene izgleda se automatski spremaju. Naslovi widgeta su uređivi izravno iz zaglavlja widgeta.

## Keširanje i osvježavanje

Svaki widget kešira svoje posljednje izračunate podatke na poslužitelju za konfigurabilno vrijeme trajanja (TTL). Dok je keš svjež, ponovno otvaranje nadzorne ploče poslužuje pohranjeni rezultat umjesto ponovnog pokretanja workflow-a. Keš se zamjenjuje na mjestu svaki put kada se podaci ponovno izračunavaju (jedan keš po widgetu, plus jedan po zapisu na [stranici s pojedinostima](#detail-pages)), a automatski se poništava kada uređujete workflow widgeta.

Koristite gumb **Osvježi** widgeta (ili **Osvježi** u alatnoj traci) kako biste zaobišli keš i odmah ponovno izračunali.
## Dijeljenje

Vlasnici dijele nadzornu ploču iz svojih postavki, s pojedinačnim korisnicima (prema e-pošti) ili s bilo kojim [timom](teams-tab.md) kojem pripadaju. Svako dijeljenje je **Čitanje** ili **Pisanje**; kada netko ima i osobno i timsko dijeljenje, primjenjuje se jače.

| Akcija | Vlasnik | Pisanje | Čitanje |
|--------|:-------:|:-------:|:-------:|
| Pregledavanje widgeta, osvježavanje, korištenje automatskog osvježavanja | ✓ | ✓ | ✓ |
| Otvaranje stranica s pojedinostima, pokretanje widgeta za pokretanje | ✓ | ✓ | ✓ |
| Dodavanje, kloniranje, brisanje, preimenovanje i promjena veličine widgeta; AI generiranje i fino podešavanje; označavanje stavki na popisu | ✓ | ✓ | |
| Otvaranje workflowa widgeta u uređivaču | ✓ | ✓ | |
| Preimenovanje ili brisanje nadzorne ploče, postavljanje formata zapisa, upravljanje dijeljenjem | ✓ | | |

**Widgeti uvijek rade kao vlasnik nadzorne ploče.** Tko god da gleda, widget koristi vjerodajnice vlasnika i globalne varijable, a njegovi radovi pojavljuju se u povijesti izvršavanja i tragovima vlasnika. Članovi tima stoga vide iste podatke bez pristupa računima iza njih, a svaki gledatelj dijeli jedan predmemorirani rezultat po widgetu. Widgeti koje dodaje ili klonira suradnik s pravima pisanja također pripadaju vlasniku.

Zbog toga **Pisanje** nosi istu razinu povjerenja kao dijeljenje workflowa za uređivanje: suradnik s pristupom za pisanje može promijeniti što se izvršava s Vašim vjerodajnicama. Dajte to samo osobama kojima biste dopustili uređivanje Vaših workflowa. Testno izvršavanje koje suradnik pokrene iz uređivača workflowa koristi njihove vlastite vjerodajnice, kao i svaki dijeljeni workflow; samo nadzorna ploča sama radi kao vlasnik. **Čitanje** ne daje pristup workflowima widgeta, a gledatelji s pravima samo za čitanje primaju sam grafikon, ali ne i detalje izvršavanja po čvorovima iza njega.

Uklanjanje dijeljenja ili smanjenje s pisanja na čitanje odmah stupa na snagu.

## Povezano

- [Chart Output node](../nodes/chart-output-node.md)
- [Analytics tab](analytics-tab.md) — ugrađene metrike izvršavanja (različite od korisnički izgrađenih nadzornih ploča)

## Rasporedi i dijagrami baza podataka

Odaberite **Gantt** u Dodaj widget za prikaz zadataka tijekom vremena s vezama dovršenosti i ovisnosti, ili **Entity relationships (DB)** za mapiranje tablica, polja i njihovih relacija. Obje vrste koriste [čvor Chart Output](../nodes/chart-output-node.md#gantt-schedules) i također su dostupne na Heym Work stranicama. Kada Work predlaže widgete za raspored ili shemu baze podataka, iscrtava preglede na temelju predloženih zadataka ili entiteta.

After a fine-tune, or a change Chat made, the widget shows **Revert previous** (an undo arrow). It puts the widget back as it was before that change. The button stays until you reload the page, revert, or the widget changes again. When the widget's workflow was saved after the change, Heym refuses the revert and says so, so a later edit is never overwritten; restore an older version from the workflow's Edit History instead.
