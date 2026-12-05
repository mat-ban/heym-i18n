# ClickHouse

**ClickHouse**-noden udfører CRUD-, tælle- og rå SQL-operationer mod en ekstern [ClickHouse](https://clickhouse.com/)-database via dens HTTP-interface. Noden kan anvendes til at skrive events ind i en ClickHouse-tabel fra et workflow, læse eller aggregere analytiske data eller køre vilkårlig SQL – uden manuelt at skrive HTTP-forespørgsler.

## Oversigt

| Egenskab | Værdi |
|----------|-------|
| Inputs | 1 |
| Outputs | 1 |
| Legitimationsoplysninger | ClickHouse |
| Output | `$nodeLabel.rows`, `$nodeLabel.count`, `$nodeLabel.row`, `$nodeLabel.success` |

## Parametre

| Parameter | Type | Beskrivelse |
|-----------|------|-------------|
| `credentialId` | UUID | ClickHouse-legitimationsoplysninger fra [Legitimationsoplysninger](../tabs/credentials-tab.md) |
| `clickhouseOperation` | string | Operation: `query`, `find`, `getAll`, `count`, `getById`, `insert`, `update`, `remove` eller `upsert` |
| `clickhouseTable` | udtryk | Simpelt tabelnavn. Påkrævet for alle operationer undtagen `query`. |
| `clickhouseQuery` | expression | Rå SQL til `query`. `SELECT`/`WITH`/`SHOW`/`DESCRIBE`/`EXPLAIN` returnerer rækker, også efter indledende kommentarer; andre sætninger køres som kommandoer. |
| `clickhouseFilter` | udtryk | JSON-objekt med lighedsfiltre, f.eks. `{"status":"active"}`. Anvendes af `find`, `count`, `update` og `remove`. Værdier er parameteriserede. |
| `clickhouseLimit` | string | Maksimalt antal rækker for `find` / `getAll` (`0` = ubegrænset, ingen LIMIT-klausul). Standardværdi `100`. |
| `clickhouseSort` | udtryk | Valgfri `column` eller `column ASC\|DESC` for `find` |
| `clickhouseRowId` | udtryk | Værdi, der matches mod tabellens `id`-kolonne for `getById` |
| `clickhouseInputMode` | string | For `insert`/`upsert`: `raw` JSON array-tilstand eller `selective` nøgle/værdi-felt-tilstand |
| `clickhouseData` | expression | JSON-array af rækkeobjekter til `insert`/`upsert` (en kolonne, som ingen række nævner, udelades fra indsættelsen og får sin standardværdi; en nøgle, som en anden række nævner, men denne række udelader, eller en `null`, er NULL, og en non-Nullable-kolonne afviser det, og kørslen mislykkes), eller JSON-objekt med kolonneværdier til `update` (`null` sætter kolonnen til NULL; en non-Nullable-kolonne afviser det, og kørslen mislykkes) |
| `clickhouseMappings` | array | `{key, value}`-par, der anvendes, når `clickhouseInputMode` er `selective` |

## Opsætning af legitimationsoplysninger

Opret **ClickHouse**-legitimationsoplysninger i fanen [Legitimationsoplysninger](../tabs/credentials-tab.md) med følgende:

1. **Host** – HTTP-værten uden skema, f.eks. `your-instance.clickhouse.cloud`
2. **Port** – HTTP-interfaceporten (`8443` for HTTPS, `8123` for HTTP)
3. **Brugernavn** / **Adgangskode** – standardværdi er `default` med tom adgangskode
4. **Database** – standardværdi er `default`
5. **Sikker** – aktiver for HTTPS (ClickHouse Cloud)

Noden forbinder via den officielle `clickhouse-connect` HTTP-klient. Anvend **Test forbindelse** i legitimationsdialogboksen for at verificere tilgængelighed før gemning.

## Operationer

| Operation | Påkrævede felter | Beskrivelse |
|-----------|-----------------|-------------|
| `query` | `clickhouseQuery` | Kør rå SQL. `SELECT` returnerer `{rows, count}`; andre statements returnerer `{result}`. |
| `find` | `clickhouseTable` | Læs rækker med valgfrie lighedsfiltre, sortering og grænse |
| `getAll` | `clickhouseTable` | Læs rækker op til grænsen uden filter |
| `count` | `clickhouseTable` | Tæl rækker, eventuelt filtreret |
| `getById` | `clickhouseTable`, `clickhouseRowId` | Læs en enkelt række via dens `id`-kolonne |
| `insert` | `clickhouseTable`, `clickhouseData` eller mappings | Indsæt en eller flere rækker |
| `update` | `clickhouseTable`, `clickhouseData`, `clickhouseFilter` | Opdater matchende rækker via `ALTER TABLE ... UPDATE` |
| `remove` | `clickhouseTable`, `clickhouseFilter` | Slet matchende rækker via `DELETE FROM` |
| `upsert` | `clickhouseTable`, `clickhouseData` eller mappings | Indsæt rækker (forudsætter en `ReplacingMergeTree`-tabel) |

## Filtersyntaks

`clickhouseFilter` er et fladt JSON-objekt med lighedskontroller pr. kolonne. Værdier sendes som bundne forespørgselsparametre, så de er sikre mod injection. En `null`-værdi matcher rækker, hvor kolonnen er NULL (`{"note": null}` kompileres til `note IS NULL`). Filterbyggeren understøtter kun lighed — til intervaller, joins eller aggregeringer skal du bruge operationen `query` med rå SQL.

```json
{ "status": "active", "tenant_id": 42 }
```

Dette kompileres til `WHERE status = {…:String} AND tenant_id = {…:Int64}`. Kun lighed understøttes i filterbyggeren – for intervaller, joins eller aggregationer skal `query`-operationen med rå SQL anvendes.

## Input-tilstande (insert / upsert)

- **JSON-array** (`raw`): angiv et JSON-array med rækkeobjekter i `clickhouseData`. Kolonnesættet er foreningen af nøglerne i alle rækker. En kolonne, som ingen række nævner, udelades fra indsættelsen og får sin standardværdi. En nøgle, som en anden række nævner, men en given række udelader, indsættes som `NULL` i den række, ligesom en `null`-værdi; en non-Nullable-kolonne afviser det, og kørslen mislykkes, uden at nogen række i batchen indsættes, som ved `update`.
- **Nøgle-værdi** (`selective`): når du har valgt en credential og en tabel, registrerer editoren tabellens kolonner og opretter ét værdifelt pr. kolonne. Der indsættes én række pr. kørsel; hver værdi understøtter udtryk. Hver værdi læses som sin kolonnes type: `true`/`false` for Bool, tal, Decimal, Date og DateTime fra ISO-tekst, og en tom værdi er NULL i en Nullable-kolonne. En DateTime uden offset læses i kolonnens tidszone (`DateTime('Asia/Tokyo')`), eller UTC når kolonnen ikke angiver nogen.

## Mutationer og ClickHouse-semantik

ClickHouse er en OLAP-database, så rækkevise skrivninger opfører sig anderledes end en OLTP-database:

- **`update`** udsteder `ALTER TABLE … UPDATE` og **`remove`** udsteder `DELETE FROM`. Begge er **asynkrone mutationer** – de anvendes efterhånden og er relativt omkostningstunge. Foretræk batchede skrivninger frem for hyppige enkelt-rækkemutationer.
- **`upsert`** udfører en `INSERT`. For at opnå merge-on-key-adfærd skal tabellen understøttes af en `ReplacingMergeTree`-motor.
- **`getById`** forudsætter, at tabellen har en `id`-kolonne.
- `update` og `remove` kræver et ikke-tomt `clickhouseFilter` for at undgå fuldtabelmutationer.

## Output-reference

| Output-felt | Type | Beskrivelse |
|-------------|------|-------------|
| `.rows` | array | Returnerede rækkeobjekter (`query` SELECT, `find`, `getAll`) |
| `.count` | number | Rækketælling (`find`, `getAll`, `count`, `insert`/`upsert`) |
| `.row` | object | Enkelt række eller `null` (`getById`) |
| `.result` | string | Kommandoresumé for ikke-SELECT `query` |
| `.success` | boolean | Angiver, om operationen lykkedes |
## Eksempel – Indsæt en hændelse

```json
{
  "type": "clickhouse",
  "data": {
    "label": "logEvent",
    "credentialId": "clickhouse-credential-uuid",
    "clickhouseOperation": "insert",
    "clickhouseTable": "events",
    "clickhouseInputMode": "raw",
    "clickhouseData": "[{\"id\": \"$input.id\", \"event\": \"signup\", \"ts\": \"$input.ts\"}]"
  }
}
```

## Eksempel – Tæl aktive brugere

```json
{
  "type": "clickhouse",
  "data": {
    "label": "activeCount",
    "credentialId": "clickhouse-credential-uuid",
    "clickhouseOperation": "count",
    "clickhouseTable": "users",
    "clickhouseFilter": "{\"status\":\"active\"}"
  }
}
```

Adgang til output: `$activeCount.count`.

## Eksempel – Dagsrapportforespørgsel

```json
{
  "type": "clickhouse",
  "data": {
    "label": "dailyReport",
    "credentialId": "clickhouse-credential-uuid",
    "clickhouseOperation": "query",
    "clickhouseQuery": "SELECT event, count() AS total FROM events WHERE ts >= today() GROUP BY event ORDER BY total DESC"
  }
}
```

Adgang til output: `$dailyReport.rows`, `$dailyReport.count`.

## Relateret

- [Node-typer](../reference/node-types.md) – Oversigt over alle node-typer
- [Legitimationsoplysninger-fanen](../tabs/credentials-tab.md) – Tilføj ClickHouse-legitimationsoplysninger
- [Tredjepartsintegrationer](../reference/integrations.md) – Opsætning af integrationslegitimationsoplysninger
