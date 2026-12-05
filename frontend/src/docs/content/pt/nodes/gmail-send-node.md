# Gmail Send

O nó **Gmail Send** envia um e-mail a partir de uma conta Gmail ou Google Workspace através da API do Gmail, com a mesma credencial `gmail` do [Gmail Trigger](./gmail-trigger-node.md). Tem todos os campos do nó [Send Email](./send-email-node.md) (To, Cc, Bcc, Subject, Body e anexos do Drive) e não há App Password nem servidor SMTP para configurar. O e-mail enviado aparece no correio **Sent** da conta.

## Visão Geral

| Propriedade | Valor |
|----------|-------|
| Entradas | 1 |
| Saídas | 1 |
| Saída | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## Parâmetros

| Parâmetro | Tipo | Descrição |
|-----------|------|-------------|
| `credentialId` | UUID | Credencial `gmail` (Google OAuth) |
| `fromAddress` | expression | Opcional. Um dos endereços **Send mail as** da conta. Em branco, o envio é feito como a conta, com o nome que o Gmail mostra para ela |
| `to` | expression | Destinatário(s). Separados por vírgula para vários; um nome entre aspas como `"Doe, John" <john@example.com>` conta como um só |
| `cc` | expression | Destinatário(s) em cópia |
| `bcc` | expression | Destinatário(s) em cópia oculta. Ocultos dos demais destinatários |
| `subject` | expression | Assunto do e-mail |
| `emailBody` | expression | Corpo do e-mail. Um corpo com etiquetas HTML como `<p>`, `<div>`, `<table>` ou `<br>` é enviado como HTML com uma alternativa em texto simples |
| `attachments` | expression | IDs de ficheiros do [Drive](./drive-node.md) separados por vírgula a anexar. Só é possível anexar ficheiros de propriedade do proprietário do workflow ou partilhados com uma das suas equipas |

Um Subject ou Body em branco permanece em branco. Cada campo de texto aceita expressões `$`, e cada um pode ser delegado a um [Agent](./agent-node.md) quando o nó é anexado como ferramenta.

## Guia de Configuração

1. Crie uma credencial `gmail` como descrito na [configuração do Gmail Trigger](./gmail-trigger-node.md#setup-guide). A mesma credencial lê e envia correio: `gmail.modify` cobre ambos, pelo que uma credencial que já executa um Gmail Trigger pode enviar sem voltar a ligar-se.
2. Arraste **Gmail Send** para o canvas e selecione a credencial.
3. Deixe **From** em branco para enviar como a conta, ou clique num dos endereços da conta apresentados por baixo. A lista contém o endereço principal e os alias **Send mail as** configurados nas definições do Gmail.
4. Preencha **To**, **Subject** e **Body** e, opcionalmente, **Cc**, **Bcc** e **Attachments**.

## Endereço de Envio

O Gmail só envia como um endereço que a conta possui: o seu endereço principal ou um alias **Send mail as** verificado. Quando **From** indica qualquer outro endereço, o nó falha com um erro claro antes de qualquer envio, em vez de o Gmail enviar silenciosamente a partir do endereço principal.

## Exemplo

Responder a um e-mail com que um Gmail Trigger com a etiqueta `supportGmail` iniciou a execução:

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

## Notas

- O Gmail aceita mensagens até 35 MB, anexos incluídos.
- `message_id` e `thread_id` são os ids do Gmail para o e-mail enviado, para um nó posterior que o etiquete ou procure.
- Uma execução com anexos é executada na instância main de um cluster, onde os ficheiros do Drive são armazenados. Sem anexos, pode ser executada em qualquer instância.
- Utilize [Send Email](./send-email-node.md) para outros fornecedores de correio.

## Relacionados

- [Gmail Trigger](./gmail-trigger-node.md): iniciar um workflow com um novo e-mail do Gmail
- [Outlook Send](./outlook-send-node.md): o mesmo nó para Outlook e Microsoft 365
- [Send Email](./send-email-node.md): enviar através de qualquer servidor SMTP
- [Integrações de Terceiros](../reference/integrations.md#gmail-oauth2): configuração da credencial Gmail
- [Compartilhamento de Credenciais](../reference/credentials-sharing.md#gmail-mailbox-access): o que o compartilhamento de uma credencial Gmail permite
