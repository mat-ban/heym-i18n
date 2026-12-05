# Agentin Pysyvä Muisti

Agent-solmut voivat säilyttää **solmukohtaisen tietoverkon** tietokannassa: entiteetit (tyypeineen ja ominaisuuksineen) sekä niiden väliset suhteet. Kun ominaisuus on käytössä, Heym **lisää yhteenvedon tästä verkosta järjestelmäpromptiin** jokaisella ajokerralla (jos verkko ei ole tyhjä). Onnistuneen suorituksen jälkeen **LLM-purkutyö** yhdistää uusia faktoja keskustelusta verkkoon taustalla.

Ala-agentit ja orkestroijat käyttävät oletusarvoisesti **oman canvas-solmun** verkkoa. Voit myös **myöntää muille agenteille luku- tai lukukirjoitusoikeuden** tämän solmun verkkoon (mukaan lukien **muiden workflowien** agentit) – katso [Jakaminen muiden agenttien kanssa](#jakaminen-muiden-agenttien-kanssa).

## Ominaisuuden käyttöönotto

| Parametri | Tyyppi | Kuvaus |
|-----------|------|-------------|
| `persistentMemoryEnabled` | boolean | Kun arvo on `true`, lataa tämän solmun verkko järjestelmäpromptiin ja ajoita purkutyö tämän solmun verkkoon suorituksen jälkeen |
| `memoryShares` | taulukko (valinnainen) | Myöntää muille agent-solmuille pääsyn **tämän** solmun muistiverkkoon; katso [Jakaminen](#jakaminen-muiden-agenttien-kanssa) |

Ota ominaisuus käyttöön Agent-solmun asetuksista (**Pysyvä muisti (verkko)**). Vaaleanpunainen **aivo**-kuvake solmussa avaa verkon editorin, kun muisti on käytössä (tai kun malli näytetään).

## Verkon editori

Dialogi näyttää entiteetit animoituna, voimajohtimilla ohjattuna verkkoina – värikkäinä ympyröinä, joiden koko perustuu yhteyksien määrään ja jotka ryhmittyvät entiteettityypin mukaan – sekä muokkaus- ja navigointityökalut (kokonäkymä, siistimpi asettelu, pikanäppäimet). Voit **lisätä, muokata tai poistaa** solmuja ja yhteyksiä manuaalisesti; Lähde/Kohde-suhteen valitsimet ovat haettavissa, jos verkossa on paljon entiteettejä. Solmun valitseminen näyttää sen lähtevät ja saapuvat yhteydet, joihin voi hypätä napsauttamalla. Muutokset koskevat vain **tämän** agentin verkkoa (canvas-solmun verkkoa, jonka aivot avasit).

### AI-lisäys ja Tyhjennä kaikki

Kaksi painiketta on dialogin oikeassa yläkulmassa **Lataa uudelleen** -painikkeen vieressä:

| Painike | Mitä se tekee |
|--------|--------------|
| **AI-lisäys** (kipinät) | Avaa tekstikentän. Liitä muistiinpanoja, sähköposti tai asiakirja ja paina **Lisää** (Cmd/Ctrl+Enter). Agentin credential ja malli lukevat tekstin ja poimivat entiteetit ja suhteet, jotka yhdistetään tähän graafiin samalla tavalla kuin suorituksen jälkeinen poiminta: jo olemassa oleva entiteetti (sama nimi, kirjainkoosta riippumatta) saa uudet ominaisuudet, ja uusi työnantaja tai sijainti korvaa vanhan yhteyden. AI-lisäys ei koskaan poista entiteettiä. Teksti voi olla enintään 24 000 merkkiä. |
| **Tyhjennä kaikki** (roskakori) | Vahvistuksen jälkeen poistaa kaikki tämän agentin graafin entiteetit ja suhteet. Peer-agenttien graafit eivät muutu. Tätä ei voi kumota. |

AI-lisäys on pois käytöstä, kunnes agent-solmuun on valittu sekä **credential** että **malli**; pidä kohdistinta painikkeen päällä nähdäksesi syyn. Tyhjennä kaikki on pois käytöstä, kun graafi on tyhjä. Kumpikaan toiminto ei päädy dialogin Ctrl+Z-historiaan, ja molemmat tyhjentävät sen, koska aiemmat vaiheet eivät ehkä enää päde. Molemmat edellyttävät kirjoitusoikeutta workflow'hun.

### Chatista ja MCP:stä

[Chat](../tabs/chat-tab.md) ja MCP-työkalu `heym_chat` voivat suorittaa saman AI-lisäyksen. Kysy esimerkiksi: "Lisää nämä tuotetiedot tukitiimin agentin muistiin: …". Assistentti löytää agentin (se kysyy, mikä niistä, jos workflow'ssa on useita) ja lisää viestisi tekstin. Kun kysyt antamatta tekstiä, esimerkiksi "Ota tukitiimin agentin muisti käyttöön, jotta voin täyttää sen", se kysyy, mitä lisätään:

| Missä | Miten annat tekstin |
|-------|-----------------------|
| Chat-välilehti, Heym Work Chat | Vapaatekstinen kysymyskortti keskustelussa |
| MCP-asiakas lomake-elicitaatiolla | Asiakkaan oma vapaatekstikenttä; kutsu odottaa enintään viisi minuuttia |
| Muut MCP-asiakkaat | Kysymys tuloksessa; vastaa tekstillä ja samalla `conversation_id`-tunnisteella |

Agentin credential ja malli poimivat tekstin (enintään 24 000 merkkiä lisäystä kohti) tähän graafiin. Kun `persistentMemoryEnabled` on pois päältä, sama vaihe ottaa sen käyttöön, tallennettuna editorin tallennuksena, ja edellinen versio säilyy muokkaushistoriassa. Epäonnistunut lisäys ei muuta mitään. Lisäys edellyttää kirjoitusoikeutta workflow'hun.

## Jakaminen muiden agenttien kanssa

Muistiverkon dialogissa **Jaa muisti muiden agenttien kanssa** voit liittää **vertaisia**, jotka voivat käyttää tätä verkkoa ajonaikaisesti:

1. Valitse **workflow** (mikä tahansa workflow, jonka voit avata editorissa).
2. Valitse **agent**-solmu kyseisessä workflowssa.
3. Aseta **Vain luku** tai **Luku ja kirjoitus**.

| Oikeus | Vaikutus |
|------------|--------|
| Vain luku | Kun **vertais**agentti suoritetaan, tämä verkko yhdistetään vertaisen järjestelmäpromptiin (jos verkossa on entiteettejä). Purkua tähän verkkoon vertaisen suorituksesta ei tehdä. |
| Luku ja kirjoitus | Sama prompt-käyttäytyminen kuin luvulla, ja **onnistuneen** vertaissuorituksen jälkeen tavallinen muistinpurkutyö voi myös **yhdistää tähän (omistajan) verkkoon** käyttäen vertaissuorituksen tunnistetietoja. |

Vertaiset tallennetaan omistajasolmuun `memoryShares`-merkintöinä, joissa on `peerWorkflowId` ja `peerCanvasNodeId` (sekä `permission`). Vanhemmissa workflowissa `peerWorkflowId` voi puuttua vertaisille **samassa** workflowssa; editori käsittelee tämän nykyisenä workflowna.

**Workflowjen välinen jakaminen** ratkaistaan suoritushetkellä skannaamalla workflowt, **joita omistat**. Suoritukset ilman todentunutta käyttäjäkontekstia ratkaisevat vain nykyisen workflown JSON-määrittelyssä määritellyt jaot (sama canvas).

## Ajonaikainen käyttäytyminen

### Oma verkko (`persistentMemoryEnabled`)

1. **Ennen LLM-kutsua** – Jos verkossa on entiteettejä, järjestelmäohjeisiin lisätään lohko, joka selittää, että nämä ovat faktoja aiemmista suorituksista (voi olla epätäydellinen; nykyinen käyttäjäviesti voittaa ristiriitatilanteissa).
2. **Onnistuneen suorituksen jälkeen** – Taustatyö pyytää mallilta (sama tunnistetieto kuin agentin suorituksessa) rakennetun JSON:n (entiteetit + suhteet). Tämä payload yhdistetään tietokantaan (deduplikaatio ja suhteiden siivoaminen koskee joitain tyyppejä, esim. työllistymistyylisiä yhteyksiä).

### Vertaiset, jotka saavat jaettuja verkkoja

Kun agentti suoritetaan, järjestelmä etsii **omistaja**solmuja (missä tahansa workflowssasi, kun mahdollista), joiden `memoryShares` osoittaa tämän suorituksen workflowen ja canvas-solmuun. Jokaisesta vastaavuudesta omistajan verkko lisätään järjestelmäpromptiin **jaetun muistin** osiona. **Luku ja kirjoitus** -vertaiset lisäksi ajoittavat purkukohteet **omistajan** workflow/verkkoon, kun suoritus onnistuu.

Purkua **ei** suoriteta, jos suoritus epäonnistuu tai päättyy HITL-odotustilaan.

## Workflow JSON (`data`-kenttä)

Tallennetaan agent-solmuun kuten muutkin asetukset:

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

`permission` on `"read"` tai `"write"`. Jätä `memoryShares` pois tai käytä `[]`, kun jakamista ei ole.

Katso [Workflow-rakenne](./workflow-structure.md) koko solmuobjektin muodosta.

## Aiheeseen liittyvät

- [Agent-solmu](../nodes/agent-node.md) – Täydellinen agentin määritys
- [Agenttien arkkitehtuuri](./agent-architecture.md) – Orkestroija, ala-agentit, työkalut
- [Workflow-rakenne](./workflow-structure.md) – JSON-workflowmuoto
- [Canvas-ominaisuudet](./canvas-features.md) – Aivojen hallinta ja verkkodialogi
- [Suoritukset-välilehti](../tabs/traces-tab.md) – LLM-pyyntöjen/vastausten tarkkailu
