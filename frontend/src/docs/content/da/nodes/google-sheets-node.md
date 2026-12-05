# Google Sheets

**Google Sheets**-noden læser, skriver og administrerer data i Google Sheets-regneark via OAuth2. Brug den til at automatisere regnearksworkflows – læse rapporter, logge resultater, opdatere trackere og meget mere.

## Oversigt

| Egenskab | Værdi |
|----------|-------|
| Inputs | 1 |
| Outputs | 1 |
| Legitimationsoplysning | Google Sheets (OAuth2) |
| Output | `$nodeLabel.rows`, `$nodeLabel.total`, `$nodeLabel.updatedRange`, `$nodeLabel.updatedRows`, `$nodeLabel.sheets`, `$nodeLabel.success` |

## Parametre

| Parameter | Type | Beskrivelse |
|-----------|------|-------------|
| `credentialId` | UUID | Google Sheets-legitimationsoplysning fra [Legitimationsoplysninger](../tabs/credentials-tab.md) |
| `gsOperation` | string | Handling: `readRange`, `appendRows`, `updateRange`, `clearRange`, `getSheetInfo` |
| `gsSpreadsheetId` | expression | Regnearkets ID eller fuld Google Sheets-URL |
| `gsSheetName` | expression | Navn på regnearksfanen (f.eks. `Sheet1`). Kræves ikke for `getSheetInfo`. |
| `gsStartRow` | expression | For `readRange`: første datarække, 1-baseret (med `gsHasHeader` er række 1 overskriften). |
| `gsMaxRows` | expression | For `readRange`: maksimalt antal datarækker (0 = alle). |
| `gsHasHeader` | boolean | For `readRange`: behandl række 1 som kolonnenavne, når sand. |
| `gsUpdateRow` | expression | Kun for `updateRange`: 1-baseret regnearksrækkenummer, der skal opdateres (kolonner A–Z); hvis den ikke er angivet, bruges `gsStartRow`. Ikke batchUpdate – ét values API PUT. |
| `gsKeepHeader` | boolean | Kun for `clearRange`: når sand beholdes række 1, og datarækkerne nedenunder ryddes (kolonner A–Z). |
| `gsAppendPlacement` | `append` \| `prepend` | Kun for `appendRows`: **Bund** tilføjer efter den sidste række med data; **Top** indsætter nye rækker direkte under række 1 (skubber data nedad). |
| `gsValuesInputMode` | `raw` \| `selective` | For `appendRows` / `updateRange`: **Raw** = hele JSON-arrayet; **Selective** = én regnearksrække, kun kolonnefelter (ingen A1-labels). |
| `gsValuesSelectiveCols` | string | Selektiv tilstand: antal kolonner (A–Z). |
| `gsValues` | expression | JSON 2D-array af værdier (f.eks. `[["Name","Age"],["Alice",30]]`). Påkravet for `appendRows`, `updateRange`. Hver celle opløses separat, så en værdi med anførselstegn eller linjeskift, såsom en e-mailtekst, skrives som den er. |

## Regnearkets ID

Feltet `gsSpreadsheetId` accepterer enten det **bare ID** (den lange alfanumeriske streng mellem `/d/` og `/edit` i en Google Sheets-URL) eller den **fulde URL** – Heym udtrækker ID'et automatisk.

## Opsætning af legitimationsoplysning

Google Sheets bruger modellen **OAuth2 "Bring Your Own App"**. Du leverer dine egne Google Cloud OAuth2-legitimationsoplysninger.

**Backend-konfiguration:** Sæt **`FRONTEND_URL`** på Heym-backenden til appens offentlige URL (den adresse, brugerne skriver i browseren), f.eks. `https://your-heym-domain`. OAuth-omdirigerings-URI'en er altid `{FRONTEND_URL}/api/credentials/google-sheets/oauth/callback` – den udledes kun fra denne indstilling, ikke fra anmodningsheadere.

1. Gå til [Google Cloud Console](https://console.cloud.google.com) → **APIs & Services** → **Enable APIs** → aktivér **Google Sheets API**.
2. Gå til **Credentials** → **Create Credentials** → **OAuth client ID** → vælg **Web application**.
3. Under **Authorized redirect URIs** tilføjer du præcis: `{your FRONTEND_URL}/api/credentials/google-sheets/oauth/callback` (for eksempel `https://your-heym-domain/api/credentials/google-sheets/oauth/callback`).
4. Kopier **Client ID** og **Client Secret**.
5. I Heym Dashboard → **Legitimationsoplysninger** → **Ny** → vælg **Google Sheets (OAuth2)**.
6. Indtast Client ID, Client Secret og et navn, og klik derefter på **Forbind** for at fuldføre OAuth2-samtykket i en browserpopup.

Tokens fornyes automatisk i baggrunden – ingen manuel tokenhåndtering påkrævet.

## Handlinger

| Handling | Obligatoriske felter | Beskrivelse |
|-----------|-----------------|-------------|
| `readRange` | gsSpreadsheetId, gsSheetName, gsStartRow, gsMaxRows, gsHasHeader | Læs celleværdier (A–Z) |
| `appendRows` | gsSpreadsheetId, gsSheetName, gsValues | Tilføj rækker i bunden (`gsAppendPlacement` append) eller under række 1 (`prepend`) |
| `updateRange` | gsSpreadsheetId, gsSheetName, gsUpdateRow, gsValues | Overskriv række(r) med start ved `gsUpdateRow` (A–Z); JSON med flere rækker skriver på hinanden følgende rækker |
| `clearRange` | gsSpreadsheetId, gsSheetName | Ryd alle værdier i kolonnerne A–Z for fanen; valgfri `gsKeepHeader` beholder den første række |
| `getSheetInfo` | gsSpreadsheetId | Hent listen over regnearkets faner |

## Outputreference

| Handling | Outputfelt | Type | Beskrivelse |
|-----------|-------------|------|-------------|
| `readRange` | `.rows` | array | Rækkeobjekter: kolonnenøgler (overskriftsnavne eller A, B, …) plus **`rowIndex`** (1-baseret regnearksrække). Med en overskriftsrække indeholder hver titel sin kolonnes celle (en gentaget titel den sidste sådanne kolonne, tomme titler nøglen `""`), derefter, efter `rowIndex`, de celler, som ingen titel rummer (hver kolonne med tom titel, som også beholder `""`; en tidligere kolonne med gentaget titel; en kolonne forbi overskriftsrækkens slutning) med nøgle efter kolonnebogstavet, eller `C_2`, når den nøgle er taget |
| `readRange` | `.total` | number | Antal returnerede datarækker |
| `appendRows` | `.updatedRange` | string | Skrevet område |
| `appendRows` | `.updatedRows` | number | Antal tilføjede rækker |
| `appendRows` | `.updatedCells` | number | Antal opdaterede celler (når `gsAppendPlacement` er `prepend`) |
| `updateRange` | `.updatedRange` | string | Skrevet område |
| `updateRange` | `.updatedCells` | number | Antal opdaterede celler |
| `clearRange` | `.clearedRange` | string | Område, der blev ryddet |
| `getSheetInfo` | `.sheets` | array | Liste over faneobjekter: `{title, sheetId, index}` (få adgang til en fanes titel via `.sheets[i].title`) |

Alle handlinger inkluderer `success: true` i outputtet.

## Eksempel – Læs et område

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

Adgang til output: `$readReport.rows[0]` (første datarækkeobjekt), `$readReport.rows[0].Name` (kolonne via overskrift), `$readReport.rows[0].rowIndex` (1-baseret regnearksrække).

## Eksempel – Tilføj en række fra input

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

Adgang til output: `$logEntry.updatedRange` (skrevet område), `$logEntry.updatedRows` (antal tilføjede rækker).

## Relateret

- [Nodetyper](../reference/node-types.md) – Oversigt over alle nodetyper
- [Fanen Legitimationsoplysninger](../tabs/credentials-tab.md) – Tilføj Google Sheets OAuth2-legitimationsoplysning
- [Tredjepartsintegrationer](../reference/integrations.md#google-sheets-oauth2) – Opsætning af Google Sheets-legitimationsoplysning
- [Google Sheets Trigger](./google-sheets-trigger-node.md): start et workflow, når en række ændres
