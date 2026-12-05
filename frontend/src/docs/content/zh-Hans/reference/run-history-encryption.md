# 运行历史加密

运行历史加密会在静态存储中加密工作流运行的输入、输出和节点结果。默认情况下，包括工作流所有者和实例管理员在内，任何人都看不到它们。当有人需要查看某次运行时，需在[执行历史](./execution-history.md)中解锁，服务器会为该单次请求解密，解锁操作会写入[审计日志](./audit.md)。

## 何时使用

用于那些运行会携带不应被人随意浏览的数据的生产工作流：来自表单、聊天和收件箱的个人数据，人力资源和薪资步骤，患者或客户记录，付款详细信息。工作流会继续运行并保留其历史记录；只有内容被密封，打开它是一项被记录的决定，而不是任何人都能进行的一次点击。

[Workflow 分析](./workflow-analysis.md)报告会在工作流似乎处理个人数据或与他人共享时建议启用此功能。

## 启用

打开工作流，取消选择所有节点，然后在工作流级别的 **Properties** 面板中开启 **Encrypt run history**。只有工作流所有者可以更改它；协作者可以看到其状态。每次更改都会以 `workflow.run_history_encryption` 记录，并带有 `enabled=true` 或 `enabled=false`。

该设置从那一刻起生效：

- 在开启期间写入的运行都会被加密，无论由什么启动：Webhook、Trigger、Cron、MCP、Portal、看板、仪表板微件，以及画布上的编辑器测试运行。
- 由加密运行启动的子工作流运行也会被加密。
- 关闭它不会解密任何内容。在开启期间记录的运行会保持加密。

## 存储的内容

| 运行的部分 | 存储方式 |
|-----------------|-----------|
| 输入、输出 | 加密 |
| 节点输出、错误、工具调用、审核详情 | 加密 |
| 运行了哪些节点、其状态和持续时间 | 明文，以便时间线、分析和警报继续工作 |
| 状态、开始时间、持续时间、Trigger、实例 | 明文，与所有运行相同 |

当运行仍在进行时，其他实例读取的注册表行会以相同方式密封保存其输入和节点结果。

在[并发队列](./webhooks.md#concurrency-limit-and-queued-runs)中等待或经过[负载均衡](./cluster.md)的运行也会留下队列行。其输入及其结果的输出部分会用相同的密钥密封，运行它的实例会在内存中解密它们。

该设置覆盖运行历史。LLM 和 Agent 调用还会记录为 [Traces](../tabs/traces-tab.md)，它们与运行历史分开保存。

加密采用 AES-256-GCM。每次运行都使用属于工作流所有者、由为该用户保存的随机密钥派生出的密钥进行密封。该密钥使用服务器的 `ENCRYPTION_KEY` 包装，绝不会由任何 API 返回，并像凭据一样通过[密钥轮换](./security.md#rotating-the-key)重新加密。每个密文都绑定到其自身的运行，因此无法复制到另一次运行上。

## 解锁运行

加密的运行在两个历史记录对话框中都会显示锁图标。选择其中一项时，会在其数据的位置显示 **Encrypted run**。

1. 点击 **Unlock**。
2. 在对话框中确认。对话框会告知您：您的账号、工作流、运行和时间将写入审计日志。
3. 该运行会在本次会话的剩余时间内打开，并显示其输入、输出和节点结果。

历史记录对话框在解锁之前绝不会收到加密运行的数据，因此数据不会事先通过网络传输。解锁需要至少对工作流具有读取权限，并且无论所有者、协作者还是管理员，都会以 `workflow.history_unlock` 记录，并带有 `permission` 和 `owned` 字段。被拒绝的解锁会以 `outcome=denied` 记录。

在解锁之前，锁定的运行无法通过 **Bring to Canvas** 或双击带到画布上。指向锁定运行的执行链接会先询问 **Open this encrypted run?**，确认后就是同一次受审计的解锁。

历史记录搜索在服务器上运行，对于加密运行，仅按工作流、状态和 Trigger 匹配。您在本次会话中已解锁的运行还会在两个历史记录对话框中于浏览器内按内容匹配。

## 观看正在运行的运行

当画布通过 **Open live**、执行链接或关注某人而连接到此类工作流的仍在进行或等待[审核](./human-in-the-loop.md)的运行，它会先询问 **Watch this encrypted run?**（对于已暂停的运行则询问 **Open this encrypted run?**）。您在编辑器中启动并因审核而暂停的运行，也会在画布继续关注之前询问。在您确认之前，不会流式传输任何内容。确认会以 `workflow.live_run_unlock` 记录，随后运行会流式传输其输入和节点结果，包括最终结果。在编辑器中启动运行的人可以直接观看它。

[Heym Work](./heym-work.md) 在 Activity 和 Quick Drawer 中以相同方式显示加密运行，并通过相同的受审计步骤解锁它们。

## 哪些内容会跳过加密的运行

所有其他读取运行内容的功能都会排除加密运行，并说明排除了多少个：

| 读取方 | 行为 |
|--------|----------|
| Chat `get_workflow_run_history`（以及通过 MCP 的 `heym_chat`） | 列出运行但不包括加密运行，并添加 `encrypted_runs_skipped`；拒绝提供加密运行的详情 |
| Chat `get_recent_executions` | 排除加密运行，添加 `encrypted_runs_skipped` |
| [Heym 节点](../nodes/heym-node.md)的 **Get Execution History** | 从 `executions` 中排除加密运行，添加 `encrypted_skipped` |
| 运行状态 URL 和 MCP `heym_execution_status` | 仅向启动该运行、并持有其排队响应所返回的 `status_token`（MCP：`run_token`）的调用方返回输出；其他所有人只会收到带有 `encrypted: true` 的状态，而没有输出 |
| [Evals](../tabs/evals-tab.md) 示例输入 | 使用最新的未加密运行 |
| 历史记录搜索 | 匹配加密运行的工作流名称、状态和 Trigger，绝不匹配其内容 |

计数和持续时间仍包括加密运行，因此 [Analytics](../tabs/analytics-tab.md)、[Alerts](../tabs/alerts-tab.md) 和状态细分保持不变。继续已暂停运行的工作，例如 [Human-in-the-Loop](./human-in-the-loop.md) 恢复或[看板](../tabs/board-tab.md)链，会在服务器上解密以继续，并且绝不会显示数据。

## 相关

- [执行历史](./execution-history.md)
- [审计日志](./audit.md)
- [安全](./security.md)
- [Workflow 分析](./workflow-analysis.md)
