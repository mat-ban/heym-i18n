# Zavičajna spremišta

Tablica **Zavičajna spremišta** upravlja vektorskim spremištima koja koriste [RAG](../nodes/rag-node.md) čvorovi. Kreirajte spremišta, učitajte dokumente i dijelite ih sa svojim timom.

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ Pogledajte demo Zavičajnih spremišta</a></p>

## Kreiranje vektorskog spremišta

1. Kliknite **Novo vektorsko spremište**
2. Unesite naziv i opcionalni opis
3. Odaberite **vjerodajnicu** vektorskog spremišta – *RAG: Qdrant + OpenAI* (vanjski Qdrant poslužitelj), *RAG: Psql + OpenAI* (Heymova vlastita Postgres baza putem pgvector), ili *RAG: Prilagođene ugradnje* (bilo koji OpenAI-kompatibilni endpoint za ugradnje, usmjeren na bilo koji backend). Vjerodajnica određuje backend spremišta.
4. Opcionalno postavite prilagođeni naziv kolekcije (zadano se generira automatski)
5. Spremite

> Backend spremišta je fiksiran njegovom vjerodajnicom u trenutku kreiranja. U RAG čvoru, **Baza podataka** padajući izbornik filtrira spremišta prema odgovarajućem backendu.

## Učitavanje dokumenata

- **Učitajte datoteke** – Povucite i ispustite ili odaberite datoteke (PDF, TXT, itd.)
- **Rukovanje dupliciranim datotekama** – Odaberite hoćete li zamijeniti ili preskočiti duplicirane nazive datoteka
- **Napredak** – Napredak učitavanja prikazan je tijekom unosa
- **Word dokumenti** – tijelo se čita redom: odlomci, retci tablice, kontrolni elementi sadržaja i tekstni okviri. Praćene promjene računaju se kao prihvaćene. Zaglavlja, podnožja, fusnote i komentari se izostavljaju
- **Excel radne knjige** – čita se svaki radni list. Njegov prvi neprazni redak imenuje stupce, a svaki sljedeći redak postaje jedan chunk, `Column: value | Column: value`, kao redak CSV-a. Svaki chunk zadržava svoj `sheet` i broj `row` kako ih Excel prikazuje. Stupac bez naziva označava se svojim slovom, a formule se čitaju kao posljednja vrijednost koju je Excel spremio

Slika bez čitljivog teksta, Word dokument ili Excel radna knjiga bez teksta, audio datoteka bez govora i binarna datoteka drugog tipa odbijaju se s porukom.

## Upravljanje sadržajem

- **Pogledajte stavke** – Vidite izvorne grupe i broj dokumenata po spremištu. Učitane datoteke grupiraju se prema svom nazivu; dokumenti koje je [RAG čvor](../nodes/rag-node.md) pohranio bez vlastitog `source` grupiraju se pod **Dodani workflow: _naziv_**, nazivajući workflow koji ih je napisao
- **Izbrišite izvore** – Uklonite specifične datoteke ili izvorne grupe iz spremišta, uključujući sve što je jedan workflow dodao
- **Uredite spremište** – Promijenite naziv, opis ili vjerodajnicu
- **Pretraživanje** – `POST /api/vector-stores/{id}/search` s parametrom `query` (i `limit` od 1 do 20, zadano 5) vraća dijelove (chunks) koje bi vratilo pretraživanje RAG čvora, počevši od najboljeg podudaranja, svaki sa svojim rezultatom i izvorom. RAG zaslon u Heym Worku koristi ga za testiranje dohvaćanja

## Dijeljenje

Vlasnik dijeli spremište s korisnicima e-poštom ili s timom i odabire dopuštenje za svako dijeljenje:

| Dopuštenje | Što korisnik može raditi |
|------------|----------------------|
| **Read** | Vidjeti spremište i njegove dokumente, pretraživati ga i koristiti u RAG operacijama `search` |
| **Write** | Sve što Read dopušta, plus učitavanje dokumenata, brisanje dokumenata i chunkova, odbacivanje neuspjelih pozadinskih učitavanja i pokretanje RAG operacija `insert`, `upsert` i `delete` |

Promijenite dopuštenje dijeljenja na padajućem izborniku u dijalogu ili uklonite dijeljenje
Preimenovanje, brisanje i dijeljenje spremišta ostaju vlasniku
Dijeljenja stvorena prije postojanja dopuštenja su **Read**
Korisnik koji do spremišta dolazi kroz više dijeljenja dobiva najjače
Podijeljena spremišta prikazuju svoje dopuštenje na kartici (**Shared · Read** ili **Shared · Write**)
`POST /api/vector-stores/{id}/shares` i `/team-shares` prihvaćaju `permission` (`read` ili `write`, zadano `read`); ponovno objavljivanje postojećeg korisnika ili tima ažurira njegovo dopuštenje

## Iz Chata i MCP-a

[Chat](./chat-tab.md), Chat Heym Worka, [MCP alat](./mcp-tab.md) `heym_chat` i [A2A](../reference/a2a.md) tretiraju vaše vector storeove kao baze znanja:

- **Postavljanje pitanja** – Kada se naziv ili opis storea uklapa u pitanje, primjerice „što naša politika povrata kaže o digitalnim dobrima?”, Chat pretražuje taj store prije pokretanja workflowa i odgovara iz odgovarajućih chunkova, navodeći korištene dokumente. Može pretražiti do pet storeova u jednom koraku i to kaže kada nijedan ne pokriva pitanje
- **Nabrojite storeove i dokumente** – Pitajte koje baze znanja imate ili koji su dokumenti u nekoj; Chat navodi svaki dokument s brojem njegovih chunkova
- **Pristup** – Chat doseže storeove koje posjedujete i one podijeljene s vama izravno ili preko tima, i pretražuje ih kroz isti endpoint za pretraživanje kao Heym Work
- **Opisi su važni** – Svaki krug pokazuje Chatu naziv i prvih 200 znakova opisa do 50 storeova (ostale navodi na zahtjev), pa mu kratak opis onoga što store sadrži pomaže odabrati pravi

## Korištenje u Workflows

U [RAG čvoru](../nodes/rag-node.md), odaberite vektorsko spremište po nazivu. Čvor preuzima relevantne dijelove i obogaćuje LLM kontekst njima.

## Povezano

- [Tablica Vjerodajnica](./credentials-tab.md) – Postavke vjerodajnica vektorskog spremišta (Qdrant, Postgres ili prilagođene ugradnje)
- [RAG Čvor](../nodes/rag-node.md) – Referenca na čvor
- [Tablica Workflows](./workflows-tab.md) – Kreirajte workflows koji koriste RAG
- [Kontekstualna izložba](../reference/contextual-showcase.md) – Kompaktni vodič za površine nadzorne ploče


## Uploading Documents

- **Upload files** – Drag and drop or pick several files. A store takes:
  - **Documents** – PDF, Word (DOCX), Excel (XLSX), Markdown, text, CSV and JSON
  - **Images** – PNG, JPEG, TIFF, WebP and BMP, read with the same Tesseract OCR as the
    [Converter](../nodes/converter-node.md) node, language detected automatically
  - **Audio** – mp3, wav, ogg, opus (WhatsApp voice notes) and flac, transcribed with the Converter's Whisper model on your
    own instance; each chunk keeps where it starts and ends in the recording
    (`start_seconds`, `end_seconds`)
  - **Any other plain-text file** – a file such as `notes` or `README` is read as text when
    it is valid UTF-8
- **Scanned PDFs** – pages without a text layer are read with OCR, up to 200 such pages per file
- **Background uploads** – audio and PDFs with scanned pages take minutes, so Heym reads them in
  the background. They show at the top of the store's items as *Transcribing* or *Reading scanned
  pages* and turn into a normal source when their chunks are in. A failed one shows why and can
  be dismissed. With **Override existing files**, the old version stays searchable until the new
  one is ready
