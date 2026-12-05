# Heym Work

**Heym Work** é uma segunda interface para equipas de negócio, construída sobre o Heym. Os utilizadores descrevem uma tarefa com as suas próprias palavras, respondem a algumas perguntas e obtêm um workflow criado e testado pelo Heym. Trabalham a partir de páginas criadas para eles, respondem a revisões e visualizam cada execução associada ao respetivo responsável. O Heym executa cada tarefa em segundo plano.

O Heym Work funciona como um contentor próprio ao lado do Heym, com uma licença separada da equipa do Heym. Saiba mais e solicite uma versão de avaliação em [heym.run/enterprise](https://heym.run/enterprise). Assista ao [vídeo de apresentação do Heym Work](https://youtu.be/5Z2gGo6bcpU) para uma visita guiada de dois minutos.

## O que as equipas de negócio obtêm

| Área | O que faz |
|------|-----------|
| **Chat** | Descreva uma tarefa através de texto ou por voz. O Heym solicita as informações necessárias, cria o workflow, testa-o e marca-o como Verificado. |
| **Flows** | Os editores criam um flow a partir de opções em vez de uma tela: o que o inicia, um rascunho de IA opcional e ações no Slack, Google Sheets e e-mail. As respostas do Slack continuam a execução, e as aprovações também aguardam em Atividade. Consulte [Flows](#flows). |
| **Páginas** | Páginas fixadas com widgets: números, gráficos, tabelas com etiquetas de estado, áreas para largar ficheiros e aprovações. Uma linha da tabela pode abrir uma página de detalhes própria. |
| **Aprovações** | As revisões provenientes de passos [Human-in-the-Loop](./human-in-the-loop.md) aguardam em Atividade e nas páginas, com as opções Aprovar, Solicitar alterações e Rejeitar. |
| **Atividade** | Cada execução, com a indicação de quem a iniciou e da instância que a executou. |
| **Funções** | Proprietário, Editor e Visualizador. O início de sessão é feito através do [Single Sign-On](./sso.md) já utilizado pelo Heym. |
| **Edições setoriais** | As edições jurídica, educação, finanças, logística, energia e comércio eletrónico abrem com páginas, dados de exemplo e workflows específicos para cada setor. |

## Flows

**Flows** está no menu do Heym Work para Editores e Proprietários. Um flow é composto por opções em vez de nós, e o Heym Work guarda-o como um workflow Heym normal através da API do Heym, em nome da pessoa que o criou. Aplicam-se as regras de acesso, histórico de edições e sincronização de triggers do Heym como no editor, e cada execução aparece em Atividade como qualquer outra.

| Parte | Opções |
|---|---|
| **O que o inicia** | A pedido, por agendamento, numa mensagem do Slack, quando um separador do Google Sheets é alterado (linhas adicionadas, modificadas ou eliminadas) ou quando um e-mail chega a uma conta Gmail, uma caixa de correio Outlook ou Microsoft 365, ou uma caixa de entrada IMAP. Um trigger Gmail pode vigiar a caixa de entrada, um separador como Primary, Important, Starred, Sent, all mail ou uma etiqueta, pode reagir apenas a endereços escolhidos e pode marcar o e-mail como lido, arquivá-lo ou movê-lo para o Lixo quando a execução começa. Um trigger Outlook pode vigiar a caixa de entrada, Focused ou Other, high importance, Sent Items, all mail ou uma pasta, pode reagir apenas a e-mails sinalizados ou a endereços escolhidos, e pode marcar o e-mail como lido, movê-lo para Archive ou movê-lo para Deleted Items quando a execução começa. A ligação **Email inbox** lista contas Gmail, caixas de correio Outlook e caixas de entrada IMAP em conjunto, e a escolhida decide qual trigger o flow utiliza. Os flows guardados antes do Gmail mantêm a sua caixa de entrada IMAP. Os triggers de folha e e-mail verificam a cada 1, 5, 15 ou 60 minutos. |
| **Rascunho de IA** (opcional) | Um modelo e instruções transformam o que iniciou o flow em texto para os passos seguintes. Um flow que não comece a partir de uma folha ou e-mail pode ler primeiro mensagens recentes do Slack de um canal ou tópico. |
| **O que acontece a seguir** | Ações em ordem, em qualquer uma das três ferramentas, independentemente do que iniciou o flow. **Slack:** mensagem de canal, mensagem direta, formulário, mensagem com botões, aprovação, resposta a tópico, atualização de mensagem e resultado final. **Google Sheets:** adicionar uma linha ou atualizar a linha que mudou. **E-mail:** enviar um e-mail a partir de uma conta Gmail, uma caixa de correio Outlook ou Microsoft 365, ou um servidor SMTP. A ligação **Email sending** lista as três em conjunto, e a escolhida decide qual nó envia. |

- **As respostas continuam a execução.** Uma aprovação, botões ou formulário pausam a execução até alguém responder no Slack. Uma aprovação também aguarda em Atividade, e uma decisão em qualquer um dos locais remove os botões da mensagem do Slack. Os passos posteriores do Slack permanecem no tópico da primeira mensagem.
- **Um único cartão de Ligações.** Cada flow mostra o espaço de trabalho do Slack, a conta do Google Sheets e as caixas de correio de onde lê e envia. São credenciais do Heym: **Slack Bot** (token de bot, `xoxb-…`), **Google Sheets**, **Gmail**, **Outlook**, **IMAP** e **SMTP**; uma credencial em falta pode ser adicionada a partir do próprio flow.
- **Uma app Slack para cada flow.** Na aplicação Slack, defina o URL de Pedido de Interatividade para `https://<o seu Heym>/api/slack/interactions/<id credencial>` e o URL de Pedido de Subscrições de Eventos para `https://<o seu Heym>/api/slack/events/<id credencial>`. O Heym Work mostra ambos para a ligação escolhida. Todos os flows associados a essa credencial partilham-nos.
- **Os triggers do Slack escolhem o que ouvem:** mensagens em canais e DMs, mensagens diretas ao bot, menções ao bot ou mensagens num único canal. As próprias publicações do bot nunca iniciam um flow.
- **Requisitos.** Os flows requerem o Heym 0.0.131 ou posterior.

Os passos construídos por um flow são os mesmos nós que pode usar na tela: [Slack](../nodes/slack-node.md), [Slack Trigger](../nodes/slack-trigger-node.md), [Google Sheets](../nodes/google-sheets-node.md), [Google Sheets Trigger](../nodes/google-sheets-trigger-node.md), [Gmail Trigger](../nodes/gmail-trigger-node.md), [Outlook Trigger](../nodes/outlook-trigger-node.md), [IMAP Trigger](../nodes/imap-trigger-node.md), [Gmail Send](../nodes/gmail-send-node.md), [Outlook Send](../nodes/outlook-send-node.md), [Send Email](../nodes/send-email-node.md) e [Cron](../nodes/cron-node.md).

## Ligar o Heym Work

Assista ao [vídeo de instalação](https://youtu.be/zXGfg1HPSLk) para conhecer todo o processo de configuração, desde o primeiro comando até à página inicial.

A ligação é configurada em **Definições → Heym Work**. O separador só surge para administradores da instância indicados em `HEYM_ADMIN_EMAILS`.

| Campo | O que faz |
|-------|-----------|
| **Endereço do Heym Work** | Onde o Heym Work é executado, por exemplo `https://work.example.com`. O início de sessão redireciona para lá. Prima **Guardar**. |
| **Chave de integração** | **Gerar chave** cria a chave que o Heym Work utiliza para cada pedido ao Heym. É apresentada apenas uma vez, com um botão para copiar. O Heym guarda apenas o seu hash. |
| **Ativar Heym Work** | Liga a ligação. Requer previamente o endereço e uma chave. |
| **Edições de indústria e equipa** | Edições jurídica, educação, finanças, logística, energia e comércio eletrónico, além de edições de TI, vendas, marketing e RH para equipas empresariais, abrem com páginas, dados de exemplo e workflows dedicados. |

De seguida, abra o endereço do Heym Work e conclua a configuração:

1. **Licença**: introduza a chave de licença fornecida pela equipa do Heym.
2. **Heym**: introduza o endereço do Heym e a chave de integração.
3. **Proprietário**: inicie sessão com uma conta registada como Proprietário do Heym Work.

A página inicial abre-se, pronta para a equipa.

### Rodar a chave

**Rodar chave** substitui a chave de integração. O Heym Work deixará de funcionar até que a nova chave seja aí introduzida, e todos os utilizadores com sessão iniciada no Heym Work serão desligados. Utilize esta funcionalidade caso suspeite de fuga da chave ou na saída de um colaborador que tenha tido acesso a ela.

### Desativar a ligação

Desative **Ativar Heym Work** para interromper a ligação. O Heym Work pedirá novamente a chave do Heym. O Heym continua a executar todos os workflows, agendamentos e webhooks em qualquer situação.

## Chat e MCP

O [separador Chat](../tabs/chat-tab.md#asking-about-heym-work) do Heym, o [`heym_chat` através de MCP](../tabs/mcp-tab.md#heym-agent) e o [agente A2A](./a2a.md) podem responder a perguntas sobre o Heym Work: o mundo, flows, skills, Discover e a documentação do Heym Work. O Chat do próprio Heym Work executa os seus turnos no Heym e recebe as mesmas respostas.

- **O Heym pergunta ao Heym Work.** Em cada turno de chat, o Heym pergunta ao Heym Work que ferramentas a pessoa com sessão iniciada pode utilizar e depois reencaminha cada chamada. O Heym Work decide o que cada função pode ver, como nos seus ecrãs.
- **O Heym tem de alcançar o endereço do Heym Work.** O Heym chama o **Endereço do Heym Work** em Definições → Heym Work. Quando o Heym não o consegue alcançar, o chat indica que o Heym Work não está a responder e continua sem ele.
- **Cada chamada transporta um token de curta duração.** O Heym assina um token para a pessoa, vinculado à chave de integração, válido durante cinco minutos (35 minutos para iniciar uma pesquisa Discover), e envia-o num cabeçalho. O Heym não o armazena, e este não funciona sem a chave de integração. O Heym não segue redirecionamentos com ele.
- **Os skills do Heym Work podem ler o Drive.** Um skill que o Heym Work envia com uma mensagem Chat, ou coloca num agente com **Use in Workflow**, recebe **Drive files** ativado, para que o seu Python possa ler os ficheiros Drive da pessoa, como os anexados no Chat do Heym Work. Só lê o que essa pessoa pode abrir.
- **Cada chamada é auditada.** O Heym escreve uma linha `work.assistant_call` no seu [registo de auditoria](./audit.md) por cada chamada, e o Heym Work registra a chamada no seu próprio registo.

## Modelo de segurança

- **Todas as alterações passam pelo Heym.** O Heym Work lê os dados apresentados a partir da base de dados do Heym e envia todas as ações para o Heym através do canal protegido por chave, onde o Heym aplica as suas próprias regras de acesso. O Heym Work guarda os seus próprios dados num esquema separado `heym_work`.
- **A chave é guardada sob a forma de hash.** O Heym compara o hash da chave fornecida e nunca armazena a chave original.
- **A autenticação permanece no Heym.** Os utilizadores iniciam sessão através do Heym, recorrendo ao respetivo fornecedor de identidade quando o [SSO](./sso.md) está ativo.
- **As alterações são auditadas.** Guardar a ligação e rodar a chave registam entradas `work_integration.update` e `work_integration.key_rotate` no [registo de auditoria](./audit.md).

## Licenciamento

O Heym Work necessita de uma chave de licença própria emitida pela equipa do Heym. Diariamente, o Heym Work envia para heym.run o seu ID de licença, um ID de instalação, o número de utilizadores ativos nos últimos 30 dias, o número total de membros, as execuções nas últimas 24 horas e as versões do Heym e do Heym Work. Os conteúdos dos workflows, entradas, saídas e credenciais permanecem sempre nos seus servidores.

Caso a sincronização diária falhe durante 30 dias, tem início um período de tolerância de 14 dias, após o qual a interface do Heym Work solicitará uma chave a um Proprietário. Uma versão de avaliação vigora até ao seu último dia e é reativada quando a equipa do Heym a renova (com o limite de uma avaliação por instalação). O Heym continua em funcionamento normal durante todo o processo. Redes sem acesso à Internet utilizam uma licença offline disponível através de enterprise@heym.run.

## Vídeos

Todos os vídeos do Heym Work encontram-se na [lista de reprodução Heym Work](https://www.youtube.com/playlist?list=PLBLCDjFQgoPQ).

## Temas relacionados

- [Enterprise](./enterprise.md): Licenciamento comercial e suporte
- [Single Sign-On](./sso.md): O início de sessão utilizado pelo Heym Work
- [Human-in-the-Loop](./human-in-the-loop.md): As revisões apresentadas no Heym Work
- [Registo de auditoria](./audit.md): As linhas registadas pelas alterações na ligação
- [Definições](./user-settings.md): Onde se localiza o separador Heym Work
