# Criptografia do Histórico de Execução

A criptografia do histórico de execução mantém as entradas, as saídas e os resultados dos nós das execuções de um workflow criptografados em repouso. Ninguém os vê por padrão, incluindo o proprietário do workflow e os administradores da instância. Quando alguém precisa de uma execução, ela é desbloqueada no [Histórico de Execução](./execution-history.md), o servidor a descriptografa para essa única solicitação e o desbloqueio é gravado no [Registro de Auditoria](./audit.md).

## Quando Usar

Use-a para workflows de produção cujas execuções carregam dados que as pessoas não deveriam navegar: dados pessoais de formulários, chats e caixas de entrada, etapas de RH e folha de pagamento, registros de pacientes ou clientes, detalhes de pagamento. O workflow continua sendo executado e mantém seu histórico; apenas o conteúdo fica selado, e abri-lo é uma decisão registrada em vez de um clique que qualquer pessoa pode dar.

O relatório [Análise de Workflow](./workflow-analysis.md) sugere ativá-la quando um workflow parece processar dados pessoais ou é compartilhado com outras pessoas.

## Ativar

Abra o workflow, desmarque todos os nós e ative **Encrypt run history** no painel **Properties** no nível do workflow. Apenas o proprietário do workflow pode alterá-la; os colaboradores veem seu estado. Cada alteração é auditada como `workflow.run_history_encryption` com `enabled=true` ou `enabled=false`.

A configuração vale a partir daquele momento:

- As execuções gravadas enquanto ela está ativa são criptografadas, seja o que for que as iniciou: webhooks, triggers, cron, MCP, o Portal, as boards, os widgets do dashboard e as execuções de teste do editor no canvas.
- As execuções de sub-workflows iniciadas por uma execução criptografada também são criptografadas.
- Desativá-la não descriptografa nada. As execuções registradas enquanto ela estava ativa permanecem criptografadas.

## O Que É Armazenado

| Parte da execução | Armazenada como |
|-----------------|-----------|
| Entradas, saídas | Criptografadas |
| Saídas dos nós, erros, chamadas de ferramentas, detalhes de revisão | Criptografados |
| Quais nós foram executados, seu status e duração | Em texto claro, para que linhas do tempo, análises e alertas continuem funcionando |
| Status, hora de início, duração, trigger, instância | Em texto claro, como em toda execução |

Enquanto uma execução ainda está em andamento, a linha do registro a partir da qual as outras instâncias a leem mantém suas entradas e resultados dos nós selados da mesma forma.

Uma execução que aguarda em uma [fila de simultaneidade](./webhooks.md#concurrency-limit-and-queued-runs) ou passa pela [distribuição de carga](./cluster.md) também deixa uma linha na fila. Suas entradas e a parte de saída do seu resultado são seladas com a mesma chave, e a instância que a executa as descriptografa em memória.

A configuração abrange o histórico de execução. As chamadas de LLM e de Agent também são registradas como [Traces](../tabs/traces-tab.md), que são mantidos separadamente do histórico de execução.

A criptografia é AES-256-GCM. Cada execução é selada com uma chave que pertence ao proprietário do workflow e é derivada de um segredo aleatório mantido para esse usuário. O segredo é envolvido com a `ENCRYPTION_KEY` do servidor, nunca é retornado por nenhuma API e é criptografado novamente pela [rotação de chaves](./security.md#rotating-the-key) como as credenciais. Cada texto cifrado está vinculado à sua própria execução, então não pode ser copiado para outra.

## Desbloquear uma Execução

As execuções criptografadas mostram um ícone de cadeado nos dois diálogos do histórico. Selecionar uma mostra **Encrypted run** no lugar dos seus dados.

1. Clique em **Unlock**.
2. Confirme no diálogo. Ele informa que sua conta, o workflow, a execução e o horário serão gravados no registro de auditoria.
3. A execução abre com suas entradas, saídas e resultados dos nós pelo restante da sessão.

Os diálogos do histórico nunca recebem os dados de uma execução criptografada antes de ela ser desbloqueada, então eles não trafegam pela rede antecipadamente. O desbloqueio exige pelo menos acesso de leitura ao workflow e é auditado como `workflow.history_unlock` para proprietários, colaboradores e administradores da mesma forma, com os campos `permission` e `owned`. Um desbloqueio recusado é auditado com `outcome=denied`.

Uma execução bloqueada não pode ser trazida para o canvas, nem com **Bring to Canvas** nem com um clique duplo, até ser desbloqueada. Um link de execução para uma execução bloqueada pergunta primeiro **Open this encrypted run?**, e confirmar é o mesmo desbloqueio auditado.

A pesquisa do histórico é executada no servidor, que corresponde uma execução criptografada apenas pelo seu workflow, status e trigger. As execuções que você desbloqueou nesta sessão também correspondem pelo seu conteúdo, no seu navegador, nos dois diálogos do histórico.

## Acompanhar uma Execução em Andamento

Quando o canvas se conecta a uma execução desse workflow que ainda está em andamento ou aguardando uma [revisão](./human-in-the-loop.md), através de **Open live**, de um link de execução ou seguindo alguém, ele pergunta primeiro **Watch this encrypted run?** (ou **Open this encrypted run?** para uma execução pausada). Uma execução que você iniciou no editor e que pausa para revisão também pergunta antes de o canvas continuar a acompanhá-la. Nada é transmitido até você confirmar. A confirmação é auditada como `workflow.live_run_unlock`, e a execução então é transmitida com suas entradas e resultados dos nós, incluindo o resultado final. Quem iniciou uma execução no editor a acompanha diretamente.

O [Heym Work](./heym-work.md) mostra as execuções criptografadas da mesma forma em **Activity** e no **Quick Drawer**, e as desbloqueia através do mesmo passo auditado.

## O Que Ignora as Execuções Criptografadas

Todo o resto que lê o conteúdo das execuções deixa as execuções criptografadas de fora e informa quantas deixou de fora:

| Leitor | Comportamento |
|--------|----------|
| Chat `get_workflow_run_history` (também `heym_chat` via MCP) | Lista as execuções sem as criptografadas, adiciona `encrypted_runs_skipped`; recusa o detalhe de uma execução criptografada |
| Chat `get_recent_executions` | Deixa as execuções criptografadas de fora, adiciona `encrypted_runs_skipped` |
| [Nó Heym](../nodes/heym-node.md) **Get Execution History** | Deixa as execuções criptografadas de fora de `executions`, adiciona `encrypted_skipped` |
| URL de status da execução e MCP `heym_execution_status` | Retornam saídas apenas ao chamador que iniciou a execução, com o `status_token` (MCP: `run_token`) que sua resposta na fila retornou; todos os outros recebem o status com `encrypted: true` e sem saídas |
| Entradas de exemplo de [Evals](../tabs/evals-tab.md) | Usa a execução mais recente que não está criptografada |
| Pesquisa do histórico | Corresponde o nome do workflow, o status e o trigger das execuções criptografadas, nunca seu conteúdo |

As contagens e durações ainda incluem as execuções criptografadas, então [Analytics](../tabs/analytics-tab.md), [Alerts](../tabs/alerts-tab.md) e as divisões por status permanecem inalterados. O trabalho que continua uma execução pausada, como uma retomada de [Human-in-the-Loop](./human-in-the-loop.md) ou uma cadeia de [Board](../tabs/board-tab.md), descriptografa no servidor para continuar e nunca mostra os dados.

## Relacionados

- [Histórico de Execução](./execution-history.md)
- [Registro de Auditoria](./audit.md)
- [Segurança](./security.md)
- [Análise de Workflow](./workflow-analysis.md)
