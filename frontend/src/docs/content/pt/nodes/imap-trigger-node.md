# Trigger IMAP

O nó **Trigger IMAP** consulta periodicamente uma caixa de correio eletrónico num intervalo fixo e inicia um workflow uma vez por cada nova mensagem detetada. Trata-se de um nó de trigger sem entradas, concebido para automação de correio eletrónico de entrada, como triagem de suporte, monitorização de caixas de correio partilhadas e caixas de aprovação.

## Visão Geral

| Propriedade | Valor |
|----------|-------|
| Entradas | 0 |
| Saídas | 1 |
| Saída | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parâmetros

| Parâmetro | Tipo | Descrição |
|-----------|------|-------------|
| `credentialId` | UUID | Credencial `imap` contendo servidor, login, caixa de correio e definições de SSL |
| `pollIntervalMinutes` | Integer | Frequência com que o Heym verifica a caixa de correio à procura de novo correio eletrónico |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. Guarda cada anexo no Heym Drive do proprietário do workflow durante a execução. Desativado por predefinição |

## Guia de Configuração

### 1. Criar uma Credencial `imap`

1. Aceda a **Settings → Credentials → New Credential**
2. Selecione o tipo **IMAP Email Inbox**
3. Introduza:
   - **IMAP Host** (por exemplo `imap.gmail.com`)
   - **IMAP Port** (`993` para SSL/TLS na maioria dos fornecedores)
   - **Username / Email**
   - **Password / App Password**
   - **Mailbox** opcional (predefinição: `INBOX`)
4. Mantenha **Use SSL / TLS** ativado, a menos que o seu servidor de correio exija explicitamente IMAP sem SSL
5. Guarde a credencial

### 2. Adicionar o Nó ao Seu Workflow

1. Arraste **IMAP Trigger** para o canvas
2. Selecione o nó para abrir o painel de Propriedades
3. Escolha a sua credencial `imap`
4. Defina **Poll Interval (Minutes)** com um valor inteiro, como `1`, `5` ou `15`
5. Ative **Download attachments to Drive** quando um nó posterior precisar dos ficheiros anexados, e não apenas dos seus nomes

## Semântica do Trigger

- A primeira consulta estabelece uma linha de base do conteúdo atual da caixa de correio e **não** reproduz correio eletrónico anterior.
- As consultas subsequentes disparam uma vez por cada mensagem cujo UID IMAP seja mais recente do que o cursor guardado.
- Se o `UIDVALIDITY` da caixa de correio for alterado, o Heym repõe o cursor e estabelece novamente a linha de base para evitar processamento duplicado.
- Apontar o trigger para uma caixa de correio diferente (credencial, host, nome de usuário ou pasta) estabelece uma nova linha de base, para que as mensagens existentes nessa caixa não sejam executadas.
- Cada novo correio eletrónico inicia uma execução de workflow separada com `trigger_source = "imap"`.

## Campos de Saída

Após o disparo do nó, os nós a jusante podem aceder a:

| Expressão | Descrição |
|------------|-------------|
| `$nodeLabel.email` | Payload completo do correio eletrónico analisado |
| `$nodeLabel.email.subject` | Assunto descodificado |
| `$nodeLabel.email.from` | Cabeçalho `From` em bruto |
| `$nodeLabel.email.fromAddresses` | Lista de remetentes analisada |
| `$nodeLabel.email.toAddresses` | Lista de destinatários analisada |
| `$nodeLabel.email.ccAddresses` | Lista de CC analisada |
| `$nodeLabel.email.replyToAddresses` | Lista de reply-to analisada |
| `$nodeLabel.email.text` | Corpo em texto simples |
| `$nodeLabel.email.html` | Corpo em HTML |
| `$nodeLabel.email.attachments` | Matriz de metadados de anexos (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Objeto de cabeçalhos descodificado |
| `$nodeLabel.email.uid` | UID IMAP para deduplicação ou registo |
| `$nodeLabel.attachments` | Um item por anexo, pela ordem do e-mail (ver abaixo) |
| `$nodeLabel.file_ids` | IDs de ficheiro do Drive dos anexos guardados; `[]` quando a opção está desativada |
| `$nodeLabel.triggered_at` | Timestamp ISO para a execução do workflow |

## Anexos no Heym Drive

Com **Download attachments to Drive** ativo, cada anexo é guardado no [Drive](../tabs/drive-tab.md) do proprietário do workflow, com o IMAP Trigger como origem. Cada item em `$nodeLabel.attachments` tem:

| Campo | Descrição |
|-------|-------------|
| `id` | ID do ficheiro do Drive, ou `null` quando o ficheiro não foi guardado |
| `filename` | Nome do ficheiro anexado |
| `content_type` | Tipo MIME, por exemplo `application/pdf` |
| `size_bytes` | Tamanho em bytes |
| `download_url` | Link de transferência do Drive, ou `null` quando o ficheiro não foi guardado |
| `skipped_reason` | `null` para um ficheiro guardado; caso contrário, `too_large`, `too_many` ou `unavailable` |

`$nodeLabel.file_ids` tem a mesma forma que os `file_ids` do nó Slack. Coloque-o numa mensagem de utilizador de um nó [Agent](./agent-node.md) e o agente abre os ficheiros com análise de ficheiros, ou passe-o a um nó [Converter](./converter-node.md) ou [Drive](./drive-node.md).

Com a opção desativada, `$nodeLabel.attachments` contém os mesmos metadados de `$nodeLabel.email.attachments` (`filename`, `content_type`, `size_bytes`), pelo que as expressões que leem `attachments` funcionam em ambos os modos. `email.attachments` nunca muda.

**Limites:**

- Um anexo maior do que o limite de tamanho do Drive é ignorado com `too_large`; os restantes são guardados na mesma.
- São guardados no máximo 10 anexos por e-mail. Os restantes são listados com `too_many`.
- Heym obtém o e-mail novamente quando a execução começa. Se foi eliminado ou movido, ou a caixa foi reconstruída (`UIDVALIDITY` alterado), nada é guardado e cada item é `unavailable`. A execução continua com o texto do e-mail.
- Um erro de armazenamento, como um disco cheio, faz falhar o passo e não deixa ficheiros parciais.
- O e-mail permanece não lido: Heym abre a caixa em modo de leitura.
- Estas execuções ficam na [instância principal](../reference/cluster.md), onde estão os ficheiros do Drive.

## Workflow de Exemplo

**Correio eletrónico de suporte de entrada → resumir → encaminhar**

```
imapTrigger → llm → condition → slack / sendEmail
```

- Etiqueta do **IMAP Trigger**: `supportInbox`
- Mensagem do utilizador do **LLM**: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**: `$supportInbox.email.subject.lower().contains("urgent")`

**Caixa de faturas → ler o PDF → registar**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- Etiqueta **IMAP Trigger**: `invoiceInbox`, **Download attachments to Drive** ativo
- Mensagem de utilizador **Agent**: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** insere uma linha por fatura

## Notas

- Muitos fornecedores exigem uma **palavra-passe de aplicação** para o acesso IMAP em vez da palavra-passe da conta principal.
- O conteúdo dos anexos nunca é colocado na entrada do workflow nem no histórico de execução; apenas os metadados. Ative **Download attachments to Drive** para trabalhar com os próprios ficheiros.
- Imagens incorporadas com um nome de ficheiro, como um logótipo de assinatura, contam como anexos.
- Use [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md) ou [DataTable](./datatable-node.md) a jusante para encaminhar ou registar novos e-mails.

## Relacionado

- [Triggers](../reference/triggers.md) – Visão geral de todos os pontos de entrada do workflow
- [Third-Party Integrations](../reference/integrations.md) – Configuração da credencial IMAP
- [Credentials Tab](../tabs/credentials-tab.md) – Adicionar e gerir credenciais `imap`
- [Send Email](./send-email-node.md) – Responder ou reencaminhar mensagens de entrada
