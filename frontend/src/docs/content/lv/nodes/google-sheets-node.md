# Google Sheets

**Google Sheets** mezgls lasa, raksta un pārvalda datus Google Sheets izklājlapās, izmantojot OAuth2. Izmantojiet to, lai automatizētu izklājlapu darbplūsmas — lasītu atskaites, reģistrētu rezultātus, atjauninātu izsekotājus un veiktu citus uzdevumus.

## Pārskats

| Īpašība | Vērtība |
|----------|-------|
| Ievades | 1 |
| Izvades | 1 |
| Akreditācijas dati | Google Sheets (OAuth2) |
| Izvade | `$nodeLabel.rows`, `$nodeLabel.total`, `$nodeLabel.updatedRange`, `$nodeLabel.updatedRows`, `$nodeLabel.sheets`, `$nodeLabel.success` |

## Parametri

| Parametrs | Tips | Apraksts |
|-----------|------|-------------|
| `credentialId` | UUID | Google Sheets akreditācijas dati no [Akreditācijas dati](../tabs/credentials-tab.md) |
| `gsOperation` | string | Darbība: `readRange`, `appendRows`, `updateRange`, `clearRange`, `getSheetInfo` |
| `gsSpreadsheetId` | expression | Izklājlapas ID vai pilns Google Sheets URL |
| `gsSheetName` | expression | Izklājlapas cilnes nosaukums (piem., `Sheet1`). Nav nepieciešams `getSheetInfo` darbībai. |
| `gsStartRow` | expression | Darbībai `readRange`: pirmā datu rinda (sākot no 1; ar `gsHasHeader` 1. rinda ir galvene). |
| `gsMaxRows` | expression | Darbībai `readRange`: maksimālais datu rindu skaits (0 = visas). |
| `gsHasHeader` | boolean | Darbībai `readRange`: ja true, 1. rinda tiek uzskatīta par kolonnu nosaukumiem. |
| `gsUpdateRow` | expression | Tikai darbībai `updateRange`: izklājlapas rindas numurs (sākot no 1), kas jāatjaunina (kolonnas A–Z); ja nav norādīts, tiek izmantots `gsStartRow`. Nav batchUpdate — viens values API PUT pieprasījums. |
| `gsKeepHeader` | boolean | Tikai darbībai `clearRange`: ja true, 1. rinda tiek saglabāta un datu rindas zem tās tiek notīrītas (kolonnas A–Z). |
| `gsAppendPlacement` | `append` \| `prepend` | Tikai darbībai `appendRows`: **Bottom** pievieno pēc pēdējās rindas ar datiem; **Top** ievieto jaunas rindas tieši zem 1. rindas (pabīda datus uz leju). |
| `gsValuesInputMode` | `raw` \| `selective` | Darbībām `appendRows` / `updateRange`: **Raw** = pilns JSON masīvs; **Selective** = viena izklājlapas rinda, tikai kolonnu lauki (bez A1 apzīmējumiem). |
| `gsValuesSelectiveCols` | string | Selective režīms: kolonnu skaits (A–Z). |
| `gsValues` | expression | JSON 2D masīvs ar vērtībām (piem., `[["Name","Age"],["Alice",30]]`). Nepieciešams darbībām `appendRows`, `updateRange`. Katra šūna tiek atrisināta atsevišķi, tāpēc vērtība ar pēdiņām vai rindu pārtraukumiem, piemēram, e-pasta pamatteksts, tiek ierakstīta tāda, kāda tā ir. |

## Izklājlapas ID

Lauks `gsSpreadsheetId` pieņem gan **tīro ID** (garo burtciparu virkni starp `/d/` un `/edit` Google Sheets URL), gan **pilnu URL** — Heym automātiski izgūst ID.

## Akreditācijas datu iestatīšana

Google Sheets izmanto **OAuth2 "Bring Your Own App"** modeli. Jūs nodrošināt savus Google Cloud OAuth2 akreditācijas datus.

**Backend konfigurācija:** Iestatiet **`FRONTEND_URL`** Heym backendā uz lietotnes publisko URL (adresi, ko lietotāji ieraksta pārlūkā), piem., `https://your-heym-domain`. OAuth novirzīšanas URI vienmēr ir `{FRONTEND_URL}/api/credentials/google-sheets/oauth/callback` — tas tiek atvasināts tikai no šī iestatījuma, nevis no pieprasījuma galvenēm.

1. Dodieties uz [Google Cloud Console](https://console.cloud.google.com) → **APIs & Services** → **Enable APIs** → iespējojiet **Google Sheets API**.
2. Dodieties uz **Credentials** → **Create Credentials** → **OAuth client ID** → izvēlieties **Web application**.
3. Sadaļā **Authorized redirect URIs** pievienojiet precīzi: `{your FRONTEND_URL}/api/credentials/google-sheets/oauth/callback` (piemēram, `https://your-heym-domain/api/credentials/google-sheets/oauth/callback`).
4. Nokopējiet **Client ID** un **Client Secret**.
5. Heym Dashboard → **Akreditācijas dati** → **New** → izvēlieties **Google Sheets (OAuth2)**.
6. Ievadiet Client ID, Client Secret un nosaukumu, pēc tam noklikšķiniet uz **Connect**, lai pabeigtu OAuth2 piekrišanu pārlūka uznirstošajā logā.

Token tiek atjaunoti automātiski fonā — manuāla token pārvaldība nav nepieciešama.

## Darbības

| Darbība | Nepieciešamie lauki | Apraksts |
|-----------|-----------------|-------------|
| `readRange` | gsSpreadsheetId, gsSheetName, gsStartRow, gsMaxRows, gsHasHeader | Lasīt šūnu vērtības (A–Z) |
| `appendRows` | gsSpreadsheetId, gsSheetName, gsValues | Pievienot rindas apakšā (`gsAppendPlacement` append) vai zem 1. rindas (`prepend`) |
| `updateRange` | gsSpreadsheetId, gsSheetName, gsUpdateRow, gsValues | Pārrakstīt rindu(-as), sākot no `gsUpdateRow` (A–Z); vairāku rindu JSON ieraksta secīgas rindas |
| `clearRange` | gsSpreadsheetId, gsSheetName | Notīrīt visas vērtības kolonnās A–Z attiecīgajā cilnē; neobligātais `gsKeepHeader` saglabā pirmo rindu |
| `getSheetInfo` | gsSpreadsheetId | Iegūt izklājlapas cilņu sarakstu |

## Izvades atsauce

| Darbība | Izvades lauks | Tips | Apraksts |
|-----------|-------------|------|-------------|
| `readRange` | `.rows` | array | Rindu objekti: kolonnu atslēgas (galvenes nosaukumi vai A, B, …) plus **`rowIndex`** (izklājlapas rindas numurs, sākot no 1). Ar galvenes rindu katrs nosaukums satur savas kolonnas šūnu (atkārtots nosaukums pēdējo šādu kolonnu, tukši nosaukumi atslēgu `""`), pēc tam aiz `rowIndex` šūnas, kuras nesatur neviens nosaukums (katra kolonna ar tukšu nosaukumu, kas arī saglabā `""`; agrāka kolonna ar atkārtotu nosaukumu; kolonna aiz galvenes rindas beigām) ar atslēgu kolonnas burts vai `C_2`, ja šī atslēga jau ir aizņemta |
| `readRange` | `.total` | number | Atgriezto datu rindu skaits |
| `appendRows` | `.updatedRange` | string | Ierakstītais diapazons |
| `appendRows` | `.updatedRows` | number | Pievienoto rindu skaits |
| `appendRows` | `.updatedCells` | number | Atjaunināto šūnu skaits (kad `gsAppendPlacement` ir `prepend`) |
| `updateRange` | `.updatedRange` | string | Ierakstītais diapazons |
| `updateRange` | `.updatedCells` | number | Atjaunināto šūnu skaits |
| `clearRange` | `.clearedRange` | string | Notīrītais diapazons |
| `getSheetInfo` | `.sheets` | array | Cilņu objektu saraksts: `{title, sheetId, index}` (pie cilnes nosaukuma var piekļūt ar `.sheets[i].title`) |

Visas darbības izvadē iekļauj `success: true`.

## Piemērs – Diapazona lasīšana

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

Piekļuve izvadei: `$readReport.rows[0]` (pirmās datu rindas objekts), `$readReport.rows[0].Name` (kolonna pēc galvenes), `$readReport.rows[0].rowIndex` (izklājlapas rindas numurs, sākot no 1).

## Piemērs – Rindas pievienošana no ievades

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

Piekļuve izvadei: `$logEntry.updatedRange` (ierakstītais diapazons), `$logEntry.updatedRows` (pievienoto rindu skaits).

## Saistītie resursi

- [Mezglu tipi](../reference/node-types.md) – Visu mezglu tipu pārskats
- [Akreditācijas datu cilne](../tabs/credentials-tab.md) – Google Sheets OAuth2 akreditācijas datu pievienošana
- [Trešo pušu integrācijas](../reference/integrations.md#google-sheets-oauth2) – Google Sheets akreditācijas datu iestatīšana
- [Google Sheets Trigger](./google-sheets-trigger-node.md): palaidiet workflow, kad rinda mainās
