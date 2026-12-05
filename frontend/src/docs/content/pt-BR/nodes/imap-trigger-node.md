# IMAP Trigger

O nó **IMAP Trigger** consulta periodicamente uma caixa de entrada de e-mail em um intervalo fixo e inicia um workflow uma vez para cada nova mensagem detectada. Trata-se de um nó de trigger sem entradas, projetado para automação de e-mails recebidos, como triagem de suporte, monitoramento de caixas de correio compartilhadas e caixas de aprovação.

## Visão Geral

| Propriedade | Valor |
|----------|-------|
| Entradas | 0 |
| Saídas | 1 |
| Saída | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parâmetros

| Parâmetro | Tipo | Descrição |
|-----------|------|-------------|
| `credentialId` | UUID | Credencial `imap` contendo servidor, login, caixa de correio e configurações de SSL |
| `pollIntervalMinutes` | Integer | Com que frequência o Heym verifica a caixa de correio em busca de novos e-mails |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. Salva cada anexo no Heym Drive do proprietário do workflow durante a execução. Desativado por padrão |

## Guia de Configuração

### 1. Criar uma Credencial `imap`

1. Acesse **Settings → Credentials → New Credential**
2. Selecione o tipo **IMAP Email Inbox**
3. Informe:
   - **IMAP Host** (por exemplo, `imap.gmail.com`)
   - **IMAP Port** (`993` para SSL/TLS na maioria dos provedores)
   - **Username / Email**
   - **Password / App Password**
   - **Mailbox** opcional (padrão: `INBOX`)
4. Mantenha **Use SSL / TLS** habilitado, a menos que seu servidor de e-mail exija explicitamente IMAP sem SSL
5. Salve a credencial

### 2. Adicionar o Nó ao Seu Workflow

1. Arraste **IMAP Trigger** para o canvas
2. Selecione o nó para abrir o painel de Propriedades
3. Escolha sua credencial `imap`
4. Defina o **Poll Interval (Minutes)** com um valor inteiro, como `1`, `5` ou `15`
5. Ative **Download attachments to Drive** quando um nó posterior precisar dos arquivos anexados, não apenas dos nomes

## Semântica do Trigger

- A primeira consulta estabelece uma linha de base do conteúdo atual da caixa de correio e **não** reproduz e-mails mais antigos.
- As consultas subsequentes disparam uma vez por mensagem cujo IMAP UID seja mais recente que o cursor salvo.
- Se o `UIDVALIDITY` da caixa de correio mudar, o Heym redefine o cursor e estabelece uma nova linha de base para evitar processamento duplicado.
- Apontar o trigger para uma caixa de correio diferente (credencial, host, nome de usuário ou pasta) estabelece uma nova linha de base, para que as mensagens existentes nessa caixa não sejam executadas.
- Cada novo e-mail inicia uma execução de workflow separada com `trigger_source = "imap"`.

## Campos de Saída

Após o nó disparar, os nós subsequentes podem acessar:

| Expressão | Descrição |
|------------|-------------|
| `$nodeLabel.email` | Payload completo do e-mail analisado |
| `$nodeLabel.email.subject` | Assunto decodificado |
| `$nodeLabel.email.from` | Cabeçalho `From` bruto |
| `$nodeLabel.email.fromAddresses` | Lista de remetentes analisada |
| `$nodeLabel.email.toAddresses` | Lista de destinatários analisada |
| `$nodeLabel.email.ccAddresses` | Lista de CC analisada |
| `$nodeLabel.email.replyToAddresses` | Lista de reply-to analisada |
| `$nodeLabel.email.text` | Corpo em texto simples |
| `$nodeLabel.email.html` | Corpo em HTML |
| `$nodeLabel.email.attachments` | Array de metadados de anexos (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Objeto de cabeçalhos decodificado |
| `$nodeLabel.email.uid` | IMAP UID para deduplicação ou registro em log |
| `$nodeLabel.attachments` | Um item por anexo, na ordem do e-mail (veja abaixo) |
| `$nodeLabel.file_ids` | IDs de arquivo do Drive dos anexos salvos; `[]` quando a opção está desativada |
| `$nodeLabel.triggered_at` | Timestamp ISO da execução do workflow |

## Anexos no Heym Drive

Com **Download attachments to Drive** ativado, cada anexo é salvo no [Drive](../tabs/drive-tab.md) do proprietário do workflow, com o IMAP Trigger como origem. Cada item em `$nodeLabel.attachments` tem:

| Campo | Descrição |
|-------|-------------|
| `id` | ID do arquivo do Drive, ou `null` quando o arquivo não foi salvo |
| `filename` | Nome do arquivo anexado |
| `content_type` | Tipo MIME, por exemplo `application/pdf` |
| `size_bytes` | Tamanho em bytes |
| `download_url` | Link de download do Drive, ou `null` quando o arquivo não foi salvo |
| `skipped_reason` | `null` para um arquivo salvo; caso contrário, `too_large`, `too_many` ou `unavailable` |

`$nodeLabel.file_ids` tem a mesma forma que os `file_ids` do nó Slack. Coloque-o em uma mensagem de usuário de um nó [Agent](./agent-node.md) e o agente abre os arquivos com análise de arquivos, ou passe-o para um nó [Converter](./converter-node.md) ou [Drive](./drive-node.md).

Com a opção desativada, `$nodeLabel.attachments` contém os mesmos metadados de `$nodeLabel.email.attachments` (`filename`, `content_type`, `size_bytes`), então as expressões que leem `attachments` funcionam nos dois modos. `email.attachments` nunca muda.

**Limites:**

- Um anexo maior que o limite de tamanho do Drive é ignorado com `too_large`; os demais são salvos mesmo assim.
- No máximo 10 anexos por e-mail são salvos. O restante é listado com `too_many`.
- Heym busca o e-mail novamente quando a execução começa. Se ele foi excluído ou movido, ou a caixa foi reconstruída (`UIDVALIDITY` alterado), nada é salvo e cada item é `unavailable`. A execução continua com o texto do e-mail.
- Um erro de armazenamento, como um disco cheio, faz a etapa falhar e não deixa arquivos parciais.
- O e-mail permanece não lido: Heym abre a caixa em modo somente leitura.
- Essas execuções ficam na [instância principal](../reference/cluster.md), onde ficam os arquivos do Drive.

## Exemplo de Workflow

**E-mail de suporte recebido → resumir → encaminhar**

```
imapTrigger → llm → condition → slack / sendEmail
```

- **IMAP Trigger** label: `supportInbox`
- **LLM** user message: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**: `$supportInbox.email.subject.lower().contains("urgent")`

**Caixa de faturas → ler o PDF → registrar**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- Rótulo **IMAP Trigger**: `invoiceInbox`, **Download attachments to Drive** ativado
- Mensagem de usuário **Agent**: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** insere uma linha por fatura

## Observações

- Muitos provedores exigem uma **senha de app** para acesso IMAP em vez da senha da conta principal.
- O conteúdo dos anexos nunca entra na entrada do workflow nem no histórico de execução; apenas os metadados. Ative **Download attachments to Drive** para trabalhar com os próprios arquivos.
- Imagens embutidas com um nome de arquivo, como um logotipo de assinatura, contam como anexos.
- Use [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md) ou [DataTable](./datatable-node.md) a jusante para encaminhar ou registrar novos e-mails.

## Relacionados

- [Triggers](../reference/triggers.md) – Visão geral de todos os pontos de entrada de workflow
- [Third-Party Integrations](../reference/integrations.md) – Configuração da credencial IMAP
- [Credentials Tab](../tabs/credentials-tab.md) – Adicionar e gerenciar credenciais `imap`
- [Send Email](./send-email-node.md) – Responder ou encaminhar mensagens recebidas
