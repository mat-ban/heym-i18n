# IMAP Trigger

Uzol **IMAP Trigger** v pravidelných intervaloch kontroluje e-mailovú schránku a spustí workflow raz pre každú novozistenú správu. Ide o trigger uzol s nulovým vstupom určený na automatizáciu prichádzajúcej e-mailovej komunikácie, ako je triage podpory, monitorovanie zdieľaných schránok a schránky na schvaľovanie.

## Prehľad

| Vlastnosť | Hodnota |
|----------|-------|
| Vstupy | 0 |
| Výstupy | 1 |
| Výstup | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametre

| Parameter | Typ | Popis |
|-----------|-----|-------|
| `credentialId` | UUID | Prihlasovacie údaje typu `imap` obsahujúce server, prihlásenie, schránku a nastavenia SSL |
| `pollIntervalMinutes` | Integer | Ako často Heym kontroluje schránku na nové e-maily |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. Uloží každú prílohu počas behu do Heym Drive vlastníka workflow. Predvolene vypnuté |

## Sprievodca nastavením

### 1. Vytvorenie prihlasovacích údajov typu `imap`

1. Prejdite do **Settings → Credentials → New Credential**
2. Vyberte typ **IMAP Email Inbox**
3. Zadajte:
   - **IMAP Host** (napríklad `imap.gmail.com`)
   - **IMAP Port** (`993` pre SSL/TLS u väčšiny poskytovateľov)
   - **Username / Email**
   - **Password / App Password**
   - Voliteľne **Mailbox** (predvolené: `INBOX`)
4. Ponechajte **Use SSL / TLS** zapnuté, pokiaľ váš poštový server výslovne nevyžaduje IMAP bez SSL
5. Uložte prihlasovacie údaje

### 2. Pridanie uzla do workflowu

1. Presuňte **IMAP Trigger** na plátno
2. Vyberte uzol a otvorte panel Properties
3. Zvoľte svoje prihlasovacie údaje typu `imap`
4. Nastavte **Poll Interval (Minutes)** na celočíselnú hodnotu, ako napríklad `1`, `5` alebo `15`
5. Zapnite **Download attachments to Drive**, keď neskorší uzol potrebuje priložené súbory, nielen ich názvy

## Sémantika triggera

- Prvá kontrola vytvorí baseline aktuálneho obsahu schránky a **neprehrá** staršie e-maily.
- Neskoršie kontroly spustia trigger raz pre každú správu, ktorej IMAP UID je novšie ako uložený kurzor.
- Ak sa zmení `UIDVALIDITY` schránky, Heym resetuje kurzor a znova vytvorí baseline, aby sa predišlo duplicitnému spracovaniu.
- Nasmerovanie triggera na inú schránku (prihlasovací údaj, host, používateľské meno alebo priečinok) vytvorí novú základnú úroveň, takže existujúce správy v tejto schránke sa nespustia.
- Každý nový e-mail spustí samostatné spustenie workflowu s `trigger_source = "imap"`.

## Výstupné polia

Po spustení triggera môžu nadväzujúce uzly pristupovať k:

| Výraz | Popis |
|------------|-------------|
| `$nodeLabel.email` | Úplný parsovaný payload e-mailu |
| `$nodeLabel.email.subject` | Dekódovaný predmet |
| `$nodeLabel.email.from` | Surová hlavička `From` |
| `$nodeLabel.email.fromAddresses` | Parsovaný zoznam odosielateľov |
| `$nodeLabel.email.toAddresses` | Parsovaný zoznam príjemcov |
| `$nodeLabel.email.ccAddresses` | Parsovaný zoznam CC |
| `$nodeLabel.email.replyToAddresses` | Parsovaný zoznam reply-to |
| `$nodeLabel.email.text` | Telo v čistom texte |
| `$nodeLabel.email.html` | Telo v HTML |
| `$nodeLabel.email.attachments` | Pole metadát príloh (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Dekódovaný objekt hlavičiek |
| `$nodeLabel.email.uid` | IMAP UID na deduplikáciu alebo logovanie |
| `$nodeLabel.attachments` | Jedna položka na prílohu, v poradí e-mailu (pozri nižšie) |
| `$nodeLabel.file_ids` | ID súborov Drive uložených príloh; `[]`, keď je prepínač vypnutý |
| `$nodeLabel.triggered_at` | ISO časová pečiatka spustenia workflowu |

## Prílohy v Heym Drive

So zapnutým **Download attachments to Drive** sa každá príloha uloží do [Drive](../tabs/drive-tab.md) vlastníka workflow, so zdrojom IMAP Trigger. Každá položka v `$nodeLabel.attachments` má:

| Pole | Popis |
|-------|-------------|
| `id` | ID súboru Drive, alebo `null`, keď súbor nebol uložený |
| `filename` | Názov súboru prílohy |
| `content_type` | Typ MIME, napríklad `application/pdf` |
| `size_bytes` | Veľkosť v bajtoch |
| `download_url` | Odkaz na stiahnutie z Drive, alebo `null`, keď súbor nebol uložený |
| `skipped_reason` | `null` pre uložený súbor, inak `too_large`, `too_many` alebo `unavailable` |

`$nodeLabel.file_ids` má rovnaký tvar ako `file_ids` uzla Slack. Vložte ich do používateľskej správy uzla [Agent](./agent-node.md) a agent súbory otvorí pomocou analýzy súborov, alebo ich odovzdajte uzlu [Converter](./converter-node.md) či [Drive](./drive-node.md).

Keď je prepínač vypnutý, `$nodeLabel.attachments` obsahuje rovnaké metadáta ako `$nodeLabel.email.attachments` (`filename`, `content_type`, `size_bytes`), takže výrazy čítajúce `attachments` fungujú v oboch režimoch. `email.attachments` sa nikdy nemení.

**Limity:**

- Príloha väčšia ako limit veľkosti súboru Drive sa preskočí s `too_large`; ostatné sa napriek tomu uložia.
- Uloží sa najviac 10 príloh na e-mail. Zvyšok je uvedený s `too_many`.
- Heym znovu načíta e-mail pri spustení behu. Ak bol vymazaný alebo presunutý, alebo bola schránka prestavaná (`UIDVALIDITY` sa zmenil), nič sa neuloží a každá položka je `unavailable`. Beh pokračuje s textom e-mailu.
- Chyba úložiska, napríklad plný disk, spôsobí zlyhanie kroku a nezanechá čiastočné súbory.
- E-mail zostane neprečítaný: Heym otvára schránku iba na čítanie.
- Tieto behy zostávajú na [hlavnej inštancii](../reference/cluster.md), kde sú súbory Drive.

## Príklad workflowu

**Prichádzajúci e-mail podpory → zhrnutie → smerovanie**

```
imapTrigger → llm → condition → slack / sendEmail
```

- **IMAP Trigger** označenie: `supportInbox`
- **LLM** používateľská správa: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**: `$supportInbox.email.subject.lower().contains("urgent")`

**Schránka faktúr → prečítať PDF → zaznamenať**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- Štítok **IMAP Trigger**: `invoiceInbox`, **Download attachments to Drive** zapnuté
- Používateľská správa **Agent**: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** vloží jeden riadok na faktúru

## Poznámky

- Mnohí poskytovatelia vyžadujú na prístup IMAP **heslo aplikácie** namiesto hesla hlavného účtu.
- Obsah príloh sa nikdy nedostane do vstupu workflow ani histórie spustení; iba metadáta. Zapnite **Download attachments to Drive**, aby ste pracovali so samotnými súbormi.
- Vložené obrázky s názvom súboru, ako logo v podpise, sa počítajú ako prílohy.
- Použite [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md) alebo [DataTable](./datatable-node.md) ďalej v toku na smerovanie alebo zaznamenávanie nových e-mailov.

## Súvisiace

- [Triggers](../reference/triggers.md) – Prehľad všetkých vstupných bodov workflowu
- [Third-Party Integrations](../reference/integrations.md) – Nastavenie prihlasovacích údajov IMAP
- [Credentials Tab](../tabs/credentials-tab.md) – Pridávanie a správa prihlasovacích údajov typu `imap`
- [Send Email](./send-email-node.md) – Odpovedanie alebo preposielanie prichádzajúcich správ
