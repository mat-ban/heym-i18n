# Gmail Send

O nó **Gmail Send** envia um e-mail de uma conta Gmail ou Google Workspace através da API do Gmail, com a mesma credencial `gmail` do [Gmail Trigger](./gmail-trigger-node.md). Ele tem todos os campos do nó [Send Email](./send-email-node.md) (To, Cc, Bcc, Subject, Body e anexos do Drive) e não há App Password nem servidor SMTP para configurar. O e-mail enviado aparece nos **Sent** da conta.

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
| `emailBody` | expression | Corpo do e-mail. Um corpo com tags HTML como `<p>`, `<div>`, `<table>` ou `<br>` é enviado como HTML com uma alternativa em texto simples |
| `attachments` | expression | IDs de arquivos do [Drive](./drive-node.md) separados por vírgula a serem anexados. Só é possível anexar arquivos de propriedade do proprietário do workflow ou compartilhados com uma de suas equipes |

Um Subject ou Body em branco permanece em branco. Cada campo de texto aceita expressões `$`, e cada um pode ser deixado para um [Agent](./agent-node.md) quando o nó é anexado como ferramenta.

## Guia de Configuração

1. Crie uma credencial `gmail` como descrito na [configuração do Gmail Trigger](./gmail-trigger-node.md#setup-guide). A mesma credencial lê e envia e-mails: `gmail.modify` cobre ambos, então uma credencial que já executa um Gmail Trigger pode enviar sem se reconectar.
2. Arraste **Gmail Send** para o canvas e selecione a credencial.
3. Deixe **From** em branco para enviar como a conta, ou clique em um dos endereços da conta exibidos abaixo. A lista contém o endereço principal e os aliases **Send mail as** configurados nas configurações do Gmail.
4. Preencha **To**, **Subject** e **Body** e, opcionalmente, **Cc**, **Bcc** e **Attachments**.

## Endereço de Envio

O Gmail só envia como um endereço que a conta possui: seu endereço principal ou um alias **Send mail as** verificado. Quando **From** indica qualquer outro endereço, o nó falha com um erro claro antes de qualquer envio, em vez de o Gmail enviar silenciosamente a partir do endereço principal.

## Exemplo

Responder a um e-mail com o qual um Gmail Trigger marcado como `supportGmail` iniciou a execução:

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

## Observações

- O Gmail aceita mensagens de até 35 MB, anexos incluídos.
- `message_id` e `thread_id` são os IDs do Gmail para o e-mail enviado, para um nó posterior que o marque ou o procure.
- Uma execução com anexos é executada na instância main de um cluster, onde os arquivos do Drive são armazenados. Sem anexos, pode ser executada em qualquer instância.
- Use [Send Email](./send-email-node.md) para outros provedores de e-mail.

## Relacionados

- [Gmail Trigger](./gmail-trigger-node.md): iniciar um workflow com um novo e-mail do Gmail
- [Outlook Send](./outlook-send-node.md): o mesmo nó para Outlook e Microsoft 365
- [Send Email](./send-email-node.md): enviar através de qualquer servidor SMTP
- [Integrações de Terceiros](../reference/integrations.md#gmail-oauth2): configuração da credencial Gmail
- [Compartilhamento de Credenciais](../reference/credentials-sharing.md#gmail-mailbox-access): o que o compartilhamento de uma credencial Gmail permite
