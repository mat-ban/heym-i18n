# Outlook Calendar

Encontre intervalos disponíveis num calendário Outlook.com ou Microsoft 365 e crie, atualize ou elimine convites de reunião com ligações do Microsoft Teams, e-mails dos participantes e horários selecionados. A conta Microsoft ligada é a proprietária do evento; os participantes recebem convites do Outlook por e-mail. Funciona para contas pessoais Outlook.com, Hotmail e Live e para calendários profissionais ou escolares no Microsoft 365 (Exchange Online).

## Ligar a Sua Conta

1. No [centro de administração do Microsoft Entra](https://entra.microsoft.com), abra **App registrations** e selecione a aplicação que utiliza para o [Outlook Mail](outlook-trigger-node.md), ou crie um novo registo. Escolha os tipos de conta suportados que correspondem a quem se vai ligar.
2. Adicione um URI de redirecionamento **Web** `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback`. Para desenvolvimento local, utilize a origem Heym do seu navegador com o mesmo caminho.
3. Em **API permissions**, adicione as permissões delegadas do Microsoft Graph `Calendars.ReadWrite`, `User.Read` e `offline_access`. Conceda o consentimento de administrador quando a sua organização o exigir.
4. Em **Certificates & secrets**, crie um segredo de cliente e copie o seu **Value**.
5. Abra **Dashboard → Credentials → New → Outlook Calendar (OAuth2)**, introduza um nome, o Application (client) ID, o segredo de cliente e o tenant, depois clique em **Connect** e inicie sessão com a conta do calendário. Selecione esta credencial no nó.

**Tenant** é `common` por predefinição, o que aceita contas profissionais, escolares e pessoais. Introduza `organizations`, `consumers`, ou o ID ou domínio de tenant da sua organização (por exemplo `contoso.com`) para restringir quem se pode ligar. Os tokens são encriptados no armazenamento e renovados automaticamente. É uma credencial separada do Outlook Mail, pelo que um workflow de calendário nunca obtém acesso à caixa de correio.

## Operações

| Operação | Comportamento | Campos obrigatórios |
| --- | --- | --- |
| `read` | Devolver os intervalos disponíveis e ocupados de um calendário | Credencial |
| `create` | Criar um evento agendado, adicionar uma reunião do Teams e enviar convites por e-mail | Título, hora de início, hora de fim |
| `update` | Aplicar os campos do evento fornecidos e notificar os convidados | ID do evento e pelo menos um campo alterado |
| `delete` | Eliminar o evento e notificar os convidados do cancelamento | ID do evento |

## Configuração

Os campos de texto abaixo aceitam expressões. Todos os campos, incluindo as duas caixas de verificação, podem ser fornecidos por um Agent quando este nó é anexado como ferramenta.

| Campo | Predefinição | Objetivo |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`, o endereço ligado, um dos nomes dos seus calendários (como `Work`) ou um ID de calendário. Para `read`, também o endereço de e-mail de outra pessoa |
| `ocTimeZone` | `UTC` | Fuso horário IANA, como `Europe/Berlin`, utilizado para datas locais e horas de resposta |
| `ocStartDate` | Hora atual | Início do intervalo de leitura, como data ISO ou datetime |
| `ocEndDate` | Primeiro dia do mês seguinte à meia-noite | Fim exclusivo do intervalo de leitura; o intervalo máximo é de 60 dias de calendário |
| `ocIncludeBusyDetails` | `false` | Apenas leitura: incluir títulos de eventos e participantes em `busy_slots`; booleano, não um campo de expressão |
| `ocEventId` | Vazio | ID do evento para update/delete; utilize o `event_id` devolvido, não a ligação do Teams |
| `ocTitle` | Vazio | Título do convite; obrigatório na criação |
| `ocDescription` | Vazio | Texto do convite |
| `ocStartTime` | Vazio | Início da reunião, por exemplo `2026-11-10T14:00:00+01:00` |
| `ocEndTime` | Vazio | Fim da reunião; deve ser posterior ao início |
| `ocAttendees` | Vazio | E-mails separados por vírgulas/ponto e vírgula/quebras de linha ou um array JSON de strings de e-mail |
| `ocLocation` | Vazio | Sala ou endereço opcional junto à reunião do Teams |
| `ocTeamsMeeting` | `true` | Apenas criação: adicionar uma reunião do Teams quando o calendário o permitir; booleano, não um campo de expressão |

### Qual Calendário

- `primary` (ou o seu próprio endereço) é o calendário predefinido da conta.
- Um nome de calendário como `Work` ou `Family` seleciona um dos seus outros calendários; os nomes são comparados sem distinguir maiúsculas. Quando dois calendários partilham um nome, utilize o ID do calendário.
- O endereço de e-mail de outra pessoa funciona apenas para `read`. O Heym lê a sua disponibilidade através da API de agendamento da Microsoft, a mesma vista do Assistente de Agendamento do Outlook. No Microsoft 365, isso abrange colegas da sua organização; fora dela, a pessoa tem de partilhar o seu calendário consigo. Os eventos são criados apenas nos calendários da própria conta ligada.
- `update` e `delete` encontram o evento pelo seu ID em qualquer um dos seus calendários, pelo que não utilizam este campo.

### Faixas Horárias Disponíveis

A 6 de novembro, a leitura predefinida abrange desde a hora atual de 6 de novembro até **1 de dezembro, 00:00**, no fuso horário selecionado. Passe `ocEndDate` para pedir sete dias, estender-se ao mês seguinte ou encurtar a janela. Um intervalo superior a 60 dias, um intervalo invertido ou uma data inválida são rejeitados antes de chamar a Microsoft.

Os eventos apresentados como **Busy**, **Tentative**, **Away** (fora do escritório) ou com um estado desconhecido bloqueiam tempo. Os eventos **Free** e **Working elsewhere** não bloqueiam, e as reuniões canceladas nunca. As reuniões recorrentes são expandidas nas suas ocorrências, e um evento de dia inteiro bloqueia os seus dias completos no fuso horário selecionado. Os intervalos ocupados são unidos e subtraídos da janela pedida. `available_slots` contém intervalos contínuos com marcas temporais `start` e `end`; não os divide em faixas do tamanho de uma reunião nem aplica horários de trabalho.

Um calendário ou colega cuja disponibilidade não pode ser lida devolve um erro, nunca uma lista de ocupação vazia. Ler a disponibilidade não reserva nenhuma faixa.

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

Em **Read Available Time Slots**, ative **Include Busy Event Details** (`ocIncludeBusyDetails: true`) para adicionar o `title` e os `attendees` de cada evento às faixas ocupadas. Está **desativado por predefinição**: os títulos dos eventos não são pedidos de todo e as faixas ocupadas mantêm a forma `{start, end}`.

Quando ativado, cada evento bloqueante torna-se a sua própria faixa ocupada com `{start, end, title, attendees}`; os eventos sobrepostos permanecem separados para que cada um conserve os seus detalhes. `attendees` lista os endereços de e-mail dos convidados sem salas e outros recursos, e é uma lista vazia para um evento sem convidados. Para o calendário de outra pessoa, `title` aparece apenas quando a sua organização partilha os assuntos dos eventos e é `null` para eventos privados, e `attendees` é sempre `null`. `available_slots` e `count` são iguais em ambos os casos.

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

Para um workflow de reservas público, mantenha a opção desativada a menos que pretenda incluir os detalhes dos eventos na saída e no histórico do workflow.

### Reservar Tempo Comigo

1. Execute um nó `read` com a credencial do proprietário do workflow e `ocCalendarId: "primary"`.
2. Mostre `available_slots` na sua interface de reservas. O visitante escolhe as horas de início e fim e introduz um endereço de e-mail.
3. Passe `email`, `startTime` e `endTime` como entradas do workflow. Volte a verificar o intervalo selecionado antes de criar o evento, porque a disponibilidade pode ter mudado.
4. Execute `create` com **a credencial do mesmo proprietário**. O visitante não precisa de uma conta Microsoft; o seu e-mail é o de um participante e recebe um convite do Teams.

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

O Outlook envia os convites por e-mail quando o evento é criado, as alterações quando é atualizado e os cancelamentos quando é eliminado, desde que a conta ligada tenha organizado a reunião. Eliminar uma reunião organizada por outra pessoa apenas a remove deste calendário. Uma verificação de disponibilidade e a criação do evento são pedidos separados, pelo que as reservas simultâneas requerem coordenação na aplicação de reservas.

### Reuniões do Teams

**Add Teams meeting** está ativado por predefinição. As contas profissionais e escolares obtêm uma reunião do Teams com a ligação de participação no convite. As contas pessoais Outlook.com não conseguem criar reuniões do Teams através do Microsoft Graph, pelo que o evento é criado sem uma e `teams_status` é `unavailable`. Desative a opção para reuniões presenciais.

### Exchange Server (Local)

Uma credencial `outlook_calendar` pode iniciar sessão no Exchange Server próprio de uma organização em vez de uma conta Microsoft (**Sign in with → Exchange Server (on-premises)**: endereço de e-mail e palavra-passe do Windows; nome de utilizador e servidor opcionais). Todas as operações funcionam da mesma forma; a disponibilidade de um colega vem da disponibilidade do Exchange. O Exchange Server não tem Teams, pelo que os eventos são criados sem ligação e `teams_status` é `unavailable`.

### Atualizações

Os campos vazios conservam os valores existentes. Forneça as horas de início e fim para reagendar. Uma lista de participantes fornecida substitui os convidados atuais; utilize a string JSON `[]` para os remover todos. A reunião do Teams é mantida. Substituir a descrição de uma reunião do Teams substitui o texto do convite, incluindo os detalhes de participação que o Teams lhe adicionou; `teams_url` continua a funcionar.

## Saída

| Operação | Campos de saída |
| --- | --- |
| `read` | `available_slots`, `busy_slots`, `count`, `calendar_id`, `time_zone`, `start`, `end` |
| `create` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event`, `calendar_id` |
| `update` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event` |
| `delete` | `event_id`, `deleted: true` |

`teams_status` é `ready` quando a ligação de participação está disponível, `pending` quando o Teams ainda não a devolveu, `unavailable` quando a conta não consegue criar reuniões do Teams e `off` quando o evento não tem nenhuma. `web_link` abre o evento no Outlook na web. Os IDs dos eventos permanecem os mesmos quando o evento se move para outro calendário.

Utilize `$Availability.available_slots` ou `$Booking.teams_url` nos nós posteriores. Cada operação também devolve `status: "success"` e a sua `operation`.

## Relacionados

- [Google Meet](google-meet-node.md) para o Google Calendar
- [Outlook Trigger](outlook-trigger-node.md)
- [Credenciais](../reference/credentials.md)
- [Integrações](../reference/integrations.md)
- [Compartilhamento de Credenciais](../reference/credentials-sharing.md)
- [Agent](agent-node.md)
