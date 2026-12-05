# Tauler

La pestanya **Tauler** és un tauler kanban agentic. El treball avança per columnes, i cada
columna pot executar workflows de Heym. Una targeta no és només una tasca — és un treball
agentic persistent que transporta context, historial de conversa, estat d'execució, sortides
i execucions de workflows.

<video src="/features/showcase/board.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/board.webm">▶ Watch Board demo</a></p>
-->

## Taulers i columnes

- Podeu crear tants taulers com necessiteu. Un tauler nou comença amb les columnes
  predeterminades **Backlog → Planning → Development → Done**.
- Cada tauler necessita un **Agentic Kanban Model** (una credencial més un model). És
  obligatori — el diàleg de tauler nou no crearà un tauler sense un, i un tauler
  que no en tingui manté les seves accions desactivades — perquè és el model que mapeja cada
  targeta als inputs dels workflows que executa i converteix la seva sortida de nou en
  text llegible.
- La icona d'engranatge a la capçalera del tauler obre la configuració del tauler: nom, descripció
  (mostrada sota la capçalera) i l'Agentic Kanban Model.
- Les columnes són completament editables: afegiu, canvieu el nom, canvieu el color, reordeneu o suprimiu-les des de la
  configuració de columna (una columna ha d'estar buida abans de poder suprimir-la).
- Les targetes s'ordenen verticalment per prioritat — arrossegueu per reordenar.
- També podeu crear una targeta des de la [pestanya de Xat](./chat-tab.md) amb una sol·licitud
  en llenguatge natural. El Xat us demana seleccionar un tauler quan cal i sempre afegeix la targeta a la primera columna
  d'aquell tauler.

## Compartir un tauler

La configuració del tauler també comparteix el tauler amb **usuaris** (per correu electrònic) i amb **equips**, amb
permís `read` o `write`:

- **read** — el tauler i les seves targetes són visibles, però no es pot canviar res: ni targetes
  noves, ni moviments, ni comentaris, ni execucions.
- **write** — ús complet del tauler: targetes, moviments, comentaris i execucions.
- Només el **propietari** veu els botons d'engranatge i d'eliminació, i només el propietari pot canviar la
  configuració del tauler, el seu Agentic Kanban Model o les seves comparticions.

### Quines credencials utilitza una execució

Una cadena s'executa com l'usuari que l'ha **iniciat**: qui ha mogut la targeta, premut **Run** o respost una targeta que esperava al pas de planificació. Els seus workflows utilitzen les credencials i variables globals d'aquest usuari, igual que una execució que iniciï des de l'editor, sigui qui sigui el propietari del tauler o qui hagi afegit el workflow a la columna. Les variables globals que escriu un workflow també es desen per a aquest usuari.

- L'avenç automàtic manté el mateix usuari: una targeta que ha mogut una persona executa la cadena de cada columna posterior com aquesta persona.
- Quan es respon una [revisió o pregunta de Codex](#human-in-the-loop-and-codex-questions), la resta de la cadena continua executant-se com l'usuari que la va iniciar, no com qui ha respost.
- Un workflow de la cadena ha d'estar **compartit amb** l'usuari que ha iniciat l'execució (o ser-ne propietari). Si no ho està, aquell pas no s'executa: la targeta mostra «*Workflow* did not run: it is not shared with the user who started the run», es torna vermella i s'ometen els passos restants.
- Un workflow que llegeix `$credentials.<name>` o utilitza una credencial seleccionada en un node només funciona per als col·laboradors que poden utilitzar aquesta credencial: compartiu-la amb ells, o cada col·laborador afegeix la seva pròpia credencial amb el mateix nom.
- L'Agentic Kanban Model continua sent una configuració del tauler: el mapatge de targetes i els resums de sortida utilitzen el model del propietari per a tothom.

## Adjuncions de targeta

Obriu una targeta i utilitzeu **Adjuntar fitxer** per afegir-hi fitxers — deixeu-los anar a la caixa o trieu-los
amb el botó, i elimineu-los de la mateixa llista. Les adjuncions s'emmagatzemen a
[Drive](./drive-tab.md).

Cada execució **resol les adjuncions abans que comencin els workflows**, per tipus:

- **Documents** (pdf, markdown, csv, json, text) s'extreuen a text, limitat a 20.000
  caràcters per fitxer, al camp `text` de l'adjunció.
- **Imatges** es lliuren com una `url` que la ruta de visió carrega directament (l'entrada d'imatge d'un node LLM
  l'accepta tal qual).
- **Qualsevol altra cosa** es passa com una referència simple (`name`, `url`, `mime_type`).

Els workflows les llegeixen a `$input.card.attachments` (i sempre a `$input.board.attachments`,
sigui el que sigui que hagi mapejat el mapper). L'Agentic Kanban Model també veu el text extret i les URL
d'imatge, de manera que pot mapejar una adjunció directament al camp que un workflow espera.

## Cadenes de workflows de columna

Cada columna es pot configurar amb una **llista ordenada de workflows** (la cadena).
Quan una targeta es mou a una columna que té una cadena:

1. La cadena s'inicia automàticament en segon pla — el moviment mateix mai no espera.
2. Els workflows s'executen **seqüencialment**. La sortida de cada workflow s'adjunta al context de la targeta
   abans que comenci el següent.
3. Si un workflow falla, la cadena s'atura: els enllaços restants se salten i la
   targeta es torna **vermella**.
4. Quan tots els enllaços tenen èxit, la targeta es torna **verda**. Mentre la cadena s'està executant
   la targeta polsa en **ambre**; una execució pausada per a revisió humana mostra un estat ambre
   estàtic.

Les execucions es registren a [Execution History](../reference/execution-history.md) amb
l'origen de trigger `board`, i cada targeta manté la seva pròpia llista d'execucions amb sortides i errors
per workflow. Obriu una targeta mentre s'executa un workflow i trieu **Obrir en directe** al costat
de l'execució per adjuntar l'editor a aquella execució exacta. La mateixa animació de canvas, els registres de Debug
incrementals i el resultat final apareixen sense iniciar una segona execució.
## Què reben els workflows

La cadena passa un payload estàndard com a entrada del workflow. Llegiu-lo amb
[expressions](../reference/expression-dsl.md) normals com ara `$input.card.title`:

```json
{
  "triggered_by": "board",
  "rerun": false,
  "card": {
    "id": "…",
    "title": "Write launch email",
    "content": "Draft the launch email for the beta",
    "metadata": { "attachments": [{ "name": "brief", "url": "…" }] },
    "comments": [{ "author": "user", "content": "…", "created_at": "…" }],
    "history": [{ "kind": "event", "content": "…", "created_at": "…" }],
    "previous_outputs": [{ "workflow_name": "…", "output": {}, "finished_at": "…" }]
  },
  "board": { "id": "…", "name": "…" },
  "move": { "from_column": "Backlog", "to_column": "Planning" },
  "chain": { "position": 0, "length": 2, "previous_workflow_outputs": [] }
}
```

- `comments` — tots els comentaris de la targeta, del més antic al més recent.
- `history` — la cronologia completa d'activitat (comentaris, moviments, sortides),
  limitada a les 200 entrades més recents.
- `previous_outputs` — sortides d'execucions anteriors completades (columnes
  prèvies i rondes de seguiment).
- `chain.previous_workflow_outputs` — sortides dels enllaços anteriors de la
  cadena *actual*.
- En les rondes de seguiment, `move` és `null` i `rerun` és `true`.

## El bucle de planificació (rondes de seguiment)

Un patró habitual és situar un workflow de planificació a la **segona columna** (per
defecte anomenada Planning — el nom no importa; la posició sí). Aquest workflow enriqueix
la targeta i planteja preguntes de seguiment:

1. Moveu una targeta a la segona columna — el workflow escriu un pla enriquit i les
   seves preguntes a la targeta com a sortida.
2. Responeu al fil de comentaris de la targeta. La resposta allibera la targeta: passa
   a la columna següent, que la recull amb la resposta en context. La cadena de la
   segona columna no es torna a executar.
3. Per millorar el pla in situ, premeu **Run follow-up round**. La mateixa cadena
   s'executa de nou amb tot el context acumulat, i després la targeta espera en aquella
   columna fins que afegiu un comentari per alliberar-la.

La porta de planificació és posicional, no basada en el nom: la columna més a l'esquerra
i la columna immediatament a la seva dreta mai no avancen per si soles — executen la
seva cadena i esperen allà per vosaltres (un comentari allibera la segona columna). A
partir de la tercera columna, una cadena completada amb èxit avança la targeta cap a la
dreta per si sola, fins a l'última columna. Canviar el nom o eliminar l'etiqueta
"Planning" per defecte no altera quina posició és la porta. Una targeta només pot tenir
una execució activa alhora.

## Human-in-the-Loop i preguntes de Codex

Si un workflow de la cadena es pausa — en un node
[Human-in-the-Loop](../reference/human-in-the-loop.md), en una eina HITL d'un agent, o
perquè un node [Codex](../nodes/codex-node.md) necessita més informació — l'execució es
desa com a pendent i la targeta mostra l'estat pendent ambre. Cada pausa conserva la
seva pròpia superfície de resposta: un enllaç de revisió HITL per a HITL, la pantalla de
seguiment de Codex per a Codex.

Un cop responeu, la cadena es reprèn per si sola: el workflow pausat finalitza, la seva
sortida arriba a la targeta, la resta de la cadena d'aquella columna s'executa i la
targeta avança com de costum. Si l'execució represa falla, la targeta es torna vermella
i s'ometen els enllaços restants.

## Relacionat

- [Workflows](./workflows-tab.md)
- [Execution History](../reference/execution-history.md)
- [Expression DSL](../reference/expression-dsl.md)
- [Human-in-the-Loop](../reference/human-in-the-loop.md)

- **Advance cards automatically** in the board settings is on by default. Turn it off for
  a plain team task board: cards then stay in the column people put them in, and column
  workflows still run when a card enters their column.
- You can also manage the board from the [Chat tab](./chat-tab.md) or any MCP client; see
  [From Chat and MCP](#from-chat-and-mcp).

## Card details

Card details open in a wide dialog on desktop and fit the viewport on phones.

En obrir una targeta, l'adreça s'actualitza a `/b/<board-id>/cards/<card-id>`. Copieu aquesta URL per tornar a la targeta o compartir-la amb algú que tingui accés al tauler. L'últim segment és l'UUID que el [node Heym](../nodes/heym-node.md#board-reads) utilitza a **Get Board Card by ID**.
Use **Preview** beside **Description** to view Markdown formatting, including unsaved
edits. Choose **Edit** to return to the source text, then **Save description** to keep
your changes. Label chips use brighter text in dark mode; hover over a shortened label
to read its full name.

Open a card to set its **Details**:

- **Assignee** — anyone who can open the board: its owner, and the people and team
  members it is shared with.
- **Priority** — Urgent, High, Medium or Low.
- **Due date** — the card shows it as a chip, amber when it is due today and red when it
  is overdue.
- **Labels** — up to ten short labels, such as a client or a project.

Column workflows receive these fields in the card's `metadata` (`assignee_user_id`,
`priority`, `due_date`, `labels`).

If someone else changes the card while you edit it, saving shows a notice and loads their
version instead of overwriting it. An open board checks for changes made elsewhere (by a
teammate, in Heym Work, from Chat or MCP) every few seconds and redraws.

Moving a card that waits for a review asks first: the move cancels that review. A move
never approves a review; reviews are approved only from the review itself.

## From Chat and MCP

The [Chat tab](./chat-tab.md), Heym Work's chat, and any MCP client through `heym_chat`
can manage boards in plain language, with the same permissions as the Board tab:

- list boards, read a board's columns and cards, and list cards across boards filtered by
  assignee ("my tasks"), column, priority, due date (overdue, today, this week), label or
  review state;
- create a board (Chat turns off automatic advancing for a plain task board), rename it or
  change its settings, and delete it after you confirm its name (owner only). A board Chat
  creates uses the chat's credential and model as its Agentic Kanban Model; ask Chat to
  give its model to one of your boards that has none, such as a board made before this;
- add, rename, reorder and delete columns;
- add, edit, assign, move, reorder and delete cards;
- comment on a card, as you. A comment on a card waiting at the planning step answers its
  agent's questions, and the card moves on, as in the card's own comment box. A comment
  never approves a review.
