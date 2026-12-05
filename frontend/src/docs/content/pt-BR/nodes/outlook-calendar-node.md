# Outlook Calendar

Encontre horários disponíveis em um calendário Outlook.com ou Microsoft 365 e crie, atualize ou exclua convites de reunião com links do Microsoft Teams, e-mails dos participantes e horários selecionados. A conta Microsoft conectada é proprietária do evento; os participantes recebem convites do Outlook por e-mail. Funciona para contas pessoais Outlook.com, Hotmail e Live e para calendários profissionais ou escolares no Microsoft 365 (Exchange Online).

## Conectar Sua Conta

1. No [centro de administração do Microsoft Entra](https://entra.microsoft.com), abra **App registrations** e selecione o app que você usa para o [Outlook Mail](outlook-trigger-node.md), ou crie um novo registro. Escolha os tipos de conta suportados que correspondem a quem vai se conectar.
2. Adicione um URI de redirecionamento **Web** `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback`. Para desenvolvimento local, use a origem Heym do seu navegador com o mesmo caminho.
3. Em **API permissions**, adicione as permissões delegadas do Microsoft Graph `Calendars.ReadWrite`, `User.Read` e `offline_access`. Conceda o consentimento de administrador quando sua organização exigir.
4. Em **Certificates & secrets**, crie um segredo de cliente e copie seu **Value**.
5. Abra **Dashboard → Credentials → New → Outlook Calendar (OAuth2)**, informe um nome, o Application (client) ID, o segredo de cliente e o tenant, depois clique em **Connect** e entre com a conta do calendário. Selecione esta credencial no nó.

**Tenant** é `common` por padrão, o que aceita contas profissionais, escolares e pessoais. Informe `organizations`, `consumers`, ou o ID ou domínio de tenant da sua organização (por exemplo `contoso.com`) para restringir quem pode se conectar. Os tokens são criptografados no armazenamento e renovados automaticamente. É uma credencial separada do Outlook Mail, então um workflow de calendário nunca obtém acesso à caixa de entrada.

## Operações

| Operação | Comportamento | Campos obrigatórios |
| --- | --- | --- |
| `read` | Retornar os intervalos disponíveis e ocupados de um calendário | Credencial |
| `create` | Criar um evento agendado, adicionar uma reunião do Teams e enviar convites por e-mail | Título, hora de início, hora de término |
| `update` | Aplicar os campos do evento fornecidos e notificar os convidados | ID do evento e pelo menos um campo alterado |
| `delete` | Excluir o evento e notificar os convidados do cancelamento | ID do evento |

## Configuração

Os campos de texto abaixo aceitam expressões. Todos os campos, incluindo as duas caixas de seleção, podem ser fornecidos por um Agent quando este nó é anexado como ferramenta.

| Campo | Padrão | Finalidade |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`, o endereço conectado, um dos nomes dos seus calendários (como `Work`) ou um ID de calendário. Para `read`, também o endereço de e-mail de outra pessoa |
| `ocTimeZone` | `UTC` | Fuso horário IANA, como `Europe/Berlin`, usado para datas locais e horários de resposta |
| `ocStartDate` | Hora atual | Início do intervalo de leitura, como data ISO ou datetime |
| `ocEndDate` | Primeiro dia do mês seguinte à meia-noite | Fim exclusivo do intervalo de leitura; o intervalo máximo é de 60 dias corridos |
| `ocIncludeBusyDetails` | `false` | Apenas leitura: incluir títulos de eventos e participantes em `busy_slots`; booleano, não um campo de expressão |
| `ocEventId` | Vazio | ID do evento para update/delete; use o `event_id` retornado, não o link do Teams |
| `ocTitle` | Vazio | Título do convite; obrigatório na criação |
| `ocDescription` | Vazio | Texto do convite |
| `ocStartTime` | Vazio | Início da reunião, por exemplo `2026-11-10T14:00:00+01:00` |
| `ocEndTime` | Vazio | Término da reunião; deve ser posterior ao início |
| `ocAttendees` | Vazio | E-mails separados por vírgula/ponto e vírgula/quebras de linha ou um array JSON de strings de e-mail |
| `ocLocation` | Vazio | Sala ou endereço opcional ao lado da reunião do Teams |
| `ocTeamsMeeting` | `true` | Apenas criação: adicionar uma reunião do Teams quando o calendário permitir; booleano, não um campo de expressão |

### Qual Calendário

- `primary` (ou seu próprio endereço) é o calendário padrão da conta.
- Um nome de calendário como `Work` ou `Family` seleciona um dos seus outros calendários; os nomes são comparados sem diferenciar maiúsculas de minúsculas. Quando dois calendários compartilham um nome, use o ID do calendário.
- O endereço de e-mail de outra pessoa funciona apenas para `read`. O Heym lê a disponibilidade dela através da API de agendamento da Microsoft, a mesma visualização do Assistente de Agendamento do Outlook. No Microsoft 365, isso abrange colegas da sua organização; fora dela, a pessoa precisa compartilhar o calendário com você. Os eventos são criados apenas nos calendários da própria conta conectada.
- `update` e `delete` encontram o evento pelo seu ID em qualquer um dos seus calendários, então não usam este campo.

### Horários Disponíveis

Em 6 de novembro, a leitura padrão abrange da hora atual de 6 de novembro até **1º de dezembro, 00:00**, no fuso horário selecionado. Informe `ocEndDate` para solicitar sete dias, estender até o mês seguinte ou encurtar a janela. Um intervalo superior a 60 dias, um intervalo invertido ou uma data inválida é rejeitado antes de chamar a Microsoft.

Eventos exibidos como **Busy**, **Tentative**, **Away** (fora do escritório) ou com status desconhecido bloqueiam horário. Eventos **Free** e **Working elsewhere** não bloqueiam, e reuniões canceladas nunca bloqueiam. Reuniões recorrentes são expandidas em suas ocorrências, e um evento de dia inteiro bloqueia seus dias completos no fuso horário selecionado. Os intervalos ocupados são mesclados e subtraídos da janela solicitada. `available_slots` contém lacunas contínuas com timestamps `start` e `end`; não as divide em faixas do tamanho de uma reunião nem aplica horários de trabalho.

Um calendário ou colega cuja disponibilidade não pode ser lida retorna um erro, nunca uma lista de ocupação vazia. Ler a disponibilidade não reserva nenhum horário.

```json
{
  "type": "outlookCalendar",
  "data": {
    "label": "Availability",
    "credentialId": "YOUR_OUTLOOK_CALENDAR_CREDENTIAL_ID",
    "ocOperation": "read",
    "ocCalendarId": "primary",
    "ocTimeZone": "Europe/Berlin",
    "ocStartDate": "2026-11-06",
    "ocEndDate": "2026-11-13"
  }
}
```

### Incluir Detalhes de Eventos Ocupados

Em **Read Available Time Slots**, ative **Include Busy Event Details** (`ocIncludeBusyDetails: true`) para adicionar o `title` e os `attendees` de cada evento aos horários ocupados. Está **desativado por padrão**: os títulos dos eventos não são solicitados de forma alguma e os horários ocupados mantêm o formato `{start, end}`.

Quando ativado, cada evento bloqueante se torna seu próprio horário ocupado com `{start, end, title, attendees}`; eventos sobrepostos permanecem separados para que cada um mantenha seus detalhes. `attendees` lista os endereços de e-mail dos convidados sem salas e outros recursos, e é uma lista vazia para um evento sem convidados. Para o calendário de outra pessoa, `title` aparece apenas quando a organização dela compartilha os assuntos dos eventos e é `null` para eventos privados, e `attendees` é sempre `null`. `available_slots` e `count` são iguais nos dois casos.

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

Para um workflow de reservas público, mantenha a opção desativada a menos que você pretenda incluir os detalhes dos eventos na saída e no histórico do workflow.

### Agendar Horário Comigo

1. Execute um nó `read` com a credencial do proprietário do workflow e `ocCalendarId: "primary"`.
2. Exiba `available_slots` na sua interface de reservas. O visitante escolhe os horários de início e término e informa um endereço de e-mail.
3. Passe `email`, `startTime` e `endTime` como entradas do workflow. Verifique novamente o intervalo selecionado antes de criar o evento, porque a disponibilidade pode ter mudado.
4. Execute `create` com **a credencial do mesmo proprietário**. O visitante não precisa de uma conta Microsoft; o e-mail dele é o de um participante e recebe um convite do Teams.

```json
{
  "type": "outlookCalendar",
  "data": {
    "label": "Booking",
    "credentialId": "YOUR_OUTLOOK_CALENDAR_CREDENTIAL_ID",
    "ocOperation": "create",
    "ocCalendarId": "primary",
    "ocTimeZone": "Europe/Berlin",
    "ocTitle": "Intro call",
    "ocDescription": "A meeting booked through Heym",
    "ocAttendees": "$input.email",
    "ocStartTime": "$input.startTime",
    "ocEndTime": "$input.endTime",
    "ocTeamsMeeting": true
  }
}
```

O Outlook envia os convites por e-mail quando o evento é criado, as alterações quando é atualizado e os cancelamentos quando é excluído, desde que a conta conectada tenha organizado a reunião. Excluir uma reunião organizada por outra pessoa apenas a remove deste calendário. Uma verificação de disponibilidade e a criação do evento são solicitações separadas, então reservas simultâneas exigem coordenação no aplicativo de reservas.

### Reuniões do Teams

**Add Teams meeting** está ativado por padrão. Contas profissionais e escolares recebem uma reunião do Teams com o link de ingresso no convite. Contas pessoais Outlook.com não conseguem criar reuniões do Teams através do Microsoft Graph, então o evento é criado sem uma e `teams_status` é `unavailable`. Desative a opção para reuniões presenciais.

### Exchange Server (Local)

Uma credencial `outlook_calendar` pode fazer login no Exchange Server próprio de uma organização em vez de uma conta Microsoft (**Sign in with → Exchange Server (on-premises)**: endereço de e-mail e senha do Windows; nome de usuário e servidor opcionais). Todas as operações funcionam da mesma forma; a disponibilidade de um colega vem da disponibilidade do Exchange. O Exchange Server não tem Teams, então os eventos são criados sem link e `teams_status` é `unavailable`.

### Atualizações

Os campos vazios mantêm seus valores existentes. Informe os horários de início e término para reagendar. Uma lista de participantes fornecida substitui os convidados atuais; use a string JSON `[]` para removê-los todos. A reunião do Teams é mantida. Substituir a descrição de uma reunião do Teams substitui o texto do convite, incluindo os detalhes de ingresso que o Teams adicionou a ele; `teams_url` continua funcionando.

## Saída

| Operação | Campos de saída |
| --- | --- |
| `read` | `available_slots`, `busy_slots`, `count`, `calendar_id`, `time_zone`, `start`, `end` |
| `create` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event`, `calendar_id` |
| `update` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event` |
| `delete` | `event_id`, `deleted: true` |

`teams_status` é `ready` quando o link de ingresso está disponível, `pending` quando o Teams ainda não o retornou, `unavailable` quando a conta não consegue criar reuniões do Teams e `off` quando o evento não tem nenhuma. `web_link` abre o evento no Outlook na web. Os IDs dos eventos permanecem os mesmos quando o evento se move para outro calendário.

Use `$Availability.available_slots` ou `$Booking.teams_url` nos nós posteriores. Cada operação também retorna `status: "success"` e sua `operation`.

## Relacionados

- [Google Meet](google-meet-node.md) para o Google Calendar
- [Outlook Trigger](outlook-trigger-node.md)
- [Credenciais](../reference/credentials.md)
- [Integrações](../reference/integrations.md)
- [Compartilhamento de Credenciais](../reference/credentials-sharing.md)
- [Agent](agent-node.md)
