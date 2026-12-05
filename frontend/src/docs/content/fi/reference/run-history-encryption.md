# Suoritushistorian salaus

Suoritushistorian salaus pitää workflown suoritusten syötteet, tulosteet ja solmujen tulokset salattuina levossa. Kukaan ei näe niitä oletuksena, myöskään workflowin omistaja tai instanssien järjestelmänvalvojat. Kun joku tarvitsee suorituksen, hän avaa sen [Suoritushistoriassa](./execution-history.md), palvelin purkaa salauksen kyseistä pyyntöä varten ja avaus kirjataan [audit-lokiin](./audit.md).

## Milloin sitä käytetään

Käytä sitä tuotantoworkflowille, joiden suoritukset sisältävät tietoja, joita ihmisten ei pitäisi selata: henkilötietoja lomakkeista, chateista ja postilaatikoista, HR- ja palkanlaskentavaiheita, potilas- tai asiakastietoja, maksutietoja. Workflow jatkaa toimintaansa ja säilyttää historiansa; vain sisältö on sinetöity, ja sen avaaminen on kirjattu päätös tavallisen klikkauksen sijaan.

[Workflow-analyysi](./workflow-analysis.md) -raportti ehdottaa sen käyttöönottoa, kun workflow näyttää käsittelevän henkilötietoja tai se on jaettu muille.

## Käyttöönotto

Avaa workflow, poista kaikkien solmujen valinta ja kytke **Salaa suoritushistoria** päälle workflow-tason **Ominaisuudet**-paneelissa. Vain workflowin omistaja voi muuttaa sitä; yhteistyökumppanit näkevät sen tilan. Jokainen muutos kirjataan audit-lokiin muodossa `workflow.run_history_encryption` arvolla `enabled=true` tai `enabled=false`.

Asetus on voimassa siitä hetkestä lähtien:

- Kun se on päällä, kirjoitettavat suoritukset salataan riippumatta siitä, mikä ne käynnisti: webhookit, triggerit, cron, MCP, Portaali, taulut, dashboard-widgetit ja editorin testiajot canvasilla.
- Salatun suorituksen käynnistämät alityönkulun (sub-workflow) suoritukset salataan myös.
- Sen poistaminen käytöstä ei pura mitään salausta. Päällä ollessa tallennetut suoritukset pysyvät salattuina.

## Mitä tallennetaan

| Suorituksen osa | Tallennetaan |
|-----------------|-----------|
| Syötteet, tulosteet | Salattuna |
| Solmujen tulosteet, virheet, työkalukutsut, tarkastuksen tiedot | Salattuna |
| Mitkä solmut ajoivat, niiden tila ja kesto | Salaamattomana, jotta aikajanat, analytiikka ja hälytykset toimivat edelleen |
| Tila, alkuaika, kesto, trigger, instanssi | Salaamattomana, kuten jokaisessa suorituksessa |

Kun suoritus on vielä käynnissä, rekisteririvi, josta muut instanssit lukevat sen, pitää sen syötteet ja solmujen tulokset sinetöityinä samalla tavalla.

Suoritus, joka odottaa [concurrency-jonossa](./webhooks.md#concurrency-limit-and-queued-runs) tai kulkee [Kuormanjako](./cluster.md) -toiminnon kautta, jättää myös jonorivin. Sen syötteet ja tuloksen tulosteosa sinetöidään samalla avaimella, ja suorittava instanssi purkaa niiden salauksen muistissa.

Asetus kattaa suoritushistorian. LLM- ja Agent-kutsut tallennetaan myös [Traces](../tabs/traces-tab.md) -kohteina, jotka pidetään erillään suoritushistoriasta.

Salaus on AES-256-GCM. Jokainen suoritus sinetöidään avaimella, joka kuuluu workflowin omistajalle ja joka johdetaan kyseiselle käyttäjälle tallennetusta satunnaisesta salaisuudesta. Salaisuus kääritään palvelimen `ENCRYPTION_KEY`-avaimella, sitä ei koskaan palauteta mistään API:sta, ja [avainten vaihto](./security.md#rotating-the-key) salaa sen uudelleen kuten tunnistetiedot. Jokainen salateksti on sidottu omaan suoritukseensa, joten sitä ei voi kopioida toiseen.

## Suorituksen avaaminen

Salatut suoritukset näyttävät lukkokuvakkeen molemmissa historiadialogeissa. Kun sellainen valitaan, sen tietojen sijaan näytetään **Salattu suoritus**.

1. Klikkaa **Avaa**.
2. Vahvista dialogissa. Se kertoo, että tili, workflow, suoritus ja aika kirjataan audit-lokiin.
3. Suoritus avautuu syötteineen, tulosteineen ja solmujen tuloksineen loppuistunnon ajaksi.

Historiadialogit eivät koskaan vastaanota salatun suorituksen tietoja ennen kuin se on avattu, joten ne eivät kulje verkon yli etukäteen. Avaaminen edellyttää vähintään workflowin lukuoikeutta ja kirjataan audit-lokiin muodossa `workflow.history_unlock` yhtä lailla omistajille, yhteistyökumppaneille ja järjestelmänvalvojille, kenttinä `permission` ja `owned`. Hylätty avaus kirjataan arvolla `outcome=denied`.

Lukittua suoritusta ei voi tuoda canvasille, ei **Bring to Canvas** -toiminnolla eikä kaksoisklikkaamalla, ennen kuin se on avattu. Lukittuun suoritukseen johtava suorituslinkki kysyy ensin **Avataanko tämä salattu suoritus?**, ja vahvistaminen on sama kirjattu avaus.

Historiahaku suoritetaan palvelimella, joka täsmäyttää salatun suorituksen vain sen workflowin, tilan ja triggerin perusteella. Tässä istunnossa avatut suoritukset täsmäytetään myös niiden sisällön perusteella selaimessa, molemmissa historiadialogeissa.

## Käynnissä olevan suorituksen valvonta

Kun canvas liittyy tällaisen workflowin suoritukseen, joka on vielä käynnissä tai odottaa [tarkastusta](./human-in-the-loop.md), **Avaa reaaliajassa** -toiminnolla, suorituslinkillä tai seuraamalla jotakuta, se kysyy ensin **Valvotaanko tätä salattua suoritusta?** (tai **Avataanko tämä salattu suoritus?** keskeytetyn kohdalla). Myös editorissa aloitettu suoritus, joka keskeytyy tarkastusta varten, kysyy ennen kuin canvas jatkaa sen seuraamista. Mitään ei striimata ennen vahvistusta. Vahvistus kirjataan audit-lokiin muodossa `workflow.live_run_unlock`, ja suoritus striimataan sen jälkeen syötteineen ja solmujen tuloksineen, mukaan lukien lopullinen tulos. Editorissa suorituksen aloittanut henkilö valvoo sitä suoraan.

[Heym Work](./heym-work.md) näyttää salatut suoritukset samalla tavalla Aktiviteetissa ja Pikavalikossa ja avaa ne saman kirjatun vaiheen kautta.

## Mitkä ohittavat salatut suoritukset

Kaikki muu suoritusten sisältöä lukeva jättää salatut suoritukset pois ja kertoo, kuinka monta jätettiin pois:

| Lukija | Toiminta |
|--------|----------|
| Chat `get_workflow_run_history` (myös `heym_chat` MCP:n kautta) | Listaa suoritukset ilman salattuja, lisää `encrypted_runs_skipped`; kieltäytyy salatun suorituksen tiedoista |
| Chat `get_recent_executions` | Jättää salatut suoritukset pois, lisää `encrypted_runs_skipped` |
| [Heym-solmu](../nodes/heym-node.md) **Get Execution History** | Jättää salatut suoritukset pois `executions`-kohteesta, lisää `encrypted_skipped` |
| Suorituksen tila-URL ja MCP `heym_execution_status` | Palauttaa tulosteet vain suorituksen käynnistäneelle kutsujalle `status_token`-arvolla (MCP: `run_token`), jonka sen jonossa oleva vastaus palautti; kaikki muut saavat tilan arvolla `encrypted: true` ilman tulosteita |
| [Evals](../tabs/evals-tab.md) -esimerkkisyötteet | Käyttää uusinta suoritusta, joka ei ole salattu |
| Historianhaku | Täsmäyttää salattujen suoritusten workflowin nimen, tilan ja triggerin, ei koskaan niiden sisältöä |

Määrät ja kestot sisältävät edelleen salatut suoritukset, joten [Analytics](../tabs/analytics-tab.md), [Alerts](../tabs/alerts-tab.md) ja tilajakaumat pysyvät ennallaan. Keskeytettyä suoritusta jatkava työ, kuten [Human-in-the-Loop](./human-in-the-loop.md) -jatko tai [Board](../tabs/board-tab.md) -ketju, purkaa salauksen palvelimella jatkaakseen eikä koskaan näytä tietoja.

## Aiheeseen liittyvät

- [Suoritushistoria](./execution-history.md)
- [Audit Logging](./audit.md)
- [Turvallisuus](./security.md)
- [Workflow-analyysi](./workflow-analysis.md)
