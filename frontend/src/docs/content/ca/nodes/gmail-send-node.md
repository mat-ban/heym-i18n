# Gmail Send

El node **Gmail Send** envia un correu electrònic des d'un compte de Gmail o Google Workspace a través de l'API de Gmail, amb la mateixa credencial `gmail` que el [Gmail Trigger](./gmail-trigger-node.md). Té tots els camps del node [Send Email](./send-email-node.md) (To, Cc, Bcc, Subject, Body i adjunts de Drive), i no cal configurar cap App Password ni cap servidor SMTP. El correu enviat apareix als missatges **Sent** del compte.

## Visió general

| Propietat | Valor |
|----------|-------|
| Entrades | 1 |
| Sortides | 1 |
| Sortida | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## Paràmetres

| Paràmetre | Tipus | Descripció |
|-----------|------|-------------|
| `credentialId` | UUID | Credencial `gmail` (Google OAuth) |
| `fromAddress` | expressió | Opcional. Una de les adreces **Send mail as** del compte. En blanc s'envia com el compte, amb el nom que Gmail mostra per a ell |
| `to` | expressió | Destinatari(s). Separats per comes per a múltiples; un nom entre cometes com `"Doe, John" <john@example.com>` compta com un de sol |
| `cc` | expressió | Destinatari(s) en còpia de carbó |
| `bcc` | expressió | Destinatari(s) en còpia de carbó oculta. Ocults per als altres destinataris |
| `subject` | expressió | Assumpte del correu electrònic |
| `emailBody` | expressió | Cos del correu electrònic. Un cos amb etiquetes HTML com `<p>`, `<div>`, `<table>` o `<br>` s'envia com a HTML amb una alternativa en text pla |
| `attachments` | expressió | IDs de fitxers de [Drive](./drive-node.md) separats per comes per adjuntar. Només es poden adjuntar fitxers propietat del propietari del workflow o compartits amb un dels seus equips |

Un Subject o Body en blanc es manté en blanc. Cada camp de text accepta expressions `$`, i cadascun es pot deixar a un [Agent](./agent-node.md) quan el node s'adjunta com a eina.

## Guia de configuració

1. Creeu una credencial `gmail` tal com es descriu a la [configuració del Gmail Trigger](./gmail-trigger-node.md#setup-guide). La mateixa credencial llegeix i envia correu: `gmail.modify` cobreix totes dues coses, així que una credencial que ja executa un Gmail Trigger pot enviar sense tornar a connectar-se.
2. Arrossegueu **Gmail Send** al canvas i seleccioneu la credencial.
3. Deixeu **From** en blanc per enviar com el compte, o feu clic en una de les adreces del compte que es mostren a sota. La llista conté l'adreça principal i els àlies **Send mail as** configurats als paràmetres de Gmail.
4. Ompliu **To**, **Subject** i **Body** i, opcionalment, **Cc**, **Bcc** i **Attachments**.

## Adreça d'enviament

Gmail només envia com una adreça que el compte posseeix: la seva adreça principal o un àlies **Send mail as** verificat. Quan **From** indica qualsevol altra adreça, el node falla amb un error clar abans d'enviar res, en lloc que Gmail enviï silenciosament des de l'adreça principal.

## Exemple

Respondre a un correu amb què un Gmail Trigger etiquetat com a `supportGmail` ha iniciat l'execució:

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

## Notes

- Gmail accepta missatges de fins a 35 MB, adjunts inclosos.
- `message_id` i `thread_id` són els IDs de Gmail del correu enviat, per a un node posterior que l'etiqueti o el cerqui.
- Una execució amb adjunts s'executa a la instància main d'un clúster, on s'emmagatzemen els fitxers de Drive. Sense adjunts, pot executar-se a qualsevol instància.
- Utilitzeu [Send Email](./send-email-node.md) per a altres proveïdors de correu.

## Relacionat

- [Gmail Trigger](./gmail-trigger-node.md): iniciar un workflow amb un correu nou de Gmail
- [Outlook Send](./outlook-send-node.md): el mateix node per a Outlook i Microsoft 365
- [Send Email](./send-email-node.md): enviar a través de qualsevol servidor SMTP
- [Integracions de tercers](../reference/integrations.md#gmail-oauth2): configuració de la credencial de Gmail
- [Compartició de credencials](../reference/credentials-sharing.md#gmail-mailbox-access): què permet compartir una credencial de Gmail
