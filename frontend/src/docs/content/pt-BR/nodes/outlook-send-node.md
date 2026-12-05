# Outlook Send

O nó **Outlook Send** envia um e-mail de uma caixa de entrada Outlook.com ou Microsoft 365 (profissional ou escolar) através do Microsoft Graph. Ele tem todos os campos do nó [Send Email](./send-email-node.md) (To, Cc, Bcc, Subject, Body e anexos do Drive) e usa a mesma credencial `outlook` do [Outlook Trigger](./outlook-trigger-node.md). A Microsoft está aposentando o login com senha para SMTP, então esta é a forma de enviar de uma caixa de entrada Microsoft. O e-mail enviado aparece nos **Sent Items** da caixa de entrada.

## Visão Geral

| Propriedade | Valor |
|----------|-------|
| Entradas | 1 |
| Saídas | 1 |
| Saída | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## Parâmetros

| Parâmetro | Tipo | Descrição |
|-----------|------|-------------|
| `credentialId` | UUID | Credencial `outlook` (Microsoft OAuth) |
| `fromAddress` | expression | Opcional. Outro endereço para enviar: um alias da conta ou uma caixa de correio compartilhada pela qual ela possa enviar. Em branco, o envio é feito como a conta conectada |
| `to` | expression | Destinatário(s). Separados por vírgula para vários; um nome entre aspas como `"Doe, John" <john@example.com>` conta como um só |
| `cc` | expression | Destinatário(s) em cópia |
| `bcc` | expression | Destinatário(s) em cópia oculta. Ocultos dos demais destinatários |
| `subject` | expression | Assunto do e-mail |
| `emailBody` | expression | Corpo do e-mail. Um corpo com tags HTML como `<p>`, `<div>`, `<table>` ou `<br>` é enviado como HTML, e qualquer outro conteúdo como texto |
| `attachments` | expression | IDs de arquivos do [Drive](./drive-node.md) separados por vírgula a serem anexados. Só é possível anexar arquivos de propriedade do proprietário do workflow ou compartilhados com uma de suas equipes |

Um Subject ou Body em branco permanece em branco. Cada campo de texto aceita expressões `$`, e cada um pode ser deixado para um [Agent](./agent-node.md) quando o nó é anexado como ferramenta.

## Guia de Configuração

1. Crie uma credencial `outlook` como descrito na [configuração do Outlook Trigger](./outlook-trigger-node.md#setup-guide). O envio precisa da permissão delegada do Microsoft Graph `Mail.Send` junto com `Mail.ReadWrite`, `User.Read` e `offline_access`.
2. Arraste **Outlook Send** para o canvas e selecione a credencial.
3. Deixe **From** em branco para enviar como a conta, ou informe outro endereço. Os endereços da própria conta são exibidos abaixo do campo.
4. Preencha **To**, **Subject** e **Body** e, opcionalmente, **Cc**, **Bcc** e **Attachments**.

### Credenciais Conectadas Antes do Outlook Send

Uma credencial Outlook conectada antes de este nó existir recebeu apenas `Mail.ReadWrite`, que não permite enviar. Seus triggers continuam funcionando. Para enviar com ela, adicione `Mail.Send` às permissões de API do app e depois abra a credencial em **Credentials** e clique novamente em **Connect**. Até lá, o nó mostra um lembrete abaixo da credencial e uma execução falha antes do envio.

### Exchange Server (Local)

Uma credencial `outlook` que faz login no Exchange Server próprio de uma organização envia através do Exchange Web Services e mantém uma cópia em Sent Items. Nenhuma permissão `Mail.Send` ou reconexão está envolvida; consulte [Login no Exchange Server](../reference/integrations.md#exchange-server-on-premises).

## Endereço de Envio

O Exchange decide quem pode enviar como qual endereço. O envio a partir de um alias funciona quando a organização permite, e o envio a partir de uma caixa de correio compartilhada exige a permissão **Send As** nessa caixa de correio. Quando a Microsoft recusa o endereço From, o nó falha com o motivo informado pela Microsoft.

## Exemplo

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

## Observações

- Anexos grandes (3 MB ou mais) são enviados em partes, então uma mensagem pode ser tão grande quanto a caixa de entrada permitir (35 MB por padrão no Microsoft 365).
- Uma execução com anexos é executada na instância main de um cluster, onde os arquivos do Drive são armazenados. Sem anexos, pode ser executada em qualquer instância.
- Use [Send Email](./send-email-node.md) para outros provedores de e-mail.

## Relacionados

- [Outlook Trigger](./outlook-trigger-node.md): iniciar um workflow com um novo e-mail do Outlook
- [Gmail Send](./gmail-send-node.md): o mesmo nó para o Gmail
- [Send Email](./send-email-node.md): enviar através de qualquer servidor SMTP
- [Integrações de Terceiros](../reference/integrations.md#outlook-mail-oauth2): configuração da credencial Outlook
- [Compartilhamento de Credenciais](../reference/credentials-sharing.md#outlook-mailbox-access): o que o compartilhamento de uma credencial Outlook permite
