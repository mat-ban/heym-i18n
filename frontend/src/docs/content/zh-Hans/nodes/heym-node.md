# Heym

**Heym** 节点用于读取 Workflow、执行历史和[看板](../tabs/board-tab.md)，并向 [Heym Chat](../tabs/chat-tab.md) 发送消息。用它来构建实例清单、执行摘要或关于看板卡片的报告，或从 Workflow 中把任务交给 Heym 助手。

## 概述

| 属性 | 值 |
|----------|-------|
| 输入 | 1 |
| 输出 | 1，或在使用 Send Chat Message 等待回复并保存聊天历史时为 2（OUT 和 QUESTION） |
| 操作 | `listWorkflows`、`getWorkflow`、`getExecutionHistory`、`getBoard`、`getBoardColumn`、`getBoardCardId`、`sendChatMessage` |
| 凭证 | 无需凭证 |

## 参数

| 参数 | 类型 | 描述 |
|-----------|------|-------------|
| `heymOperation` | Select | 执行哪种读取操作 |
| `heymWorkflowId` | UUID | 目标 Workflow。`getWorkflow` 和 `getExecutionHistory` 必填。在 `getExecutionHistory` 中将其设置为 `all`，即可读取你能访问的每个 Workflow。支持表达式。 |
| `heymLimit` | String | 返回的最大行数。**留空或输入 `0` 将返回全部内容**——这是默认行为。支持表达式。 |
| `heymStatus` | String | `getExecutionHistory` 的可选状态过滤条件。支持表达式。 |
| `heymSinceDays` | String | `getExecutionHistory` 的可选回溯天数。支持表达式。 |
| `heymBoardId` | UUID | `getBoard` 的 **Board ID**。使用 Board 选项卡 URL 中的 board UUID。 |
| `heymBoardColumnId` | UUID | `getBoardColumn` 的 **Column ID**。使用 `getBoard` 返回的列 UUID。 |
| `heymBoardCardId` | UUID | `getBoardCardId` 的 **Card ID**。使用 `getBoardColumn` 返回的卡片 UUID 或卡片 URL 的最后一段。 |
| `heymChatMessage` | String | `sendChatMessage` 的 **Message**。必填，最多 20,000 个字符。支持表达式。 |
| `heymChatNoHistory` | Boolean | **Don't save chat history**。默认关闭。 |
| `heymChatContinue` | Boolean | **Continue a conversation**。默认关闭。不能与 **Don't save chat history** 同时开启。 |
| `heymChatConversationId` | UUID | 要继续的 **Conversation ID**。开启 **Continue a conversation** 时显示。支持表达式。 |
| `heymChatFireAndForget` | Boolean | **Don't wait for the reply**。默认关闭。 |

Workflow 选择器是一个可搜索的下拉列表，列出你能访问的每个 Workflow。对于 Get Execution History，它的第一项是 **All workflows**。

使用可搜索的选择器按名称选择一个可访问的 board。对于列或卡片，先选择其 board，然后按名称选择列或按标题选择卡片。所选内容会填入对应的 ID 字段。你也可以直接在该字段中输入 UUID 或表达式。当 Heym 作为 Agent 工具连接时，使用 ID 旁的 Agent 图标让 agent 在运行时提供该值。

## 访问范围

结果的范围限定为**该次运行所属的用户**，即其凭证和全局变量所解析到的同一个用户：

- **有人运行 Workflow。** 从画布、API、execution token、Chat 或 MCP 启动的运行，以启动者的访问范围读取。运行共享 Workflow 的协作者看到的是他们自己能够打开的 Workflow，而不是所有者的。
- **无人运行它。** Cron、门户、平台事件、匿名 Webhook 及其他触发的运行属于 **Workflow 所有者**，因此节点以所有者的访问范围读取。

对于该用户，可见集合包括：

- 他们拥有的 Workflow，
- 直接共享给他们的 Workflow，
- 共享给他们所属团队的 Workflow，
- 当他们是[实例管理员](../tabs/workflows-tab.md#instance-administration)时，实例上的每个 Workflow。

因此，同一个 Workflow 可能因运行者不同而返回不同的结果。基于此节点构建的定时报告在每次 Cron 运行时返回所有者的视图，而团队成员从编辑器中测试时看到的是他们自己的视图。

> **Write 权限会延伸到触发的运行。** 任何拥有 Workflow **Write** 权限的人都可以把 Cron 或其他 Trigger 放在 Heym 节点前面。该运行属于所有者，因此以所有者的访问范围读取，其输出会进入 Workflow 的运行历史，协作者可以打开该历史。对于不应触及你的访问范围的人，请授予 **Read**，参见[共享 Workflow](../reference/workflow-organization.md#sharing-workflows)。若要阻止 Workflow 的运行数据进入任何 Heym 节点，请开启[加密运行历史](../reference/run-history-encryption.md)：加密的运行会被计数，但永远不会被列出。请将密钥保存在凭证中，而不是粘贴到节点字段里，因为 **Get Workflow** 会按保存时的原样返回节点配置。

你无法访问的 Workflow 与不存在的 Workflow 会产生相同的错误消息，因此该节点无法被用于探测 Workflow id。

Board 操作使用 Board 权限。运行的用户可以读取他们拥有的，或直接或通过团队共享给他们的 board。列和卡片从父 board 继承访问权限。

**Send Chat Message** 遵循同一规则：消息发送给运行该 Workflow 的人的 Chat，而在 Cron、门户、事件或其他触发的运行中，则发送给 Workflow 所有者的 Chat。运行共享 Workflow 的协作者会写入自己的 Chat，使用自己的默认模型，绝不会写入所有者的。由于拥有 **Write** 权限的协作者可以把 Trigger 放在节点前面，他们可以让所有者的 Chat 采取行动（包括构建 Workflow），这与触发的运行使用所有者凭证的方式相同。对于不应如此的人，请共享 **Read**。

## 操作

### List Workflows

返回该次运行的用户可以访问的每个 Workflow，按最近更新排序。

| 表达式 | 描述 |
|------------|-------------|
| `$nodeLabel.workflows` | Workflow 摘要数组 |
| `$nodeLabel.workflows[0].id` | Workflow UUID |
| `$nodeLabel.workflows[0].name` | Workflow 名称 |
| `$nodeLabel.workflows[0].description` | 描述，或 `null` |
| `$nodeLabel.workflows[0].active` | Workflow 是否处于激活状态 |
| `$nodeLabel.workflows[0].folder_id` | 文件夹 UUID，或 `null` |
| `$nodeLabel.workflows[0].updated_at` | 最后一次保存的 ISO 时间戳 |
| `$nodeLabel.workflows[0].node_count` | Workflow 包含的节点数量 |
| `$nodeLabel.total` | 应用限制**之前**的完整可访问数量 |

`total` 特意为不受限制的数量，因此当你限制返回行数时，`$inventory.total` 仍会报告真实大小。清空 **Limit**，或将其设置为 `0`，将返回每个 Workflow——这是默认行为。

### Get Workflow

返回单个 Workflow 的身份和结构。

| 表达式 | 描述 |
|------------|-------------|
| `$nodeLabel.id`、`$nodeLabel.name`、`$nodeLabel.description` | Workflow 身份 |
| `$nodeLabel.active`、`$nodeLabel.folder_id`、`$nodeLabel.updated_at` | Workflow 元数据 |
| `$nodeLabel.node_count` | 节点数量 |
| `$nodeLabel.nodes` | `{ id, type, label, position, data }` 数组 |
| `$nodeLabel.edges` | `{ id, source, target, sourceHandle, targetHandle }` 数组 |

`data` 是**完整的节点配置**——保存时的每个字段。这正是审计得以实现的原因：如果节点拒绝显示字段，你就无法扫描 Workflow 中某人粘贴到字段里的 API key。

这不会授予该次运行的用户原本没有的访问权限。该节点的范围限定为该用户本就能在编辑器中打开的 Workflow（在触发的运行中为所有者），且存储的凭证密钥仍不在此处：节点数据仅包含凭证 **id**，而密钥本身加密存储在凭证表中。

### 扫描硬编码密钥

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

将 `$detail.nodes` 提供给 agent，并要求它标记任何看起来像有效密钥或 Token 的 `data` 值。值得关注的字段是自由文本字段——HTTP 节点上的 `curl`、LLM 和 Agent 节点上的 `userMessage` 和 `systemInstruction`，以及 Python 工具主体——因为凭证 id 是无害的 UUID，但粘贴的 `sk-…` 则不是。

### 获取执行历史

返回单个 Workflow 的执行历史条目；当选择 **All workflows** 时，返回你所能访问的每个 Workflow 的条目，最新的在前。

| 表达式 | 描述 |
|------------|-------------|
| `$nodeLabel.executions` | 历史条目的数组 |
| `$nodeLabel.executions[0].id` | 执行 UUID |
| `$nodeLabel.executions[0].status` | `success`、`error` 等 |
| `$nodeLabel.executions[0].started_at` | ISO 时间戳 |
| `$nodeLabel.executions[0].execution_time_ms` | 实际耗时 |
| `$nodeLabel.executions[0].trigger_source` | 触发本次运行的原因，例如 `cron` 或 `heym_event` |
| `$nodeLabel.executions[0].recovered` | 该次运行是否在崩溃后被恢复 |
| `$nodeLabel.executions[0].inputs` | 该次运行接收到的内容——Trigger 的 Payload 或调用方的输入 |
| `$nodeLabel.executions[0].outputs` | 该次运行的工作流输出 |
| `$nodeLabel.workflow_id`、`$nodeLabel.workflow_name` | 该历史所属的 Workflow；使用 **All workflows** 时为 `null` |
| `$nodeLabel.executions[0].workflow_id`、`$nodeLabel.executions[0].workflow_name` | 使用 **All workflows** 时，每次运行所属的 Workflow |
| `$nodeLabel.total` | 在限制**之前**匹配的执行总数 |
| `$nodeLabel.by_status` | 按状态统计的计数，例如 `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | 时间窗口的起点，若为完整历史则为 `null` |
| `$nodeLabel.encrypted_skipped` | 因所属 Workflow [加密运行历史](../reference/run-history-encryption.md)而未列入 `executions` 的运行 |

条目同时携带 `inputs` 和 `outputs`——即该次运行接收到的内容和返回的内容——但绝不包含 `node_results`：逐节点追踪是表中最大的列，会令下游所有内容相形见绌。当你需要完整追踪时，请通过 API 获取单次执行。

`total` 和 `by_status` 始终描述**整个**匹配历史，即使 **Limit** 限制了返回的条目数量——因此你可以只拉取最近五次运行，同时仍能报告准确的失败计数。

将 **Since (days)** 留空以覆盖全部内容，将 **Status filter** 留空以包含所有状态，将 **Limit** 留空或设为 `0` 以返回所有条目。

**All workflows** 覆盖与 [List Workflows](#list-workflows) 相同的集合，此时 `total` 和 `by_status` 会统计整个集合中的运行。它能在单个节点中回答实例范围的问题，例如过去一天有多少次运行失败，而无需先遍历 Workflow 列表。

### Board 读取

| 操作 | 结果 |
|-----------|--------|
| **Get Board** (`getBoard`) | Board 的 `id`、`name`、`description`、`auto_advance` 和按 board 顺序排列的 `columns`。每列包含 `id`、`board_id`、`name`、`position` 和 `color`。 |
| **Get Board Column** (`getBoardColumn`) | 列的字段、`ai_instructions` 以及按列顺序排列的 `cards`。每张卡片包含 `id`、`board_id`、`column_id`、`title`、`position`、`run_status` 和 `path`。空列返回 `cards: []`。 |
| **Get Board Card by ID** (`getBoardCardId`) | 卡片的字段以及 `content`、`card_metadata`、`created_at` 和 `updated_at`。`fields` 对象包含 `assignee_user_id`、`priority`、`due_date` 和 `labels`。 |

例如，在标记为 `board` 的节点上将 **Board ID** 设为 `$input.board_id`。在下一个标记为 `column` 的 Heym 节点上，将 **Column ID** 设为 `$board.columns[0].id`。如果该列有卡片，将 `$column.cards[0].id` 传给 **Get Board Card by ID**。将返回的 `path` 与你的 Heym 地址一起使用，即可直接链接到该卡片。

使用 `$board.columns[0].name` 获取列名，使用 `$column.cards[0].title` 获取卡片的显示名称。

### Send Chat Message

向 [Heym Chat](../tabs/chat-tab.md) 发送一条消息，它与 Chat 选项卡、MCP `heym_chat` 和 A2A 是同一个助手。它可以回答、使用其工具、运行并构建 Workflow：保存、测试和完成 Workflow，以及创建 skill。该轮对话使用该次运行所属用户的 **Chat default model**，因此节点没有 model 或凭证字段。请在 Chat 选项卡中选择该模型；没有模型时节点会失败并说明原因。

| Switch | 关闭（默认） | 开启 |
|--------|---------------|----|
| **Don't save chat history** | 该轮对话作为会话保存在 Chat 选项卡中，并显示 Workflow 图标 | 该轮对话在临时会话中运行，永远不会被列出，并在该轮结束时删除 |
| **Continue a conversation** | 开始新会话 | 消息写入 **Conversation ID** 指定的会话 |
| **Don't wait for the reply** | 节点等待回复 | 消息被接受后节点立即返回；该轮对话在后台完成 |

**Don't save chat history** 与 **Continue a conversation** 不能同时开启：被继续的会话会被保存。

使用 **Continue a conversation** 时，已删除、不存在或属于他人的会话会使节点失败，并返回 `Conversation not found or not accessible`。节点绝不会改为开始新会话。仍在运行的会话也会使节点失败。使用 **Don't wait for the reply** 时，这些检查仍会在节点返回前进行。

**输出。** 当节点等待回复并保存聊天历史时，它有两个输出：

| 该轮以以下方式结束 | 输出 | `status` |
|--------------------|--------|----------|
| 一条回复 | OUT | `completed` |
| 节点等待期间在 Chat 选项卡中停止 | OUT | `canceled` |
| 一个澄清问题 | QUESTION | `input_required` |
| 一个需要填写的凭证表单 | QUESTION | `auth_required` |

QUESTION 输出不会暂停运行。将它连接到向人提问的节点（例如 Slack 或邮件），并在之后的运行中使用 **Continue a conversation** 和相同的 `conversation_id` 作答。

使用 **Don't wait for the reply** 时，回复永远不会到达节点；使用 **Don't save chat history** 时，会话会被删除，因此问题无法在之后被回答。在这两种情况下，节点只有 OUT：不等待时以 `status: "started"` 触发，不保留历史时以任意 `status`（包括 `input_required`）触发。开启任一 Switch 都会移除从 QUESTION 引出的边。

| 表达式 | 描述 |
|------------|-------------|
| `$nodeLabel.conversation_id` | 消息所进入的会话；无历史时为 `null` |
| `$nodeLabel.status` | `completed`、`canceled`、`input_required`、`auth_required` 或 `started` |
| `$nodeLabel.reply` | 助手的回复 |
| `$nodeLabel.questions` | 在 QUESTION 上，它提出的澄清问题，每个包含 `id`、`text`（问题本身）和 `type`；当它提供选项时还包含 `options`；否则为 `[]` |
| `$nodeLabel.tool_names` | 该轮对话使用的工具 |
| `$nodeLabel.verified` | 当该轮对话保存的 Workflow 的最新测试运行通过时为 `true` |
| `$nodeLabel.workflow_links` | 该轮对话保存的每个 Workflow 的 `{ name, url }` |
| `$nodeLabel.eval_suite_links` | 该轮对话保存的每个 eval suite 的 `{ name, url }` |
| `$nodeLabel.credential_form_urls` | 在 `auth_required` 时，需要在 Heym 中打开的凭证表单 |

不等待时，输出仅包含 `conversation_id` 和 `status: "started"`。

**停止与超时。** 在节点等待期间停止运行，或达到 Workflow 超时，也会停止该轮 Chat 对话。以 **Don't wait for the reply** 开始的对话在 Workflow 结束后会继续运行。保存了聊天历史时，可从 Chat 选项卡停止它，其会话会显示在那里。若同时开启 **Don't save chat history**，会话永远不会被列出，因此该轮对话会一直运行到结束。

**循环。** 一轮 Chat 对话可以运行一个再次发送聊天消息的 Workflow。每一次这样的跳转，以及每一次子 Workflow 调用，都计入上限 5；下一条消息会以 `Max Heym Chat call depth exceeded` 失败。

**Cluster。** 使用此操作的 Workflow 在主实例上运行。

## 示例工作流

**每日实例摘要**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** `listWorkflows` 标记为 `inventory`
- **Loop** 遍历 `$inventory.workflows`
- **Heym** `getExecutionHistory`，将 `heymWorkflowId` 设置为循环项的 `id`，`heymSinceDays` 为 `1`，`heymLimit` 为 `5`
- **LLM** 将收集到的运行记录和状态计数转换为可读的摘要

## 说明

- 无需凭证；该节点读取的是 Heym 运行所依赖的同一个数据库。Send Chat Message 使用该次运行用户的 Chat 默认模型。
- **Limit** 是两个列表操作共用的同一字段，含义也相同：留空或设为 `0` 返回全部内容。
- 该节点接受普通输入，并可挂载到 Agent 节点作为工具，因此 Agent 可以回答关于你的 Heym 实例的问题——或对其进行审计。
- `getWorkflow` 的 Payload 会随 Workflow 增长：冗长的 Prompt 和 Python 工具主体都会包含在 `data` 中传输。
- 将其与 [Heym Trigger](./heym-trigger-node.md) 搭配使用，可在 Workflow 发生变化时即时响应，而无需按计划轮询。

## 相关

- [Heym Trigger](./heym-trigger-node.md) – 从平台事件启动 Workflow
- [Execute](./execute-node.md) – 运行另一个 Workflow，而非描述它
- [Loop](./loop-node.md) – 遍历返回的 Workflow 列表
