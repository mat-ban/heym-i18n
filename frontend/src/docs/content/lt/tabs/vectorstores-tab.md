# Vektorių saugyklos skirtukas

**Vektorių saugyklos** skirtukas valdo vektorių saugyklas, naudojamas [RAG](../nodes/rag-node.md) mazguose. Kurkite saugyklas, įkelkite dokumentus ir dalinkitės jais su savo komanda.

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ Žiūrėti Vektorių saugyklų demonstraciją</a></p>

## Vektorių saugyklos kūrimas

1. Paspauskite **Nauja vektorių saugykla**
2. Įveskite pavadinimą ir pasirenkamą aprašymą
3. Pasirinkite vektorių saugyklos **kredencialą** – *RAG: Qdrant + OpenAI* (išorinis Qdrant serveris), *RAG: Psql + OpenAI* (Heym nuosavas Postgres duomenų bazė per pgvector) arba *RAG: Custom Embeddings* (bet koks OpenAI suderinamas embedding endpoint, orientuotas į bet kurį backend). Kredencialas nustato saugyklos backend.
4. Pasirinktinai nustatykite pasirinktą kolekcijos pavadinimą (pagal nutylėjimą automatiškai sugeneruojamas)
5. Išsaugokite

> Saugyklos backend yra fiksuotas pagal jos kredencialą sukūrimo metu. RAG mazge **Duomenų bazės** išskleidžiamasis meniu filtruoja saugyklas pagal atitinkamą backend.

## Dokumentų įkėlimas

- **Upload files** – Drag and drop or pick several files. A store takes:
  - **Documents** – PDF, Word (DOCX), Excel (XLSX), Markdown, text, CSV and JSON
  - **Images** – PNG, JPEG, TIFF, WebP and BMP, read with the same Tesseract OCR as the
    [Converter](../nodes/converter-node.md) node, language detected automatically
  - **Audio** – mp3, wav, ogg, opus (WhatsApp voice notes) and flac, transcribed with the Converter's Whisper model on your
    own instance; each chunk keeps where it starts and ends in the recording
    (`start_seconds`, `end_seconds`)
  - **Any other plain-text file** – a file such as `notes` or `README` is read as text when
    it is valid UTF-8
- **Word dokumentai** – turinys skaitomas iš eilės: pastraipos, lentelės eilutės, turinio valdikliai ir teksto laukai. Sekami pakeitimai laikomi priimtais. Antraštės, poraštės, išnašos ir komentarai praleidžiami
- **Excel darbaknygės** – skaitomas kiekvienas darbalapis. Pirmoji ne tuščia jo eilutė įvardija stulpelius, o kiekviena kita eilutė tampa vienu chunk, `Column: value | Column: value`, kaip CSV eilutė. Kiekvienas chunk išsaugo savo `sheet` ir `row` numerį taip, kaip juos rodo Excel. Stulpelis be pavadinimo vadinamas jo raide, o formulės skaitomos kaip paskutinė Excel išsaugota reikšmė
- **Scanned PDFs** – pages without a text layer are read with OCR, up to 200 such pages per file
- **Background uploads** – audio and PDFs with scanned pages take minutes, so Heym reads them in
  the background. They show at the top of the store's items as *Transcribing* or *Reading scanned
  pages* and turn into a normal source when their chunks are in. A failed one shows why and can
  be dismissed. With **Override existing files**, the old version stays searchable until the new
  one is ready
- **Dublikato tvarkymas** – Pasirinkite, ar perrašyti, ar praleisti dublikuojančius failų pavadinimus
- **Progresas** – Įkėlimo progresas rodomas per įkėlimo procesą

Vaizdas be įskaitomo teksto, Word dokumentas ar Excel darbaknygė be teksto, garso failas be kalbos ir kito tipo dvejetainis failas atmetami su pranešimu.

## Turinys valdymas

- **Peržiūrėti elementus** – Matykite šaltinio grupes ir dokumentų skaičių kiekvienoje saugykloje. Įkelti failai grupuojami pagal jų failo pavadinimą; dokumentai, kuriuos [RAG mazgas](../nodes/rag-node.md) saugojo be savo `source`, grupuojami po **Pridėtas workflow: _pavadinimas_**, nurodant workflow, kuris juos sukūrė
- **Ištrinti šaltinius** – Pašalinkite konkrečius failus arba šaltinio grupes iš saugyklos, įskaitant viską, ką pridėjo viena workflow
- **Redaguoti saugyklą** – Keiskite pavadinimą, aprašymą arba kredencialą
- **Paieška** – `POST /api/vector-stores/{id}/search` su `query` (ir `limit` nuo 1 iki 20, numatytasis 5) grąžina fragmentus (chunks), kuriuos grąžintų RAG mazgo paieška, pirmiausia geriausią atitikmenį, kiekvieną su jo balu ir šaltiniu. „Heym Work" RAG ekranas jį naudoja išgavimui testuoti

## Dalinimasis

Savininkas bendrina store su vartotojais el. paštu arba su komanda ir kiekvienam bendrinimui pasirenka leidimą:

| Leidimas | Ką vartotojas gali daryti |
|------------|----------------------|
| **Read** | Matyti store ir jo dokumentus, ieškoti jame ir naudoti jį RAG `search` operacijose |
| **Write** | Viską, ką leidžia Read, ir dokumentų įkėlimą, dokumentų bei chunkų trynimą, nepavykusių foninių įkėlimų atmetimą bei RAG `insert`, `upsert` ir `delete` operacijų vykdymą |

Pakeisti bendrinimo leidimą dialogo išskleidžiamajame meniu arba pašalinti bendrinimą
Store pervadinimas, trynimas ir bendrinimas lieka savininkui
Bendrinimai, sukurti prieš atsirandant leidimams, yra **Read**
Vartotojas, kuris pasiekia store per kelis bendrinimus, gauna stipriausią
Bendrinami store rodo savo leidimą kortelėje (**Shared · Read** arba **Shared · Write**)
`POST /api/vector-stores/{id}/shares` ir `/team-shares` priima `permission` (`read` arba `write`, numatytasis `read`); iš naujo paskelbus esamą vartotoją ar komandą, atnaujinamas jo leidimas

## Iš Chato ir MCP

[Chat](./chat-tab.md), Heym Work Chat, [MCP įrankis](./mcp-tab.md) `heym_chat` ir [A2A](../reference/a2a.md) traktuoja tavo vector store kaip žinių bazes:

- **Klausimo uždavimas** – Kai store pavadinimas ar aprašymas atitinka klausimą, pavyzdžiui, „ką mūsų grąžinimo politika sako apie skaitmenines prekes?”, Chat prieš paleisdamas workflow ieško tame store ir atsako iš atitinkančių chunkų, nurodydamas naudotus dokumentus. Jis gali vienu žingsniu ieškoti iki penkių store, ir pasako, kai nė vienas jų neapima klausimo
- **Store ir dokumentų sąrašas** – Paklausk, kokias žinių bazes turi ar kokie dokumentai yra kurioje nors; Chat išvardija kiekvieną dokumentą su jo chunkų skaičiumi
- **Prieiga** – Chat pasiekia tau priklausančius store ir tuos, kurie bendrinami su tavimi tiesiogiai ar per komandą, ir ieško juose per tą patį search endpoint kaip Heym Work
- **Aprašymai svarbūs** – Kiekvieną kartą Chat mato iki 50 store pavadinimus ir pirmuosius 200 aprašymo simbolių (likusius išvardija paprašius), todėl trumpas aprašymas, ką store saugo, padeda jam išsirinkti tinkamą

## Naudojimas Workflows

[ RAG mazge](../nodes/rag-node.md) pasirinkite vektorių saugyklą pagal pavadinimą. Mazgas gauna atitinkamus fragmentus ir papildomai praturtina LLM kontekstą su jais.

## Susiję

- [Kredencialų skirtukas](./credentials-tab.md) – Vektorių saugyklos kredencialų nustatymas (Qdrant, Postgres arba pasirinktinių embedding)
- [RAG mazgas](../nodes/rag-node.md) – Mazgo nuoroda
- [Workflows skirtukas](./workflows-tab.md) – Kurkite workflows, kurios naudoja RAG
- [Kontekstinis demonstravimas](../reference/contextual-showcase.md) – Kompaktiška puslapio gairė valdymo skydeliui
