# IMAP Trigger

Uzel **IMAP Trigger** v pravidelných intervalech kontroluje e-mailovou schránku a spustí workflow jednou pro každou nově zjištěnou zprávu. Jedná se o trigger uzel s nulovým vstupem určený pro automatizaci příchozí e-mailové komunikace, jako je třídění požadavků podpory, sledování sdílených schránek a schránek pro schvalování.

## Přehled

| Vlastnost | Hodnota |
|----------|-------|
| Vstupy | 0 |
| Výstupy | 1 |
| Výstup | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametry

| Parametr | Typ | Popis |
|-----------|------|-------------|
| `credentialId` | UUID | Přihlašovací údaj `imap` obsahující server, přihlašovací údaje, schránku a nastavení SSL |
| `pollIntervalMinutes` | Integer | Jak často Heym kontroluje schránku na nové e-maily |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. Uloží každou přílohu během běhu do Heym Drive vlastníka workflow. Ve výchozím nastavení vypnuto |

## Průvodce nastavením

### 1. Vytvoření přihlašovacího údaje `imap`

1. Přejděte do **Settings → Credentials → New Credential**
2. Vyberte typ **IMAP Email Inbox**
3. Zadejte:
   - **IMAP Host** (například `imap.gmail.com`)
   - **IMAP Port** (`993` pro SSL/TLS u většiny poskytovatelů)
   - **Username / Email**
   - **Password / App Password**
   - Volitelně **Mailbox** (výchozí: `INBOX`)
4. Ponechte **Use SSL / TLS** zapnuté, pokud váš poštovní server výslovně nevyžaduje IMAP bez SSL
5. Uložte přihlašovací údaj

### 2. Přidání uzlu do workflow

1. Přetáhněte **IMAP Trigger** na canvas
2. Vyberte uzel pro otevření panelu Properties
3. Zvolte svůj přihlašovací údaj `imap`
4. Nastavte **Poll Interval (Minutes)** na celočíselnou hodnotu, například `1`, `5` nebo `15`
5. Zapněte **Download attachments to Drive**, když pozdější uzel potřebuje přiložené soubory, ne jen jejich názvy

## Sémantika triggeru

- První kontrola vytvoří výchozí stav aktuálního obsahu schránky a **nepřehrává** starší e-maily.
- Následné kontroly spustí workflow jednou pro každou zprávu, jejíž IMAP UID je novější než uložený kurzor.
- Pokud se změní `UIDVALIDITY` schránky, Heym resetuje kurzor a znovu vytvoří výchozí stav, aby se zabránilo duplicitnímu zpracování.
- Nasměrování triggeru na jinou schránku (přihlašovací údaj, host, uživatelské jméno nebo složka) vytvoří novou výchozí úroveň, takže stávající zprávy v této schránce se nespustí.
- Každý nový e-mail spustí samostatné spuštění workflow s `trigger_source = "imap"`.

## Výstupní pole

Po spuštění uzlu mohou navazující uzly přistupovat k:

| Výraz | Popis |
|------------|-------------|
| `$nodeLabel.email` | Úplný zpracovaný payload e-mailu |
| `$nodeLabel.email.subject` | Dekódovaný předmět |
| `$nodeLabel.email.from` | Surová hlavička `From` |
| `$nodeLabel.email.fromAddresses` | Zpracovaný seznam odesílatelů |
| `$nodeLabel.email.toAddresses` | Zpracovaný seznam příjemců |
| `$nodeLabel.email.ccAddresses` | Zpracovaný seznam CC |
| `$nodeLabel.email.replyToAddresses` | Zpracovaný seznam reply-to |
| `$nodeLabel.email.text` | Tělo ve formátu prostého textu |
| `$nodeLabel.email.html` | Tělo ve formátu HTML |
| `$nodeLabel.email.attachments` | Pole metadat příloh (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Dekódovaný objekt hlaviček |
| `$nodeLabel.email.uid` | IMAP UID pro deduplikaci nebo protokolování |
| `$nodeLabel.attachments` | Jedna položka na přílohu, v pořadí e-mailu (viz níže) |
| `$nodeLabel.file_ids` | ID souborů Drive uložených příloh; `[]`, když je přepínač vypnutý |
| `$nodeLabel.triggered_at` | Časové razítko ISO pro spuštění workflow |

## Přílohy v Heym Drive

Se zapnutým **Download attachments to Drive** se každá příloha uloží do [Drive](../tabs/drive-tab.md) vlastníka workflow, se zdrojem IMAP Trigger. Každá položka v `$nodeLabel.attachments` má:

| Pole | Popis |
|-------|-------------|
| `id` | ID souboru Drive, nebo `null`, když soubor nebyl uložen |
| `filename` | Název souboru přílohy |
| `content_type` | Typ MIME, například `application/pdf` |
| `size_bytes` | Velikost v bajtech |
| `download_url` | Odkaz ke stažení z Drive, nebo `null`, když soubor nebyl uložen |
| `skipped_reason` | `null` pro uložený soubor, jinak `too_large`, `too_many` nebo `unavailable` |

`$nodeLabel.file_ids` má stejný tvar jako `file_ids` uzlu Slack. Vložte je do uživatelské zprávy uzlu [Agent](./agent-node.md) a agent soubory otevře pomocí analýzy souborů, nebo je předejte uzlu [Converter](./converter-node.md) či [Drive](./drive-node.md).

Když je přepínač vypnutý, `$nodeLabel.attachments` obsahuje stejná metadata jako `$nodeLabel.email.attachments` (`filename`, `content_type`, `size_bytes`), takže výrazy čtoucí `attachments` fungují v obou režimech. `email.attachments` se nikdy nemění.

**Limity:**

- Příloha větší než limit velikosti souboru Drive se přeskočí s `too_large`; ostatní se přesto uloží.
- Uloží se nejvýše 10 příloh na e-mail. Zbytek je uveden s `too_many`.
- Heym znovu načte e-mail při spuštění běhu. Pokud byl smazán nebo přesunut, nebo byla schránka přestavěna (`UIDVALIDITY` se změnil), nic se neuloží a každá položka je `unavailable`. Běh pokračuje s textem e-mailu.
- Chyba úložiště, například plný disk, způsobí selhání kroku a nezanechá částečné soubory.
- E-mail zůstane nepřečtený: Heym otevírá schránku jen pro čtení.
- Tyto běhy zůstávají na [hlavní instanci](../reference/cluster.md), kde jsou soubory Drive.

## Příklad workflow

**Příchozí e-mail podpory → shrnutí → směrování**

```
imapTrigger → llm → condition → slack / sendEmail
```

- **IMAP Trigger** označení: `supportInbox`
- **LLM** uživatelská zpráva: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**: `$supportInbox.email.subject.lower().contains("urgent")`

**Schránka faktur → přečíst PDF → zaznamenat**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- Štítek **IMAP Trigger**: `invoiceInbox`, **Download attachments to Drive** zapnuto
- Uživatelská zpráva **Agent**: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** vloží jeden řádek na fakturu

## Poznámky

- Mnoho poskytovatelů vyžaduje pro přístup IMAP **heslo aplikace** místo hesla hlavního účtu.
- Obsah příloh se nikdy nedostane do vstupu workflow ani historie spuštění; pouze metadata. Zapněte **Download attachments to Drive**, abyste pracovali se samotnými soubory.
- Vložené obrázky s názvem souboru, jako logo v podpisu, se počítají jako přílohy.
- Použijte [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md) nebo [DataTable](./datatable-node.md) dále v toku pro směrování nebo protokolování nových e-mailů.

## Související

- [Triggers](../reference/triggers.md) – Přehled všech vstupních bodů workflow
- [Third-Party Integrations](../reference/integrations.md) – Nastavení přihlašovacích údajů IMAP
- [Credentials Tab](../tabs/credentials-tab.md) – Přidání a správa přihlašovacích údajů `imap`
- [Send Email](./send-email-node.md) – Odpověď nebo přeposlání příchozích zpráv
