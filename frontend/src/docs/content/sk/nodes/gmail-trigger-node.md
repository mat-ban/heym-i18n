# Gmail Trigger

Uzol **Gmail Trigger** sleduje schránku Gmail alebo Google Workspace prostredníctvom Gmail API a spustí workflow raz pre každý nový e-mail. Robí všetko, čo [IMAP Trigger](./imap-trigger-node.md), s rovnakým výstupom `email`, a pridáva to, čo má iba Gmail: karty doručenej pošty (Primary, Promotions a ďalšie), štítky, aliasy a akciu, ktorú Heym vykoná s e-mailom po spustení jeho behu, napríklad označenie ako prečítaný.

## Prehľad

| Vlastnosť | Hodnota |
|----------|-------|
| Vstupy | 0 |
| Výstupy | 1 |
| Výstup | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametre

| Parameter | Typ | Popis |
|-----------|------|-------------|
| `credentialId` | UUID | Prihlasovacie údaje `gmail` (Google OAuth) |
| `pollIntervalMinutes` | Integer | Ako často Heym kontroluje schránku. Minimum a predvolená hodnota `1` |
| `gmailMailbox` | String | Ktorá pošta spustí beh. Pozri [Schránky](#mailboxes). Predvolené `inbox` |
| `gmailLabelId` | String | ID štítku Gmailu, keď má `gmailMailbox` hodnotu `label`. `gmailLabelName` zachováva jeho zobrazovaný názov |
| `gmailAliases` | String[] | Beh spustí iba e-mail odoslaný alebo doručený na jednu z týchto adries. Prázdna hodnota znamená akúkoľvek adresu |
| `gmailAfterAction` | String | Čo Heym vykoná s e-mailom po spustení jeho behu. Pozri [Po spustení behu](#after-the-run-starts). Predvolené `none` |
| `gmailDownloadAttachments` | Boolean | **Download attachments to Drive**. Počas behu uloží každú prílohu do Heym Drive vlastníka workflowu. Predvolene vypnuté |

Tieto polia obsahujú jednoduché hodnoty, nie výrazy: polling ich načíta ešte predtým, než existuje akýkoľvek beh.

## Sprievodca nastavením

### 1. Vytvorenie prihlasovacích údajov `gmail`

1. V [Google Cloud Console](https://console.cloud.google.com) povoľte **Gmail API**.
2. Nakonfigurujte obrazovku súhlasu OAuth a vytvorte klienta OAuth pre **Web application**. Ak je aplikácia v testovacom režime, pridajte svoj účet Google ako testovacieho používateľa.
3. Zaregistrujte `https://your-heym-domain/api/credentials/gmail/oauth/callback` ako autorizovaný identifikátor URI na presmerovanie. Pre lokálny vývoj použite origin Heym vo svojom prehliadači s rovnakou cestou.
4. Otvorte **Dashboard → Credentials → New → Gmail (OAuth2)**, zadajte názov, Client ID a Client Secret, potom kliknite na **Connect** a prihláste sa účtom Gmail, ktorý chcete sledovať.
5. Povoľte Heymu čítať, odosielať a organizovať poštu (`gmail.modify`). Prihlasovacie údaje potom zobrazia pripojenú adresu.

Tokeny sú v úložišti šifrované a automaticky obnovované. `gmail.modify` umožňuje Heymu čítať poštu, meniť štítky a presúvať poštu do koša a uzlu [Gmail Send](./gmail-send-node.md) odosielať z účtu. Trvalé mazanie pošty neumožňuje.

### 2. Pridanie uzla do workflowu

1. Presuňte **Gmail Trigger** na plátno a vyberte svoje prihlasovacie údaje `gmail`.
2. Zvoľte **Mailbox**. Pri možnosti **A label…** vyberte zo zoznamu jeden zo štítkov účtu.
3. Voliteľne uveďte adresy v poli **Only email sent to**. Vlastné adresy účtu (primárna adresa a aliasy **Send mail as**) sa zobrazujú ako čipy, na ktoré možno kliknúť.
4. Zvoľte, čo sa má stať **After the run starts**, a zapnite **Download attachments to Drive**, ak neskorší uzol súbory potrebuje.

## Schránky

| `gmailMailbox` | Spúšťa beh pre |
|----------------|------------------|
| `inbox` | Každý e-mail v doručenej pošte bez ohľadu na kartu |
| `primary` | E-mail v doručenej pošte na karte **Primary**, teda mimo Social, Promotions, Updates a Forums |
| `social`, `promotions`, `updates`, `forums` | E-mail v doručenej pošte na danej karte |
| `important` | E-mail, ktorý Gmail označí ako dôležitý |
| `starred` | E-mail, ktorému dáte hviezdičku |
| `sent` | E-mail, ktorý účet odošle |
| `all` | Všetka prijatá pošta vrátane archivovanej (napríklad správy, ktoré filter Gmailu preskočí v doručenej pošte). Vlastná odoslaná pošta účtu je vynechaná |
| `label` | E-mail s vybraným štítkom |

Beh sa spustí, keď e-mail príde do schránky, a tiež keď je do nej neskôr presunutý alebo označený štítkom: pridanie hviezdičky spustí beh `starred` a filter Gmailu, ktorý použije štítok, spustí beh `label`. E-mail, ktorý schránku opustí a vráti sa, spustí nový beh, rovnako ako správa presunutá späť do priečinka IMAP. Koncepty, Spam a Kôš nikdy nespúšťajú behy.

## Aliasy

Keď sú v poli **Only email sent to** (`gmailAliases`) uvedené adresy, e-mail spustí beh iba vtedy, keď je jedna z nich medzi jeho adresami `To`, `Cc`, `Delivered-To`, `X-Original-To` alebo `X-Forwarded-To`. Porovnávanie ignoruje veľkosť písmen a pri adresách `gmail.com` ignoruje bodky, ktoré ignoruje Gmail, takže `jane.doe@gmail.com` zodpovedá `janedoe@gmail.com`.

Použite ho pre:

- alias **Send mail as** alebo alias Google Workspace, napríklad `sales@example.com`,
- plus adresu, napríklad `me+invoices@gmail.com`. Plus adresa zodpovedá iba sama sebe: `me@gmail.com` nezodpovedá pošte odoslanej na `me+invoices@gmail.com` ani naopak.

## Po spustení behu

| `gmailAfterAction` | Účinok v Gmaile |
|--------------------|-----------------|
| `none` | Nič. E-mail zostane tak, ako je (predvolené) |
| `markRead` | Označí e-mail ako prečítaný |
| `archive` | Odstráni ho z doručenej pošty |
| `markReadAndArchive` | Oboje |
| `trash` | Presunie ho do Koša, kde ho Gmail uchová 30 dní |

Heym vykoná akciu po spustení behu e-mailu bez ohľadu na výsledok behu, aj keď beh čaká na ľudskú revíziu alebo beží na inej [inštancii](../reference/cluster.md). Ak beh vôbec nebolo možné spustiť, e-mail zostane nedotknutý. Akciu, ktorú Gmail odmietne, zaznamená do logu a ďalší e-mail sa napriek tomu spustí. Heym nikdy nemaže poštu trvalo.

Trigger, ktorého akcia presunie e-mail mimo schránky (archivácia, Kôš), môže spôsobiť, že ho iný Gmail Trigger na tej istej schránke nezachytí, ak sa dotazuje neskôr. Takýmto workflowom dajte rovnaký trigger alebo namiesto toho použite `markRead`.

## Sémantika triggera

- Prvá kontrola zaznamená aktuálny stav schránky a **neprehráva** staršie e-maily.
- Každý nový e-mail spustí samostatný beh s `trigger_source = "gmail"`, najviac raz, aj v inštaláciách s viacerými workermi a viacerými inštanciami.
- Jedna kontrola spracuje najviac 50 e-mailov; zvyšok sa spustí pri ďalšej kontrole.
- Keď sa prihlasovacie údaje znovu pripoja k inému účtu Google alebo Gmail prestane uchovávať históriu schránky od poslednej kontroly (po približne týždni vypnutia), trigger znovu zaznamená aktuálny stav schránky bez spúšťania behov.
- Vypnutie a opätovné zapnutie triggera začne od stavu schránky v danom okamihu.

## Výstupné polia

Payload `email` má rovnaké polia ako [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), bez IMAP `uid`, a navyše:

| Výraz | Popis |
|------------|-------------|
| `$nodeLabel.email.id` | ID správy Gmail |
| `$nodeLabel.email.threadId` | ID vlákna Gmail |
| `$nodeLabel.email.labelIds` | Štítky Gmailu pri správe, napríklad `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | Krátky náhľad tela od Gmailu |
| `$nodeLabel.attachments` | Jedna položka na prílohu v poradí e-mailu |
| `$nodeLabel.file_ids` | ID súborov Drive uložených príloh; `[]`, keď je prepínač vypnutý |
| `$nodeLabel.triggered_at` | ISO časová značka spustenia workflowu |

## Prílohy v Heym Drive

**Download attachments to Drive** funguje ako pri [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): rovnaké polia položiek `attachments` a hodnoty `skipped_reason`, najviac 10 príloh na e-mail, každá v limite veľkosti súboru Drive. Heym počas behu znovu načíta e-mail podľa jeho ID Gmail, takže e-mail presunutý akciou po behu do Koša možno stále prečítať. Tieto behy zostávajú na [hlavnej inštancii](../reference/cluster.md), kde sú súbory Drive.

## Príklady workflowov

**Doručená pošta Primary → zhrnutie → označiť ako prečítané**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger** s označením `supportGmail`, schránka **Primary tab**, po spustení behu **Mark as read**
- **LLM** používateľská správa: `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**Štítok faktúr → prečítanie PDF → archivácia**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger** s označením `invoiceGmail`, schránka **A label…** `Invoices`, **Mark as read and archive**
- **Agent** používateľská správa: `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## Poznámky

- Pre poskytovateľov pošty iných ako Gmail použite [IMAP Trigger](./imap-trigger-node.md).
- Obsah príloh sa nikdy nedostane do vstupu workflowu ani histórie spustení; iba metadáta.
- Workflow, ktoré sleduje `sent` a zároveň odosiela e-maily rovnakým účtom, spúšťa samo seba. Najprv filtrujte podľa príjemcu alebo predmetu.

## Súvisiace

- [Triggery](../reference/triggers.md): všetky vstupné body workflowu
- [Integrácie tretích strán](../reference/integrations.md#gmail-oauth2): nastavenie prihlasovacích údajov Gmail
- [Zdieľanie prihlasovacích údajov](../reference/credentials-sharing.md#gmail-mailbox-access): čo zdieľanie prihlasovacích údajov Gmail umožňuje
- [Gmail Send](./gmail-send-node.md): odpoveď z rovnakého účtu Gmail
- [Send Email](./send-email-node.md): odpoveď na prichádzajúci e-mail alebo jeho preposlanie cez SMTP
