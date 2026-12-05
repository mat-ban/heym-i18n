# Keskustelu-välilehti

**Keskustelu**-välilehti tarjoaa suoran LLM-keskustelukäyttöliittymän. Käytä sitä mallien testaamiseen, kysymysten esittämiseen, olemassa olevien workflowjen suorittamiseen tai uuden workflown luomiseen luonnollisen kielen pyynnöstä.

<video src="/features/showcase/chat.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/chat.webm">▶ Katso Keskustelu-esittely</a></p>

## Asetukset

1. Valitse [tunnistetiedot](./credentials-tab.md) (API-avain OpenAIta, Googlea jne. varten)
2. Valitse pudotusvalikosta malli (mallit ladataan valituista tunnistetiedoista)
3. Aloita viestien lähettäminen kirjoittamalla

Keskustelun voi aloittaa myös [Workflowt-välilehden](./workflows-tab.md) chat-ruudusta. Se lähettää ensimmäisen viestisi ja avaa uuden keskustelun tänne, jossa vastaus on jo virtaamassa.

## Ominaisuudet

- **Globaalit muuttujat kontekstina** – [Globaalit muuttujat](../reference/global-variables.md) ovat saatavilla LLM:lle, joten voit kysyä niistä tai viitata tallennettuihin arvoihin
- **Kanban boards** – Ask naturally to add, assign, move, update or comment on a task, list your overdue tasks or what waits for a review, or create and arrange boards and columns. When you have multiple boards and do not name one, Chat presents a board picker before creating a card. See [Board › From Chat and MCP](./board-tab.md#from-chat-and-mcp)
- **Send now** – Click **Send now** beside a queued message to stop the active reply and send that message immediately. The partial reply stays in the conversation, followed by your message and the new answer. The message keeps its files and chosen model; the other queued messages remain and resume in order afterward
- **Changing direction** – After **Send now**, your latest message controls the task. A cancelled question stays as context and is not another pending job. Interrupted requests appear as **cancelled** in Traces and run history, including ones stopped before the model answers
- **Työtilan mallipohjat kontekstina** – Työtilan jaettujen workflowjen ja solmujen mallipohjat sisältyvät kontekstiin, joten Keskustelu voi vastata saatavilla olevista malleista
- **Pitkäkestoinen agentti** – Keskustelu jatkaa toimintaansa taustalla, vaikka selain suljettaisiin, joten voit palata toiselta laitteelta ja jatkaa samaa keskustelua
- **Workflown luominen** – Pyydä Keskustelua luomaan tai määrittelemään workflow, ja se käyttää samaa Workflow AI Builder -moottoria kuin editoriavustaja workflown luomiseen ja tallentamiseen
- **Kanban-tehtävien luominen** – Pyydä luonnollisella kielellä lisäämään tehtävä tai luomaan kortti. Keskustelu lisää sen pyydetyn taulun ensimmäiseen sarakkeeseen; kun tauluja on useita etkä nimeä yhtä, Keskustelu esittää taulunvalitsimen ennen kortin luomista
- **Jonotetut jatkokysymykset** – Lähetä lisää viestejä, kun vastaus on vielä virtaamassa. Jonotetut viestit säilyvät, niitä voi muokata tai poistaa ennen kuin ne alkavat, ja ne suoritetaan järjestyksessä aktiivisen vastauksen jälkeen
- **Suunnittelutauot** – Kun Keskustelu tarvitsee suunnittelutietoja, se esittää selvennyskysymyksiä ja keskeyttää jonotetut jatkokysymykset, kunnes vastaat. Kun suunnitteluvastaus on valmis, jonotetut viestit jatkavat
- **Tunnistetiedot** – Kun Keskustelun luoma tai muokkaama workflow tarvitsee tunnistetiedot, Keskustelu kysyy mitä käyttää, tarjoaa uuden luomista keskustelussa tai antaa jatkaa ilman. Voit myös pyytää Keskustelua luomaan tunnistetiedot tai päivittämään omistamiasi; se avaa tunnistetietolomakkeen keskusteluun. Malli näkee tunnistetietojen nimen ja tyypin, ei koskaan arvoja, sekä omistamillesi että kanssasi jaetuille tunnistetiedoille. Keskustelun lisäämät LLM- ja Agent-solmut suoritetaan keskusteluun valitulla tunnistetiedolla ja mallilla, mukaan lukien jaetut tunnistetiedot; kun Keskustelu muokkaa workflow'ta, sen olemassa olevat LLM- ja Agent-solmut säilyttävät tunnistetietonsa ja mallinsa. Katso [AI-avustaja › Tunnistetiedot](../reference/ai-assistant.md#credentials)
- **Dashboards** – Kysy, mitä [dashboards](./dashboard-tab.md) -koontinäyttöjä sinulla on, mitä jollakin niistä on tai millä koontinäytöllä workflow on. Pyydä Chatia lisäämään uusi widget koontinäyttöön (se asettaa tyhjän widgetin, rakentaa ja testaa sen workflow'n), sijoittamaan olemassa olevan workflow'n koontinäyttöön widgettinä, nimeämään uudelleen tai poistamaan widgetin tai siistimään koontinäytön asettelua. Heym Work näyttää nämä koontinäytöt sivuinaan. Katso [Dashboard › Chatista ja MCP:stä](./dashboard-tab.md#chatista-ja-mcp-stä)
- **Datataulukot** – Kun Chatin luoma tai muokkaama workflow tallentaa tietueita, Chat kysyy, mitä [datataulukkoa](./datatable-tab.md) käytetään, tai tarjoaa uuden luomista tarvittavilla sarakkeilla. Se voi myös tarkastaa rivejä, lisätä tai poistaa sarakkeita sekä lisätä, päivittää tai poistaa rivejä suoraan taulukoissa, jotka omistat tai joita voit muokata. Anna sille taulukon nimi tai DataTable-linkki. Sarakkeiden poistaminen ja kaikkien rivien tyhjentäminen pyytävät vahvistuksen; sarakkeiden lisääminen säilyttää olemassa olevat tiedot. Katso [AI-avustaja › Datataulukot](../reference/ai-assistant.md#data-tables)
- **Agentin muisti** – Pyydä Chatia lisäämään muistiinpanoja, faktoja tai asiakirja agentin muistiin, esimerkiksi ”lisää nämä tuotefaktat tuktiagentin muistiin”. Agentin oma malli poimii entiteetit ja suhteet sen [pysyvään muistigraafiin](../reference/agent-persistent-memory.md#chatista-ja-mcpstä), enintään 24 000 merkkiä lisäystä kohden. Jos kysyt antamatta tekstiä, Chat pyytää sitä vapaatekstikysymyksessä. Jos agentin pysyvä muisti on pois päältä, lisäys kytkee sen päälle tavallisena tallennuksena
- **Tietopohjat** – Esitä kysymys, johon asiakirjasi vastaavat, esimerkiksi ”mitä palautuskäytäntömme sanoo digitaalisista tuotteista?”, ja Chat hakee ennen workflown suorittamista ne [vector storet](./vectorstores-tab.md#chatista-ja-mcpstä), joiden nimi tai kuvaus sopii, ja vastaa vastaavista kohdista nimeten käytetyt asiakirjat. Se hakee omistamistasi storeista ja kanssasi suoraan tai tiimin kautta jaetuista samalla tavalla kuin Vector Stores -välilehden haku. Voit myös kysyä, mitä tietopohjia sinulla on tai mitä asiakirjoja missäkin on. Hyvä kuvaus kussakin storessa auttaa Chatia valitsemaan oikean. Katso [Vector Stores › Chatista ja MCP:stä](./vectorstores-tab.md#chatista-ja-mcpstä)
- **Virtaavat vastaukset** – Näe mallin tuloste virtaamassa reaaliajassa
- **Vastauksen keskeytys** – Keskeytä virtaava vastaus milloin tahansa; keskeyttäminen tyhjentää myös kyseisen keskustelun jonotetut viestit
- **Markdown-muotoilu** – Vastaukset tukevat Markdown-muotoilua, mukaan lukien upotetut kuvat
- **Kuvien näyttäminen** – Vastauksiin upotetut kuvat (esim. LLM:n luomat kuvat) näkyvät sisällä; napsauta mitä tahansa kuvaa nähdäksesi sen kokonäytöllä. Paina **Esc** tai paluunäppäintä (mobiili) sulkeaksesi kokonäytön näkymän
- **Viestien ajat** – Jokaisen viestin alla on aika, jolloin lähetit sen tai vastaus saapui, selaimen aikavyöhykkeellä ja kielellä, esimerkiksi `14:32`, `Eilen 14:32` tai `27. marrask. 14:32`. Vastaus näyttää myös, kauanko se kesti viestisi jälkeen, esimerkiksi `14:33 · 48s`. Vie hiiri ajan päälle nähdäksesi täyden päivämäärän sekunteineen ja aikavyöhykkeineen. Heym Workin Chat näyttää samat ajat
- **Viestien kopiointi** – Kopioi mikä tahansa viesti leikepöydälle
- **Keskustelun tyhjennys** – Aloita uusi keskustelu
- **Äänisyöte** – Käytä mikrofoni-painiketta puheentunnistukseen (selaimen tukema). Kun tallennus pysähtyy, Heym voi siistiä tekstin hieman ennen lähettämistä
- **Aikataulutetut workflowt** – Kysy milloin cron-workflowt suoritetaan (tänään, tällä viikolla, tässä kuussa tai mukautetulla aikavälillä). Avustaja käyttää samaa aikataulutietoa kuin [Aikataulutetut](./scheduled-tab.md) -välilehti ja voi rajoittaa tulokset omistamiisi workflowihin tai sisältää jaetut
- **Workflown suoritushistoria** – Kysy yhdestä workflowsta ("kuinka monta kertaa päivittäinen raportti suoritettiin?", "epäonnistuiko se?", "milloin se viimeksi suoritettiin?"). Keskustelu etsii workflown ID:llä ja vastaa sen suoritusmäärästä, tilajakaumasta, ensimmäisestä ja viimeisestä suoritusajasta sekä keskimääräisestä kestosta. Kysy miksi suoritus epäonnistui tai mitä se palautti, ja Keskustelu avaa kyseisen suorituksen lukeakseen sen syötteet, tulosteet ja solmukohtaiset virheet
- **Missä suoritukset epäonnistuvat ja miksi ne ovat hitaita** – Kysy, missä workflowsi epäonnistuvat tai miksi ne ovat hitaita, ja Chat nimeää workflowt, joita suoritettiin eniten, jotka epäonnistuivat eniten ja jotka ovat hitaimpia, sekä solmutyypit, jotka vievät eniten aikaa (keskiarvo kutsua kohden ja yhteensä), epäonnistuvat eniten ja suoritetaan eniten – samat luvut kuin [Analytics](./analytics-tab.md) -välilehdellä. Solmutyypit lasketaan suorituksista siitä versiosta alkaen, joka toi solmuanalytiikan. Kysy viimeisestä tunnista, 3 tai 6 tunnista, 24 tunnista, 7 tai 30 päivästä tai koko ajalta; tuntiaukot alkavat tasatunnein, joten "viimeinen tunti" klo 15:20 kattaa ajan klo 14:00:sta tähän hetkeen.
- **Live-suoritustila** – Kysy mitä parhaillaan suoritetaan, ja Keskustelu vastaa määrällä, workflowjen nimillä, kunkin suorituksen kestolla, millä solmulla se on ja linkillä suoraan live-suoritukseen
## Chatin käyttö MCP-asiakasohjelmasta

Chat-moottoriin voi ottaa yhteyttä myös selaimen ulkopuolelta. Ota **Heym Chat -työkalu** käyttöön [MCP / A2A-välilehdessä](./mcp-tab.md), jolloin MCP-asiakasohjelmat – kuten Claude, Cursor ja muut MCP-yhteensopivat ohjelmat – saavat käyttöönsä `heym_chat`-työkalun, joka käyttää samaa moottoria kaikine ominaisuuksineen. Workflow voi myös lähettää viestin tälle moottorille [Heym-solmun](../nodes/heym-node.md) **Send Chat Message** -toiminnolla; nämä keskustelut näyttävät workflow-kuvakkeen.

Näistä keskusteluista näkyy historia Chat-välilehdessä, ja ne on merkitty pistokekuvakkeella keskustelulistassa. Avaa keskustelu nähdäksesi, mitä asiakasohjelma kysyi, mitä työkortteja se laukaisi, ja jatka keskustelua itse. Kysymyksiin vastaaminen toimii samalla tavalla, riippumatta siitä alkoiko vuoro Chat-välilehdessä vai MCP-asiakasohjelmasta.

MCP-yhteyden kautta Chat ei näytä, valitse tai luo tunnistetietoja. Sen luomien workflowjen tunnistetietokentät jäävät tyhjiksi, ja vastauksessa kerrotaan, mitkä solmut vaativat tunnistetiedon, jotta voit asettaa ne editorissa.

Datataulukot toimivat myös MCP:n kautta: Chat voi muokata sarakkeita ja rivejä suoraan, luoda taulukoita ja kytkeä ne workflow-malleihin. Taulukkokysymykset ja poistovahvistukset saapuvat tekstinä tuloksessa; vastaa samalla `conversation_id`:llä.

Tietopohjat toimivat myös MCP:n kautta: esitä `heym_chat`ille kysymys, johon asiakirjasi vastaavat, niin se hakee vastaavat tietopohjat ja vastaa vastauksella ja lähdeasiakirjoilla.

Agentin muisti toimii myös MCP:n kautta. Kun lisättävä teksti puuttuu, MCP-lomakkeiden elicitointia tukeva asiakasohjelma pyytää sitä vapaatekstikentässä; muut asiakasohjelmat saavat kysymyksen tuloksessa. Katso [MCP-välilehti › Agentin muisti](./mcp-tab.md#agentin-muisti).

## Kontekstirajoitus

Chat säilyttää kontekstissa enintään 25 viimeisintä viestiä. Vanhemmat viestit typistetään pysyäkseen mallin rajoissa.

## Workflowjen luominen

Kun pyydät Chattia luomaan, rakentamaan, generoimaan tai määrittelemään workflown, se luo uuden tallennetun workflown automaattisesti generoidulla nimellä ja kuvauksella. Vastaus sisältää vain luettavan esikatselun generoiduista solmuista ja yhteyksistä sekä **Avaa workflow** -linkin, joka avaa workflow-editorin uuteen selainvälilehteen. Käytä esikatselukortin **Suorita** -painiketta, kun haluat ajaa workflown.

Seuraavat palautteet samassa keskustelussa muokkaavat tätä workflowa uuden luomisen sijaan. Esimerkiksi workflown luomisen jälkeen voit sanoa "lisää hyväksyntävaihe", "muuta tulostusmuotoa" tai "şöyle yap", ja Chat päivittää tallennetun workflown ja päivittää esikatselun.

Tämä toiminto sopii parhaiten pyyntöihin, joissa haluat työn tehtäväksi uudelleenkäytettävänä automaationa, ei vain kertaluonteisena vastauksena.

## Kanban-tehtävien luominen

Pyydä Chattia luomaan tehtävä arkikielellä, esimerkiksi "Lisää tehtävä nimeltä Korjaa kirjautumisbugi" tai
"Luo uusi kortti Päivitä dokumentaatio Launch-taululle." Voit sisällyttää kuvauksen samaan pyyntöön. Chat luo aina kortin valitun taulun ensimmäiseen sarakkeeseen.

Jos työtilassasi on useita tauluja etkä määritä yhtä, Chat keskeyttää toiminnon ja näyttää taulunvalitsimen. Valitse taulu tehtävän luomisen viimeistelemiseksi. Kauttaviivaa tai erityistä viestimuotoa ei vaadita.

## Kysymyksiä Heym Workista

Kun [Heym Work](../reference/heym-work.md) on yhdistetty, Chat voi vastata siitä sinuna. Kysy tavallisella kielellä, esimerkiksi ”kuinka monta flowta minulla on ja miten ne viimeksi toimivat?”, ”mitä maailmani Orders-nurkassa on?”, ”kuinka monta skilliä minulla on ja mitkä on jaettu kanssani?”, ”mitä viimeisin Discover-hakuni löysi?” tai ”käynnistä Discover-haku skillille, joka lukee laskuja”.

| Kysyt aiheesta | Chat vastaa |
|---------------|-------------------|
| **World** | Toimialasi maailman nurkat sekä niiden takana oleva datataulukko tai workflowt. Nurkan taulukon rivejä varten Chat lukee kyseisen [datataulukon](./datatable-tab.md) Heymissä, joten Heym tarkistaa käyttöoikeutesi uudelleen. |
| **Flows** | Kuinka monta flowta sinulla on (kaikki lasketaan aktiivisiksi, koska kunkin trigger on käytössä), kunkin flown trigger, vaiheet ja viimeisin suoritus. Juuri nyt käynnissä olevasta flowsta Chat kysyy [mitä on käynnissä](#kysely-käynnissä-olevista-toiminnoista). |
| **Skills** | Kuinka monta skilliä sinulla on, kuinka monta on omiasi ja kuinka monta on jaettu kanssasi, määrä kansioittain ja yhden skillin tiedot: sen `SKILL.md`, tiedostot ja mitä Discover siitä sanoi. |
| **Discover** | Viimeisimmät hakusi ja mitä kukin löysi, sekä uusi haku linkistä tai kuvauksesta. Haku suoritetaan taustalla Heym Workissa; kysy siitä uudelleen lukeaksesi tulokset ja tuo tulos Heym Workin Discover-näytössä. |
| **Documentation** | Heym Workin omat artikkelit linkkeineen Heym Workiin. |

Heym Work soveltaa Heym Work -rooliasi samoin kuin sen näytöillä: Viewer voi kysyä maailmasta ja dokumentaatiosta, ja Flows, Skills ja Discover vaativat Editorin tai Ownerin. Henkilö, joka ei ole Heym Workin jäsen, tai asennus, jonka lisenssi ei ole aktiivinen, voi hakea vain Heym Workin dokumentaatiosta. Poistettu Heym-tili ei saa mitään. Jos Heym Work ei vastaa, Chat sanoo niin sen sijaan, että arvaisi.

## Kysely käynnissä olevista toiminnoista

Kysy arkikielellä – "mitä on käynnissä?", "kuinka monta workflowta on aktiivisena juuri nyt?",
"missä solmussa yöraportti on?" – ja Chat raportoi tilanteen reaaliajassa:

- **Kuinka monta** suoritusta on käynnissä, jaoteltuna käynnissä oleviin ja ihmisen arviointia odottaviin
- **Mihin workflowhin** ne kuuluvat nimen perusteella
- **Kuinka kauan** kukin suoritus on kestänyt (esimerkiksi `1m 35s`, `3h 25m`)
- **Missä solmussa** suoritus on parhaillaan, sen canvas-merkinnän perusteella, sekä viimeksi valmistunut solmu
- **Linkki** jokaiseen käynnissä olevaan suoritukseen, joka avaa canvasin kyseisen suorituksen toistamiseksi

[Human-in-the-Loop](../reference/human-in-the-loop.md) - tai Codex-arviointia odottavat suoritukset merkitään odottaviksi, ei käynnissä oleviksi. Tämä on sama tieto kuin otsikon aktiivisten suoritusten merkinnässä, joten Chat ja merkintä eivät koskaan eroa toisistaan. Valmiista suorituksista voi kysyä viimeaikaisia suorituksia – tämä lukee [Suoritushistoriaa](../reference/execution-history.md).

## Kysely suorituksesta

Valitse Workflow-suoritus [Execution History](../reference/execution-history.md#ask-ai) -ikkunassa editorista tai All History -näkymästä ja napsauta **Kysy AI:lta** -painiketta valintaikkunan otsikon vieressä. Chat avaa uuden keskustelun kahdella sirulla viestikentän yläpuolella:

- **Workflow:** Workflowin nimi
- **Execution:** valitun suoritustunnisteen ensimmäiset merkit

Poista siru sen **×**-painikkeella, jos haluat jättää sen pois. Esitä sitten kysymys, esimerkiksi ”miksi tämä suoritus kesti niin kauan?”, ”mikä tässä epäonnistui?” tai ”voitko korjata tämän?”. Jäljelle jäävät sirut liitetään tähän viestiin täydellisillä tunnisteilla, jolloin Chat lukee suorituksen syötteet, tulosteet ja solmukohtaisen jäljityksen suoraan Workflowin etsimisen sijaan. Workflowin korjaamiseksi Chat tallentaa, testaa ja vahvistaa muutoksen kohdassa [Workflow-luominen](#workflow-luominen) kuvatulla tavalla.

Lähetetty viesti näyttää sirut kysymyksen alla. Ne kuuluvat vain kyseiseen viestiin; saman keskustelun jatkokysymykset säilyttävät historian kontekstin.

## Kysely hälytyksistä

Chat voi vastata määriteltyihin [hälytyksiin](./alerts-tab.md) liittyviin kysymyksiin:

- **Mitä on olemassa** – "mitä hälytyksiä minulla on?", "onko laskutusworkflowssa hälytystä?",
  "mitkä hälytykset ovat aktiivisia juuri nyt?"
- **Miten jokin on määritelty** – "mikä on kustannushälytyksen kynnysarvo?", "miten tämä on asetettu?"
- **Miksi ja milloin se laukesi** – "miksi kustannushälytys laukesi?", "milloin tämä laukesi viimeksi?"

"miksi se laukesi" -kysymyksessä Chat lukee hälytystiedot ja kertoo todetun arvon, kynnysarvon ja tarkastetun ikkunan, sekä lisätiedot:
epäonnistuneiden suoritusten tunnukset ja virheviestit virhehälytyksissä, mallikohtaiset kustannukset kustannushälytyksissä tai
laukaisulähteen jakauma suoritusmäärähälytyksissä. Se raportoi tilanteen hälytyksen laukeamishetkellä, ei laske sitä uudelleen, koska ikkuna on jo mennyt ja uusi laskelma voi antaa eri tuloksen.

## Käyttäjän säännöt

[Käyttäjän säännöt](../reference/user-settings.md) (asetuksista määriteltävät) lisätään automaattisesti jokaiseen Chat-keskusteluun järjestelmätason ohjeina. Aseta ne kerran soveltaaksesi pysyviä mieltymyksiä kaikkiin chat-pyyntöihin.

## Työskentely Evals-osion kanssa

Chat voi luoda, muuttaa ja suorittaa sarjoja [Evals](./evals-tab.md) -osiossa, sekä prompt-sarjoja että agenttisarjoja:

- **Prompt-sarja**: "tee prompt-sarja tukivastauspromptilleni 8 testitapauksella ja vertaa gpt-4o:ta gpt-4.1-miniin". Chat kirjoittaa testitapaukset odotettuine vastauksineen, valitsee pisteytysmenetelmän ja tallentaa sarjan.
  - Ennen sarjan luomista se selvittää, mitä LLM-tunnistetietoa ja malleja käytetään. Jos LLM-tunnistetietoja on tasan yksi, se käyttää sitä ja ilmoittaa siitä; muussa tapauksessa se kysyy.
  - LLM-as-Judge-pisteytyksessä se kysyy myös, pitäisikö erillisen tuomarin arvioida vastaukset.
- **Agenttisarja**: "tarkista, että tukiagenttini etsii aina dokumentaatiosta eikä koskaan lähetä sähköpostia". Chat löytää agentin ja tallentaa työkalutarkistukset ja kynnysarvot. Pyydettäessä se suorittaa workflow'n luoden eri syötteen jokaista suoritusta varten.
  - Agenttisarjan suoritukset ovat todellisia workflow-suorituksia, joten niiden sivuvaikutukset tapahtuvat oikeasti. Chat ilmoittaa, kuinka monta suoritusta se käynnistää.
- **Baseline**: Chat voi käsitellä agentin perustasoa kolmella tavalla:
  - Raportoida sen agentin viimeisimmistä suorituksista.
  - Rakentaa sen käynnistämistään suorituksista ("suorita se 5 kertaa ja käytä sitä perustasona").
  - Tallentaa antamasi luvut ("aseta perustasoksi 3 sekuntia p95 ja 0,01 $ suoritusta kohden").
- **Suoritukset**: Chat odottaa suoritusta enintään minuutin ja raportoi sitten tuloksen:
  - Prompt-sarjalle: kunkin mallin hyväksyttyjen määrän ja epäonnistuneet tapaukset.
  - Agenttisarjalle: hyväksymisprosentin, epäonnistuneet tarkistukset ja poikkeaman perustasosta.
  - Pidempi suoritus jatkuu Evals-osiossa; pyydä Chatia tarkistamaan se uudelleen.

Kun Chat luo tai muuttaa sarjaa, vastaus näyttää kortin, jossa on sarjan nimi, sen tyyppi ja **Avaa Evals-osiossa** -painike, aivan kuten tallennetun workflow'n kortissa. MCP:n kautta `heym_chat`-tulos luetteloi linkin jokaiseen kyseisessä kutsussa tallennettuun sarjaan.

Sama toimii MCP-asiakkaasta `heym_chat`-työkalun kautta (katso [Chatin käyttö MCP-asiakkaasta](#chatin-käyttö-mcp-asiakkaasta)). Arviointityökalut pysyvät `heym_chat`-työkalun sisällä; MCP-asiakkaat eivät näe niitä erillisinä työkaluina.

Editorin AI-avustaja ei luo sarjoja.

## Työskentely Evals-osion kanssa

Chat voi luoda, muuttaa ja suorittaa sarjoja [Evals](./evals-tab.md) -osiossa, sekä prompt-sarjoja että agenttisarjoja:

- **Prompt-sarja**: "tee prompt-sarja tukivastauspromptilleni 8 testitapauksella ja vertaa gpt-4o:ta gpt-4.1-miniin". Chat kirjoittaa testitapaukset odotettuine vastauksineen, valitsee pisteytysmenetelmän ja tallentaa sarjan.
  - Ennen sarjan luomista se selvittää, mitä LLM-tunnistetietoa ja malleja käytetään. Jos LLM-tunnistetietoja on tasan yksi, se käyttää sitä ja ilmoittaa siitä; muussa tapauksessa se kysyy.
  - LLM-as-Judge-pisteytyksessä se kysyy myös, pitäisikö erillisen tuomarin arvioida vastaukset.
- **Agenttisarja**: "tarkista, että tukiagenttini etsii aina dokumentaatiosta eikä koskaan lähetä sähköpostia". Chat löytää agentin ja tallentaa työkalutarkistukset ja kynnysarvot. Pyydettäessä se suorittaa workflow'n luoden eri syötteen jokaista suoritusta varten.
  - Agenttisarjan suoritukset ovat todellisia workflow-suorituksia, joten niiden sivuvaikutukset tapahtuvat oikeasti. Chat ilmoittaa, kuinka monta suoritusta se käynnistää.
- **Baseline**: Chat voi käsitellä agentin perustasoa kolmella tavalla:
  - Raportoida sen agentin viimeisimmistä suorituksista.
  - Rakentaa sen käynnistämistään suorituksista ("suorita se 5 kertaa ja käytä sitä perustasona").
  - Tallentaa antamasi luvut ("aseta perustasoksi 3 sekuntia p95 ja 0,01 $ suoritusta kohden").
- **Suoritukset**: Chat odottaa suoritusta enintään minuutin ja raportoi sitten tuloksen:
  - Prompt-sarjalle: kunkin mallin hyväksyttyjen määrän ja epäonnistuneet tapaukset.
  - Agenttisarjalle: hyväksymisprosentin, epäonnistuneet tarkistukset ja poikkeaman perustasosta.
  - Pidempi suoritus jatkuu Evals-osiossa; pyydä Chatia tarkistamaan se uudelleen.

Kun Chat luo tai muuttaa sarjaa, vastaus näyttää kortin, jossa on sarjan nimi, sen tyyppi ja **Avaa Evals-osiossa** -painike, aivan kuten tallennetun workflow'n kortissa. MCP:n kautta `heym_chat`-tulos luetteloi linkin jokaiseen kyseisessä kutsussa tallennettuun sarjaan.

Sama toimii MCP-asiakkaasta `heym_chat`-työkalun kautta (katso [Chatin käyttö MCP-asiakkaasta](#chatin-käyttö-mcp-asiakkaasta)). Arviointityökalut pysyvät `heym_chat`-työkalun sisällä; MCP-asiakkaat eivät näe niitä erillisinä työkaluina.

Editorin AI-avustaja ei luo sarjoja.

## Liittyvät

- [MCP / A2A-välilehti](./mcp-tab.md) – Näytä tämä moottori MCP-asiakkaille `heym_chat` -työkaluna
- [Asetukset](../reference/user-settings.md) – Määritä käyttäjäsäännöt, jotka koskevat kaikkia keskustelupyyntöjä
- [Tunnistetiedot-välilehti](./credentials-tab.md) – Lisää ja hallinnoi API-avaimia
- [Muuttujat-välilehti](./global-variables-tab.md) – Keskustelussa käytettävissä olevat globaalit muuttujat
- [Solmutyypit](../reference/node-types.md) – LLM- ja agenttisolmut workfloweille
- [Agenttisolmu](../nodes/agent-node.md) – Tekoälyagentti työkutsuntoiminnoilla
- [Tekoälyavustaja](../reference/ai-assistant.md) – Editoriavustaja, joka käyttää samaa workflow-rakentajan DSL:ää
- [Suoritushistoria](../reference/execution-history.md) – Näytä aiemmat suoritukset (Historia-painike otsikkopalkissa)
- [Aikataulut-välilehti](./scheduled-tab.md) – Tulevien cron-suoritusten kalenteri (sama data, jonka keskustelu voi tiivistää)
- [Hälytykset-välilehti](./alerts-tab.md) – Kynnyshälytykset, joita keskustelu voi listata ja selittää
- [Kontekstuaalinen esittely](../reference/contextual-showcase.md) – Tiivisti sovelluksen sisäinen orientaatio tälle sivulle
- [Keskustelun ääni (TTS & STT)](../reference/chat-voice.md) – Lue viestit ääneen ja keskustele kädet vapaana ElevenLabsin avulla

## Työkutsut ja kontekstin koko

Joka kerta, kun avustaja käyttää työkalua (workflown suorittaminen, suoritusten listaaminen, uuden workflown rakentaminen), keskusteluun ilmestyy taittuva kortti. Kortti avautuu automaattisesti työkalun suorituksen aikana näyttäen tarkat argumentit. Kun työkalu on valmis, kortti sulkeutuu yhden rivin yhteenvetoon, jossa on kulunut aika. Klikkaa mitä tahansa korttia avataksesi argumentit ja vastauksen yhteenvedon uudelleen.

Syöttökentän alla oleva pieni rengasmerkki näyttää nykyisen kontekstin käytön prosentteina mallin ikkunasta (esim. `12% · ~9.2k`). Vie hiiri merkin päälle nähdäksesi erittelyn: järjestelmän kehote, AGENTS.md, workflowt-lohko, käyttäjäsäännöt, historia ja luonnoksesi. Kun käyttö ylittää 80 %, rengas muuttuu keltaiseksi; 95 %:n kohdalla se muuttuu punaiseksi.

Jos käyttö lähestyy rajaa, Heym tiivistää automaattisesti vanhemmat viestit lyhyeksi yhteenvedoksi käyttäen samaa mekanismia, jota agenttisolmut käyttävät. "Konteksti tiivistetty" -kortti ilmestyy keskusteluun näyttämään, mitä tapahtui.
