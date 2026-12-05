# Gmail Trigger

Uzel **Gmail Trigger** sleduje schránku Gmail nebo Google Workspace prostřednictvím Gmail API a spustí workflow jednou pro každý nový e-mail. Dělá vše, co [IMAP Trigger](./imap-trigger-node.md), se stejným výstupem `email`, a přidává to, co má pouze Gmail: karty doručené pošty (Primary, Promotions a další), štítky, aliasy a akci, kterou Heym s e-mailem provede po spuštění jeho běhu, například označení jako přečtený.

## Přehled

| Vlastnost | Hodnota |
|----------|-------|
| Vstupy | 0 |
| Výstupy | 1 |
| Výstup | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametry

| Parametr | Typ | Popis |
|-----------|------|-------------|
| `credentialId` | UUID | Přihlašovací údaj `gmail` (Google OAuth) |
| `pollIntervalMinutes` | Integer | Jak často Heym kontroluje schránku. Minimum a výchozí hodnota `1` |
| `gmailMailbox` | String | Která pošta spustí běh. Viz [Schránky](#mailboxes). Výchozí `inbox` |
| `gmailLabelId` | String | ID štítku Gmail, když má `gmailMailbox` hodnotu `label`. `gmailLabelName` zachovává jeho zobrazovaný název |
| `gmailAliases` | String[] | Běh spustí pouze e-mail odeslaný nebo doručený na jednu z těchto adres. Prázdná hodnota znamená jakoukoli adresu |
| `gmailAfterAction` | String | Co Heym s e-mailem provede po spuštění jeho běhu. Viz [Po spuštění běhu](#after-the-run-starts). Výchozí `none` |
| `gmailDownloadAttachments` | Boolean | **Download attachments to Drive**. Během běhu uloží každou přílohu do Heym Drive vlastníka workflow. Ve výchozím nastavení vypnuto |

Tato pole obsahují prosté hodnoty, nikoli výrazy: polling je načte ještě předtím, než existuje jakýkoli běh.

## Průvodce nastavením

### 1. Vytvořte přihlašovací údaj `gmail`

1. V [Google Cloud Console](https://console.cloud.google.com) povolte **Gmail API**.
2. Nakonfigurujte obrazovku souhlasu OAuth a vytvořte klienta OAuth pro **Web application**. Pokud je aplikace v testovacím režimu, přidejte svůj účet Google jako testovacího uživatele.
3. Zaregistrujte `https://your-heym-domain/api/credentials/gmail/oauth/callback` jako autorizovaný identifikátor URI pro přesměrování. Pro místní vývoj použijte původ Heym ve svém prohlížeči se stejnou cestou.
4. Otevřete **Dashboard → Credentials → New → Gmail (OAuth2)**, zadejte název, Client ID a Client Secret, poté klikněte na **Connect** a přihlaste se účtem Gmail, který chcete sledovat.
5. Povolte Heymu číst, odesílat a organizovat poštu (`gmail.modify`). Přihlašovací údaj poté zobrazí připojenou adresu.

Tokeny jsou v úložišti šifrovány a automaticky obnovovány. `gmail.modify` umožňuje Heymu číst poštu, měnit štítky a přesouvat poštu do koše a uzlu [Gmail Send](./gmail-send-node.md) odesílat z účtu. Trvale mazat poštu neumožňuje.

### 2. Přidejte uzel do svého workflow

1. Přetáhněte **Gmail Trigger** na plátno a vyberte svůj přihlašovací údaj `gmail`.
2. Zvolte **Mailbox**. U možnosti **A label…** vyberte ze seznamu jeden ze štítků účtu.
3. Volitelně uveďte adresy v poli **Only email sent to**. Vlastní adresy účtu (primární adresa a aliasy **Send mail as**) se zobrazují jako čipy, na které lze kliknout.
4. Zvolte, co se má stát **After the run starts**, a zapněte **Download attachments to Drive**, pokud pozdější uzel soubory potřebuje.

## Schránky

| `gmailMailbox` | Spouští běh pro |
|----------------|------------------|
| `inbox` | Každý e-mail v doručené poště bez ohledu na kartu |
| `primary` | E-mail v doručené poště na kartě **Primary**, tedy mimo Social, Promotions, Updates a Forums |
| `social`, `promotions`, `updates`, `forums` | E-mail v doručené poště na dané kartě |
| `important` | E-mail, který Gmail označí jako důležitý |
| `starred` | E-mail, kterému dáte hvězdičku |
| `sent` | E-mail, který účet odešle |
| `all` | Všechna přijatá pošta včetně archivované (například zprávy, které filtr Gmailu přeskočí v doručené poště). Vlastní odeslaná pošta účtu je vynechána |
| `label` | E-mail s vybraným štítkem |

Běh se spustí, když e-mail dorazí do schránky, a také když je do ní později přesunut nebo označen štítkem: přidání hvězdičky spustí běh `starred` a filtr Gmailu, který použije štítek, spustí běh `label`. E-mail, který schránku opustí a vrátí se, spustí nový běh, stejně jako zpráva přesunutá zpět do složky IMAP. Koncepty, Spam a Koš nikdy nespouštějí běhy.

## Aliasy

Když jsou v poli **Only email sent to** (`gmailAliases`) uvedeny adresy, e-mail spustí běh pouze tehdy, když je jedna z nich mezi jeho adresami `To`, `Cc`, `Delivered-To`, `X-Original-To` nebo `X-Forwarded-To`. Porovnávání ignoruje velikost písmen a u adres `gmail.com` ignoruje tečky, které ignoruje Gmail, takže `jane.doe@gmail.com` odpovídá `janedoe@gmail.com`.

Použijte jej pro:

- alias **Send mail as** nebo alias Google Workspace, například `sales@example.com`,
- plus adresu, například `me+invoices@gmail.com`. Plus adresa odpovídá pouze sama sobě: `me@gmail.com` neodpovídá poště odeslané na `me+invoices@gmail.com` ani naopak.

## Po spuštění běhu

| `gmailAfterAction` | Účinek v Gmailu |
|--------------------|-----------------|
| `none` | Nic. E-mail zůstane tak, jak je (výchozí) |
| `markRead` | Označí e-mail jako přečtený |
| `archive` | Odebere jej z doručené pošty |
| `markReadAndArchive` | Obojí |
| `trash` | Přesune jej do Koše, kde jej Gmail uchová 30 dní |

Heym akci provede po spuštění běhu e-mailu bez ohledu na výsledek běhu, také když běh čeká na lidskou revizi nebo běží na jiné [instanci](../reference/cluster.md). Pokud běh vůbec nešlo spustit, e-mail zůstane nedotčen. Akce, kterou Gmail odmítne, se zaznamená do logu a další e-mail se přesto spustí. Heym nikdy nemaže poštu trvale.

Trigger, jehož akce přesune e-mail mimo schránku (archivace, Koš), může způsobit, že jej jiný Gmail Trigger na stejné schránce nezachytí, pokud se dotazuje později. Takovým workflow dejte stejný trigger, nebo místo toho použijte `markRead`.

## Sémantika triggeru

- První kontrola zaznamená aktuální stav schránky a **nepřehrává** starší e-maily.
- Každý nový e-mail spustí samostatný běh s `trigger_source = "gmail"`, nejvýše jednou, také v instalacích s více workery a více instancemi.
- Jedna kontrola zpracuje nejvýše 50 e-mailů; zbytek se spustí při další kontrole.
- Když se přihlašovací údaj znovu připojí k jinému účtu Google nebo Gmail přestane uchovávat historii schránky od poslední kontroly (po přibližně týdnu vypnutí), trigger znovu zaznamená aktuální stav schránky bez spouštění běhů.
- Vypnutí a opětovné zapnutí triggeru začne od stavu schránky v daném okamžiku.

## Výstupní pole

Payload `email` má stejná pole jako [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), bez IMAP `uid`, a navíc:

| Výraz | Popis |
|------------|-------------|
| `$nodeLabel.email.id` | ID zprávy Gmail |
| `$nodeLabel.email.threadId` | ID vlákna Gmail |
| `$nodeLabel.email.labelIds` | Štítky Gmailu u zprávy, například `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | Krátký náhled těla od Gmailu |
| `$nodeLabel.attachments` | Jedna položka na přílohu v pořadí e-mailu |
| `$nodeLabel.file_ids` | ID souborů Drive uložených příloh; `[]`, když je přepínač vypnutý |
| `$nodeLabel.triggered_at` | ISO časové razítko spuštění workflow |

## Přílohy v Heym Drive

**Download attachments to Drive** funguje jako u [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): stejná pole položek `attachments` a hodnoty `skipped_reason`, nejvýše 10 příloh na e-mail, každá v limitu velikosti souboru Drive. Heym během běhu znovu načte e-mail podle jeho ID Gmail, takže e-mail přesunutý akcí po běhu do Koše lze stále přečíst. Tyto běhy zůstávají na [hlavní instanci](../reference/cluster.md), kde jsou soubory Drive.

## Příklady workflow

**Doručená pošta Primary → shrnutí → označit jako přečtené**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger** s označením `supportGmail`, schránka **Primary tab**, po spuštění běhu **Mark as read**
- **LLM** uživatelská zpráva: `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**Štítek faktur → přečtení PDF → archivace**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger** s označením `invoiceGmail`, schránka **A label…** `Invoices`, **Mark as read and archive**
- **Agent** uživatelská zpráva: `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## Poznámky

- Pro poskytovatele pošty jiné než Gmail použijte [IMAP Trigger](./imap-trigger-node.md).
- Obsah příloh se nikdy nedostane do vstupu workflow ani historie spuštění; pouze metadata.
- Workflow, které sleduje `sent` a zároveň odesílá e-maily stejným účtem, spouští samo sebe. Nejprve filtrujte podle příjemce nebo předmětu.

## Související

- [Triggers](../reference/triggers.md): všechny vstupní body workflow
- [Integrace třetích stran](../reference/integrations.md#gmail-oauth2): nastavení přihlašovacích údajů Gmail
- [Sdílení přihlašovacích údajů](../reference/credentials-sharing.md#gmail-mailbox-access): co sdílení přihlašovacích údajů Gmail umožňuje
- [Gmail Send](./gmail-send-node.md): odpověď ze stejného účtu Gmail
- [Send Email](./send-email-node.md): odpověď na příchozí e-mail nebo jeho přeposlání přes SMTP
