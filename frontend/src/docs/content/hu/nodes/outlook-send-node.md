# Outlook Send

Az **Outlook Send** csomópont e-mailt küld egy Outlook.com- vagy Microsoft 365- (munkahelyi vagy iskolai) postafiókból a Microsoft Graphon keresztül. Rendelkezik az [E-mail küldése](./send-email-node.md) csomópont összes mezőjével (To, Cc, Bcc, Subject, Body és Drive-mellékletek), és ugyanazt az `outlook` hitelesítési adatot használja, mint az [Outlook Trigger](./outlook-trigger-node.md). A Microsoft megszünteti az SMTP jelszavas bejelentkezését, így ez az módja annak, hogy Microsoft-postafiókból küldjön. Az elküldött e-mail a postafiók **Sent Items** mappájában jelenik meg.

## Áttekintés

| Tulajdonság | Érték |
|----------|-------|
| Bemenetek | 1 |
| Kimenetek | 1 |
| Kimenet | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## Paraméterek

| Paraméter | Típus | Leírás |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook` hitelesítési adat (Microsoft OAuth) |
| `fromAddress` | expression | Opcionális. Egy másik cím, amelyről küldeni szeretne: a fiók egy álneve vagy egy megosztott postafiók, amelynek nevében küldhet. Üresen hagyva a bejelentkezett fiók nevében küld |
| `to` | expression | Címzett(ek). Több címzett esetén vesszővel elválasztva; az idézőjeles név, például `"Doe, John" <john@example.com>`, egy címzettnek számít |
| `cc` | expression | Másolatot kapó címzett(ek) |
| `bcc` | expression | Rejtett másolatot kapó címzett(ek). A többi címzett elől rejtve |
| `subject` | expression | E-mail tárgya |
| `emailBody` | expression | E-mail törzse. A `<p>`, `<div>`, `<table>` vagy `<br>` HTML-címkéket tartalmazó törzs HTML-ként kerül elküldésre, minden más szövegként |
| `attachments` | expression | Vesszővel elválasztott [Drive](./drive-node.md) fájl-azonosítók csatoláshoz. Csak a workflow tulajdonosa által birtokolt vagy valamelyik csapatával megosztott fájlok csatolhatók |

Az üres Subject vagy Body üres marad. Minden szövegmező elfogad `$` kifejezéseket, és mindegyik az [Agent](./agent-node.md) csomópontra bízható, ha a csomópont eszközként van csatolva.

## Beállítási útmutató

1. Hozzon létre egy `outlook` hitelesítési adatot az [Outlook Trigger beállítása](./outlook-trigger-node.md#setup-guide) szerint. A küldéshez a `Mail.ReadWrite`, `User.Read` és `offline_access` mellett a Microsoft Graph `Mail.Send` delegált engedélyére is szükség van.
2. Húzza az **Outlook Send** csomópontot a vászonra, és válassza ki a hitelesítési adatot.
3. Hagyja üresen a **From** mezőt, hogy a fiók nevében küldjön, vagy adjon meg egy másik címet. A fiók saját címei a mező alatt jelennek meg.
4. Töltse ki a **To**, **Subject** és **Body** mezőket, valamint opcionálisan a **Cc**, **Bcc** és **Attachments** mezőket.

### Az Outlook Send megjelenése előtt csatlakoztatott hitelesítési adatok

Egy olyan Outlook hitelesítési adat, amelyet e csomópont létezése előtt csatlakoztattak, csak `Mail.ReadWrite` engedélyt kapott, amellyel nem lehet küldeni. A triggerjei továbbra is működnek. A vele való küldéshez adja hozzá a `Mail.Send` engedélyt az alkalmazás API-engedélyeihez, majd nyissa meg a hitelesítési adatot a **Credentials** alatt, és kattintson ismét a **Connect** gombra. Addig a csomópont emlékeztetőt jelenít meg a hitelesítési adat alatt, és a futás a küldés előtt meghiúsul.

### Exchange Server (on-premises)

Egy olyan `outlook` hitelesítési adat, amely egy szervezet saját Exchange Serverébe jelentkezik be, az Exchange Web Servicesen keresztül küld, és másolatot őriz meg a Sent Items mappában. Nem érintett `Mail.Send` engedély vagy újracsatlakozás; lásd: [Exchange Server sign-in](../reference/integrations.md#exchange-server-on-premises).

## Feladó cím

Az Exchange dönti el, ki melyik címről küldhet. Az álnévről való küldés működik, ha a szervezet engedélyezi, a megosztott postafiókból való küldéshez pedig **Send As** engedély szükséges azon a postafiókon. Ha a Microsoft elutasítja a From címet, a csomópont a Microsoft indokával hiúsul meg.

## Példa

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

## Megjegyzések

- A nagy mellékletek (3 MB és több) részekben kerülnek feltöltésre, így egy üzenet akkora lehet, amekkorát a postafiók engedélyez (a Microsoft 365-ben alapértelmezés szerint 35 MB).
- A mellékleteket tartalmazó futás a klaszter main példányán fut, ahol a Drive-fájlok tárolódnak. Mellékletek nélkül bármelyik példányon futhat.
- Más e-mail-szolgáltatókhoz használja az [E-mail küldése](./send-email-node.md) csomópontot.

## Kapcsolódó

- [Outlook Trigger](./outlook-trigger-node.md): workflow indítása új Outlook-e-mail esetén
- [Gmail Send](./gmail-send-node.md): ugyanaz a csomópont Gmailhez
- [E-mail küldése](./send-email-node.md): küldés bármely SMTP-kiszolgálón keresztül
- [Harmadik féltől származó integrációk](../reference/integrations.md#outlook-mail-oauth2): Outlook hitelesítési adat beállítása
- [Hitelesítési adatok megosztása](../reference/credentials-sharing.md#outlook-mailbox-access): mit tesz lehetővé egy Outlook hitelesítési adat megosztása
