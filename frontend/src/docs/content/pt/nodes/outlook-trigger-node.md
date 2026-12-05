# Outlook Trigger

O nó **Outlook Trigger** monitoriza uma caixa de correio Outlook.com ou Microsoft 365 (profissional ou escolar) através do Microsoft Graph e inicia um workflow uma vez por cada novo e-mail. Faz tudo o que o [IMAP Trigger](./imap-trigger-node.md) faz, com a mesma saída `email`, e acrescenta o que o Outlook tem: a caixa de entrada Focused e Other, pastas de correio, e-mail sinalizado, alias e uma ação que o Heym executa no e-mail depois de a execução começar, como marcá-lo como lido.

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
| `pollIntervalMinutes` | Integer | Com que frequência o Heym verifica a caixa de correio. Mínimo e predefinição `1` |
| `outlookMailbox` | String | Que correio inicia uma execução. Consulte [Caixas de Correio](#mailboxes). Predefinição `inbox` |
| `outlookFolderId` | String | ID da pasta de correio quando `outlookMailbox` é `folder`. `outlookFolderName` conserva o seu caminho, como `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Flagged email only**. Só o e-mail sinalizado na caixa de correio inicia uma execução. Consulte [E-mail Sinalizado](#flagged-email). Desativado por predefinição |
| `outlookAliases` | String[] | Só o e-mail enviado ou entregue a um destes endereços inicia uma execução. Vazio significa qualquer endereço |
| `outlookAfterAction` | String | O que o Heym faz ao e-mail depois de a execução começar. Consulte [Depois do Início da Execução](#after-the-run-starts). Predefinição `none` |
| `outlookDownloadAttachments` | Boolean | **Download attachments to Drive**. Guarda cada anexo no Heym Drive do proprietário do workflow durante a execução. Desativado por predefinição |

Estes campos contêm valores simples, não expressões: o poller lê-os antes de existir qualquer execução.

## Guia de Configuração

### 1. Criar uma Credencial `outlook`

1. No [centro de administração do Microsoft Entra](https://entra.microsoft.com), abra **App registrations → New registration**. Em **Supported account types**, escolha as contas que devem ligar-se: qualquer organização mais contas Microsoft pessoais, ou apenas a sua organização.
2. Adicione um URI de redirecionamento **Web**: `https://your-heym-domain/api/credentials/outlook/oauth/callback`. Para desenvolvimento local, utilize a origem Heym do seu navegador com o mesmo caminho.
3. Em **API permissions**, adicione as permissões delegadas do Microsoft Graph `Mail.ReadWrite`, `Mail.Send`, `User.Read` e `offline_access`. Se a sua organização não permitir que os utilizadores consintam aplicações, um administrador clica em **Grant admin consent**.
4. Em **Certificates & secrets**, crie um segredo de cliente e copie o seu **Value**.
5. Abra **Dashboard → Credentials → New → Outlook Mail (OAuth2)**, introduza um nome, o **Application (client) ID**, o segredo de cliente e o **Tenant**, depois clique em **Connect** e inicie sessão com a caixa de correio a monitorizar.

| Tenant | Quem se pode ligar |
|--------|-----------------|
| `common` (predefinição) | Contas Microsoft profissionais, escolares e pessoais |
| `organizations` | Qualquer conta profissional ou escolar |
| `consumers` | Apenas contas Outlook.com, Hotmail e Live |
| Um ID ou domínio de tenant, como `contoso.com` | Contas dessa única organização |

Os tokens são encriptados no armazenamento e renovados automaticamente. `Mail.ReadWrite` permite ao Heym ler correio, marcá-lo como lido e movê-lo entre pastas, e `Mail.Send` permite que o [Outlook Send](./outlook-send-node.md) envie a partir da caixa de correio. O Heym nunca elimina correio permanentemente. A credencial mostra o endereço ligado depois de ligada.

### 2. Adicionar o Nó ao Seu Workflow

1. Arraste **Outlook Trigger** para o canvas e selecione a sua credencial `outlook`.
2. Escolha um **Mailbox**. Para **A folder…**, escolha uma das pastas da conta na lista; as pastas aninhadas mostram o seu caminho.
3. Ative **Flagged email only** para iniciar execuções apenas para o e-mail que sinaliza.
4. Opcionalmente, indique endereços em **Only email sent to**. Os endereços da própria conta (o principal e os seus alias) aparecem como chips onde pode clicar.
5. Escolha o que acontece **After the run starts** e ative **Download attachments to Drive** quando um nó posterior precisar dos ficheiros.

### Exchange Server (Local)

Para uma organização que executa o seu próprio Exchange Server em vez do Microsoft 365, escolha **Sign in with → Exchange Server (on-premises)** na credencial `outlook` e introduza o endereço de e-mail e a palavra-passe do Windows; o nome de utilizador (em branco inicia sessão com o endereço de e-mail) e o servidor são opcionais. O Heym lê a caixa de correio através do Exchange Web Services; consulte [Início de sessão no Exchange Server](../reference/integrations.md#exchange-server-on-premises). Todas as caixas de correio funcionam exceto **Focused** e **Other**, que o Exchange Server não tem. Se o Exchange recusar a palavra-passe, o trigger deixa de consultar até a credencial ser atualizada.

## Caixas de Correio

| `outlookMailbox` | Inicia uma execução para |
|------------------|------------------|
| `inbox` | Todo o e-mail recebido na caixa de entrada |
| `focused` | E-mail na caixa de entrada em **Focused** |
| `other` | E-mail na caixa de entrada em **Other** |
| `important` | E-mail marcado com importância alta, em qualquer pasta que receba correio |
| `sent` | E-mail que a conta envia (Sent Items) |
| `all` | Todo o e-mail recebido, incluindo o arquivado e o classificado. Sent Items, Drafts, Deleted Items, Junk Email e Outbox ficam de fora |
| `folder` | E-mail na pasta escolhida, por exemplo uma para a qual uma regra do Outlook classifica correio |

Uma execução começa quando um e-mail é recebido na caixa de correio. O correio que uma regra do Outlook classifica numa pasta conta para essa pasta. Mover manualmente correio mais antigo para uma pasta não inicia uma execução; utilize **Flagged email only** quando quiser escolher você mesmo correio mais antigo.

## E-mail Sinalizado

Com **Flagged email only** (`outlookFlaggedOnly`) ativado, só o e-mail sinalizado na caixa de correio escolhida inicia uma execução:

- Sinalizar um e-mail inicia a sua execução na consulta seguinte, independentemente da idade do e-mail.
- Um e-mail que chega já sinalizado (por exemplo, por uma regra) também inicia uma execução.
- O e-mail sinalizado antes de o trigger ser ativado não inicia execuções.
- Retirar a sinalização de um e-mail e sinalizá-lo novamente inicia outra execução. Marcar uma sinalização como concluída conta como retirar a sinalização.

Combina-se com todas as caixas de correio: **Inbox** mais **Flagged email only** reage às sinalizações na caixa de entrada, **All mail** às sinalizações em qualquer lugar. O trigger acompanha até 1 000 e-mails sinalizados por caixa de correio.

## Alias

Com endereços em **Only email sent to** (`outlookAliases`), um e-mail inicia uma execução apenas quando um deles figura entre os seus endereços `To`, `Cc`, `Delivered-To`, `X-Original-To` ou `X-Forwarded-To`. A correspondência ignora maiúsculas.

Utilize-o para:

- um alias Microsoft 365 (um endereço adicional da caixa de correio), como `sales@contoso.com`;
- um endereço plus como `me+invoices@contoso.com`. Um endereço plus corresponde apenas a si mesmo.

## Depois do Início da Execução

| `outlookAfterAction` | Efeito no Outlook |
|----------------------|-------------------|
| `none` | Nada. O e-mail fica como está (predefinição) |
| `markRead` | Marca o e-mail como lido |
| `archive` | Move-o para a pasta Archive |
| `markReadAndArchive` | Ambas as ações |
| `delete` | Move-o para Deleted Items, onde continua recuperável |

O Heym aplica a ação depois de a execução do e-mail começar, independentemente do resultado da execução, também quando a execução aguarda revisão humana ou é executada noutra [instância](../reference/cluster.md). Se a execução não pôde começar de todo, o e-mail fica como está. Uma ação recusada pelo Outlook (por exemplo, **Archive** numa caixa de correio sem pasta Archive) é registada e o e-mail seguinte é executado na mesma. O Heym nunca elimina correio permanentemente.

## Semântica do Trigger

- A primeira consulta registra o estado da caixa de correio e **não** reproduz correio anterior.
- Cada novo e-mail inicia uma execução separada com `trigger_source = "outlook"`, no máximo uma vez, também em instalações multi-worker e multi-instância.
- O e-mail que aparece na caixa de correio até 10 minutos depois de recebido ainda inicia a sua execução.
- Uma consulta processa no máximo 50 e-mails; os restantes são processados na consulta seguinte.
- Alterar a conta, a caixa de correio, a pasta ou **Flagged email only** registra novamente o estado da caixa de correio sem iniciar execuções.
- Desativar e reativar o trigger recomeça a partir da caixa de correio tal como está nesse momento.

## Campos de Saída

O payload `email` tem os mesmos campos do [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), sem o `uid` do IMAP, mais:

| Expressão | Descrição |
|------------|-------------|
| `$nodeLabel.email.id` | ID da mensagem do Outlook (permanece o mesmo quando o e-mail se move entre pastas) |
| `$nodeLabel.email.conversationId` | ID da conversa do Outlook |
| `$nodeLabel.email.folderId` | ID da pasta onde o e-mail se encontra |
| `$nodeLabel.email.categories` | As categorias do Outlook do e-mail, por exemplo `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal` ou `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` ou `other` |
| `$nodeLabel.email.flagged` | Se o e-mail está sinalizado |
| `$nodeLabel.email.isRead` | Se o e-mail já tinha sido lido quando a consulta o viu |
| `$nodeLabel.email.webLink` | Ligação que abre o e-mail no Outlook na web |
| `$nodeLabel.email.snippet` | Pré-visualização curta do corpo fornecida pelo Outlook |
| `$nodeLabel.attachments` | Um item por anexo, pela ordem do e-mail |
| `$nodeLabel.file_ids` | IDs de ficheiros do Drive dos anexos guardados; `[]` quando a opção está desativada |
| `$nodeLabel.triggered_at` | Timestamp ISO da execução do workflow |

## Anexos no Heym Drive

**Download attachments to Drive** funciona como no [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): os mesmos campos dos itens `attachments` e valores `skipped_reason`, no máximo 10 anexos por e-mail, cada um dentro do limite de tamanho de ficheiro do Drive. O Heym volta a obter o e-mail pelo seu ID do Outlook durante a execução, pelo que um e-mail movido para Archive ou Deleted Items pela ação posterior à execução ainda pode ser lido. Estas execuções ficam na [instância main](../reference/cluster.md), onde vivem os ficheiros do Drive.

## Workflows de Exemplo

**Caixa de entrada Focused → resumir → marcar como lido**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** etiqueta `supportOutlook`, Mailbox **Focused Inbox**, After the run starts **Mark as read**
- **LLM** mensagem do utilizador: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**Sinalizar um e-mail → criar uma tarefa de seguimento**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** etiqueta `flaggedOutlook`, Mailbox **Inbox**, **Flagged email only** ativado
- **Agent** mensagem do utilizador: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Pasta Invoice → ler os PDFs → arquivar**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** etiqueta `invoiceOutlook`, Mailbox **A folder…** `Inbox / Invoices`, **Mark as read and move to Archive**
- **Agent** mensagem do utilizador: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Notas

- Utilize o [Gmail Trigger](./gmail-trigger-node.md) para o Gmail e o [IMAP Trigger](./imap-trigger-node.md) para outros fornecedores de correio. O Microsoft 365 já não aceita palavras-passe por IMAP, pelo que deve preferir este nó para caixas de correio Outlook.
- O trigger lê a caixa de correio do próprio utilizador ligado.
- O conteúdo dos anexos nunca entra na entrada do workflow nem no histórico de execuções; apenas os metadados o fazem.
- Um workflow que monitoriza `sent` e também envia e-mail através da mesma conta inicia-se a si próprio novamente. Filtre primeiro pelo destinatário ou pelo assunto.

## Relacionados

- [Triggers](../reference/triggers.md): todos os pontos de entrada do workflow
- [Integrações de Terceiros](../reference/integrations.md#outlook-mail-oauth2): configuração da credencial Outlook
- [Compartilhamento de Credenciais](../reference/credentials-sharing.md#outlook-mailbox-access): o que o compartilhamento de uma credencial Outlook permite
- [Outlook Send](./outlook-send-node.md): responder a partir da mesma caixa de correio Outlook
- [Send Email](./send-email-node.md): responder ou reencaminhar correio recebido por SMTP
