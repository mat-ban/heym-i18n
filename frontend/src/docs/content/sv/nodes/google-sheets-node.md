# Google Sheets

**Google Sheets**-noden läser, skriver och hanterar data i Google Sheets-kalkylblad via OAuth2. Använd den för att automatisera kalkylbladsarbetsflöden – läsa rapporter, logga resultat, uppdatera spårare och mer.

## Översikt

| Egenskap | Värde |
|----------|-------|
| Ingångar | 1 |
| Utgångar | 1 |
| Autentiseringsuppgift | Google Sheets (OAuth2) |
| Utdata | `$nodeLabel.rows`, `$nodeLabel.total`, `$nodeLabel.updatedRange`, `$nodeLabel.updatedRows`, `$nodeLabel.sheets`, `$nodeLabel.success` |

## Parametrar

| Parameter | Typ | Beskrivning |
|-----------|------|-------------|
| `credentialId` | UUID | Google Sheets-autentiseringsuppgift från [Autentiseringsuppgifter](../tabs/credentials-tab.md) |
| `gsOperation` | string | Åtgärd: `readRange`, `appendRows`, `updateRange`, `clearRange`, `getSheetInfo` |
| `gsSpreadsheetId` | expression | Kalkylbladets ID eller fullständig Google Sheets-URL |
| `gsSheetName` | expression | Fliknamn i kalkylbladet (t.ex. `Sheet1`). Krävs inte för `getSheetInfo`. |
| `gsStartRow` | expression | För `readRange`: första dataraden, 1-baserad (med `gsHasHeader` är rad 1 rubriken). |
| `gsMaxRows` | expression | För `readRange`: högsta antal datarader (0 = alla). |
| `gsHasHeader` | boolean | För `readRange`: behandla rad 1 som kolumnnamn när sant. |
| `gsUpdateRow` | expression | Endast för `updateRange`: 1-baserat kalkylbladsradnummer att uppdatera (kolumner A–Z); om det inte är angivet används `gsStartRow`. Inte batchUpdate – en values API PUT. |
| `gsKeepHeader` | boolean | Endast för `clearRange`: när sant behålls rad 1 och dataraderna under rensas (kolumner A–Z). |
| `gsAppendPlacement` | `append` \| `prepend` | Endast för `appendRows`: **Botten** lägger till efter sista raden med data; **Toppen** infogar nya rader direkt under rad 1 (flyttar data nedåt). |
| `gsValuesInputMode` | `raw` \| `selective` | För `appendRows` / `updateRange`: **Raw** = hela JSON-arrayen; **Selective** = en kalkylbladsrad, endast kolumnfält (inga A1-etiketter). |
| `gsValuesSelectiveCols` | string | Selektivt läge: antal kolumner (A–Z). |
| `gsValues` | expression | JSON 2D-array med värden (t.ex. `[["Name","Age"],["Alice",30]]`). Krävs för `appendRows`, `updateRange`. Varje cell löses separat, så ett värde med citattecken eller radbrytningar, som en e-posttext, skrivs som det är. |

## Kalkylblads-ID

Fältet `gsSpreadsheetId` accepterar antingen ett **bart ID** (den långa alfanumeriska strängen mellan `/d/` och `/edit` i en Google Sheets-URL) eller en **fullständig URL** – Heym extraherar ID:t automatiskt.

## Konfigurera autentiseringsuppgift

Google Sheets använder modellen **OAuth2 "Bring Your Own App"**. Du tillhandahåller dina egna Google Cloud OAuth2-autentiseringsuppgifter.

**Serverkonfiguration:** Ställ in **`FRONTEND_URL`** på Heym-servern till appens offentliga URL (adressen användarna skriver i webbläsaren), t.ex. `https://your-heym-domain`. OAuth-omdirigerings-URI:n är alltid `{FRONTEND_URL}/api/credentials/google-sheets/oauth/callback` – den härleds endast från denna inställning, inte från begärandehuvuden.

1. Gå till [Google Cloud Console](https://console.cloud.google.com) → **APIs & Services** → **Enable APIs** → aktivera **Google Sheets API**.
2. Gå till **Credentials** → **Create Credentials** → **OAuth client ID** → välj **Web application**.
3. Under **Authorized redirect URIs** lägger du till exakt: `{your FRONTEND_URL}/api/credentials/google-sheets/oauth/callback` (till exempel `https://your-heym-domain/api/credentials/google-sheets/oauth/callback`).
4. Kopiera **Client ID** och **Client Secret**.
5. I Heym Dashboard → **Autentiseringsuppgifter** → **Ny** → välj **Google Sheets (OAuth2)**.
6. Ange Client ID, Client Secret och ett namn och klicka sedan på **Anslut** för att slutföra OAuth2-samtycket i en webbläsarpopup.

Token uppdateras automatiskt i bakgrunden – ingen manuell tokenhantering krävs.

## Åtgärder

| Åtgärd | Obligatoriska fält | Beskrivning |
|-----------|-----------------|-------------|
| `readRange` | gsSpreadsheetId, gsSheetName, gsStartRow, gsMaxRows, gsHasHeader | Läs cellvärden (A–Z) |
| `appendRows` | gsSpreadsheetId, gsSheetName, gsValues | Lägg till rader längst ned (`gsAppendPlacement` append) eller under rad 1 (`prepend`) |
| `updateRange` | gsSpreadsheetId, gsSheetName, gsUpdateRow, gsValues | Skriv över rad(er) med början vid `gsUpdateRow` (A–Z); flerrads-JSON skriver på varandra följande rader |
| `clearRange` | gsSpreadsheetId, gsSheetName | Rensa alla värden i kolumnerna A–Z för fliken; valfri `gsKeepHeader` behåller första raden |
| `getSheetInfo` | gsSpreadsheetId | Hämta lista över kalkylbladets flikar |

## Utdatareferens

| Åtgärd | Utdatafält | Typ | Beskrivning |
|-----------|-------------|------|-------------|
| `readRange` | `.rows` | array | Radobjekt: kolumnnycklar (rubriknamn eller A, B, …) plus **`rowIndex`** (1-baserad kalkylbladsrad). Med en rubrikrad innehåller varje rubrik sin kolumns cell (en upprepad rubrik den sista sådana kolumnen, tomma rubriker nyckeln `""`), därefter, efter `rowIndex`, de celler som ingen rubrik fångar (varje kolumn med tom rubrik, som också behåller `""`; en tidigare kolumn med upprepad rubrik; en kolumn bortom rubrikradens slut) med nyckel enligt kolumnbokstaven, eller `C_2` när den nyckeln är upptagen |
| `readRange` | `.total` | number | Antal returnerade datarader |
| `appendRows` | `.updatedRange` | string | Skrivet område |
| `appendRows` | `.updatedRows` | number | Antal tillagda rader |
| `appendRows` | `.updatedCells` | number | Antal uppdaterade celler (när `gsAppendPlacement` är `prepend`) |
| `updateRange` | `.updatedRange` | string | Skrivet område |
| `updateRange` | `.updatedCells` | number | Antal uppdaterade celler |
| `clearRange` | `.clearedRange` | string | Område som rensades |
| `getSheetInfo` | `.sheets` | array | Lista över flikobjekt i kalkylbladet: `{title, sheetId, index}` (nå en fliks titel via `.sheets[i].title`) |

Alla åtgärder inkluderar `success: true` i utdata.

## Exempel – Läsa ett område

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

Åtkomst till utdata: `$readReport.rows[0]` (första dataradsobjektet), `$readReport.rows[0].Name` (kolumn via rubrik), `$readReport.rows[0].rowIndex` (1-baserad kalkylbladsrad).

## Exempel – Lägga till en rad från indata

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

Åtkomst till utdata: `$logEntry.updatedRange` (skrivet område), `$logEntry.updatedRows` (antal tillagda rader).

## Relaterat

- [Nodtyper](../reference/node-types.md) – Översikt över alla nodtyper
- [Fliken Autentiseringsuppgifter](../tabs/credentials-tab.md) – Lägg till Google Sheets OAuth2-autentiseringsuppgift
- [Tredjepartsintegrationer](../reference/integrations.md#google-sheets-oauth2) – Konfigurera Google Sheets-autentiseringsuppgift
- [Google Sheets Trigger](./google-sheets-trigger-node.md): starta ett workflow när en rad ändras
