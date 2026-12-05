# ClickHouse

Uzel **ClickHouse** provádí operace CRUD, počítání a surové SQL operace vůči externí databázi [ClickHouse](https://clickhouse.com/) prostřednictvím jejího HTTP rozhraní. Použijte jej k zápisu událostí do tabulky ClickHouse z workflow, ke čtení nebo agregaci analytických dat, případně ke spuštění libovolného SQL — bez ručního sestavování HTTP požadavků.

## Přehled

| Vlastnost | Hodnota |
|----------|-------|
| Vstupy | 1 |
| Výstupy | 1 |
| Přihlašovací údaje | ClickHouse |
| Výstup | `$nodeLabel.rows`, `$nodeLabel.count`, `$nodeLabel.row`, `$nodeLabel.success` |

## Parametry

| Parametr | Typ | Popis |
|-----------|------|-------------|
| `credentialId` | UUID | Přihlašovací údaje ClickHouse z [Přihlašovacích údajů](../tabs/credentials-tab.md) |
| `clickhouseOperation` | string | Operace: `query`, `find`, `getAll`, `count`, `getById`, `insert`, `update`, `remove` nebo `upsert` |
| `clickhouseTable` | expression | Jednoduchý název tabulky. Vyžadováno pro všechny operace kromě `query`. |
| `clickhouseQuery` | expression | Nezpracovaný SQL pro `query`. `SELECT`/`WITH`/`SHOW`/`DESCRIBE`/`EXPLAIN` vracejí řádky, a to i po úvodních komentářích; ostatní příkazy se spouštějí jako příkazy. |
| `clickhouseFilter` | expression | JSON objekt s filtry rovnosti, např. `{"status":"active"}`. Používá se u `find`, `count`, `update` a `remove`. Hodnoty jsou parametrizované. |
| `clickhouseLimit` | string | Maximální počet řádků pro `find` / `getAll` (`0` = neomezeno, bez klauzule LIMIT). Výchozí `100`. |
| `clickhouseSort` | expression | Volitelné `column` nebo `column ASC\|DESC` pro `find` |
| `clickhouseRowId` | expression | Hodnota porovnávaná se sloupcem `id` tabulky pro `getById` |
| `clickhouseInputMode` | string | Pro `insert`/`upsert`: režim `raw` (JSON pole) nebo `selective` (režim klíč/hodnota) |
| `clickhouseData` | expression | Pole JSON objektů řádků pro `insert`/`upsert` (sloupec, který žádný řádek neuvádí, se z vložení vynechá a získá výchozí hodnotu; klíč, který uvádí jiný řádek, ale tento řádek jej vynechá, nebo `null`, je NULL a sloupec non-Nullable jej odmítne a běh selže), nebo objekt JSON hodnot sloupců pro `update` (`null` nastaví sloupec na NULL; sloupec non-Nullable jej odmítne a běh selže) |
| `clickhouseMappings` | array | Páry `{key, value}` používané, když je `clickhouseInputMode` nastaven na `selective` |

## Nastavení přihlašovacích údajů

Vytvořte přihlašovací údaje **ClickHouse** v [záložce Přihlašovací údaje](../tabs/credentials-tab.md) s následujícím:

1. **Host** — HTTP host bez schématu, například `your-instance.clickhouse.cloud`
2. **Port** — port HTTP rozhraní (`8443` pro HTTPS, `8123` pro HTTP)
3. **Username** / **Password** — výchozí je `default` s prázdným heslem
4. **Database** — výchozí je `default`
5. **Secure** — zapněte pro HTTPS (ClickHouse Cloud)

Uzel se připojuje přes oficiální HTTP klient `clickhouse-connect`. Před uložením ověřte dostupnost pomocí tlačítka **Test connection** v dialogu přihlašovacích údajů.

## Operace

| Operace | Povinná pole | Popis |
|-----------|-----------------|-------------|
| `query` | `clickhouseQuery` | Spustí surové SQL. `SELECT` vrací `{rows, count}`; ostatní příkazy vrací `{result}`. |
| `find` | `clickhouseTable` | Čte řádky s volitelnými filtry rovnosti, řazením a limitem |
| `getAll` | `clickhouseTable` | Čte řádky do limitu bez filtru |
| `count` | `clickhouseTable` | Počítá řádky, volitelně s filtrem |
| `getById` | `clickhouseTable`, `clickhouseRowId` | Čte jeden řádek podle jeho sloupce `id` |
| `insert` | `clickhouseTable`, `clickhouseData` nebo mappings | Vloží jeden nebo více řádků |
| `update` | `clickhouseTable`, `clickhouseData`, `clickhouseFilter` | Aktualizuje odpovídající řádky přes `ALTER TABLE ... UPDATE` |
| `remove` | `clickhouseTable`, `clickhouseFilter` | Odstraní odpovídající řádky přes `DELETE FROM` |
| `upsert` | `clickhouseTable`, `clickhouseData` nebo mappings | Vloží řádky (předpokládá tabulku `ReplacingMergeTree`) |

## Syntaxe filtru

`clickhouseFilter` je plochý objekt JSON kontrol rovnosti sloupců. Hodnoty se odesílají jako vázané parametry dotazu, takže jsou bezpečné proti injection. Hodnota `null` odpovídá řádkům, kde je sloupec NULL (`{"note": null}` se zkompiluje na `note IS NULL`). Tvůrce filtrů podporuje pouze rovnost — pro rozsahy, spojení nebo agregace použijte operaci `query` s nezpracovaným SQL.

```json
{ "status": "active", "tenant_id": 42 }
```

Toto se přeloží na `WHERE status = {…:String} AND tenant_id = {…:Int64}`. V tvůrci filtrů je podporována pouze rovnost — pro rozsahy, joiny nebo agregace použijte operaci `query` se surovým SQL.

## Režimy vstupu (insert / upsert)

- **Pole JSON** (`raw`): v `clickhouseData` zadejte pole JSON objektů řádků. Množina sloupců je sjednocením klíčů všech řádků. Sloupec, který žádný řádek neuvádí, se z vložení vynechá a získá výchozí hodnotu. Klíč, který uvádí jiný řádek, ale daný řádek jej vynechá, se v tomto řádku vloží jako `NULL`, stejně jako hodnota `null`; sloupec non-Nullable jej odmítne a běh selže, aniž by byl vložen kterýkoli řádek dávky, stejně jako u `update`.
- **Klíč-hodnota** (`selective`): po výběru přihlašovacích údajů a tabulky editor zjistí sloupce tabulky a pro každý sloupec vytvoří pole hodnoty. Na jedno spuštění se vloží jeden řádek; každá hodnota podporuje výrazy. Každá hodnota se čte jako typ jejího sloupce: `true`/`false` pro Bool, čísla, Decimal, Date a DateTime z textu ISO a prázdná hodnota je NULL ve sloupci Nullable. DateTime bez posunu se čte v časovém pásmu sloupce (`DateTime('Asia/Tokyo')`), nebo v UTC, pokud sloupec žádné neuvádí.

## Mutace a sémantika ClickHouse

ClickHouse je OLAP databáze, takže zápisy na úrovni řádků se chovají odlišně od OLTP úložiště:

- **`update`** vydává `ALTER TABLE … UPDATE` a **`remove`** vydává `DELETE FROM`. Obě jsou **asynchronní mutace** — aplikují se postupně a jsou poměrně nákladné. Upřednostněte dávkové zápisy před častými mutacemi jednotlivých řádků.
- **`upsert`** provádí `INSERT`. Chcete-li dosáhnout chování merge-on-key, použijte pro tabulku engine `ReplacingMergeTree`.
- **`getById`** předpokládá, že tabulka má sloupec `id`.
- `update` a `remove` vyžadují neprázdný `clickhouseFilter`, aby se zabránilo mutacím celé tabulky.

## Reference výstupu

| Výstupní pole | Typ | Popis |
|-------------|------|-------------|
| `.rows` | array | Vrácené objekty řádků (`query` SELECT, `find`, `getAll`) |
| `.count` | number | Počet řádků (`find`, `getAll`, `count`, `insert`/`upsert`) |
| `.row` | object | Jeden řádek nebo `null` (`getById`) |
| `.result` | string | Souhrn commandu pro `query` bez SELECT |
| `.success` | boolean | Zda operace proběhla úspěšně |
## Příklad – Vložení události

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

## Příklad – Počet aktivních uživatelů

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

Přístup k výstupu: `$activeCount.count`.

## Příklad – Dotaz pro denní přehled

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

Přístup k výstupu: `$dailyReport.rows`, `$dailyReport.count`.

## Související

- [Typy uzlů](../reference/node-types.md) – Přehled všech typů uzlů
- [Záložka Přihlašovací údaje](../tabs/credentials-tab.md) – Přidání přihlašovacích údajů ClickHouse
- [Integrace třetích stran](../reference/integrations.md) – Nastavení přihlašovacích údajů pro integrace
