# Outlook Send

Uzel **Outlook Send** odesílá e-mail ze schránky Outlook.com nebo Microsoft 365 (pracovní či školní) prostřednictvím Microsoft Graph. Má všechna pole uzlu [Send Email](./send-email-node.md) (To, Cc, Bcc, Subject, Body a přílohy z Drive) a používá stejný přihlašovací údaj `outlook` jako [Outlook Trigger](./outlook-trigger-node.md). Microsoft ruší přihlašování heslem přes SMTP, takže toto je způsob odesílání ze schránky Microsoft. Odeslaný e-mail se zobrazí ve složce **Sent Items**.

## Přehled

| Vlastnost | Hodnota |
|----------|-------|
| Vstupy | 1 |
| Výstupy | 1 |
| Výstup | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## Parametry

| Parametr | Typ | Popis |
|-----------|------|-------------|
| `credentialId` | UUID | Přihlašovací údaj `outlook` (Microsoft OAuth) |
| `fromAddress` | expression | Volitelné. Jiná adresa, ze které se má odesílat: alias účtu nebo sdílená schránka, ze které účet může odesílat. Prázdné pole odešle jako přihlášený účet |
| `to` | expression | Příjemce/příjemci. Pro více příjemců je oddělte čárkou; jméno v uvozovkách, například `"Doe, John" <john@example.com>`, se počítá jako jedna adresa |
| `cc` | expression | Příjemce/příjemci v kopii (CC) |
| `bcc` | expression | Příjemce/příjemci v skryté kopii (BCC). Skryté před ostatními příjemci |
| `subject` | expression | Předmět e-mailu |
| `emailBody` | expression | Tělo e-mailu. Tělo s HTML značkami, jako jsou `<p>`, `<div>`, `<table>` nebo `<br>`, se odešle jako HTML, vše ostatní jako text |
| `attachments` | expression | ID souborů z [Drive](./drive-node.md) oddělená čárkou, která mají být přiložena. Přiložit lze pouze soubory vlastněné vlastníkem workflow nebo sdílené s jedním z jeho týmů |

Prázdné pole Subject nebo Body zůstane prázdné. Každé textové pole přijímá výrazy `$` a každé z nich lze přenechat [Agentovi](./agent-node.md), když je uzel připojen jako nástroj.

## Průvodce nastavením

1. Vytvořte přihlašovací údaj `outlook` podle popisu v části [nastavení Outlook Triggeru](./outlook-trigger-node.md#setup-guide). Odesílání vyžaduje delegované oprávnění Microsoft Graph `Mail.Send` vedle `Mail.ReadWrite`, `User.Read` a `offline_access`.
2. Přetáhněte **Outlook Send** na plátno a vyberte přihlašovací údaj.
3. Ponechte **From** prázdné, chcete-li odesílat jako účet, nebo zadejte jinou adresu. Vlastní adresy účtu se zobrazují pod polem.
4. Vyplňte **To**, **Subject** a **Body** a volitelně **Cc**, **Bcc** a **Attachments**.

### Přihlašovací údaje připojené před Outlook Send

Přihlašovací údaj Outlook připojený před vznikem tohoto uzlu získal pouze `Mail.ReadWrite`, což odesílání neumožňuje. Jeho triggery dál fungují. Chcete-li s ním odesílat, přidejte `Mail.Send` do oprávnění API aplikace, poté otevřete přihlašovací údaj v **Credentials** a znovu klikněte na **Connect**. Do té doby uzel pod přihlašovacím údajem zobrazuje připomínku a běh před odesláním selže.

### Exchange Server (on-premises)

Přihlašovací údaj `outlook`, který se přihlašuje k vlastnímu Exchange Serveru organizace, odesílá prostřednictvím Exchange Web Services a uchovává kopii v Sent Items. Nevyžaduje oprávnění `Mail.Send` ani opětovné připojení; viz [přihlášení k Exchange Serveru](../reference/integrations.md#exchange-server-on-premises).

## Adresa odesílatele

O tom, kdo může odesílat z které adresy, rozhoduje Exchange. Odesílání z aliasu funguje, když to organizace povoluje, a odesílání ze sdílené schránky vyžaduje oprávnění **Send As** na této schránce. Když Microsoft adresu From odmítne, uzel selže s uvedením důvodu.

## Příklad

```json
{
  "type": "outlookSend",
  "data": {
    "label": "sendQuote",
    "credentialId": "outlook-credential-uuid",
    "to": "$crmLookup.body.contact_email",
    "cc": "sales@contoso.com",
    "subject": "Your quote $crmLookup.body.quote_number",
    "emailBody": "Hello $crmLookup.body.contact_name,\n\nYour quote is attached.\n\nBest regards",
    "attachments": "$quotePdf.id"
  }
}
```

## Poznámky

- Velké přílohy (3 MB a více) se nahrávají po částech, takže zpráva může být tak velká, jak schránka povoluje (ve výchozím nastavení 35 MB v Microsoft 365).
- Běh s přílohami probíhá na hlavní instanci clusteru, kde jsou uloženy soubory Drive. Bez příloh může běžet na kterékoli instanci.
- Pro jiné poskytovatele pošty použijte [Send Email](./send-email-node.md).

## Související

- [Outlook Trigger](./outlook-trigger-node.md): spuštění workflow při novém e-mailu v Outlooku
- [Gmail Send](./gmail-send-node.md): stejný uzel pro Gmail
- [Send Email](./send-email-node.md): odesílání přes libovolný SMTP server
- [Integrace třetích stran](../reference/integrations.md#outlook-mail-oauth2): nastavení přihlašovacích údajů Outlook
- [Sdílení přihlašovacích údajů](../reference/credentials-sharing.md#outlook-mailbox-access): co sdílení přihlašovacích údajů Outlook umožňuje
