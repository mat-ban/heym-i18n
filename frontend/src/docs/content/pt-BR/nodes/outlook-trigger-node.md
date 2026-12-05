# Outlook Trigger

O nó **Outlook Trigger** monitora uma caixa de entrada Outlook.com ou Microsoft 365 (profissional ou escolar) através do Microsoft Graph e inicia um workflow uma vez para cada novo e-mail. Ele faz tudo o que o [IMAP Trigger](./imap-trigger-node.md) faz, com a mesma saída `email`, e acrescenta o que o Outlook tem: a caixa de entrada Focused e Other, pastas de e-mail, e-mail sinalizado, aliases e uma ação que o Heym executa no e-mail depois que a execução começa, como marcá-lo como lido.

## Visão Geral

| Propriedade | Valor |
|----------|-------|
| Entradas | 0 |
| Saídas | 1 |
| Saída | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parâmetros

| Parâmetro | Tipo | Descrição |
|-----------|------|-------------|
| `credentialId` | UUID | Credencial `outlook` (Microsoft OAuth) |
| `pollIntervalMinutes` | Integer | Com que frequência o Heym verifica a caixa de entrada. Mínimo e padrão `1` |
| `outlookMailbox` | String | Qual e-mail inicia uma execução. Consulte [Caixas de Entrada](#mailboxes). Padrão `inbox` |
| `outlookFolderId` | String | ID da pasta de e-mail quando `outlookMailbox` é `folder`. `outlookFolderName` mantém seu caminho, como `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Flagged email only**. Apenas o e-mail sinalizado na caixa de entrada inicia uma execução. Consulte [E-mail Sinalizado](#flagged-email). Desativado por padrão |
| `outlookAliases` | String[] | Apenas o e-mail enviado ou entregue a um destes endereços inicia uma execução. Vazio significa qualquer endereço |
| `outlookAfterAction` | String | O que o Heym faz com o e-mail depois que a execução começa. Consulte [Depois que a Execução Começa](#after-the-run-starts). Padrão `none` |
| `outlookDownloadAttachments` | Boolean | **Download attachments to Drive**. Salva cada anexo no Heym Drive do proprietário do workflow durante a execução. Desativado por padrão |

Estes campos contêm valores simples, não expressões: o poller os lê antes de qualquer execução existir.

## Guia de Configuração

### 1. Criar uma Credencial `outlook`

1. No [centro de administração do Microsoft Entra](https://entra.microsoft.com), abra **App registrations → New registration**. Em **Supported account types**, escolha as contas que devem se conectar: qualquer organização mais contas Microsoft pessoais, ou apenas sua organização.
2. Adicione um URI de redirecionamento **Web**: `https://your-heym-domain/api/credentials/outlook/oauth/callback`. Para desenvolvimento local, use a origem Heym do seu navegador com o mesmo caminho.
3. Em **API permissions**, adicione as permissões delegadas do Microsoft Graph `Mail.ReadWrite`, `Mail.Send`, `User.Read` e `offline_access`. Se sua organização não permite que os usuários consintam com apps, um administrador clica em **Grant admin consent**.
4. Em **Certificates & secrets**, crie um segredo de cliente e copie seu **Value**.
5. Abra **Dashboard → Credentials → New → Outlook Mail (OAuth2)**, informe um nome, o **Application (client) ID**, o segredo de cliente e o **Tenant**, depois clique em **Connect** e entre com a caixa de entrada a monitorar.

| Tenant | Quem pode se conectar |
|--------|-----------------|
| `common` (padrão) | Contas Microsoft profissionais, escolares e pessoais |
| `organizations` | Qualquer conta profissional ou escolar |
| `consumers` | Apenas contas Outlook.com, Hotmail e Live |
| Um ID ou domínio de tenant, como `contoso.com` | Contas dessa única organização |

Os tokens são criptografados no armazenamento e renovados automaticamente. `Mail.ReadWrite` permite ao Heym ler e-mails, marcá-los como lidos e movê-los entre pastas, e `Mail.Send` permite que o [Outlook Send](./outlook-send-node.md) envie pela caixa de entrada. O Heym nunca exclui e-mails permanentemente. A credencial mostra o endereço conectado depois de conectada.

### 2. Adicionar o Nó ao Seu Workflow

1. Arraste **Outlook Trigger** para o canvas e selecione sua credencial `outlook`.
2. Escolha um **Mailbox**. Para **A folder…**, escolha uma das pastas da conta na lista; pastas aninhadas mostram seu caminho.
3. Ative **Flagged email only** para iniciar execuções apenas para e-mails que você sinaliza.
4. Opcionalmente, liste endereços em **Only email sent to**. Os endereços da própria conta (o principal e seus aliases) aparecem como chips em que você pode clicar.
5. Escolha o que acontece **After the run starts** e ative **Download attachments to Drive** quando um nó posterior precisar dos arquivos.

### Exchange Server (Local)

Para uma organização que executa seu próprio Exchange Server em vez do Microsoft 365, escolha **Sign in with → Exchange Server (on-premises)** na credencial `outlook` e informe o endereço de e-mail e a senha do Windows; o nome de usuário (em branco faz login com o endereço de e-mail) e o servidor são opcionais. O Heym lê a caixa de entrada através do Exchange Web Services; consulte [Login no Exchange Server](../reference/integrations.md#exchange-server-on-premises). Todas as caixas de entrada funcionam exceto **Focused** e **Other**, que o Exchange Server não tem. Se o Exchange recusar a senha, o trigger para de consultar até a credencial ser atualizada.

## Caixas de Entrada

| `outlookMailbox` | Inicia uma execução para |
|------------------|------------------|
| `inbox` | Todo e-mail recebido na caixa de entrada |
| `focused` | E-mail na caixa de entrada em **Focused** |
| `other` | E-mail na caixa de entrada em **Other** |
| `important` | E-mail marcado com importância alta, em qualquer pasta que receba e-mails |
| `sent` | E-mail que a conta envia (Sent Items) |
| `all` | Todo e-mail recebido, incluindo arquivados e classificados. Sent Items, Drafts, Deleted Items, Junk Email e Outbox ficam de fora |
| `folder` | E-mail na pasta escolhida, por exemplo uma para a qual uma regra do Outlook classifica e-mails |

Uma execução começa quando um e-mail é recebido na caixa de entrada. O e-mail que uma regra do Outlook classifica em uma pasta conta para essa pasta. Mover manualmente e-mails mais antigos para uma pasta não inicia uma execução; use **Flagged email only** quando quiser escolher você mesmo e-mails mais antigos.

## E-mail Sinalizado

Com **Flagged email only** (`outlookFlaggedOnly`) ativado, apenas o e-mail sinalizado na caixa de entrada escolhida inicia uma execução:

- Sinalizar um e-mail inicia sua execução na próxima consulta, por mais antigo que o e-mail seja.
- Um e-mail que chega já sinalizado (por exemplo, por uma regra) também inicia uma execução.
- O e-mail que foi sinalizado antes de o trigger ser ativado não inicia execuções.
- Remover a sinalização de um e-mail e sinalizá-lo novamente inicia outra execução. Marcar uma sinalização como concluída conta como remover a sinalização.

Combina-se com todas as caixas de entrada: **Inbox** mais **Flagged email only** reage às sinalizações na caixa de entrada, **All mail** às sinalizações em qualquer lugar. O trigger acompanha até 1.000 e-mails sinalizados por caixa de entrada.

## Aliases

Com endereços em **Only email sent to** (`outlookAliases`), um e-mail inicia uma execução apenas quando um deles está entre seus endereços `To`, `Cc`, `Delivered-To`, `X-Original-To` ou `X-Forwarded-To`. A correspondência ignora maiúsculas.

Use-o para:

- um alias Microsoft 365 (um endereço adicional da caixa de entrada), como `sales@contoso.com`;
- um endereço plus como `me+invoices@contoso.com`. Um endereço plus corresponde apenas a si mesmo.

## Depois que a Execução Começa

| `outlookAfterAction` | Efeito no Outlook |
|----------------------|-------------------|
| `none` | Nada. O e-mail permanece como está (padrão) |
| `markRead` | Marca o e-mail como lido |
| `archive` | Move-o para a pasta Archive |
| `markReadAndArchive` | Ambas as ações |
| `delete` | Move-o para Deleted Items, onde continua recuperável |

O Heym aplica a ação depois que a execução do e-mail começa, qualquer que seja o resultado da execução, também quando a execução aguarda revisão humana ou é executada em outra [instância](../reference/cluster.md). Se a execução não pôde começar de forma alguma, o e-mail fica como está. Uma ação recusada pelo Outlook (por exemplo, **Archive** em uma caixa de entrada sem pasta Archive) é registrada e o próximo e-mail é executado mesmo assim. O Heym nunca exclui e-mails permanentemente.

## Semântica do Trigger

- A primeira consulta registra o estado da caixa de entrada e **não** reproduz e-mails anteriores.
- Cada novo e-mail inicia uma execução separada com `trigger_source = "outlook"`, no máximo uma vez, também em instalações multi-worker e multi-instância.
- O e-mail que aparece na caixa de entrada até 10 minutos depois de recebido ainda inicia sua execução.
- Uma consulta processa no máximo 50 e-mails; os demais são processados na consulta seguinte.
- Alterar a conta, a caixa de entrada, a pasta ou **Flagged email only** registra novamente o estado da caixa de entrada sem iniciar execuções.
- Desativar e reativar o trigger recomeça a partir da caixa de entrada como ela está naquele momento.

## Campos de Saída

O payload `email` tem os mesmos campos do [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), sem o `uid` do IMAP, mais:

| Expressão | Descrição |
|------------|-------------|
| `$nodeLabel.email.id` | ID da mensagem do Outlook (permanece o mesmo quando o e-mail muda de pasta) |
| `$nodeLabel.email.conversationId` | ID da conversa do Outlook |
| `$nodeLabel.email.folderId` | ID da pasta em que o e-mail está |
| `$nodeLabel.email.categories` | As categorias do Outlook do e-mail, por exemplo `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal` ou `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` ou `other` |
| `$nodeLabel.email.flagged` | Se o e-mail está sinalizado |
| `$nodeLabel.email.isRead` | Se o e-mail já tinha sido lido quando a consulta o viu |
| `$nodeLabel.email.webLink` | Link que abre o e-mail no Outlook na web |
| `$nodeLabel.email.snippet` | Prévia curta do corpo fornecida pelo Outlook |
| `$nodeLabel.attachments` | Um item por anexo, na ordem do e-mail |
| `$nodeLabel.file_ids` | IDs de arquivos do Drive dos anexos salvos; `[]` quando a opção está desativada |
| `$nodeLabel.triggered_at` | Timestamp ISO da execução do workflow |

## Anexos no Heym Drive

**Download attachments to Drive** funciona como no [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): os mesmos campos dos itens `attachments` e valores `skipped_reason`, no máximo 10 anexos por e-mail, cada um dentro do limite de tamanho de arquivo do Drive. O Heym busca novamente o e-mail pelo seu ID do Outlook durante a execução, então um e-mail movido para Archive ou Deleted Items pela ação posterior à execução ainda pode ser lido. Essas execuções ficam na [instância main](../reference/cluster.md), onde os arquivos do Drive vivem.

## Exemplos de Workflow

**Caixa de entrada Focused → resumir → marcar como lido**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** rótulo `supportOutlook`, Mailbox **Focused Inbox**, After the run starts **Mark as read**
- **LLM** mensagem do usuário: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**Sinalizar um e-mail → criar uma tarefa de acompanhamento**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** rótulo `flaggedOutlook`, Mailbox **Inbox**, **Flagged email only** ativado
- **Agent** mensagem do usuário: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Pasta Invoice → ler os PDFs → arquivar**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** rótulo `invoiceOutlook`, Mailbox **A folder…** `Inbox / Invoices`, **Mark as read and move to Archive**
- **Agent** mensagem do usuário: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Observações

- Use o [Gmail Trigger](./gmail-trigger-node.md) para o Gmail e o [IMAP Trigger](./imap-trigger-node.md) para outros provedores de e-mail. O Microsoft 365 não aceita mais senhas por IMAP, então prefira este nó para caixas de entrada Outlook.
- O trigger lê a caixa de entrada do próprio usuário conectado.
- O conteúdo dos anexos nunca entra na entrada do workflow nem no histórico de execução; apenas os metadados entram.
- Um workflow que monitora `sent` e também envia e-mails pela mesma conta inicia a si mesmo novamente. Filtre primeiro pelo destinatário ou pelo assunto.

## Relacionados

- [Triggers](../reference/triggers.md): todos os pontos de entrada de workflow
- [Integrações de Terceiros](../reference/integrations.md#outlook-mail-oauth2): configuração da credencial Outlook
- [Compartilhamento de Credenciais](../reference/credentials-sharing.md#outlook-mailbox-access): o que o compartilhamento de uma credencial Outlook permite
- [Outlook Send](./outlook-send-node.md): responder pela mesma caixa de entrada Outlook
- [Send Email](./send-email-node.md): responder ou encaminhar e-mails recebidos por SMTP
