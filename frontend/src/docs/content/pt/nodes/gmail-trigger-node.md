# Gmail Trigger

O nó **Gmail Trigger** monitoriza uma caixa de correio Gmail ou Google Workspace através da API do Gmail e inicia um workflow uma vez por cada novo e-mail. Faz tudo o que o [IMAP Trigger](./imap-trigger-node.md) faz, com a mesma saída `email`, e acrescenta o que só o Gmail tem: os separadores da caixa de entrada (Primary, Promotions e os restantes), as etiquetas, os alias e uma ação que o Heym executa no e-mail depois de a execução começar, como marcá-lo como lido.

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
| `pollIntervalMinutes` | Integer | Com que frequência o Heym verifica a caixa de correio. Mínimo e predefinição `1` |
| `gmailMailbox` | String | Que correio inicia uma execução. Consulte [Caixas de Correio](#mailboxes). Predefinição `inbox` |
| `gmailLabelId` | String | ID da etiqueta do Gmail quando `gmailMailbox` é `label`. `gmailLabelName` conserva o seu nome apresentado |
| `gmailAliases` | String[] | Só o e-mail enviado ou entregue a um destes endereços inicia uma execução. Vazio significa qualquer endereço |
| `gmailAfterAction` | String | O que o Heym faz ao e-mail depois de a execução começar. Consulte [Depois do Início da Execução](#after-the-run-starts). Predefinição `none` |
| `gmailDownloadAttachments` | Boolean | **Download attachments to Drive**. Guarda cada anexo no Heym Drive do proprietário do workflow durante a execução. Desativado por predefinição |

Estes campos contêm valores simples, não expressões: o poller lê-os antes de existir qualquer execução.

## Guia de Configuração

### 1. Criar uma Credencial `gmail`

1. Na [Google Cloud Console](https://console.cloud.google.com), ative a **Gmail API**.
2. Configure o ecrã de consentimento OAuth e crie um cliente OAuth do tipo **Web application**. Adicione a sua conta Google como utilizador de teste se a aplicação estiver em modo de teste.
3. Registe `https://your-heym-domain/api/credentials/gmail/oauth/callback` como URI de redirecionamento autorizado. Para desenvolvimento local, utilize a origem Heym do seu navegador com o mesmo caminho.
4. Abra **Dashboard → Credentials → New → Gmail (OAuth2)**, introduza um nome, Client ID e Client Secret, depois clique em **Connect** e inicie sessão com a conta Gmail a monitorizar.
5. Permita que o Heym leia, envie e organize o seu correio (`gmail.modify`). A credencial mostra então o endereço ligado.

Os tokens são encriptados no armazenamento e renovados automaticamente. `gmail.modify` permite ao Heym ler correio, alterar etiquetas e mover correio para o Lixo, e permite que o [Gmail Send](./gmail-send-node.md) envie a partir da conta. Não consegue eliminar correio permanentemente.

### 2. Adicionar o Nó ao Seu Workflow

1. Arraste **Gmail Trigger** para o canvas e selecione a sua credencial `gmail`.
2. Escolha um **Mailbox**. Para **A label…**, escolha uma das etiquetas da conta na lista.
3. Opcionalmente, indique endereços em **Only email sent to**. Os endereços da própria conta (o principal e os seus alias **Send mail as**) aparecem como chips onde pode clicar.
4. Escolha o que acontece **After the run starts** e ative **Download attachments to Drive** quando um nó posterior precisar dos ficheiros.

## Caixas de Correio

| `gmailMailbox` | Inicia uma execução para |
|----------------|------------------|
| `inbox` | Todo o e-mail na caixa de entrada, seja qual for o separador |
| `primary` | E-mail na caixa de entrada no separador **Primary**, ou seja, que não está em Social, Promotions, Updates ou Forums |
| `social`, `promotions`, `updates`, `forums` | E-mail na caixa de entrada nesse separador |
| `important` | E-mail que o Gmail marca como importante |
| `starred` | E-mail que marca com uma estrela |
| `sent` | E-mail que a conta envia |
| `all` | Todo o e-mail recebido, incluindo o arquivado (por exemplo, correio que um filtro do Gmail retira da caixa de entrada). O correio enviado pela própria conta fica de fora |
| `label` | E-mail com a etiqueta escolhida |

Uma execução começa quando um e-mail chega à caixa de correio e também quando é movido ou etiquetado para ela mais tarde: marcar um e-mail com uma estrela inicia uma execução `starred`, e um filtro do Gmail que aplica uma etiqueta inicia uma execução `label`. Um e-mail que sai da caixa de correio e volta inicia uma nova execução, como uma mensagem devolvida a uma pasta IMAP. Rascunhos, Spam e Lixo nunca iniciam execuções.

## Alias

Com endereços em **Only email sent to** (`gmailAliases`), um e-mail inicia uma execução apenas quando um deles figura entre os seus endereços `To`, `Cc`, `Delivered-To`, `X-Original-To` ou `X-Forwarded-To`. A correspondência ignora maiúsculas e, para endereços `gmail.com`, ignora os pontos que o Gmail ignora, pelo que `jane.doe@gmail.com` corresponde a `janedoe@gmail.com`.

Utilize-o para:

- um alias **Send mail as** ou um alias Google Workspace, como `sales@example.com`;
- um endereço plus como `me+invoices@gmail.com`. Um endereço plus corresponde apenas a si mesmo: `me@gmail.com` não corresponde ao correio enviado para `me+invoices@gmail.com`, e vice-versa.

## Depois do Início da Execução

| `gmailAfterAction` | Efeito no Gmail |
|--------------------|-----------------|
| `none` | Nada. O e-mail fica como está (predefinição) |
| `markRead` | Marca o e-mail como lido |
| `archive` | Retira-o da caixa de entrada |
| `markReadAndArchive` | Ambas as ações |
| `trash` | Move-o para o Lixo, onde o Gmail o conserva durante 30 dias |

O Heym aplica a ação depois de a execução do e-mail começar, independentemente do resultado da execução, também quando a execução aguarda revisão humana ou é executada noutra [instância](../reference/cluster.md). Se a execução não pôde começar de todo, o e-mail fica como está. Uma ação recusada pelo Gmail é registada e o e-mail seguinte é executado na mesma. O Heym nunca elimina correio permanentemente.

Um trigger cuja ação retira o e-mail da caixa de correio (arquivar, Lixo) pode fazer com que outro Gmail Trigger na mesma caixa de correio não o veja, se esse consultar mais tarde. Dê a esses workflows o mesmo trigger, ou utilize `markRead`.

## Semântica do Trigger

- A primeira consulta registra o estado da caixa de correio e **não** reproduz correio anterior.
- Cada novo e-mail inicia uma execução separada com `trigger_source = "gmail"`, no máximo uma vez, também em instalações multi-worker e multi-instância.
- Uma consulta processa no máximo 50 e-mails; os restantes são processados na consulta seguinte.
- Quando a credencial é reconectada a outra conta Google, ou o Gmail já não conserva o histórico da caixa de correio desde a última consulta (após cerca de uma semana desativado), o trigger registra novamente o estado da caixa de correio sem iniciar execuções.
- Desativar e reativar o trigger recomeça a partir da caixa de correio tal como está nesse momento.

## Campos de Saída

O payload `email` tem os mesmos campos do [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), sem o `uid` do IMAP, mais:

| Expressão | Descrição |
|------------|-------------|
| `$nodeLabel.email.id` | ID da mensagem do Gmail |
| `$nodeLabel.email.threadId` | ID da conversa do Gmail |
| `$nodeLabel.email.labelIds` | As etiquetas do Gmail da mensagem, por exemplo `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | Pré-visualização curta do corpo fornecida pelo Gmail |
| `$nodeLabel.attachments` | Um item por anexo, pela ordem do e-mail |
| `$nodeLabel.file_ids` | IDs de ficheiros do Drive dos anexos guardados; `[]` quando a opção está desativada |
| `$nodeLabel.triggered_at` | Timestamp ISO da execução do workflow |

## Anexos no Heym Drive

**Download attachments to Drive** funciona como no [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): os mesmos campos dos itens `attachments` e valores `skipped_reason`, no máximo 10 anexos por e-mail, cada um dentro do limite de tamanho de ficheiro do Drive. O Heym volta a obter o e-mail pelo seu ID do Gmail durante a execução, pelo que um e-mail movido para o Lixo pela ação posterior à execução ainda pode ser lido. Estas execuções ficam na [instância main](../reference/cluster.md), onde vivem os ficheiros do Drive.

## Workflows de Exemplo

**Caixa de entrada Primary → resumir → marcar como lido**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger** etiqueta `supportGmail`, Mailbox **Primary tab**, After the run starts **Mark as read**
- **LLM** mensagem do utilizador: `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**Etiqueta Invoice → ler os PDFs → arquivar**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger** etiqueta `invoiceGmail`, Mailbox **A label…** `Invoices`, **Mark as read and archive**
- **Agent** mensagem do utilizador: `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## Notas

- Utilize o [IMAP Trigger](./imap-trigger-node.md) para fornecedores de correio diferentes do Gmail.
- O conteúdo dos anexos nunca entra na entrada do workflow nem no histórico de execuções; apenas os metadados o fazem.
- Um workflow que monitoriza `sent` e também envia e-mail através da mesma conta inicia-se a si próprio novamente. Filtre primeiro pelo destinatário ou pelo assunto.

## Relacionados

- [Triggers](../reference/triggers.md): todos os pontos de entrada do workflow
- [Integrações de Terceiros](../reference/integrations.md#gmail-oauth2): configuração da credencial Gmail
- [Compartilhamento de Credenciais](../reference/credentials-sharing.md#gmail-mailbox-access): o que o compartilhamento de uma credencial Gmail permite
- [Gmail Send](./gmail-send-node.md): responder a partir da mesma conta Gmail
- [Send Email](./send-email-node.md): responder ou reencaminhar correio recebido por SMTP
