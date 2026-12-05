# Outlook Trigger

Uzel **Outlook Trigger** sleduje schránku Outlook.com nebo Microsoft 365 (pracovní či školní) prostřednictvím Microsoft Graph a spustí workflow jednou pro každý nový e-mail. Dělá vše, co [IMAP Trigger](./imap-trigger-node.md), se stejným výstupem `email`, a přidává to, co má Outlook: schránku Focused a Other, poštovní složky, označené e-maily, aliasy a akci, kterou Heym s e-mailem provede po spuštění jeho běhu, například označení jako přečtený.

## Přehled

| Vlastnost | Hodnota |
|----------|-------|
| Vstupy | 0 |
| Výstupy | 1 |
| Výstup | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametry

| Parametr | Typ | Popis |
|-----------|------|-------------|
| `credentialId` | UUID | Přihlašovací údaj `outlook` (Microsoft OAuth) |
| `pollIntervalMinutes` | Integer | Jak často Heym kontroluje schránku. Minimum a výchozí hodnota `1` |
| `outlookMailbox` | String | Která pošta spustí běh. Viz [Schránky](#mailboxes). Výchozí `inbox` |
| `outlookFolderId` | String | ID poštovní složky, když má `outlookMailbox` hodnotu `folder`. `outlookFolderName` zachovává svou cestu, například `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Flagged email only**. Běh spustí pouze označené e-maily ve schránce. Viz [Označené e-maily](#flagged-email). Ve výchozím nastavení vypnuto |
| `outlookAliases` | String[] | Běh spustí pouze e-mail odeslaný nebo doručený na jednu z těchto adres. Prázdná hodnota znamená jakoukoli adresu |
| `outlookAfterAction` | String | Co Heym s e-mailem provede po spuštění jeho běhu. Viz [Po spuštění běhu](#after-the-run-starts). Výchozí `none` |
| `outlookDownloadAttachments` | Boolean | **Download attachments to Drive**. Během běhu uloží každou přílohu do Heym Drive vlastníka workflow. Ve výchozím nastavení vypnuto |

Tato pole obsahují prosté hodnoty, nikoli výrazy: polling je načte ještě předtím, než existuje jakýkoli běh.

## Průvodce nastavením

### 1. Vytvořte přihlašovací údaj `outlook`

1. V [Microsoft Entra admin center](https://entra.microsoft.com) otevřete **App registrations → New registration**. V části **Supported account types** zvolte účty, které se mají připojit: libovolná organizace plus osobní účty Microsoft, nebo pouze vaše organizace.
2. Přidejte identifikátor URI pro přesměrování typu **Web**: `https://your-heym-domain/api/credentials/outlook/oauth/callback`. Pro místní vývoj použijte původ Heym ve svém prohlížeči se stejnou cestou.
3. V části **API permissions** přidejte delegovaná oprávnění Microsoft Graph `Mail.ReadWrite`, `Mail.Send`, `User.Read` a `offline_access`. Pokud vaše organizace nedovoluje uživatelům souhlas s aplikacemi, klikne správce na **Grant admin consent**.
4. V části **Certificates & secrets** vytvořte tajný klíč klienta a zkopírujte jeho **Value**.
5. Otevřete **Dashboard → Credentials → New → Outlook Mail (OAuth2)**, zadejte název, **Application (client) ID**, tajný klíč klienta a **Tenant**, poté klikněte na **Connect** a přihlaste se ke schránce, kterou chcete sledovat.

| Tenant | Kdo se může připojit |
|--------|-----------------|
| `common` (výchozí) | Pracovní, školní a osobní účty Microsoft |
| `organizations` | Libovolný pracovní nebo školní účet |
| `consumers` | Pouze účty Outlook.com, Hotmail a Live |
| ID nebo doména tenanta, například `contoso.com` | Účty této jedné organizace |

Tokeny jsou v úložišti šifrovány a automaticky obnovovány. `Mail.ReadWrite` umožňuje Heymu číst poštu, označovat ji jako přečtenou a přesouvat mezi složkami a `Mail.Send` umožňuje uzlu [Outlook Send](./outlook-send-node.md) odesílat ze schránky. Heym nikdy nemaže poštu trvale. Po připojení přihlašovací údaj zobrazí připojenou adresu.

### 2. Přidejte uzel do svého workflow

1. Přetáhněte **Outlook Trigger** na plátno a vyberte svůj přihlašovací údaj `outlook`.
2. Zvolte **Mailbox**. U možnosti **A folder…** vyberte ze seznamu jednu ze složek účtu; vnořené složky zobrazují svou cestu.
3. Zapněte **Flagged email only**, aby se běhy spouštěly pouze pro e-maily, které označíte.
4. Volitelně uveďte adresy v poli **Only email sent to**. Vlastní adresy účtu (primární adresa a její aliasy) se zobrazují jako čipy, na které lze kliknout.
5. Zvolte, co se má stát **After the run starts**, a zapněte **Download attachments to Drive**, pokud pozdější uzel soubory potřebuje.

### Exchange Server (on-premises)

Pro organizaci, která provozuje vlastní Exchange Server místo Microsoft 365, zvolte v přihlašovacím údaji `outlook` možnost **Sign in with → Exchange Server (on-premises)** a zadejte e-mailovou adresu a heslo Windows; uživatelské jméno (prázdné pole znamená přihlášení e-mailovou adresou) a server jsou volitelné. Heym čte schránku prostřednictvím Exchange Web Services; viz [přihlášení k Exchange Serveru](../reference/integrations.md#exchange-server-on-premises). Funguje každá schránka kromě **Focused** a **Other**, které Exchange Server nemá. Pokud Exchange heslo odmítne, trigger přestane provádět kontroly, dokud se přihlašovací údaj neaktualizuje.

## Schránky

| `outlookMailbox` | Spouští běh pro |
|------------------|------------------|
| `inbox` | Každý e-mail přijatý v doručené poště |
| `focused` | E-mail v doručené poště v **Focused** |
| `other` | E-mail v doručené poště v **Other** |
| `important` | E-mail označený vysokou důležitostí v jakékoli složce, která přijímá poštu |
| `sent` | E-mail, který účet odešle (Sent Items) |
| `all` | Všechna přijatá pošta včetně archivované a zařazené. Sent Items, Drafts, Deleted Items, Junk Email a Outbox jsou vynechány |
| `folder` | E-mail ve zvolené složce, například ve složce, do které pravidlo Outlooku zařazuje poštu |

Běh se spustí, když je e-mail přijat do schránky. Pošta, kterou pravidlo Outlooku zařadí do složky, se počítá pro tuto složku. Ruční přesunutí staršího e-mailu do složky běh nespustí; použijte **Flagged email only**, pokud chcete starší e-maily vybírat sami.

## Označené e-maily

Když je zapnuto **Flagged email only** (`outlookFlaggedOnly`), běh spustí pouze označené e-maily ve zvolené schránce:

- Označení e-mailu spustí jeho běh při další kontrole, bez ohledu na stáří e-mailu.
- E-mail, který dorazí už označený (například pravidlem), také spustí běh.
- E-mail označený před zapnutím triggeru běhy nespouští.
- Odznačení e-mailu a opětovné označení spustí další běh. Označení příznaku jako dokončeného se počítá jako odznačení.

Kombinuje se s každou schránkou: **Inbox** plus **Flagged email only** reaguje na označení v doručené poště, **All mail** na označení kdekoli. Trigger sleduje až 1 000 označených e-mailů na schránku.

## Aliasy

Když jsou v poli **Only email sent to** (`outlookAliases`) uvedeny adresy, e-mail spustí běh pouze tehdy, když je jedna z nich mezi jeho adresami `To`, `Cc`, `Delivered-To`, `X-Original-To` nebo `X-Forwarded-To`. Porovnávání ignoruje velikost písmen.

Použijte jej pro:

- alias Microsoft 365 (další adresu schránky), například `sales@contoso.com`,
- plus adresu, například `me+invoices@contoso.com`. Plus adresa odpovídá pouze sama sobě.

## Po spuštění běhu

| `outlookAfterAction` | Účinek v Outlooku |
|----------------------|-------------------|
| `none` | Nic. E-mail zůstane tak, jak je (výchozí) |
| `markRead` | Označí e-mail jako přečtený |
| `archive` | Přesune jej do složky Archive |
| `markReadAndArchive` | Obojí |
| `delete` | Přesune jej do Deleted Items, odkud jej lze obnovit |

Heym akci provede po spuštění běhu e-mailu bez ohledu na výsledek běhu, také když běh čeká na lidskou revizi nebo běží na jiné [instanci](../reference/cluster.md). Pokud běh vůbec nešlo spustit, e-mail zůstane nedotčen. Akce, kterou Outlook odmítne (například **Archive** ve schránce bez složky Archive), se zaznamená do logu a další e-mail se přesto spustí. Heym nikdy nemaže poštu trvale.

## Sémantika triggeru

- První kontrola zaznamená aktuální stav schránky a **nepřehrává** starší e-maily.
- Každý nový e-mail spustí samostatný běh s `trigger_source = "outlook"`, nejvýše jednou, také v instalacích s více workery a více instancemi.
- E-mail, který se ve schránce objeví do 10 minut po přijetí, stále spustí svůj běh.
- Jedna kontrola zpracuje nejvýše 50 e-mailů; zbytek se spustí při další kontrole.
- Změna účtu, schránky, složky nebo možnosti **Flagged email only** znovu zaznamená aktuální stav schránky bez spouštění běhů.
- Vypnutí a opětovné zapnutí triggeru začne od stavu schránky v daném okamžiku.

## Výstupní pole

Payload `email` má stejná pole jako [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), bez IMAP `uid`, a navíc:

| Výraz | Popis |
|------------|-------------|
| `$nodeLabel.email.id` | ID zprávy Outlook (zůstává stejné, když se e-mail přesouvá mezi složkami) |
| `$nodeLabel.email.conversationId` | ID konverzace Outlook |
| `$nodeLabel.email.folderId` | ID složky, ve které se e-mail nachází |
| `$nodeLabel.email.categories` | Kategorie Outlooku u e-mailu, například `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal` nebo `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` nebo `other` |
| `$nodeLabel.email.flagged` | Zda je e-mail označený |
| `$nodeLabel.email.isRead` | Zda byl e-mail přečtený, když jej kontrola viděla |
| `$nodeLabel.email.webLink` | Odkaz, který otevře e-mail v Outlooku na webu |
| `$nodeLabel.email.snippet` | Krátký náhled těla od Outlooku |
| `$nodeLabel.attachments` | Jedna položka na přílohu v pořadí e-mailu |
| `$nodeLabel.file_ids` | ID souborů Drive uložených příloh; `[]`, když je přepínač vypnutý |
| `$nodeLabel.triggered_at` | ISO časové razítko spuštění workflow |

## Přílohy v Heym Drive

**Download attachments to Drive** funguje jako u [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): stejná pole položek `attachments` a hodnoty `skipped_reason`, nejvýše 10 příloh na e-mail, každá v limitu velikosti souboru Drive. Heym během běhu znovu načte e-mail podle jeho ID Outlook, takže e-mail přesunutý akcí po běhu do Archive nebo Deleted Items lze stále přečíst. Tyto běhy zůstávají na [hlavní instanci](../reference/cluster.md), kde jsou soubory Drive.

## Příklady workflow

**Doručená pošta Focused → shrnutí → označit jako přečtené**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** s označením `supportOutlook`, schránka **Focused Inbox**, po spuštění běhu **Mark as read**
- **LLM** uživatelská zpráva: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**Označení e-mailu → vytvoření navazujícího úkolu**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** s označením `flaggedOutlook`, schránka **Inbox**, zapnuto **Flagged email only**
- **Agent** uživatelská zpráva: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Složka faktur → přečtení PDF → archivace**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** s označením `invoiceOutlook`, schránka **A folder…** `Inbox / Invoices`, **Mark as read and move to Archive**
- **Agent** uživatelská zpráva: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Poznámky

- Pro Gmail použijte [Gmail Trigger](./gmail-trigger-node.md) a pro jiné poskytovatele pošty [IMAP Trigger](./imap-trigger-node.md). Microsoft 365 už nepřijímá hesla přes IMAP, takže pro schránky Outlook upřednostněte tento uzel.
- Trigger čte vlastní schránku přihlášeného uživatele.
- Obsah příloh se nikdy nedostane do vstupu workflow ani historie spuštění; pouze metadata.
- Workflow, které sleduje `sent` a zároveň odesílá e-maily stejným účtem, spouští samo sebe. Nejprve filtrujte podle příjemce nebo předmětu.

## Související

- [Triggers](../reference/triggers.md): všechny vstupní body workflow
- [Integrace třetích stran](../reference/integrations.md#outlook-mail-oauth2): nastavení přihlašovacích údajů Outlook
- [Sdílení přihlašovacích údajů](../reference/credentials-sharing.md#outlook-mailbox-access): co sdílení přihlašovacích údajů Outlook umožňuje
- [Outlook Send](./outlook-send-node.md): odpověď ze stejné schránky Outlook
- [Send Email](./send-email-node.md): odpověď na příchozí e-mail nebo jeho přeposlání přes SMTP
