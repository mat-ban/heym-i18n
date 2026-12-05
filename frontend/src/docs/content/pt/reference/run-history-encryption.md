# Encriptação do Histórico de Execuções

A encriptação do histórico de execuções mantém as entradas, as saídas e os resultados dos nós das execuções de um workflow encriptados em repouso. Ninguém os vê por predefinição, incluindo o proprietário do workflow e os administradores da instância. Quando alguém precisa de uma execução, desbloqueia-a no [Histórico de Execuções](./execution-history.md), o servidor desencripta-a para esse único pedido e o desbloqueio é escrito no [Registro de Auditoria](./audit.md).

## Quando Utilizar

Utilize-a para workflows de produção cujas execuções transportam dados que as pessoas não devem consultar: dados pessoais de formulários, chats e caixas de correio, passos de recursos humanos e folhas de pagamento, registos de pacientes ou clientes, detalhes de pagamento. O workflow continua a ser executado e conserva o seu histórico; só o conteúdo está selado, e abri-lo é uma decisão registada em vez de um clique que qualquer pessoa pode dar.

O relatório [Análise de Workflow](./workflow-analysis.md) sugere ativá-la quando um workflow parece processar dados pessoais ou é partilhado com outras pessoas.

## Ativar

Abra o workflow, desselecione todos os nós e ative **Encrypt run history** no painel **Properties** ao nível do workflow. Só o proprietário do workflow o pode alterar; os colaboradores veem o estado. Cada alteração é auditada como `workflow.run_history_encryption` com `enabled=true` ou `enabled=false`.

A definição aplica-se a partir desse momento:

- As execuções escritas enquanto está ativa são encriptadas, seja o que for que as iniciou: webhooks, triggers, cron, MCP, o Portal, as boards, os widgets do dashboard e as execuções de teste do editor no canvas.
- As execuções de sub-workflows iniciadas por uma execução encriptada também são encriptadas.
- Desativá-la não desencripta nada. As execuções registadas enquanto estava ativa permanecem encriptadas.

## O Que É Armazenado

| Parte da execução | Armazenada como |
|-----------------|-----------|
| Entradas, saídas | Encriptadas |
| Saídas dos nós, erros, chamadas a ferramentas, detalhes de revisão | Encriptados |
| Que nós foram executados, o seu estado e a sua duração | Em claro, para que as linhas temporais, o analytics e os alertas continuem a funcionar |
| Estado, hora de início, duração, trigger, instância | Em claro, como em todas as execuções |

Enquanto uma execução ainda está em curso, a linha do registo a partir da qual as outras instâncias a leem mantém as suas entradas e resultados dos nós selados da mesma forma.

Uma execução que aguarda numa [fila de simultaneidade](./webhooks.md#concurrency-limit-and-queued-runs) ou passa pela [distribuição de carga](./cluster.md) também deixa uma linha na fila. As suas entradas e a parte de saída do seu resultado são seladas com a mesma chave, e a instância que a executa desencripta-as em memória.

A definição abrange o histórico de execuções. As chamadas a LLM e a Agent também são registadas como [Rastreios](../tabs/traces-tab.md), que são conservados separadamente do histórico de execuções.

A encriptação é AES-256-GCM. Cada execução é selada com uma chave que pertence ao proprietário do workflow e é derivada de um segredo aleatório conservado para esse utilizador. O segredo é envolvido com a `ENCRYPTION_KEY` do servidor, nunca é devolvido por nenhuma API e é novamente encriptado pela [rotação de chaves](./security.md#rotating-the-key) como as credenciais. Cada texto cifrado está vinculado à sua própria execução, pelo que não pode ser copiado para outra.

## Desbloquear uma Execução

As execuções encriptadas mostram um ícone de cadeado em ambas as caixas de diálogo do histórico. Selecionar uma mostra **Encrypted run** em vez dos seus dados.

1. Clique em **Unlock**.
2. Confirme na caixa de diálogo. Esta indica que a sua conta, o workflow, a execução e a hora serão escritos no registro de auditoria.
3. A execução abre com as suas entradas, saídas e resultados dos nós durante o resto da sessão.

As caixas de diálogo do histórico nunca recebem os dados de uma execução encriptada antes de esta ser desbloqueada, pelo que não circulam pela rede antecipadamente. O desbloqueio requer pelo menos acesso de leitura ao workflow e é auditado como `workflow.history_unlock` para proprietários, colaboradores e administradores de igual forma, com os campos `permission` e `owned`. Um desbloqueio recusado é auditado com `outcome=denied`.

Uma execução bloqueada não pode ser levada para o canvas, nem com **Bring to Canvas** nem com um duplo clique, até ser desbloqueada. Uma ligação de execução para uma execução bloqueada pergunta primeiro **Open this encrypted run?**, e confirmá-la é o mesmo desbloqueio auditado.

A pesquisa do histórico é executada no servidor, que faz corresponder uma execução encriptada apenas pelo seu workflow, estado e trigger. As execuções que desbloqueou nesta sessão também correspondem pelo seu conteúdo, no seu navegador, em ambas as caixas de diálogo do histórico.

## Observar uma Execução em Curso

Quando o canvas se liga a uma execução desse workflow que ainda está em curso ou à espera de uma [revisão](./human-in-the-loop.md), através de **Open live**, de uma ligação de execução ou seguindo alguém, pergunta primeiro **Watch this encrypted run?** (ou **Open this encrypted run?** para uma execução em pausa). Uma execução que iniciou no editor e que entra em pausa para revisão também pergunta antes de o canvas continuar a segui-la. Nada é transmitido até confirmar. A confirmação é auditada como `workflow.live_run_unlock`, e a execução é então transmitida com as suas entradas e resultados dos nós, incluindo o resultado final. Quem iniciou uma execução no editor observa-a diretamente.

O [Heym Work](./heym-work.md) mostra as execuções encriptadas da mesma forma em **Activity** e no **Quick Drawer**, e desbloqueia-as através do mesmo passo auditado.

## O Que Ignora as Execuções Encriptadas

Tudo o resto que lê o conteúdo das execuções deixa de fora as execuções encriptadas e indica quantas deixou de fora:

| Leitor | Comportamento |
|--------|----------|
| Chat `get_workflow_run_history` (também `heym_chat` sobre MCP) | Lista as execuções sem as encriptadas, adiciona `encrypted_runs_skipped`; recusa o detalhe de uma execução encriptada |
| Chat `get_recent_executions` | Deixa de fora as execuções encriptadas, adiciona `encrypted_runs_skipped` |
| [Nó Heym](../nodes/heym-node.md) **Get Execution History** | Deixa de fora as execuções encriptadas de `executions`, adiciona `encrypted_skipped` |
| URL de estado da execução e MCP `heym_execution_status` | Devolvem as saídas apenas ao autor da chamada que iniciou a execução, com o `status_token` (MCP: `run_token`) que a sua resposta em fila devolveu; todos os outros recebem o estado com `encrypted: true` e sem saídas |
| Entradas de exemplo de [Avaliações](../tabs/evals-tab.md) | Utiliza a execução mais recente que não está encriptada |
| Pesquisa do histórico | Faz corresponder o nome do workflow, o estado e o trigger das execuções encriptadas, nunca o seu conteúdo |

As contagens e as durações continuam a incluir as execuções encriptadas, pelo que o [Analytics](../tabs/analytics-tab.md), os [Alertas](../tabs/alerts-tab.md) e as repartições por estado não mudam. O trabalho que continua uma execução em pausa, como retomar um [Human-in-the-Loop](./human-in-the-loop.md) ou uma cadeia do [Board](../tabs/board-tab.md), desencripta no servidor para continuar e nunca mostra os dados.

## Relacionados

- [Histórico de Execuções](./execution-history.md)
- [Registro de Auditoria](./audit.md)
- [Segurança](./security.md)
- [Análise de Workflow](./workflow-analysis.md)
