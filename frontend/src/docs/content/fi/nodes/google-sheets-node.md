# Google Sheets

**Google Sheets** -solmu lukee, kirjoittaa ja hallinnoi tietoja Google Sheets -taulukoissa OAuth2:n kautta. Käytä sitä taulukoiden workflowjen automatisointiin – raporttien lukemiseen, tulosten kirjaamiseen, seurantataulukoiden päivittämiseen ja paljon muuhun.

## Yleiskatsaus

| Ominaisuus | Arvo |
|----------|-------|
| Syötteet | 1 |
| Tulosteet | 1 |
| Tunnistetiedot | Google Sheets (OAuth2) |
| Tuloste | `$nodeLabel.rows`, `$nodeLabel.total`, `$nodeLabel.updatedRange`, `$nodeLabel.updatedRows`, `$nodeLabel.sheets`, `$nodeLabel.success` |

## Parametrit

| Parametri | Tyyppi | Kuvaus |
|-----------|------|-------------|
| `credentialId` | UUID | Google Sheets -tunnistetiedot kohdasta [Tunnistetiedot](../tabs/credentials-tab.md) |
| `gsOperation` | string | Toiminto: `readRange`, `appendRows`, `updateRange`, `clearRange`, `getSheetInfo` |
| `gsSpreadsheetId` | expression | Taulukon ID tai koko Google Sheets -URL |
| `gsSheetName` | expression | Välilehden nimi (esim. `Sheet1`). Ei vaadita `getSheetInfo`-toiminnossa. |
| `gsStartRow` | expression | `readRange`-toiminnolle: 1-pohjainen ensimmäinen datarivi (kun `gsHasHeader` on käytössä, rivi 1 on otsikkorivi). |
| `gsMaxRows` | expression | `readRange`-toiminnolle: datarivien enimmäismäärä (0 = kaikki). |
| `gsHasHeader` | boolean | `readRange`-toiminnolle: käsittele rivi 1 sarakeniminä, kun arvo on tosi. |
| `gsUpdateRow` | expression | Vain `updateRange`-toiminnolle: 1-pohjainen päivitettävä taulukkorivi (sarakkeet A–Z); jos arvoa ei ole asetettu, käytetään `gsStartRow`-arvoa. Ei batchUpdate – yksi values API PUT. |
| `gsKeepHeader` | boolean | Vain `clearRange`-toiminnolle: kun arvo on tosi, rivi 1 säilytetään ja sen alla olevat datarivit tyhjennetään (sarakkeet A–Z). |
| `gsAppendPlacement` | `append` \| `prepend` | Vain `appendRows`-toiminnolle: **Bottom** lisää viimeisen datarivin jälkeen; **Top** lisää uudet rivit suoraan rivin 1 alle (siirtää dataa alaspäin). |
| `gsValuesInputMode` | `raw` \| `selective` | `appendRows` / `updateRange`-toiminnoille: **Raw** = täysi JSON-taulukko; **Selective** = yksi taulukkorivi, vain sarakekentät (ei A1-tunnisteita). |
| `gsValuesSelectiveCols` | string | Selective-tila: sarakkeiden määrä (A–Z). |
| `gsValues` | expression | Arvojen JSON 2D-taulukko (esim. `[["Name","Age"],["Alice",30]]`). Vaaditaan `appendRows`- ja `updateRange`-toiminnoille. Jokainen solu ratkaistaan erikseen, joten lainausmerkkejä tai rivinvaihtoja sisältävä arvo, kuten sähköpostin runko, kirjoitetaan sellaisenaan. |

## Taulukon ID

Kenttä `gsSpreadsheetId` hyväksyy joko **pelkän ID:n** (pitkä aakkosnumeerinen merkkijono Google Sheets -URL-osoitteen `/d/` ja `/edit` välissä) tai **koko URL-osoitteen** – Heym poimii ID:n automaattisesti.

## Tunnistetietojen määritys

Google Sheets käyttää **OAuth2 "Bring Your Own App"** -mallia. Anna omat Google Cloud OAuth2 -tunnistetietosi.

**Taustajärjestelmän määritys:** Aseta **`FRONTEND_URL`** Heymin taustajärjestelmässä sovelluksen julkiseksi URL-osoitteeksi (osoite, jonka käyttäjät kirjoittavat selaimeen), esim. `https://your-heym-domain`. OAuth-uudelleenohjauksen URI on aina `{FRONTEND_URL}/api/credentials/google-sheets/oauth/callback` – se johdetaan vain tästä asetuksesta, ei pyyntöotsikoista.

1. Siirry [Google Cloud Console](https://console.cloud.google.com) → **APIs & Services** → **Enable APIs** → ota käyttöön **Google Sheets API**.
2. Siirry kohtaan **Credentials** → **Create Credentials** → **OAuth client ID** → valitse **Web application**.
3. Lisää **Authorized redirect URIs** -kohtaan täsmälleen: `{your FRONTEND_URL}/api/credentials/google-sheets/oauth/callback` (esimerkiksi `https://your-heym-domain/api/credentials/google-sheets/oauth/callback`).
4. Kopioi **Client ID** ja **Client Secret**.
5. Heym Dashboardissa → **Tunnistetiedot** → **New** → valitse **Google Sheets (OAuth2)**.
6. Anna Client ID, Client Secret ja nimi ja napsauta sitten **Connect** viimeistelläksesi OAuth2-suostumuksen selaimen ponnahdusikkunassa.

Tokenit päivittyvät automaattisesti taustalla – manuaalista tokenien hallintaa ei tarvita.

## Toiminnot

| Toiminto | Pakolliset kentät | Kuvaus |
|-----------|-----------------|-------------|
| `readRange` | gsSpreadsheetId, gsSheetName, gsStartRow, gsMaxRows, gsHasHeader | Lue solujen arvot (A–Z) |
| `appendRows` | gsSpreadsheetId, gsSheetName, gsValues | Lisää rivit alaosaan (`gsAppendPlacement` append) tai rivin 1 alle (`prepend`) |
| `updateRange` | gsSpreadsheetId, gsSheetName, gsUpdateRow, gsValues | Kirjoita rivi(t) uudelleen alkaen `gsUpdateRow`-rivistä (A–Z); monirivinen JSON kirjoittaa peräkkäiset rivit |
| `clearRange` | gsSpreadsheetId, gsSheetName | Tyhjennä kaikki arvot sarakkeista A–Z välilehdeltä; valinnainen `gsKeepHeader` säilyttää ensimmäisen rivin |
| `getSheetInfo` | gsSpreadsheetId | Hae välilehtien luettelo |

## Tulosteviite

| Toiminto | Tulostekenttä | Tyyppi | Kuvaus |
|-----------|-------------|------|-------------|
| `readRange` | `.rows` | array | Rivioliot: sarakeavaimet (otsikkonimet tai A, B, …) sekä **`rowIndex`** (1-pohjainen taulukkorivi). Kun otsikkorivi on käytössä, jokainen otsikko sisältää oman sarakkeensa solun (toistuva otsikko viimeisimmän sellaisen sarakkeen, tyhjät otsikot avaimen `""`), ja `rowIndex`-kentän jälkeen solut, joita mikään otsikko ei sisällä (jokainen tyhjällä otsikolla varustettu sarake, joka säilyttää myös avaimen `""`; aiempi sarake, jolla on toistuva otsikko; sarake otsikkorivin lopun jälkeen) avaimenaan sarakkeen kirjain tai `C_2`, kun kyseinen avain on jo varattu |
| `readRange` | `.total` | number | Palautettujen datarivien määrä |
| `appendRows` | `.updatedRange` | string | Kirjoitettu alue |
| `appendRows` | `.updatedRows` | number | Lisättyjen rivien määrä |
| `appendRows` | `.updatedCells` | number | Päivitettyjen solujen määrä (kun `gsAppendPlacement` on `prepend`) |
| `updateRange` | `.updatedRange` | string | Kirjoitettu alue |
| `updateRange` | `.updatedCells` | number | Päivitettyjen solujen määrä |
| `clearRange` | `.clearedRange` | string | Tyhjennetty alue |
| `getSheetInfo` | `.sheets` | array | Luettelo välilehtien objekteista: `{title, sheetId, index}` (välilehden otsikkoon pääsee käsiksi polulla `.sheets[i].title`) |

Kaikki toiminnot sisältävät tulosteessa `success: true`.

## Esimerkki – Lue alue

```json
{
  "type": "googleSheets",
  "data": {
    "label": "readReport",
    "credentialId": "google-sheets-credential-uuid",
    "gsOperation": "readRange",
    "gsSpreadsheetId": "1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgVE2upms",
    "gsSheetName": "Sheet1",
    "gsStartRow": "1",
    "gsMaxRows": "100",
    "gsHasHeader": true
  }
}
```

Tulosteen käyttö: `$readReport.rows[0]` (ensimmäinen datariviolio), `$readReport.rows[0].Name` (sarake otsikon mukaan), `$readReport.rows[0].rowIndex` (1-pohjainen taulukkorivi).

## Esimerkki – Lisää rivi syötteestä

```json
{
  "type": "googleSheets",
  "data": {
    "label": "logEntry",
    "credentialId": "google-sheets-credential-uuid",
    "gsOperation": "appendRows",
    "gsSpreadsheetId": "$input.spreadsheetUrl",
    "gsSheetName": "Log",
    "gsValues": "[[\"$input.name\", \"$input.email\", \"$input.timestamp\"]]"
  }
}
```

Tulosteen käyttö: `$logEntry.updatedRange` (kirjoitettu alue), `$logEntry.updatedRows` (lisättyjen rivien määrä).

## Aiheeseen liittyvää

- [Solmutyypit](../reference/node-types.md) – Yleiskatsaus kaikista solmutyypeistä
- [Tunnistetiedot-välilehti](../tabs/credentials-tab.md) – Lisää Google Sheets OAuth2 -tunnistetiedot
- [Kolmannen osapuolen integraatiot](../reference/integrations.md#google-sheets-oauth2) – Google Sheets -tunnistetietojen määritys
- [Google Sheets Trigger](./google-sheets-trigger-node.md): käynnistä workflow, kun rivi muuttuu
