# Outlook Trigger

Uzol **Outlook Trigger** sleduje schránku Outlook.com alebo Microsoft 365 (pracovnú či školskú) prostredníctvom Microsoft Graph a spustí workflow raz pre každý nový e-mail. Robí všetko, čo [IMAP Trigger](./imap-trigger-node.md), s rovnakým výstupom `email`, a pridáva to, čo má Outlook: schránku Focused a Other, poštové priečinky, označené e-maily, aliasy a akciu, ktorú Heym vykoná s e-mailom po spustení jeho behu, napríklad označenie ako prečítaný.

## Prehľad

| Vlastnosť | Hodnota |
|----------|-------|
| Vstupy | 0 |
| Výstupy | 1 |
| Výstup | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametre

| Parameter | Typ | Popis |
|-----------|------|-------------|
| `credentialId` | UUID | Prihlasovacie údaje `outlook` (Microsoft OAuth) |
| `pollIntervalMinutes` | Integer | Ako často Heym kontroluje schránku. Minimum a predvolená hodnota `1` |
| `outlookMailbox` | String | Ktorá pošta spustí beh. Pozri [Schránky](#mailboxes). Predvolené `inbox` |
| `outlookFolderId` | String | ID poštového priečinka, keď má `outlookMailbox` hodnotu `folder`. `outlookFolderName` zachováva svoju cestu, napríklad `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Flagged email only**. Beh spustia iba označené e-maily v schránke. Pozri [Označené e-maily](#flagged-email). Predvolene vypnuté |
| `outlookAliases` | String[] | Beh spustí iba e-mail odoslaný alebo doručený na jednu z týchto adries. Prázdna hodnota znamená akúkoľvek adresu |
| `outlookAfterAction` | String | Čo Heym vykoná s e-mailom po spustení jeho behu. Pozri [Po spustení behu](#after-the-run-starts). Predvolené `none` |
| `outlookDownloadAttachments` | Boolean | **Download attachments to Drive**. Počas behu uloží každú prílohu do Heym Drive vlastníka workflowu. Predvolene vypnuté |

Tieto polia obsahujú jednoduché hodnoty, nie výrazy: polling ich načíta ešte predtým, než existuje akýkoľvek beh.

## Sprievodca nastavením

### 1. Vytvorenie prihlasovacích údajov `outlook`

1. V [Microsoft Entra admin center](https://entra.microsoft.com) otvorte **App registrations → New registration**. V časti **Supported account types** zvoľte účty, ktoré sa majú pripojiť: ľubovoľná organizácia plus osobné účty Microsoft, alebo iba vaša organizácia.
2. Pridajte identifikátor URI na presmerovanie typu **Web**: `https://your-heym-domain/api/credentials/outlook/oauth/callback`. Pre lokálny vývoj použite origin Heym vo svojom prehliadači s rovnakou cestou.
3. V časti **API permissions** pridajte delegované oprávnenia Microsoft Graph `Mail.ReadWrite`, `Mail.Send`, `User.Read` a `offline_access`. Ak vaša organizácia nedovoľuje používateľom súhlas s aplikáciami, administrátor klikne na **Grant admin consent**.
4. V časti **Certificates & secrets** vytvorte tajný kľúč klienta a skopírujte jeho **Value**.
5. Otvorte **Dashboard → Credentials → New → Outlook Mail (OAuth2)**, zadajte názov, **Application (client) ID**, tajný kľúč klienta a **Tenant**, potom kliknite na **Connect** a prihláste sa do schránky, ktorú chcete sledovať.

| Tenant | Kto sa môže pripojiť |
|--------|-----------------|
| `common` (predvolené) | Pracovné, školské a osobné účty Microsoft |
| `organizations` | Ľubovoľný pracovný alebo školský účet |
| `consumers` | Iba účty Outlook.com, Hotmail a Live |
| ID alebo doména tenanta, napríklad `contoso.com` | Účty tejto jednej organizácie |

Tokeny sú v úložišti šifrované a automaticky obnovované. `Mail.ReadWrite` umožňuje Heymu čítať poštu, označovať ju ako prečítanú a presúvať medzi priečinkami a `Mail.Send` umožňuje uzlu [Outlook Send](./outlook-send-node.md) odosielať zo schránky. Heym nikdy nemaže poštu trvalo. Po pripojení prihlasovacie údaje zobrazia pripojenú adresu.

### 2. Pridanie uzla do workflowu

1. Presuňte **Outlook Trigger** na plátno a vyberte svoje prihlasovacie údaje `outlook`.
2. Zvoľte **Mailbox**. Pri možnosti **A folder…** vyberte zo zoznamu jeden z priečinkov účtu; vnorené priečinky zobrazujú svoju cestu.
3. Zapnite **Flagged email only**, aby sa behy spúšťali iba pre e-maily, ktoré označíte.
4. Voliteľne uveďte adresy v poli **Only email sent to**. Vlastné adresy účtu (primárna adresa a jej aliasy) sa zobrazujú ako čipy, na ktoré možno kliknúť.
5. Zvoľte, čo sa má stať **After the run starts**, a zapnite **Download attachments to Drive**, ak neskorší uzol súbory potrebuje.

### Exchange Server (on-premises)

Pre organizáciu, ktorá prevádzkuje vlastný Exchange Server namiesto Microsoft 365, zvoľte v prihlasovacích údajoch `outlook` možnosť **Sign in with → Exchange Server (on-premises)** a zadajte e-mailovú adresu a heslo Windows; používateľské meno (prázdne pole znamená prihlásenie e-mailovou adresou) a server sú voliteľné. Heym číta schránku prostredníctvom Exchange Web Services; pozri [prihlásenie k Exchange Serveru](../reference/integrations.md#exchange-server-on-premises). Funguje každá schránka okrem **Focused** a **Other**, ktoré Exchange Server nemá. Ak Exchange heslo odmietne, trigger prestane vykonávať kontroly, kým sa prihlasovacie údaje neaktualizujú.

## Schránky

| `outlookMailbox` | Spúšťa beh pre |
|------------------|------------------|
| `inbox` | Každý e-mail prijatý v doručenej pošte |
| `focused` | E-mail v doručenej pošte v **Focused** |
| `other` | E-mail v doručenej pošte v **Other** |
| `important` | E-mail označený vysokou dôležitosťou v akomkoľvek priečinku, ktorý prijíma poštu |
| `sent` | E-mail, ktorý účet odošle (Sent Items) |
| `all` | Všetka prijatá pošta vrátane archivovanej a zaradenej. Sent Items, Drafts, Deleted Items, Junk Email a Outbox sú vynechané |
| `folder` | E-mail vo vybranom priečinku, napríklad v priečinku, do ktorého pravidlo Outlooku zaraďuje poštu |

Beh sa spustí, keď je e-mail prijatý do schránky. Pošta, ktorú pravidlo Outlooku zaraďuje do priečinka, sa počíta pre tento priečinok. Ručné presunutie staršieho e-mailu do priečinka beh nespustí; použite **Flagged email only**, ak chcete staršie e-maily vyberať sami.

## Označené e-maily

Keď je zapnuté **Flagged email only** (`outlookFlaggedOnly`), beh spustia iba označené e-maily vo zvolenej schránke:

- Označenie e-mailu spustí jeho beh pri ďalšej kontrole bez ohľadu na vek e-mailu.
- E-mail, ktorý dorazí už označený (napríklad pravidlom), tiež spustí beh.
- E-mail označený pred zapnutím triggera behy nespúšťa.
- Odznačenie e-mailu a opätovné označenie spustí ďalší beh. Označenie príznaku ako dokončeného sa počíta ako odznačenie.

Kombinuje sa s každou schránkou: **Inbox** plus **Flagged email only** reaguje na označenie v doručenej pošte, **All mail** na označenie kdekoľvek. Trigger sleduje až 1 000 označených e-mailov na schránku.

## Aliasy

Keď sú v poli **Only email sent to** (`outlookAliases`) uvedené adresy, e-mail spustí beh iba vtedy, keď je jedna z nich medzi jeho adresami `To`, `Cc`, `Delivered-To`, `X-Original-To` alebo `X-Forwarded-To`. Porovnávanie ignoruje veľkosť písmen.

Použite ho pre:

- alias Microsoft 365 (ďalšiu adresu schránky), napríklad `sales@contoso.com`,
- plus adresu, napríklad `me+invoices@contoso.com`. Plus adresa zodpovedá iba sama sebe.

## Po spustení behu

| `outlookAfterAction` | Účinok v Outlooku |
|----------------------|-------------------|
| `none` | Nič. E-mail zostane tak, ako je (predvolené) |
| `markRead` | Označí e-mail ako prečítaný |
| `archive` | Presunie ho do priečinka Archive |
| `markReadAndArchive` | Oboje |
| `delete` | Presunie ho do Deleted Items, odkiaľ ho možno obnoviť |

Heym akciu vykoná po spustení behu e-mailu bez ohľadu na výsledok behu, aj keď beh čaká na ľudskú revíziu alebo beží na inej [inštancii](../reference/cluster.md). Ak beh vôbec nebolo možné spustiť, e-mail zostane nedotknutý. Akcia, ktorú Outlook odmietne (napríklad **Archive** v schránke bez priečinka Archive), sa zaznamená do logu a ďalší e-mail sa napriek tomu spustí. Heym nikdy nemaže poštu trvalo.

## Sémantika triggera

- Prvá kontrola zaznamená aktuálny stav schránky a **neprehráva** staršie e-maily.
- Každý nový e-mail spustí samostatný beh s `trigger_source = "outlook"`, najviac raz, aj v inštaláciách s viacerými workermi a viacerými inštanciami.
- E-mail, ktorý sa v schránke objaví do 10 minút po prijatí, stále spustí svoj beh.
- Jedna kontrola spracuje najviac 50 e-mailov; zvyšok sa spustí pri ďalšej kontrole.
- Zmena účtu, schránky, priečinka alebo možnosti **Flagged email only** znovu zaznamená aktuálny stav schránky bez spúšťania behov.
- Vypnutie a opätovné zapnutie triggera začne od stavu schránky v danom okamihu.

## Výstupné polia

Payload `email` má rovnaké polia ako [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), bez IMAP `uid`, a navyše:

| Výraz | Popis |
|------------|-------------|
| `$nodeLabel.email.id` | ID správy Outlook (zostáva rovnaké, keď sa e-mail presúva medzi priečinkami) |
| `$nodeLabel.email.conversationId` | ID konverzácie Outlook |
| `$nodeLabel.email.folderId` | ID priečinka, v ktorom sa e-mail nachádza |
| `$nodeLabel.email.categories` | Kategórie Outlooku pri e-maile, napríklad `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal` alebo `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` alebo `other` |
| `$nodeLabel.email.flagged` | Či je e-mail označený |
| `$nodeLabel.email.isRead` | Či bol e-mail prečítaný, keď ho kontrola videla |
| `$nodeLabel.email.webLink` | Odkaz, ktorý otvorí e-mail v Outlooku na webe |
| `$nodeLabel.email.snippet` | Krátky náhľad tela od Outlooku |
| `$nodeLabel.attachments` | Jedna položka na prílohu v poradí e-mailu |
| `$nodeLabel.file_ids` | ID súborov Drive uložených príloh; `[]`, keď je prepínač vypnutý |
| `$nodeLabel.triggered_at` | ISO časová značka spustenia workflowu |

## Prílohy v Heym Drive

**Download attachments to Drive** funguje ako pri [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): rovnaké polia položiek `attachments` a hodnoty `skipped_reason`, najviac 10 príloh na e-mail, každá v limite veľkosti súboru Drive. Heym počas behu znovu načíta e-mail podľa jeho ID Outlook, takže e-mail presunutý akciou po behu do Archive alebo Deleted Items možno stále prečítať. Tieto behy zostávajú na [hlavnej inštancii](../reference/cluster.md), kde sú súbory Drive.

## Príklady workflowov

**Doručená pošta Focused → zhrnutie → označiť ako prečítané**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** s označením `supportOutlook`, schránka **Focused Inbox**, po spustení behu **Mark as read**
- **LLM** používateľská správa: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**Označenie e-mailu → vytvorenie nadväzujúcej úlohy**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** s označením `flaggedOutlook`, schránka **Inbox**, zapnuté **Flagged email only**
- **Agent** používateľská správa: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Priečinok faktúr → prečítanie PDF → archivácia**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** s označením `invoiceOutlook`, schránka **A folder…** `Inbox / Invoices`, **Mark as read and move to Archive**
- **Agent** používateľská správa: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Poznámky

- Pre Gmail použite [Gmail Trigger](./gmail-trigger-node.md) a pre iných poskytovateľov pošty [IMAP Trigger](./imap-trigger-node.md). Microsoft 365 už neprijíma heslá cez IMAP, takže pre schránky Outlook uprednostnite tento uzol.
- Trigger číta vlastnú schránku prihláseného používateľa.
- Obsah príloh sa nikdy nedostane do vstupu workflowu ani histórie spustení; iba metadáta.
- Workflow, ktoré sleduje `sent` a zároveň odosiela e-maily rovnakým účtom, spúšťa samo seba. Najprv filtrujte podľa príjemcu alebo predmetu.

## Súvisiace

- [Triggery](../reference/triggers.md): všetky vstupné body workflowu
- [Integrácie tretích strán](../reference/integrations.md#outlook-mail-oauth2): nastavenie prihlasovacích údajov Outlook
- [Zdieľanie prihlasovacích údajov](../reference/credentials-sharing.md#outlook-mailbox-access): čo zdieľanie prihlasovacích údajov Outlook umožňuje
- [Outlook Send](./outlook-send-node.md): odpoveď z rovnakej schránky Outlook
- [Send Email](./send-email-node.md): odpoveď na prichádzajúci e-mail alebo jeho preposlanie cez SMTP
