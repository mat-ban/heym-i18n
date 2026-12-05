# Google Sheets

Vozlišče **Google Sheets** bere, piše in upravlja podatke v preglednicah Google Sheets prek OAuth2. Uporabite ga za avtomatizacijo delovnih tokov preglednic — branje poročil, beleženje rezultatov, posodabljanje sledilnikov in še več.

## Pregled

| Lastnost | Vrednost |
|----------|-------|
| Vhodi | 1 |
| Izhodi | 1 |
| Poverilnica | Google Sheets (OAuth2) |
| Izhod | `$nodeLabel.rows`, `$nodeLabel.total`, `$nodeLabel.updatedRange`, `$nodeLabel.updatedRows`, `$nodeLabel.sheets`, `$nodeLabel.success` |

## Parametri

| Parameter | Tip | Opis |
|-----------|-----|------|
| `credentialId` | UUID | Poverilnica Google Sheets iz [Poverilnic](../tabs/credentials-tab.md) |
| `gsOperation` | niz | Operacija: `readRange`, `appendRows`, `updateRange`, `clearRange`, `getSheetInfo` |
| `gsSpreadsheetId` | izraz | ID preglednice ali polna URL povezava Google Sheets |
| `gsSheetName` | izraz | Ime zavihka preglednice (npr. `Sheet1`). Ni potrebno za `getSheetInfo`. |
| `gsStartRow` | izraz | Za `readRange`: prva podatkovna vrstica, šteto od 1 (z `gsHasHeader` je vrstica 1 glava). |
| `gsMaxRows` | izraz | Za `readRange`: največje število podatkovnih vrstic (0 = vse). |
| `gsHasHeader` | boolean | Za `readRange`: vrstico 1 obravnavaj kot imena stolpcev, ko je resnična. |
| `gsUpdateRow` | izraz | Samo za `updateRange`: številka vrstice preglednice, šteto od 1, za posodobitev (stolpci A–Z); če ni nastavljena, se uporabi `gsStartRow`. Ni batchUpdate — en API PUT za vrednosti. |
| `gsKeepHeader` | boolean | Samo za `clearRange`: ko je resnična, se vrstica 1 obdrži, podatkovne vrstice spodaj pa se izbrišejo (stolpci A–Z). |
| `gsAppendPlacement` | `append` \| `prepend` | Samo za `appendRows`: **Dno** doda za zadnjo vrstico s podatki; **Vrh** vstavi nove vrstice neposredno pod vrstico 1 (premakne podatke navzdol). |
| `gsValuesInputMode` | `raw` \| `selective` | Za `appendRows` / `updateRange`: **Raw** = celoten JSON niz; **Selective** = ena vrstica preglednice, samo polja stolpcev (brez oznak A1). |
| `gsValuesSelectiveCols` | niz | Selektivni način: število stolpcev (A–Z). |
| `gsValues` | izraz | JSON 2D niz vrednosti (npr. `[["Name","Age"],["Alice",30]]`). Obvezno za `appendRows`, `updateRange`. Vsaka celica se razreši posebej, zato se vrednost z narekovaji ali prelomi vrstic, na primer telo e-pošte, zapiše takšna, kot je. |

## ID preglednice

Polje `gsSpreadsheetId` sprejema bodisi **goli ID** (dolgo alfanumerično zaporedje med `/d/` in `/edit` v URL-ju Google Sheets) bodisi **polno URL povezavo** — Heym ID izlušči samodejno.

## Nastavitev poverilnice

Google Sheets uporablja model **OAuth2 "Bring Your Own App"**. Sami zagotovite svoje poverilnice Google Cloud OAuth2.

**Konfiguracija ozadja:** Na Heym ozadju nastavite **`FRONTEND_URL`** na javni URL aplikacije (naslov, ki ga uporabniki vpišejo v brskalnik), npr. `https://your-heym-domain`. URI za preusmeritev OAuth je vedno `{FRONTEND_URL}/api/credentials/google-sheets/oauth/callback` — izpelje se samo iz te nastavitve, ne iz glav zahtevkov.

1. Pojdite na [Google Cloud Console](https://console.cloud.google.com) → **APIs & Services** → **Enable APIs** → omogočite **Google Sheets API**.
2. Pojdite na **Credentials** → **Create Credentials** → **OAuth client ID** → izberite **Web application**.
3. Pod **Authorized redirect URIs** dodajte natančno: `{your FRONTEND_URL}/api/credentials/google-sheets/oauth/callback` (na primer `https://your-heym-domain/api/credentials/google-sheets/oauth/callback`).
4. Kopirajte **Client ID** in **Client Secret**.
5. V Heym Dashboard → **Poverilnice** → **Novo** → izberite **Google Sheets (OAuth2)**.
6. Vnesite Client ID, Client Secret in ime, nato kliknite **Poveži**, da dokončate soglasje OAuth2 v pojavnem oknu brskalnika.

Žetoni se samodejno osvežujejo v ozadju — ročno upravljanje žetonov ni potrebno.

## Operacije

| Operacija | Obvezna polja | Opis |
|-----------|-----------------|-------------|
| `readRange` | gsSpreadsheetId, gsSheetName, gsStartRow, gsMaxRows, gsHasHeader | Preberite vrednosti celic (A–Z) |
| `appendRows` | gsSpreadsheetId, gsSheetName, gsValues | Dodajte vrstice na dno (`gsAppendPlacement` append) ali pod vrstico 1 (`prepend`) |
| `updateRange` | gsSpreadsheetId, gsSheetName, gsUpdateRow, gsValues | Prepišite vrstico(e), začenši pri `gsUpdateRow` (A–Z); večvrstični JSON zapiše zaporedne vrstice |
| `clearRange` | gsSpreadsheetId, gsSheetName | Izbrišite vse vrednosti v stolpcih A–Z za zavihek; neobvezni `gsKeepHeader` obdrži prvo vrstico |
| `getSheetInfo` | gsSpreadsheetId | Pridobite seznam zavihkov preglednice |

## Referenca izhoda

| Operacija | Izhodno polje | Tip | Opis |
|-----------|-------------|------|-------------|
| `readRange` | `.rows` | tabela | Objekti vrstic: ključi stolpcev (imena glav ali A, B, …) plus **`rowIndex`** (vrstica preglednice, šteto od 1). Z vrstico glave vsak naslov vsebuje celico svojega stolpca (ponovljeni naslov dobi zadnji tak stolpec, prazni naslovi ključ `""`), za `rowIndex` pa sledijo celice, ki jih noben naslov ne vsebuje (vsak stolpec s praznim naslovom, ki ohrani tudi `""`; prejšnji stolpec s ponovljenim naslovom; stolpec za koncem vrstice glave), s ključem po črki stolpca ali `C_2`, ko je ta ključ zaseden |
| `readRange` | `.total` | število | Število vrnjenih podatkovnih vrstic |
| `appendRows` | `.updatedRange` | niz | Zapisani obseg |
| `appendRows` | `.updatedRows` | število | Število dodanih vrstic |
| `appendRows` | `.updatedCells` | število | Število posodobljenih celic (ko je `gsAppendPlacement` enak `prepend`) |
| `updateRange` | `.updatedRange` | niz | Zapisani obseg |
| `updateRange` | `.updatedCells` | število | Število posodobljenih celic |
| `clearRange` | `.clearedRange` | niz | Obseg, ki je bil izbrisan |
| `getSheetInfo` | `.sheets` | tabela | Seznam objektov zavihkov preglednice: `{title, sheetId, index}` (do naslova zavihka dostopate prek `.sheets[i].title`) |

Vse operacije v izhodu vključujejo `success: true`.

## Primer – Branje obsega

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

Dostop do izhoda: `$readReport.rows[0]` (prvi objekt podatkovne vrstice), `$readReport.rows[0].Name` (stolpec po glavi), `$readReport.rows[0].rowIndex` (vrstica na listu, šteto od 1).

## Primer – Dodajanje vrstice iz vnosa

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

Dostop do izhoda: `$logEntry.updatedRange` (zapisani obseg), `$logEntry.updatedRows` (število dodanih vrstic).

## Sorodno

- [Vrste vozlišč](../reference/node-types.md) – Pregled vseh vrst vozlišč
- [Zavihek Poverilnice](../tabs/credentials-tab.md) – Dodajanje Google Sheets OAuth2 poverilnice
- [Integracije tretjih oseb](../reference/integrations.md#google-sheets-oauth2) – Nastavitev Google Sheets poverilnice
- [Google Sheets Trigger](./google-sheets-trigger-node.md): zaženite workflow, ko se vrstica spremeni
