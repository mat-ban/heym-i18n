# Google Sheets

Čvor **Google Sheets** čita, piše i upravlja podacima u Google Sheets proračunskim tablicama putem OAuth2. Koristite ga za automatizaciju workflowa proračunskih tablica — čitanje izvještaja, bilježenje rezultata, ažuriranje praćenja i još mnogo toga.

## Pregled

| Svojstvo | Vrijednost |
|----------|------------|
| Ulazi | 1 |
| Izlazi | 1 |
| Vjerodajnice | Google Sheets (OAuth2) |
| Izlaz | `$nodeLabel.rows`, `$nodeLabel.total`, `$nodeLabel.updatedRange`, `$nodeLabel.updatedRows`, `$nodeLabel.sheets`, `$nodeLabel.success` |

## Parametri

| Parametar | Tip | Opis |
|-----------|------|------|
| `credentialId` | UUID | Google Sheets vjerodajnice iz [Vjerodajnice](../tabs/credentials-tab.md) |
| `gsOperation` | string | Operacija: `readRange`, `appendRows`, `updateRange`, `clearRange`, `getSheetInfo` |
| `gsSpreadsheetId` | izraz | ID proračunske tablice ili puna Google Sheets URL adresa |
| `gsSheetName` | izraz | Ime kartice lista (npr. `Sheet1`). Nije obavezno za `getSheetInfo`. |
| `gsStartRow` | izraz | Za `readRange`: prvi red podataka (1-baziran; uz `gsHasHeader`, red 1 je zaglavlje). |
| `gsMaxRows` | izraz | Za `readRange`: maksimalan broj redova podataka (0 = svi). |
| `gsHasHeader` | boolean | Za `readRange`: tretirajte red 1 kao nazive stupaca kada je istina. |
| `gsUpdateRow` | izraz | Samo za `updateRange`: 1-bazirani redni broj lista koji se ažurira (stupci A–Z); ako nije postavljen, koristi se `gsStartRow`. Nije batchUpdate — jedan values API PUT. |
| `gsKeepHeader` | boolean | Samo za `clearRange`: kada je istina, red 1 se zadržava, a podaci ispod se brišu (stupci A–Z). |
| `gsAppendPlacement` | `append` \| `prepend` | Samo za `appendRows`: **Dno** dodaje nakon posljednjeg reda s podacima; **Vrh** umetne nove redove izravno ispod reda 1 (pomakne podatke prema dolje). |
| `gsValuesInputMode` | `raw` \| `selective` | Za `appendRows` / `updateRange`: **Raw** = puni JSON niz; **Selective** = jedan red lista, samo polja stupaca (bez A1 oznaka). |
| `gsValuesSelectiveCols` | string | Selektivni način: broj stupaca (A–Z). |
| `gsValues` | izraz | JSON 2D niz vrijednosti (npr. `[["Name","Age"],["Alice",30]]`). Obavezno za `appendRows`, `updateRange`. Svaka ćelija razrješava se zasebno, pa se vrijednost s navodnicima ili prijelomima redaka, poput tijela e-pošte, zapisuje onakvom kakva jest. |

## ID proračunske tablice

Polje `gsSpreadsheetId` prihvaća ili **goli ID** (dugi alfanumerički niz između `/d/` i `/edit` u Google Sheets URL-u) ili **punu URL adresu** — Heym automatski izvlači ID.

## Postavljanje vjerodajnica

Google Sheets koristi model **OAuth2 "Bring Your Own App"**. Vi pružate svoje vlastite Google Cloud OAuth2 vjerodajnice.

**Konfiguracija backenda:** Postavite **`FRONTEND_URL`** na Heym backendu na javnu URL adresu aplikacije (adresu koju korisnici upisuju u preglednik), npr. `https://your-heym-domain`. OAuth preusmjerena URI je uvijek `{FRONTEND_URL}/api/credentials/google-sheets/oauth/callback` — ona se izvodi samo iz ove postavke, a ne iz zaglavlja zahtjeva.

1. Idite na [Google Cloud Console](https://console.cloud.google.com) → **APIs & Services** → **Enable APIs** → omogućite **Google Sheets API**.
2. Idite na **Credentials** → **Create Credentials** → **OAuth client ID** → odaberite **Web application**.
3. Pod **Authorized redirect URIs**, dodajte točno: `{your FRONTEND_URL}/api/credentials/google-sheets/oauth/callback` (na primjer `https://your-heym-domain/api/credentials/google-sheets/oauth/callback`).
4. Kopirajte **Client ID** i **Client Secret**.
5. U Heym Dashboard → **Credentials** → **New** → odaberite **Google Sheets (OAuth2)**.
6. Unesite Client ID, Client Secret i ime, zatim kliknite **Connect** za dovršetak OAuth2 pristanka u skočnom prozoru preglednika.

Tokeni se automatski osvježavaju u pozadini — nije potrebna ručna uprava tokenima.

## Operacije

| Operacija | Obavezna polja | Opis |
|-----------|----------------|------|
| `readRange` | gsSpreadsheetId, gsSheetName, gsStartRow, gsMaxRows, gsHasHeader | Čitanje vrijednosti ćelija (A–Z) |
| `appendRows` | gsSpreadsheetId, gsSheetName, gsValues | Dodavanje redova na dno (`gsAppendPlacement` append) ili ispod reda 1 (`prepend`) |
| `updateRange` | gsSpreadsheetId, gsSheetName, gsUpdateRow, gsValues | Presnimavanje reda/redova počevši od `gsUpdateRow` (A–Z); višeredni JSON zapisuje uzastopne redove |
| `clearRange` | gsSpreadsheetId, gsSheetName | Brisanje svih vrijednosti u stupcima A–Z za karticu; neobavezni `gsKeepHeader` zadržava prvi red |
| `getSheetInfo` | gsSpreadsheetId | Dohvat popisa kartica lista |

## Referenca izlaza

| Operacija | Izlazno polje | Tip | Opis |
|-----------|---------------|-----|------|
| `readRange` | `.rows` | niz | Objekti redaka: ključevi stupaca (nazivi zaglavlja ili A, B, …) plus **`rowIndex`** (1-bazirani red lista). Uz red zaglavlja svaki naslov drži ćeliju svog stupca (kod ponovljenog naslova posljednji takav stupac, prazni naslovi ključ `""`), zatim, nakon `rowIndex`, ćelije koje ne drži nijedan naslov (svaki stupac s praznim naslovom, koji također zadržava `""`; raniji stupac s ponovljenim naslovom; stupac nakon kraja retka zaglavlja) s ključem slova stupca, ili `C_2` kada je taj ključ zauzet |
| `readRange` | `.total` | broj | Broj vraćenih redova podataka |
| `appendRows` | `.updatedRange` | string | Raspon koji je zapisan |
| `appendRows` | `.updatedRows` | broj | Broj dodanih redova |
| `appendRows` | `.updatedCells` | broj | Broj ažuriranih ćelija (kada je `gsAppendPlacement` `prepend`) |
| `updateRange` | `.updatedRange` | string | Raspon koji je zapisan |
| `updateRange` | `.updatedCells` | broj | Broj ažuriranih ćelija |
| `clearRange` | `.clearedRange` | string | Raspon koji je očišćen |
| `getSheetInfo` | `.sheets` | niz | Popis objekata kartica lista: `{title, sheetId, index}` (pristup naslovu kartice putem `.sheets[i].title`) |

Sve operacije uključuju `success: true` u izlazu.

## Primjer – Čitanje raspona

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

Pristup izlazu: `$readReport.rows[0]` (objekt prvog reda podataka), `$readReport.rows[0].Name` (stupac prema zaglavlju), `$readReport.rows[0].rowIndex` (1-bazirani red lista).

## Primjer – Dodavanje retka iz ulaza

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

Pristup izlazu: `$logEntry.updatedRange` (raspon koji je zapisan), `$logEntry.updatedRows` (broj dodanih redova).

## Povezano

- [Tipovi čvorova](../reference/node-types.md) – Pregled svih tipova čvorova
- [Zaslon Vjerodajnica](../tabs/credentials-tab.md) – Dodavanje Google Sheets OAuth2 vjerodajnice
- [Integracije trećih strana](../reference/integrations.md#google-sheets-oauth2) – Postavljanje Google Sheets vjerodajnice
- [Google Sheets Trigger](./google-sheets-trigger-node.md): pokrenite workflow kada se red promijeni
