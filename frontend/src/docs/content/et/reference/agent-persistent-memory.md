# Agendi püsiv mälu

Agendi node'id saavad hoida **node-põhist teadmiste graafi** andmebaasis: entiteedid (koos tüüpide ja omadustega) ning nendevahelised seosed. Kui see on lubatud, süstib Heym **iga käivituse ajal selle graafi kokkuvõtte süsteemi prompti** (kui graaf ei ole tühi). Pärast edukat käivitust liidab **LLM-i ekstraktimise töö** taustal vestlusest uued faktid graafi.

Alamagendid ja orkestraatorid kasutavad vaikimisi igaüks **oma lõuendi node'iga** seotud graafi. Samuti on võimalik **anda teistele agentidele selle node'i graafile lugemis- või lugemis-/kirjutamisõigus** (sealhulgas agentidele **teistes workflow'des**, mis kuuluvad Teile) — vt [Jagamine teiste agentidega](#sharing-with-other-agents).

## Lubamine

| Parameeter | Tüüp | Kirjeldus |
|-----------|------|-------------|
| `persistentMemoryEnabled` | boolean | Kui `true`, laaditakse selle node'i graaf süsteemi prompti ja planeeritakse käivitusejärgne ekstraktimine selle node'i graafi jaoks |
| `memoryShares` | massiiv (valikuline) | Annab teistele agendi node'idele juurdepääsu **selle** node'i mälugraafile; vt [Jagamine](#sharing-with-other-agents) |

Lülitage see sisse agendi node'i omadustes (**Persistent memory (graph)**). Node'il olev roosa **aju** ikoon avab graafi redaktori, kui mälu on lubatud (või kui mudel on kuvatud).

## Graafi redaktor

Dialoog kuvab entiteete animeeritud, jõupõhise graafina — värvilised ringid, mille suurus sõltub ühenduste arvust ja mis on rühmitatud entiteedi tüübi järgi — lisaks redigeerimine ja navigeerimine (vaate sobitamine, korrastatud paigutus, kiirklahvid). Node'e ja servi saab **käsitsi lisada, muuta või kustutada**; Source/Target seose valijad on otsitavad graafide puhul, kus on palju entiteete. Node'i valimisel kuvatakse selle väljuvad ja sisenevad ühendused, millest igaühele saab klõpsata, et hüpata selle node'i juurde. Muudatused rakenduvad **ainult selle** agendi graafile (selle lõuendi node'i graaf, mille aju avasite).

### AI-insert ja Kustuta kõik

Dialoogi ülaosast paremal, **Laadi uuesti** kõrval on kaks nuppu:

| Nupp | Mida see teeb |
|--------|--------------|
| **AI-insert** (sädemed) | Avab tekstivälja. Kleepige märkmed, e-kiri või dokument ja vajutage **Sisesta** (Cmd/Ctrl+Enter). Agendi credential ja mudel loevad teksti ning eraldavad olemid ja seosed, mis ühendatakse selle graafiga samamoodi nagu pärast käivitust tehtav eraldamine: olemasolev olem (sama nimi, suur- ja väiketähti eristamata) saab uued atribuudid ning uus tööandja või asukoht asendab vana seose. AI-insert ei kustuta kunagi olemit. Tekst võib olla kuni 24 000 tähemärki. |
| **Kustuta kõik** (prügikast) | Pärast kinnitust kustutab kõik selle agendi graafis olevad olemid ja seosed. Peeride graafe ei muudeta. Seda ei saa tagasi võtta. |

AI-insert on välja lülitatud, kuni agent-sõlmes on valitud nii **credential** kui ka **mudel**; põhjuse nägemiseks hõljutage kursorit nupu kohal. Kustuta kõik on välja lülitatud, kuni graaf on tühi. Kumbki toiming ei satu dialoogi Ctrl+Z-ajaloole ja mõlemad tühjendavad selle, sest varasemad sammud ei pruugi enam kehtida. Mõlemad nõuavad workflow'le kirjutamisõigust.

### Chatist ja MCP-st

[Chat](../tabs/chat-tab.md) ja MCP-tööriist `heym_chat` saavad teha sama AI-inserti. Küsige näiteks: „Lisa need tooteandmed tugiagendi mällu: …”. Assistent leiab agendi (kui workflow's on neid mitu, küsib see, millist) ja sisestab teie sõnumi teksti. Kui küsite teksti esitamata, näiteks „Lülita tugiagendi mälu sisse, et saaksin selle täita”, küsib see, mida sisestada:

| Kus | Kuidas te teksti esitate |
|-------|-----------------------|
| Chati vahekaart, Heym Work Chat | Vabatekstiline küsimuskaart vestluses |
| MCP klient vormi-elicitation'iga | Kliendi enda vabateksti väli; kutse ootab kuni viis minutit |
| Muud MCP kliendid | Küsimus tulemuses; vastake tekstiga ja sama `conversation_id`-ga |

Agendi credential ja mudel eraldavad teksti (kuni 24 000 tähemärki sisestuse kohta) sellesse graafi. Kui `persistentMemoryEnabled` on väljas, lülitab sama samm selle sisse, salvestatuna redaktori salvestusena, kusjuures eelmine versioon säilib redigeerimisajaloos. Ebaõnnestunud sisestus ei muuda midagi. Sisestamine nõuab workflow'le kirjutamisõigust.

## Jagamine teiste agentidega

Mälugraafi dialoogis võimaldab **Share memory with other agents** lisada **kaaslasi**, kes võivad seda graafi käitusajal tarbida:

1. Valige **workflow** (ükskõik milline workflow, mille saate redaktoris avada).
2. Valige selles workflow's **agendi** node.
3. Määrake **Read only** või **Read & write**.

| Õigus | Mõju |
|------------|--------|
| Read only | Kui **kaaslane** agent käivitub, liidetakse see graaf kaaslase süsteemi prompti (kui sellel on entiteete). Kaaslase käivitusest ei toimu ekstraktimist sellesse graafi. |
| Read & write | Sama prompti käitumine nagu lugemisel, ning pärast **edukat** kaaslase lõpetamist võib tavaline mälu ekstraktimine samuti **liita sellesse (omaniku) graafi**, kasutades kaaslase käivituse mandaati. |

Kaaslased salvestatakse omaniku node'i kohta `memoryShares` kirjetena koos `peerWorkflowId` ja `peerCanvasNodeId` (ning `permission`). Vanemad workflow'd võivad **samas** workflow's olevate kaaslaste puhul `peerWorkflowId` välja jätta; redaktor käsitleb seda praeguse workflow'na.

**Workflow'devaheline jagamine** lahendatakse käitusajal, skaneerides workflow'sid, **mis kuuluvad Teile**. Käivitused ilma autenditud kasutaja kontekstita lahendavad ainult **praeguse** workflow' JSON-is (samas lõuendis) määratletud jagamised.

## Käitumine käitusajal

### Oma graaf (`persistentMemoryEnabled`)

1. **Enne LLM-i kutset** — Kui graafis on entiteete, lisatakse süsteemi juhisele plokk, mis selgitab, et need on faktid varasematest käivitustest (võivad olla puudulikud; vastuolu korral on praegune kasutaja sõnum ülimuslik).
2. **Pärast edukat lõpetamist** — Taustatöö küsib mudelilt (sama mandaat nagu agendi käivitusel) struktureeritud JSON-i (entiteedid + seosed). See payload liidetakse andmebaasi (deduplikatsioon ja seoste puhastamine rakenduvad mõne tüübi puhul, nt töösuhte stiilis servad).

### Kaaslane, kes saab jagatud graafe

Kui agent käivitub, leiab süsteem **omaniku** node'id (ükskõik millises Teie workflow's, kui võimalik), mille `memoryShares` osutavad selle käivituse workflow'le ja lõuendi node'ile. Iga vastavuse korral lisatakse selle omaniku graaf süsteemi prompti **jagatud mälu** jaotisena. **Read & write** kaaslased planeerivad lisaks ekstraktimise sihtmärgid **omaniku** workflow'/graafi jaoks, kui käivitus õnnestub.

Ekstraktimine **ei toimu**, kui käivitus ebaõnnestub või lõpeb HITL-i ootel olekus.

## Workflow' JSON (`data` väli)

Salvestatakse agendi node'ile nagu teised seaded:

```json
{
  "type": "agent",
  "data": {
    "label": "supportAgent",
    "persistentMemoryEnabled": true,
    "userMessage": "$input.text",
    "memoryShares": [
      {
        "peerWorkflowId": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee",
        "peerCanvasNodeId": "agent-peer-canvas-id",
        "permission": "read"
      }
    ]
  }
}
```

`permission` on `"read"` või `"write"`. Jätke `memoryShares` välja või kasutage `[]`, kui jagamist ei toimu.

Node'i objekti täieliku kuju kohta vt [Workflow Structure](./workflow-structure.md).

## Seotud

- [Agent Node](../nodes/agent-node.md) — Agendi täielik konfiguratsioon
- [Agent Architecture](./agent-architecture.md) — Orkestraator, alamagendid, tööriistad
- [Workflow Structure](./workflow-structure.md) — JSON workflow' formaat
- [Canvas Features](./canvas-features.md) — Aju juhtelement ja graafi dialoog
- [Traces tab](../tabs/traces-tab.md) — LLM-i päringute/vastuste jälgitavus
