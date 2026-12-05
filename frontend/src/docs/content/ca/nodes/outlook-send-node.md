# Outlook Send

El node **Outlook Send** envia un correu electrònic des d'una bústia d'Outlook.com o Microsoft 365 (professional o educatiu) a través de Microsoft Graph. Té tots els camps del node [Send Email](./send-email-node.md) (To, Cc, Bcc, Subject, Body i adjunts de Drive) i utilitza la mateixa credencial `outlook` que l'[Outlook Trigger](./outlook-trigger-node.md). Microsoft està retirant l'inici de sessió amb contrasenya per a SMTP, així que aquesta és la manera d'enviar des d'una bústia de Microsoft. El correu enviat apareix als **Sent Items** de la bústia.

## Visió general

| Propietat | Valor |
|----------|-------|
| Entrades | 1 |
| Sortides | 1 |
| Sortida | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## Paràmetres

| Paràmetre | Tipus | Descripció |
|-----------|------|-------------|
| `credentialId` | UUID | Credencial `outlook` (Microsoft OAuth) |
| `fromAddress` | expressió | Opcional. Una altra adreça des de la qual enviar: un àlies del compte o una bústia compartida des de la qual pugui enviar. En blanc s'envia com el compte connectat |
| `to` | expressió | Destinatari(s). Separats per comes per a múltiples; un nom entre cometes com `"Doe, John" <john@example.com>` compta com un de sol |
| `cc` | expressió | Destinatari(s) en còpia de carbó |
| `bcc` | expressió | Destinatari(s) en còpia de carbó oculta. Ocults per als altres destinataris |
| `subject` | expressió | Assumpte del correu electrònic |
| `emailBody` | expressió | Cos del correu electrònic. Un cos amb etiquetes HTML com `<p>`, `<div>`, `<table>` o `<br>` s'envia com a HTML, i qualsevol altre contingut com a text |
| `attachments` | expressió | IDs de fitxers de [Drive](./drive-node.md) separats per comes per adjuntar. Només es poden adjuntar fitxers propietat del propietari del workflow o compartits amb un dels seus equips |

Un Subject o Body en blanc es manté en blanc. Cada camp de text accepta expressions `$`, i cadascun es pot deixar a un [Agent](./agent-node.md) quan el node s'adjunta com a eina.

## Guia de configuració

1. Creeu una credencial `outlook` tal com es descriu a la [configuració de l'Outlook Trigger](./outlook-trigger-node.md#setup-guide). L'enviament necessita el permís delegat de Microsoft Graph `Mail.Send` juntament amb `Mail.ReadWrite`, `User.Read` i `offline_access`.
2. Arrossegueu **Outlook Send** al canvas i seleccioneu la credencial.
3. Deixeu **From** en blanc per enviar com el compte, o introduïu una altra adreça. Les adreces del mateix compte es mostren a sota del camp.
4. Ompliu **To**, **Subject** i **Body** i, opcionalment, **Cc**, **Bcc** i **Attachments**.

### Credencials connectades abans de l'Outlook Send

Una credencial d'Outlook connectada abans que existís aquest node només va rebre `Mail.ReadWrite`, que no permet enviar. Els seus Triggers continuen funcionant. Per enviar-hi, afegiu `Mail.Send` als permisos d'API de l'aplicació i després obriu la credencial a **Credentials** i feu clic de nou a **Connect**. Fins llavors, el node mostra un recordatori sota la credencial i una execució falla abans d'enviar.

### Exchange Server (local)

Una credencial `outlook` que inicia sessió a l'Exchange Server propi d'una organització envia a través d'Exchange Web Services i conserva una còpia a Sent Items. No hi intervé cap permís `Mail.Send` ni reconnexió; vegeu [Inici de sessió a Exchange Server](../reference/integrations.md#exchange-server-on-premises).

## Adreça d'enviament

Exchange decideix qui pot enviar com a quina adreça. Enviar des d'un àlies funciona quan l'organització ho permet, i enviar des d'una bústia compartida necessita el permís **Send As** en aquesta bústia. Quan Microsoft rebutja l'adreça From, el node falla amb el motiu indicat per Microsoft.

## Exemple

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

## Notes

- Els adjunts grans (3 MB o més) es carreguen per parts, de manera que un missatge pot ser tan gran com la bústia permeti (35 MB per defecte a Microsoft 365).
- Una execució amb adjunts s'executa a la instància main d'un clúster, on s'emmagatzemen els fitxers de Drive. Sense adjunts, pot executar-se a qualsevol instància.
- Utilitzeu [Send Email](./send-email-node.md) per a altres proveïdors de correu.

## Relacionat

- [Outlook Trigger](./outlook-trigger-node.md): iniciar un workflow amb un correu nou d'Outlook
- [Gmail Send](./gmail-send-node.md): el mateix node per a Gmail
- [Send Email](./send-email-node.md): enviar a través de qualsevol servidor SMTP
- [Integracions de tercers](../reference/integrations.md#outlook-mail-oauth2): configuració de la credencial d'Outlook
- [Compartició de credencials](../reference/credentials-sharing.md#outlook-mailbox-access): què permet compartir una credencial d'Outlook
