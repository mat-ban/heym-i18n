# Chat Tab

Tablica **Chat** pruža izravno sučelje za razgovor s LLM-om. Koristite ga za testiranje modela, postavljanje pitanja, pokretanje postojećih workflows-a ili stvaranje novog workflows-a iz zahtjeva na prirodnom jeziku.

<video src="/features/showcase/chat.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/chat.webm">▶ Pogledajte Chat demo</a></p>

## Postavljanje

1. Odaberite [vjerodajnicu](./credentials-tab.md) (API ključ za OpenAI, Google itd.)
2. Odaberite model iz padajućeg izbornika (modeli se učitavaju iz odabrane vjerodajnice)
3. Počnite tipkati kako biste slali poruke

Također možete započeti razgovor iz okvira za chat na [Workflows tab](./workflows-tab.md). To šalje vašu prvu poruku i otvara novi razgovor ovdje s odgovorom koji se već prenosi.

## Značajke

- **Kontekst globalnih varijabli** – Vaše [Globalne Varijable](../reference/global-variables.md) su dostupne LLM-u, tako da možete postavljati pitanja ili se referirati na pohranjene vrijednosti
- **Kontekst predložaka radnog prostora** – Dijeljeni workflows-i i predlošci čvorova u vašem radnom prostoru uključeni su kao kontekst, tako da Chat može odgovarati na pitanja o dostupnim predlošcima
- **Agent koji dugo radi** – Chat nastavlja raditi u pozadini čak i ako se preglednik zatvori, tako da se možete vratiti s drugog uređaja i nastaviti isti razgovor
- **Stvaranje workflows-a** – Zamolite Chat da stvori ili postavi workflow, a on koristi isti Workflow AI Builder motor kao asistent u uređivaču za generiranje i spremanje workflows-a
- **Stvaranje Kanban zadataka** – Prirodno zatražite dodavanje zadatka ili stvaranje kartice. Chat ga dodaje u prvu kolonu zatraženog ploče; kada imate više ploča i ne imenujete jednu, Chat prikazuje odabir ploče prije stvaranja kartice
- **Redoslijed slijedećih poruka** – Šaljite više poruka dok se odgovor prenosi. Poruke u redu se čuvaju, mogu se uređivati ili brisati prije nego što započnu, a izvršavaju se redom nakon aktivnog odgovora
- **Kanban boards** – Ask naturally to add, assign, move, update or comment on a task, list your overdue tasks or what waits for a review, or create and arrange boards and columns. When you have multiple boards and do not name one, Chat presents a board picker before creating a card. See [Board › From Chat and MCP](./board-tab.md#from-chat-and-mcp)
- **Send now** – Click **Send now** beside a queued message to stop the active reply and send that message immediately. The partial reply stays in the conversation, followed by your message and the new answer. The message keeps its files and chosen model; the other queued messages remain and resume in order afterward
- **Changing direction** – After **Send now**, your latest message controls the task. A cancelled question stays as context and is not another pending job. Interrupted requests appear as **cancelled** in Traces and run history, including ones stopped before the model answers
- **Pauze za planiranje** – Kada Chat treba detalje o planiranju, postavlja pitanja za pojašnjenje i pauzira poruke u redu dok ne odgovorite. Nakon što se odgovor na planiranje završi, poruke u redu se nastavljaju
- **Vjerodajnice** – Kada workflow koji Chat stvara ili uređuje treba vjerodajnicu, Chat pita koju koristiti, nudi stvaranje nove u razgovoru ili vam omogućuje nastavak bez nje. Također možete zatražiti od Chata da stvori vjerodajnicu ili ažurira onu koju posjedujete; otvara obrazac za vjerodajnice u razgovoru. Model vidi ime i tip vjerodajnice, nikada njezine vrijednosti, kako za vjerodajnice u vašem vlasništvu tako i za one podijeljene s vama. LLM i Agent čvorovi koje Chat dodaje pokreću se na vjerodajnici i modelu odabranom za chat, uključujući dijeljene vjerodajnice; kada Chat uređuje workflow, postojeći LLM i Agent čvorovi zadržavaju svoju vjerodajnicu i model. Pogledajte [AI Assistant › Vjerodajnice](../reference/ai-assistant.md#credentials)
- **Dashboards** – Pitajte koje [dashboards](./dashboard-tab.md) imate, što je na nekoj od njih ili na kojoj se upravljačkoj ploči nalazi workflow. Zatražite od Chata da doda novi widget na dashboard (ondje postavlja prazan widget, a zatim gradi i testira njegov workflow), stavi postojeći workflow na dashboard kao widget, preimenuje ili izbriše widget ili uredi izgled dashboarda. Heym Work prikazuje ove ploče kao svoje stranice. Pogledajte [Dashboard › Iz Chata i MCP-a](./dashboard-tab.md#iz-chata-i-mcp-a)
- **Tablice podataka** – Kada workflow koji Chat stvara ili uređuje pohranjuje zapise, Chat pita koju [tablicu podataka](./datatable-tab.md) koristiti ili nudi stvaranje nove sa stupcima koji su potrebni workflowu. Također može pregledavati retke, dodavati ili uklanjati stupce te izravno umetati, ažurirati ili brisati retke u tablicama koje posjedujete ili možete uređivati. Navedite mu naziv tablice ili poveznicu DataTable. Uklanjanje stupaca i brisanje svih redaka traže potvrdu; dodavanje stupaca zadržava postojeće podatke. Pogledajte [AI asistent › Tablice podataka](../reference/ai-assistant.md#data-tables)
- **Memorija agenta** – Zamolite Chat da doda bilješke, činjenice ili dokument u memoriju agenta, primjerice „dodaj ove činjenice o proizvodu u memoriju agenta za podršku”. Model samog agenta izvlači entitete i veze u njegov [graf trajne memorije](../reference/agent-persistent-memory.md#iz-chata-i-mcp-a), najviše 24 000 znakova po umetanju. Ako pitate bez davanja teksta, Chat ga zatraži u pitanju sa slobodnim tekstom. Ako je trajna memorija agenta isključena, umetanje je uključuje kao normalno spremanje
- **Baze znanja** – Postavite pitanje na koje odgovaraju vaši dokumenti, primjerice „što naša politika povrata kaže o digitalnim dobrima?”, i Chat prije pokretanja workflowa pretražuje [vector storeove](./vectorstores-tab.md#iz-chata-i-mcp-a) čiji se naziv ili opis uklapa, zatim odgovara iz odgovarajućih odlomaka navodeći korištene dokumente. Pretražuje storeove koje posjedujete i one podijeljene s vama izravno ili preko tima, na isti način kao pretraživanje na kartici Vector Stores. Možete pitati i koje baze znanja imate ili koji su dokumenti u nekoj. Dobar opis svakog storea pomaže Chatu odabrati pravi. Vidi [Vector Stores › Iz Chata i MCP-a](./vectorstores-tab.md#iz-chata-i-mcp-a)
- **Streaming odgovori** – Vidite izlaz modela dok se prenosi
- **Prekid odgovora** – Prekinite trenutni streaming odgovor u bilo kojem trenutku; prekid također briše poruke u redu za taj razgovor
- **Markdown renderiranje** – Odgovori podržavaju markdown formatiranje, uključujući inline slike
- **Prikaz slika** – Slike ugrađene u odgovore (npr. iz generiranja slika LLM-a) pojavljuju se inline; kliknite na bilo koju sliku da biste je vidjeli na cijelom ekranu. Pritisnite **Esc** ili gumb za povratak (mobilno) da biste zatvorili prikaz na cijelom ekranu
- **Vremena poruka** – Ispod svake poruke je vrijeme kada ste je poslali ili kada je odgovor stigao, u vremenskoj zoni i jeziku vašeg preglednika, primjerice `14:32`, `Jučer 14:32` ili `27. stu 14:32`. Odgovor također pokazuje koliko je trajao nakon vaše poruke, primjerice `14:33 · 48s`. Prijeđite pokazivačem preko vremena za prikaz punog datuma sa sekundama i vremenskom zonom. Chat u Heym Worku prikazuje ista vremena
- **Kopiranje poruka** – Kopirajte bilo koju poruku u međuspremnik
- **Brisanje chata** – Započnite novi razgovor
- **Unos glasa** – Koristite gumb mikrofona za pretvaranje govora u tekst (podržano u pregledniku). Kada snimanje završi, Heym može lagano očistiti transkript prije nego što ga pošaljete
- **Raspoređeni workflows-i** – Pitajte kada se cron workflows-i izvode (danas, ovaj tjedan, ovaj mjesec ili prilagođeni datum). Asistent koristi iste podatke o rasporedu kao [Raspoređeni](./scheduled-tab.md) tab i može ograničiti rezultate na workflows-e koje posjedujete ili uključiti one koje su s vama dijeljene
- **Povijest izvršavanja workflows-a** – Pitajte o jednom workflow-u ("koliko je puta dnevno izvješće izvršeno?", "je li neuspješno?", "kada je posljednji put izvršeno?"). Chat pretražuje workflow prema njegovom ID-u i odgovara na temelju broja izvršavanja, razdiobe statusa, vremena prvog i posljednjeg izvršavanja te prosječnog trajanja. Pitajte zašto je izvršavanje neuspjelo ili što je vratilo, a Chat tada otvara to pojedinačno izvršavanje kako bi pročitao njegove ulaze, izlaze i greške po čvorovima
- **Gdje izvođenja ne uspijevaju i zašto su spora** – Pitajte gdje vaši workflowi ne uspijevaju ili zašto su spori i Chat će navesti workflowe koji su se najviše izvodili, najviše puta nisu uspjeli i najsporiji su, kao i vrste čvorova koji oduzimaju najviše vremena (prosjek po pozivu i ukupno), najviše puta ne uspijevaju i najviše se izvode, iste brojke kao na kartici [Analytics](./analytics-tab.md). Vrste čvorova broje se za izvođenja od izdanja koje je dodalo analitiku čvorova. Pitajte o zadnjem satu, 3 ili 6 sati, 24 sata, 7 ili 30 dana ili za cijelo vrijeme; satni prozori počinju na puni sat, pa „zadnji sat” u 15:20 pokriva vrijeme od 14:00 do sada.
- **Status aktivnog izvršavanja** – Pitajte što se trenutno izvršava i Chat odgovara s brojem, imenima workflows-a, koliko dugo svako izvršavanje traje, na kojem je čvoru i poveznicom izravno na aktivno izvršavanje
## Korištenje Chata iz MCP Klijenta

Chat motor također se može koristiti izvan preglednika. Omogućite **Heym Chat Alat** u [MCP / A2A kartici](./mcp-tab.md) i MCP klijenti — Claude, Cursor i bilo što drugo što podržava MCP — dobivaju jedan `heym_chat` alat koji pokreće ovaj isti motor sa svim svojim mogućnostima. Workflow također može poslati poruku ovom motoru, kroz operaciju **Send Chat Message** [Heym čvora](../nodes/heym-node.md); ti razgovori prikazuju ikonu workflowa.

Te razgovore možete pronaći u povijesti ove kartice, označene ikonom utičnice u popisu razgovora. Otvorite jedan kako biste pročitali što je klijent pitao, vidjeli alate koje je aktivirao i nastavili raspravu sami. Odgovaranje na pitanje za pojašnjenje funkcionira na isti način, bez obzira na to je li razgovor započeo ovdje ili iz MCP klijenta.

Preko MCP-a, Chat ne navodi, ne bira niti stvara vjerodajnice. Workflows koje gradi ostavljaju polja za vjerodajnice praznima, a odgovor navodi čvorove koji trebaju vjerodajnicu kako biste ih mogli postaviti u uređivaču.

Tablice podataka također rade preko MCP-a: Chat navodi vaše tablice, stvara nove i povezuje ih u workflows koje gradi. Njegovo pitanje o tablici dolazi kao tekst u rezultatu, stoga mu odgovorite s istim `conversation_id`.

Baze znanja rade i preko MCP-a: postavite `heym_chat` pitanje na koje odgovaraju vaši dokumenti, i on pretražuje odgovarajuće baze znanja te odgovara s odgovorom i izvornim dokumentima.

Memorija agenta radi i preko MCP-a. Kada nedostaje tekst za umetanje, klijent koji podržava MCP elicitation obrazaca traži ga u polju slobodnog teksta; ostali klijenti dobivaju pitanje u rezultatu. Vidi [Kartica MCP › Memorija agenta](./mcp-tab.md#memorija-agenta).

## Ograničenje Konteksta

Chat zadržava do 25 nedavnih poruka u kontekstu. Starije poruke se uklanjaju kako bi se ostalo unutar ograničenja modela.

## Kreiranje Workflows

Kada zatražite od Chata da kreira, izgradi, generira ili postavi workflow, on stvara novi spremljeni workflow s generiranim imenom i opisom. Odgovor uključuje pregled platna samo za čitanje generiranih čvorova i rubova, plus **Otvorite workflow** poveznicu koja otvara uređivač workflow-a u novoj kartici preglednika. Koristite **Pokreni** gumb na pregledu kartice kada želite izvršiti workflow.

Povratne informacije u istom chatu uređuju taj workflow umjesto da kreiraju novi. Na primjer, nakon što Chat kreira workflow, možete reći "dodaj korak odobrenja", "promijeni format izlaza" ili "şöyle yap" i Chat ažurira spremljeni workflow i osvježava pregled.

Ovo je najbolje za zahtjeve gdje želite da se posao obavi kao ponovna automatizacija, a ne samo kao jednokratni odgovor.

## Kreiranje Kanban Zadatka

Zatražite od Chata na običnom jeziku, na primjer, “Dodaj zadatak pod nazivom Popravi grešku prijave” ili “Kreiraj novu karticu Ažuriraj dokumentaciju na Launch ploči.” Možete uključiti opis u istom zahtjevu. Chat uvijek stvara karticu u prvom stupcu odabrane ploče.

Ako vaš radni prostor ima nekoliko ploča i ne identificirate jednu, Chat se zaustavlja s odabirom ploče s jednim izborom. Odaberite ploču kako biste završili kreiranje kartice. Nema potrebe za slash naredbom ili posebnim formatom poruke.

## Pitanja o Heym Work

Kada je [Heym Work](../reference/heym-work.md) povezan, Chat može odgovarati iz njega u vaše ime. Pitajte običnim jezikom, primjerice „koliko flowova imam i kako su posljednji put radili?”, „što je u kutu Orders mog svijeta?”, „koliko skillova imam i koji su podijeljeni sa mnom?”, „što je pronašlo moje posljednje Discover pretraživanje?” ili „pokreni Discover pretraživanje za skill koji čita fakture”.

| Pitate o | Chat odgovara s |
|---------------|-------------------|
| **World** | Kutovima vašeg svijeta industrije, s tablicom podataka ili workflowima iza svakoga. Za retke u tablici kuta Chat čita tu [tablicu podataka](./datatable-tab.md) u Heymu, pa Heym ponovno provjerava vaš pristup. |
| **Flows** | Koliko flowova imate (svi se računaju kao aktivni jer je trigger svakoga aktivan), trigger, korake i posljednje izvršavanje svakog flowa. Za flow koji upravo radi, Chat pita [što se izvodi](#pitanje-što-se-izvodi). |
| **Skills** | Koliko skillova imate, koliko je vaših i koliko je podijeljeno s vama, broj po mapi i pojedinosti jednog skilla: njegov `SKILL.md`, datoteke i što je Discover rekao o njemu. |
| **Discover** | Vaša nedavna pretraživanja i što je svako pronašlo, te novo pretraživanje iz poveznice ili opisa. Pretraživanje radi u pozadini u Heym Worku; pitajte ponovno da pročitate rezultate i uvezite rezultat na Discover zaslonu Heym Worka. |
| **Documentation** | Vlastite članke Heym Worka, s poveznicama u Heym Work. |

Heym Work primjenjuje vašu ulogu u Heym Worku, kao i na svojim zaslonima: Viewer može pitati o svijetu i dokumentaciji, a Flows, Skills i Discover zahtijevaju Editora ili Ownera. Netko tko nije član Heym Worka, ili instalacija čija licenca nije aktivna, može pretraživati samo dokumentaciju Heym Worka. Deaktivirani Heym račun ne dobiva ništa. Ako Heym Work ne odgovori, Chat to kaže umjesto da nagađa.

## Pitanje Što Se Izvodi

Pitajte na običnom jeziku — "što se izvodi?", "koliko je workflows aktivno upravo sada?", "na kojem je čvoru noćno izvješće?" — i Chat izvještava o trenutnoj situaciji:

- **Koliko** izvršavanja je u tijeku, podijeljeno na aktivna i ona koja čekaju ljudsku reviziju
- **Koji workflows** im pripadaju, po imenu
- **Koliko dugo** svaka izvedba traje (na primjer `1m 35s`, `3h 25m`)
- **Koji čvor** se trenutno izvršava, prema oznaci na platnu, plus posljednji čvor koji je završio
- **Poveznica** na svaku aktivnu izvedbu, koja otvara platno s tom izvršbom koja se ponavlja

Izvedbe koje su pauzirane za [Human-in-the-Loop](../reference/human-in-the-loop.md) ili Codex reviziju izvještavaju se kao čekanje na Vas, a ne kao aktivne. Ovo su isti podaci kao oznaka aktivnih izvršavanja u zaglavlju, tako da Chat i oznaka nikada ne proturječe. Za izvedbe koje su već završile, pitajte za nedavna izvršavanja umjesto toga — to se odnosi na [Povijest Izvršavanja](../reference/execution-history.md).

## Pitanja o izvođenju

Odaberite izvođenje Workflowa u [Execution History](../reference/execution-history.md#ask-ai), iz uređivača ili iz All History, i kliknite na **Pitaj AI** pored naslova dijaloga. Chat otvara novi razgovor s dva čipa iznad okvira za poruku:

- **Workflow:** naziv Workflowa
- **Execution:** prve znakove identifikatora odabranog izvođenja

Uklonite čip pomoću njegovog **×** kako biste ga izostavili. Zatim postavite svoje pitanje, na primjer „zašto je ovo izvođenje trajalo toliko dugo?“, „što je ovdje pošlo po zlu?“ ili „možete li to popraviti?“. Preostali čipovi prilažu se toj poruci s punim identifikatorima, tako da Chat izravno čita ulaze, izlaze i trag po čvoru izvođenja umjesto traženja Workflowa. Da bi popravio Workflow, Chat sprema, testira i provjerava promjenu kako je opisano u [Stvaranje workflowa](#stvaranje-workflowa).

Poslana poruka prikazuje čipove ispod vašeg pitanja. Oni pripadaju samo toj poruci; daljnja pitanja u istom razgovoru zadržavaju kontekst iz povijesti.

## Pitanje O Upozorenjima

Chat može odgovoriti na pitanja o [upozorenjima](./alerts-tab.md) koje ste definirali:

- **Što postoji** — "koja upozorenja imam?", "ima li upozorenje na workflow-u za fakturu?", "koja upozorenja se trenutno aktiviraju?"
- **Kako je postavljeno** — "koja je granica na upozorenju o troškovima?", "kako je to konfigurirano?"
- **Zašto i kada se aktiviralo** — "zašto se aktiviralo upozorenje o troškovima?", "kada je ovo posljednji put aktivirano?"

Za pitanje "zašto se aktiviralo", Chat čita zapis o aktivaciji i citira stvarnu zabilježenu vrijednost, granicu i točan vremenski okvir koji je evaluiran, plus detalje koji su doprinijeli: identifikatori neuspješnih izvršavanja i poruke o grešci za upozorenja o grešci, potrošnja po modelu za upozorenja o troškovima ili raspodjela izvora okidača za upozorenja o broju izvršavanja. Izvještava što je bilo točno kada se upozorenje aktiviralo, umjesto da ponovo izračunava vremenski okvir, jer je vremenski okvir prošao i svježi izračun može dati drugačiji odgovor.

## Pravila Korisnika

[Pravila Korisnika](../reference/user-settings.md) (konfigurirana u Postavkama) automatski se umetnu u svaki Chat razgovor kao upute na razini sustava. Postavite ih jednom kako biste primijenili trajne preferencije na sve chat zahtjeve.

## Rad s Evals

Chat može stvarati, mijenjati i pokretati pakete u [Evals](./evals-tab.md), kako pakete promptova tako i pakete agenata:

- **Paket promptova**: „napravi paket promptova za moj prompt odgovora podrške s 8 testnih slučajeva i usporedi gpt-4o s gpt-4.1-mini”. Chat piše testne slučajeve s očekivanim odgovorima, bira metodu ocjenjivanja i sprema paket.
  - Prije stvaranja paketa određuje koje LLM vjerodajnice i modele koristiti. S točno jednom LLM vjerodajnicom koristi nju i to napominje; u suprotnom pita.
  - Za ocjenjivanje LLM-as-Judge također pita treba li zasebni sudac ocijeniti odgovore.
- **Paket agenta**: „provjeri pretražuje li moj agent podrške uvijek dokumentaciju i nikada ne šalje e-poštu”. Chat pronalazi agenta i sprema provjere alata i pragove. Na zahtjev pokreće workflow, generirajući različit unos za svako izvođenje.
  - Izvođenja paketa agenta stvarna su izvođenja workflowa, pa se njihovi nuspojave događaju. Chat navodi koliko izvođenja pokreće.
- **Baseline**: Chat može raditi s početnom linijom agenta na tri načina:
  - Izvijestiti o njoj iz najnovijih izvođenja agenta.
  - Izgraditi je iz izvođenja koja pokreće („pokreni ga 5 puta i koristi to kao baseline”).
  - Pohraniti brojeve koje mu zadate („postavi baseline na 3 sekunde p95 i 0,01 $ po izvođenju”).
- **Izvođenja**: Chat čeka do jedne minute na izvođenje, a zatim javlja rezultat:
  - Za paket promptova: broj prolaza svakog modela i slučajeve koji nisu uspjeli.
  - Za paket agenta: stopu prolaznosti, neuspjele provjere i odstupanje od početne linije.
  - Duže izvođenje nastavlja se u Evals; zatražite od Chata da ga ponovno provjeri.

Nakon što Chat stvori ili promijeni paket, odgovor prikazuje karticu s nazivom paketa, njegovom vrstom i gumbom **Otvori u Evals**, slično kartici spremljenog workflowa. Putem MCP-a rezultat `heym_chat` navodi poveznicu svakog paketa spremljenog u tom pozivu.

Isto funkcionira iz MCP klijenta putem `heym_chat` (pogledajte [Korištenje Chata iz MCP klijenta](#korištenje-chata-iz-mcp-klijenta)). Alati za evaluaciju ostaju unutar `heym_chat`; MCP klijenti ih ne vide kao zasebne alate.

AI asistent u uređivaču ne stvara pakete.

## Rad s Evals

Chat može stvarati, mijenjati i pokretati pakete u [Evals](./evals-tab.md), kako pakete promptova tako i pakete agenata:

- **Paket promptova**: „napravi paket promptova za moj prompt odgovora podrške s 8 testnih slučajeva i usporedi gpt-4o s gpt-4.1-mini”. Chat piše testne slučajeve s očekivanim odgovorima, bira metodu ocjenjivanja i sprema paket.
  - Prije stvaranja paketa određuje koje LLM vjerodajnice i modele koristiti. S točno jednom LLM vjerodajnicom koristi nju i to napominje; u suprotnom pita.
  - Za ocjenjivanje LLM-as-Judge također pita treba li zasebni sudac ocijeniti odgovore.
- **Paket agenta**: „provjeri pretražuje li moj agent podrške uvijek dokumentaciju i nikada ne šalje e-poštu”. Chat pronalazi agenta i sprema provjere alata i pragove. Na zahtjev pokreće workflow, generirajući različit unos za svako izvođenje.
  - Izvođenja paketa agenta stvarna su izvođenja workflowa, pa se njihovi nuspojave događaju. Chat navodi koliko izvođenja pokreće.
- **Baseline**: Chat može raditi s početnom linijom agenta na tri načina:
  - Izvijestiti o njoj iz najnovijih izvođenja agenta.
  - Izgraditi je iz izvođenja koja pokreće („pokreni ga 5 puta i koristi to kao baseline”).
  - Pohraniti brojeve koje mu zadate („postavi baseline na 3 sekunde p95 i 0,01 $ po izvođenju”).
- **Izvođenja**: Chat čeka do jedne minute na izvođenje, a zatim javlja rezultat:
  - Za paket promptova: broj prolaza svakog modela i slučajeve koji nisu uspjeli.
  - Za paket agenta: stopu prolaznosti, neuspjele provjere i odstupanje od početne linije.
  - Duže izvođenje nastavlja se u Evals; zatražite od Chata da ga ponovno provjeri.

Nakon što Chat stvori ili promijeni paket, odgovor prikazuje karticu s nazivom paketa, njegovom vrstom i gumbom **Otvori u Evals**, slično kartici spremljenog workflowa. Putem MCP-a rezultat `heym_chat` navodi poveznicu svakog paketa spremljenog u tom pozivu.

Isto funkcionira iz MCP klijenta putem `heym_chat` (pogledajte [Korištenje Chata iz MCP klijenta](#korištenje-chata-iz-mcp-klijenta)). Alati za evaluaciju ostaju unutar `heym_chat`; MCP klijenti ih ne vide kao zasebne alate.

AI asistent u uređivaču ne stvara pakete.

## Povezano

- [MCP / A2A Tab](./mcp-tab.md) – Izložite ovaj motor klijentima MCP-a kao alat `heym_chat`
- [Postavke](../reference/user-settings.md) – Postavite korisnička pravila primjenjiva na sve chat zahtjeve
- [Tablica vjerodajnica](./credentials-tab.md) – Dodajte i upravljajte API ključevima
- [Tablica varijabli](./global-variables-tab.md) – Globalne varijable dostupne za Chat
- [Tipovi čvorova](../reference/node-types.md) – LLM i Agent čvorovi za workflows
- [Agent čvor](../nodes/agent-node.md) – AI Agent s pozivima alata
- [AI Asistent](../reference/ai-assistant.md) – Asistent za uređivanje pokretan istim DSL-om za izgradnju workflows
- [Povijest izvršavanja](../reference/execution-history.md) – Pregledajte prethodna izvršavanja (gumb Povijest u zaglavlju)
- [Raspoređena tablica](./scheduled-tab.md) – Kalendar nadolazećih cron izvršavanja (isti podaci koje Chat može sažeti)
- [Tablica upozorenja](./alerts-tab.md) – Upozorenja o pragovima koja Chat može navesti i objasniti
- [Kontekstualna izložba](../reference/contextual-showcase.md) – Kompaktna orijentacija unutar aplikacije za ovu stranicu
- [Chat glas (TTS & STT)](../reference/chat-voice.md) – Čitajte poruke naglas i razgovarajte bez ruku s ElevenLabs

## Pozivi alata i veličina konteksta

Svaki put kada asistent pozove alat (izvodi workflow, navodi izvršavanja, gradi novi workflow), u razgovoru se pojavljuje sklopiva kartica. Kartica se automatski širi dok alat radi, prikazujući točne argumente. Kada alat završi, kartica se smanjuje na sažetak u jednoj liniji s proteklim vremenom. Kliknite na bilo koju karticu da ponovo proširite argumente i sažetak odgovora.

Mala oznaka u obliku prstena ispod unosa prikazuje trenutnu upotrebu konteksta kao postotak prozora modela (npr. `12% · ~9.2k`). Pređite mišem preko oznake da biste vidjeli detaljnu analizu: sistemski prompt, AGENTS.md, blok workflows, korisnička pravila, povijest i Vaš nacrt unosa. Kada upotreba prijeđe 80%, prsten postaje žut; pri 95% postaje crven.

Ako upotreba dođe blizu granice, Heym automatski komprimira starije poruke u kratak sažetak koristeći isti mehanizam koji koriste agent čvorovi. Kartica "Kontekst komprimiran" pojavljuje se unutar teksta kako bi prikazala što se dogodilo.
