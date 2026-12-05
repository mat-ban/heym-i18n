# Gmail Trigger

O nó **Gmail Trigger** monitora uma caixa de entrada do Gmail ou Google Workspace através da API do Gmail e inicia um workflow uma vez para cada novo e-mail. Ele faz tudo o que o [IMAP Trigger](./imap-trigger-node.md) faz, com a mesma saída `email`, e acrescenta o que só o Gmail tem: as abas da caixa de entrada (Primary, Promotions e as demais), marcadores, aliases e uma ação que o Heym executa no e-mail depois que a execução começa, como marcá-lo como lido.

## Visão Geral

| Propriedade | Valor |
|----------|-------|
| Entradas | 0 |
| Saídas | 1 |
| Saída | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parâmetros

| Parâmetro | Tipo | Descrição |
|-----------|------|-------------|
| `credentialId` | UUID | Credencial `gmail` (Google OAuth) |
| `pollIntervalMinutes` | Integer | Com que frequência o Heym verifica a caixa de entrada. Mínimo e padrão `1` |
| `gmailMailbox` | String | Qual e-mail inicia uma execução. Consulte [Caixas de Entrada](#mailboxes). Padrão `inbox` |
| `gmailLabelId` | String | ID do marcador do Gmail quando `gmailMailbox` é `label`. `gmailLabelName` mantém seu nome de exibição |
| `gmailAliases` | String[] | Apenas o e-mail enviado ou entregue a um destes endereços inicia uma execução. Vazio significa qualquer endereço |
| `gmailAfterAction` | String | O que o Heym faz com o e-mail depois que a execução começa. Consulte [Depois que a Execução Começa](#after-the-run-starts). Padrão `none` |
| `gmailDownloadAttachments` | Boolean | **Download attachments to Drive**. Salva cada anexo no Heym Drive do proprietário do workflow durante a execução. Desativado por padrão |

Estes campos contêm valores simples, não expressões: o poller os lê antes de qualquer execução existir.

## Guia de Configuração

### 1. Criar uma Credencial `gmail`

1. No [Google Cloud Console](https://console.cloud.google.com), habilite a **Gmail API**.
2. Configure a tela de consentimento OAuth e crie um cliente OAuth do tipo **Web application**. Adicione sua conta do Google como usuário de teste se o app estiver em modo de teste.
3. Registre `https://your-heym-domain/api/credentials/gmail/oauth/callback` como URI de redirecionamento autorizado. Para desenvolvimento local, use a origem Heym do seu navegador com o mesmo caminho.
4. Abra **Dashboard → Credentials → New → Gmail (OAuth2)**, informe um nome, Client ID e Client Secret, depois clique em **Connect** e entre com a conta do Gmail a monitorar.
5. Permita que o Heym leia, envie e organize seu e-mail (`gmail.modify`). A credencial então mostra o endereço conectado.

Os tokens são criptografados no armazenamento e renovados automaticamente. `gmail.modify` permite ao Heym ler e-mails, alterar marcadores e mover e-mails para a Lixeira, e permite que o [Gmail Send](./gmail-send-node.md) envie pela conta. Ele não consegue excluir e-mails permanentemente.

### 2. Adicionar o Nó ao Seu Workflow

1. Arraste **Gmail Trigger** para o canvas e selecione sua credencial `gmail`.
2. Escolha um **Mailbox**. Para **A label…**, escolha um dos marcadores da conta na lista.
3. Opcionalmente, liste endereços em **Only email sent to**. Os endereços da própria conta (o principal e seus aliases **Send mail as**) aparecem como chips em que você pode clicar.
4. Escolha o que acontece **After the run starts** e ative **Download attachments to Drive** quando um nó posterior precisar dos arquivos.

## Caixas de Entrada

| `gmailMailbox` | Inicia uma execução para |
|----------------|------------------|
| `inbox` | Todo e-mail na caixa de entrada, qualquer que seja sua aba |
| `primary` | E-mail na caixa de entrada na aba **Primary**, ou seja, que não está em Social, Promotions, Updates ou Forums |
| `social`, `promotions`, `updates`, `forums` | E-mail na caixa de entrada nessa aba |
| `important` | E-mail que o Gmail marca como importante |
| `starred` | E-mail que você marca com uma estrela |
| `sent` | E-mail que a conta envia |
| `all` | Todo o e-mail recebido, incluindo o arquivado (por exemplo, e-mail que um filtro do Gmail tira da caixa de entrada). O e-mail enviado pela própria conta fica de fora |
| `label` | E-mail com o marcador escolhido |

Uma execução começa quando um e-mail chega à caixa de entrada e também quando ele é movido ou marcado para ela mais tarde: marcar um e-mail com uma estrela inicia uma execução `starred`, e um filtro do Gmail que aplica um marcador inicia uma execução `label`. Um e-mail que sai da caixa de entrada e volta inicia uma nova execução, como uma mensagem devolvida a uma pasta IMAP. Rascunhos, Spam e Lixeira nunca iniciam execuções.

## Aliases

Com endereços em **Only email sent to** (`gmailAliases`), um e-mail inicia uma execução apenas quando um deles está entre seus endereços `To`, `Cc`, `Delivered-To`, `X-Original-To` ou `X-Forwarded-To`. A correspondência ignora maiúsculas e, para endereços `gmail.com`, ignora os pontos que o Gmail ignora, então `jane.doe@gmail.com` corresponde a `janedoe@gmail.com`.

Use-o para:

- um alias **Send mail as** ou um alias do Google Workspace, como `sales@example.com`;
- um endereço plus como `me+invoices@gmail.com`. Um endereço plus corresponde apenas a si mesmo: `me@gmail.com` não corresponde ao e-mail enviado para `me+invoices@gmail.com`, e vice-versa.

## Depois que a Execução Começa

| `gmailAfterAction` | Efeito no Gmail |
|--------------------|-----------------|
| `none` | Nada. O e-mail permanece como está (padrão) |
| `markRead` | Marca o e-mail como lido |
| `archive` | Remove-o da caixa de entrada |
| `markReadAndArchive` | Ambas as ações |
| `trash` | Move-o para a Lixeira, onde o Gmail o mantém por 30 dias |

O Heym aplica a ação depois que a execução do e-mail começa, qualquer que seja o resultado da execução, também quando a execução aguarda revisão humana ou é executada em outra [instância](../reference/cluster.md). Se a execução não pôde começar de forma alguma, o e-mail fica como está. Uma ação recusada pelo Gmail é registrada e o próximo e-mail é executado mesmo assim. O Heym nunca exclui e-mails permanentemente.

Um trigger cuja ação tira o e-mail da caixa de entrada (arquivar, Lixeira) pode fazer com que outro Gmail Trigger na mesma caixa de entrada não o veja, se este consultar mais tarde. Dê a esses workflows o mesmo trigger, ou use `markRead`.

## Semântica do Trigger

- A primeira consulta registra o estado da caixa de entrada e **não** reproduz e-mails anteriores.
- Cada novo e-mail inicia uma execução separada com `trigger_source = "gmail"`, no máximo uma vez, também em instalações multi-worker e multi-instância.
- Uma consulta processa no máximo 50 e-mails; os demais são processados na consulta seguinte.
- Quando a credencial é reconectada a outra conta do Google, ou o Gmail não mantém mais o histórico da caixa de entrada desde a última consulta (após cerca de uma semana desativado), o trigger registra novamente o estado da caixa de entrada sem iniciar execuções.
- Desativar e reativar o trigger recomeça a partir da caixa de entrada como ela está naquele momento.

## Campos de Saída

O payload `email` tem os mesmos campos do [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), sem o `uid` do IMAP, mais:

| Expressão | Descrição |
|------------|-------------|
| `$nodeLabel.email.id` | ID da mensagem do Gmail |
| `$nodeLabel.email.threadId` | ID da conversa do Gmail |
| `$nodeLabel.email.labelIds` | Os marcadores do Gmail da mensagem, por exemplo `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | Prévia curta do corpo fornecida pelo Gmail |
| `$nodeLabel.attachments` | Um item por anexo, na ordem do e-mail |
| `$nodeLabel.file_ids` | IDs de arquivos do Drive dos anexos salvos; `[]` quando a opção está desativada |
| `$nodeLabel.triggered_at` | Timestamp ISO da execução do workflow |

## Anexos no Heym Drive

**Download attachments to Drive** funciona como no [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): os mesmos campos dos itens `attachments` e valores `skipped_reason`, no máximo 10 anexos por e-mail, cada um dentro do limite de tamanho de arquivo do Drive. O Heym busca novamente o e-mail pelo seu ID do Gmail durante a execução, então um e-mail movido para a Lixeira pela ação posterior à execução ainda pode ser lido. Essas execuções ficam na [instância main](../reference/cluster.md), onde os arquivos do Drive vivem.

## Exemplos de Workflow

**Caixa de entrada Primary → resumir → marcar como lido**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger** rótulo `supportGmail`, Mailbox **Primary tab**, After the run starts **Mark as read**
- **LLM** mensagem do usuário: `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**Marcador Invoice → ler os PDFs → arquivar**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger** rótulo `invoiceGmail`, Mailbox **A label…** `Invoices`, **Mark as read and archive**
- **Agent** mensagem do usuário: `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## Observações

- Use o [IMAP Trigger](./imap-trigger-node.md) para provedores de e-mail diferentes do Gmail.
- O conteúdo dos anexos nunca entra na entrada do workflow nem no histórico de execução; apenas os metadados entram.
- Um workflow que monitora `sent` e também envia e-mails pela mesma conta inicia a si mesmo novamente. Filtre primeiro pelo destinatário ou pelo assunto.

## Relacionados

- [Triggers](../reference/triggers.md): todos os pontos de entrada de workflow
- [Integrações de Terceiros](../reference/integrations.md#gmail-oauth2): configuração da credencial Gmail
- [Compartilhamento de Credenciais](../reference/credentials-sharing.md#gmail-mailbox-access): o que o compartilhamento de uma credencial Gmail permite
- [Gmail Send](./gmail-send-node.md): responder pela mesma conta do Gmail
- [Send Email](./send-email-node.md): responder ou encaminhar e-mails recebidos por SMTP
