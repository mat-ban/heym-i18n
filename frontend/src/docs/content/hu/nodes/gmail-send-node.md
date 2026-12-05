# Gmail Send

A **Gmail Send** csomópont e-mailt küld egy Gmail- vagy Google Workspace-fiókból a Gmail API-n keresztül, ugyanazzal a `gmail` hitelesítési adattal, mint a [Gmail Trigger](./gmail-trigger-node.md). Rendelkezik az [E-mail küldése](./send-email-node.md) csomópont összes mezőjével (To, Cc, Bcc, Subject, Body és Drive-mellékletek), és nincs szükség App Password vagy SMTP-kiszolgáló beállítására. Az elküldött e-mail a fiók **Sent** mappájában jelenik meg.

## Áttekintés

| Tulajdonság | Érték |
|----------|-------|
| Bemenetek | 1 |
| Kimenetek | 1 |
| Kimenet | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## Paraméterek

| Paraméter | Típus | Leírás |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail` hitelesítési adat (Google OAuth) |
| `fromAddress` | expression | Opcionális. A fiók egyik **Send mail as** címe. Üresen hagyva a fiók nevében küld, azzal a névvel, amelyet a Gmail megjelenít hozzá |
| `to` | expression | Címzett(ek). Több címzett esetén vesszővel elválasztva; az idézőjeles név, például `"Doe, John" <john@example.com>`, egy címzettnek számít |
| `cc` | expression | Másolatot kapó címzett(ek) |
| `bcc` | expression | Rejtett másolatot kapó címzett(ek). A többi címzett elől rejtve |
| `subject` | expression | E-mail tárgya |
| `emailBody` | expression | E-mail törzse. A `<p>`, `<div>`, `<table>` vagy `<br>` HTML-címkéket tartalmazó törzs HTML-ként kerül elküldésre egyszerű szöveges alternatívával |
| `attachments` | expression | Vesszővel elválasztott [Drive](./drive-node.md) fájl-azonosítók csatoláshoz. Csak a workflow tulajdonosa által birtokolt vagy valamelyik csapatával megosztott fájlok csatolhatók |

Az üres Subject vagy Body üres marad. Minden szövegmező elfogad `$` kifejezéseket, és mindegyik az [Agent](./agent-node.md) csomópontra bízható, ha a csomópont eszközként van csatolva.

## Beállítási útmutató

1. Hozzon létre egy `gmail` hitelesítési adatot a [Gmail Trigger beállítása](./gmail-trigger-node.md#setup-guide) szerint. Ugyanaz a hitelesítési adat olvassa és küldi az e-mailt: a `gmail.modify` mindkettőt lefedi, így egy már Gmail Triggerrel működő hitelesítési adat újracsatlakozás nélkül is tud küldeni.
2. Húzza a **Gmail Send** csomópontot a vászonra, és válassza ki a hitelesítési adatot.
3. Hagyja üresen a **From** mezőt, hogy a fiók nevében küldjön, vagy kattintson az alatta megjelenő fiókcímek egyikére. A lista az elsődleges címet és a Gmail beállításaiban létrehozott **Send mail as** álneveket tartalmazza.
4. Töltse ki a **To**, **Subject** és **Body** mezőket, valamint opcionálisan a **Cc**, **Bcc** és **Attachments** mezőket.

## Feladó cím

A Gmail csak olyan címről küld, amely a fiókhoz tartozik: az elsődleges címéről vagy egy ellenőrzött **Send mail as** álnévről. Ha a **From** bármely más címet nevez meg, a csomópont egyértelmű hibával meghiúsul, mielőtt bármi elküldésre kerülne, ahelyett hogy a Gmail csendben az elsődleges címről küldene.

## Példa

Válaszoljon egy e-mailre, amelynek futását egy `supportGmail` címkével ellátott Gmail Trigger indította el:

```json
{
  "type": "gmailSend",
  "data": {
    "label": "replyByGmail",
    "credentialId": "gmail-credential-uuid",
    "fromAddress": "support@example.com",
    "to": "$supportGmail.email.fromAddresses[0].email",
    "subject": "Re: $supportGmail.email.subject",
    "emailBody": "<p>Hi,</p><p>$draftReply.text</p>",
    "attachments": "$drive.id"
  }
}
```

## Megjegyzések

- A Gmail legfeljebb 35 MB méretű üzeneteket fogad el, a mellékletekkel együtt.
- A `message_id` és a `thread_id` a Gmail azonosítói az elküldött e-mailhez, egy későbbi csomópont számára, amely címkézi vagy megkeresi azt.
- A mellékleteket tartalmazó futás a klaszter main példányán fut, ahol a Drive-fájlok tárolódnak. Mellékletek nélkül bármelyik példányon futhat.
- Más e-mail-szolgáltatókhoz használja az [E-mail küldése](./send-email-node.md) csomópontot.

## Kapcsolódó

- [Gmail Trigger](./gmail-trigger-node.md): workflow indítása új Gmail-e-mail esetén
- [Outlook Send](./outlook-send-node.md): ugyanaz a csomópont Outlookhoz és Microsoft 365-höz
- [E-mail küldése](./send-email-node.md): küldés bármely SMTP-kiszolgálón keresztül
- [Harmadik féltől származó integrációk](../reference/integrations.md#gmail-oauth2): Gmail hitelesítési adat beállítása
- [Hitelesítési adatok megosztása](../reference/credentials-sharing.md#gmail-mailbox-access): mit tesz lehetővé egy Gmail hitelesítési adat megosztása
