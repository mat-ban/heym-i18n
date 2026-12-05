# Vectorstores 标签页

**Vectorstores** 标签页用于管理 [RAG](../nodes/rag-node.md) 节点所使用的向量存储。您可以创建存储、上传文档，并与团队共享。

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ 观看 Vectorstores 演示</a></p>

## 创建向量存储

1. 点击 **New Vector Store**
2. 输入名称和可选描述
3. 选择向量存储 **credential** —— *RAG: Qdrant + OpenAI*（外部 Qdrant 服务器）、*RAG: Psql + OpenAI*（Heym 自有的 Postgres 数据库，通过 pgvector 实现），或 *RAG: Custom Embeddings*（任意兼容 OpenAI 的 embedding Endpoint，可指向任一后端）。credential 决定了该存储的后端。
4. 可选设置自定义 collection 名称（默认为自动生成）
5. 保存

> 存储的后端在创建时由其 credential 固定。在 RAG 节点中，**Database** 下拉菜单会按匹配的后端筛选存储。

## 上传文档

- **Upload files** – Drag and drop or pick several files. A store takes:
  - **Documents** – PDF, Word (DOCX), Excel (XLSX), Markdown, text, CSV and JSON
  - **Images** – PNG, JPEG, TIFF, WebP and BMP, read with the same Tesseract OCR as the
    [Converter](../nodes/converter-node.md) node, language detected automatically
  - **Audio** – mp3, wav, ogg, opus (WhatsApp voice notes) and flac, transcribed with the Converter's Whisper model on your
    own instance; each chunk keeps where it starts and ends in the recording
    (`start_seconds`, `end_seconds`)
  - **Any other plain-text file** – a file such as `notes` or `README` is read as text when
    it is valid UTF-8
- **Word 文档** – 按顺序读取正文：段落、表格行、内容控件和文本框。修订内容视为已接受。页眉、页脚、脚注和批注会被排除
- **Excel 工作簿** – 读取每个工作表。第一个非空行作为列名，其后的每一行成为一个 chunk，格式为 `Column: value | Column: value`，与 CSV 行相同。每个 chunk 保留其 `sheet` 和 `row` 编号，与 Excel 显示的一致。没有名称的列以其字母代替，公式读取为 Excel 最后保存的值
- **Scanned PDFs** – pages without a text layer are read with OCR, up to 200 such pages per file
- **Background uploads** – audio and PDFs with scanned pages take minutes, so Heym reads them in
  the background. They show at the top of the store's items as *Transcribing* or *Reading scanned
  pages* and turn into a normal source when their chunks are in. A failed one shows why and can
  be dismissed. With **Override existing files**, the old version stays searchable until the new
  one is ready
- **重复处理** —— 选择覆盖或跳过重复文件名
- **进度** —— 摄取过程中显示上传进度

没有可读文本的图片、没有文本的 Word 文档或 Excel 工作簿、没有语音的音频文件，以及其他类型的二进制文件，都会被拒绝并显示消息。

## 管理内容

- **查看条目** —— 查看每个存储的源分组和文档数量。上传的文件按其文件名分组；[RAG 节点](../nodes/rag-node.md)存储的、自身没有 `source` 的文档则归入 **Added workflow: _name_** 分组，其中 _name_ 为写入这些文档的 Workflow 名称
- **删除源** —— 从存储中移除特定文件或源分组，包括某个 Workflow 添加的全部内容
- **编辑存储** —— 修改名称、描述或 credential
- **搜索** —— 使用 `query`（以及 1 到 20 之间的 `limit`，默认为 5）调用 `POST /api/vector-stores/{id}/search`，会返回 RAG 节点搜索将返回的文本块（chunks），最佳匹配排在最前，每个文本块均附带其得分和来源。Heym Work 的 RAG 界面使用它来测试检索效果

## 共享

所有者可以通过电子邮件或与团队共享 store，并为每个共享选择权限：

| 权限 | 用户可以做什么 |
|------------|----------------------|
| **Read** | 查看 store 及其文档、搜索它，并在 RAG `search` 操作中使用它 |
| **Write** | Read 允许的所有操作，外加上传文档、删除文档和 chunk、忽略失败的后台上传，以及运行 RAG `insert`、`upsert` 和 `delete` 操作 |

在对话框的下拉菜单中更改共享的权限，或移除共享
重命名、删除和共享 store 保留给所有者
在权限功能出现之前创建的共享为 **Read**
通过多个共享访问同一 store 的用户会获得最强的一项权限
共享的 store 会在卡片上显示其权限（**Shared · Read** 或 **Shared · Write**）
`POST /api/vector-stores/{id}/shares` 和 `/team-shares` 接受 `permission`（`read` 或 `write`，默认 `read`）；再次提交现有用户或团队会更新其权限

## 从 Chat 和 MCP

[Chat](./chat-tab.md)、Heym Work 的 Chat、`heym_chat` [MCP 工具](./mcp-tab.md)和 [A2A](../reference/a2a.md) 会把你的 vector store 视为知识库：

- **提问** – 当某个 store 的名称或描述与问题相符时，例如“我们的退款政策对数字商品是怎么说的？”，Chat 会先搜索该 store，再运行 Workflow，并根据匹配的 chunk 回答，同时列出所用文档。它可以在一步中搜索最多五个 store，并在它们都无法覆盖问题时说明这一点
- **列出 store 和文档** – 询问你有哪些知识库，或某个知识库中有哪些文档；Chat 会列出每个文档及其 chunk 数
- **访问** – Chat 可以访问你拥有的 store，以及直接或通过团队共享给你的 store，并通过与 Heym Work 相同的 search endpoint 搜索它们
- **描述很重要** – 每一轮都会向 Chat 显示最多 50 个 store 的名称和描述的前 200 个字符（其余按需列出），因此对 store 内容的简短描述能帮助它选对

## 在 Workflows 中使用

在 [RAG 节点](../nodes/rag-node.md)中，按名称选择向量存储。该节点会检索相关分块，并将其加入 LLM 上下文。

## 相关

- [Credentials 标签页](./credentials-tab.md) —— 向量存储 credential 设置（Qdrant、Postgres 或自定义 embeddings）
- [RAG 节点](../nodes/rag-node.md) —— 节点参考
- [Workflows 标签页](./workflows-tab.md) —— 创建使用 RAG 的 Workflows
- [Contextual Showcase](../reference/contextual-showcase.md) —— 仪表盘界面的精简页面指南
