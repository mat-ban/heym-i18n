# Aba Vectorstores

A aba **Vectorstores** gerencia os vector stores utilizados por nós [RAG](../nodes/rag-node.md). Crie stores, faça upload de documentos e compartilhe-os com sua equipe.

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ Assista à demonstração de Vectorstores</a></p>

## Criando um Vector Store

1. Clique em **New Vector Store**
2. Insira um nome e uma descrição opcional
3. Selecione uma **credential** de vector store – *RAG: Qdrant + OpenAI* (servidor Qdrant externo), *RAG: Psql + OpenAI* (banco de dados Postgres do próprio Heym via pgvector) ou *RAG: Custom Embeddings* (qualquer endpoint de embeddings compatível com OpenAI, direcionado a qualquer um dos backends). A credential determina o backend do store.
4. Opcionalmente, defina um nome de coleção personalizado (o padrão é gerado automaticamente)
5. Salve

> O backend de um store é fixado pela sua credential no momento da criação. Em um nó RAG, o dropdown **Database** filtra os stores para o backend correspondente.

## Fazendo Upload de Documentos

- **Upload files** – Drag and drop or pick several files. A store takes:
  - **Documents** – PDF, Word (DOCX), Excel (XLSX), Markdown, text, CSV and JSON
  - **Images** – PNG, JPEG, TIFF, WebP and BMP, read with the same Tesseract OCR as the
    [Converter](../nodes/converter-node.md) node, language detected automatically
  - **Audio** – mp3, wav, ogg, opus (WhatsApp voice notes) and flac, transcribed with the Converter's Whisper model on your
    own instance; each chunk keeps where it starts and ends in the recording
    (`start_seconds`, `end_seconds`)
  - **Any other plain-text file** – a file such as `notes` or `README` is read as text when
    it is valid UTF-8
- **Documentos Word** – o corpo é lido em ordem: parágrafos, linhas de tabela, controles de conteúdo e caixas de texto. As alterações controladas contam como aceitas. Cabeçalhos, rodapés, notas de rodapé e comentários ficam de fora
- **Pastas de trabalho Excel** – cada planilha é lida. Sua primeira linha não vazia nomeia as colunas, e cada linha seguinte se torna um chunk, `Column: value | Column: value`, como uma linha CSV. Cada chunk mantém seu `sheet` e seu número de `row` como o Excel os mostra. Uma coluna sem nome é chamada pela sua letra, e as fórmulas são lidas como o último valor salvo pelo Excel
- **Scanned PDFs** – pages without a text layer are read with OCR, up to 200 such pages per file
- **Background uploads** – audio and PDFs with scanned pages take minutes, so Heym reads them in
  the background. They show at the top of the store's items as *Transcribing* or *Reading scanned
  pages* and turn into a normal source when their chunks are in. A failed one shows why and can
  be dismissed. With **Override existing files**, the old version stays searchable until the new
  one is ready

Uma imagem sem texto legível, um documento Word ou uma pasta de trabalho Excel sem texto, um arquivo de áudio sem fala e um arquivo binário de outro tipo são recusados com uma mensagem.

## Gerenciando Conteúdo

- **Visualizar itens** – Veja grupos de origem e contagens de documentos por store. Arquivos enviados são agrupados
  sob seu nome de arquivo; documentos que um [nó RAG](../nodes/rag-node.md) armazenou sem um
  `source` próprio são agrupados sob **Added workflow: _name_**, nomeando o workflow que
  os gravou
- **Excluir origens** – Remova arquivos específicos ou grupos de origem de um store, incluindo
  tudo o que um workflow adicionou
- **Editar store** – Altere nome, descrição ou credential
- **Buscar** – `POST /api/vector-stores/{id}/search` com uma `query` (e um `limit` de 1 a 20,
  padrão 5) retorna os chunks que a busca de um nó RAG retornaria, melhor correspondência primeiro, cada um com sua
  pontuação e origem. A tela RAG do Heym Work usa isso para testar a recuperação

## Compartilhamento

O proprietário compartilha um store com usuários por e-mail ou com uma equipe, e escolhe uma permissão para cada compartilhamento:

| Permissão | O que o usuário pode fazer |
|------------|----------------------|
| **Read** | Ver o store e seus documentos, pesquisá-lo e usá-lo em operações RAG `search` |
| **Write** | Tudo o que Read permite, mais enviar documentos, excluir documentos e chunks, dispensar uploads em segundo plano com falha e executar operações RAG `insert`, `upsert` e `delete` |

Alterar a permissão de um compartilhamento no menu suspenso da caixa de diálogo, ou remover o compartilhamento
Renomear, excluir e compartilhar o store continuam com o proprietário
Compartilhamentos criados antes de as permissões existirem são **Read**
Um usuário que chega a um store por vários compartilhamentos obtém o mais forte
Stores compartilhados mostram sua permissão no cartão (**Shared · Read** ou **Shared · Write**)
`POST /api/vector-stores/{id}/shares` e `/team-shares` aceitam `permission` (`read` ou `write`, padrão `read`); publicar novamente um usuário ou equipe existente atualiza sua permissão

## Do Chat e MCP

O [Chat](./chat-tab.md), o Chat do Heym Work, a [ferramenta MCP](./mcp-tab.md) `heym_chat` e o [A2A](../reference/a2a.md) tratam seus vector stores como bases de conhecimento:

- **Fazer uma pergunta** – Quando o nome ou a descrição de um store se encaixa em uma pergunta, como “o que nossa política de reembolso diz sobre bens digitais?”, o Chat pesquisa nesse store antes de executar um workflow e responde a partir dos chunks correspondentes, nomeando os documentos usados. Ele pode pesquisar até cinco stores em uma única etapa e avisa quando nenhum deles cobre a pergunta
- **Listar stores e documentos** – Pergunte quais bases de conhecimento você tem, ou quais documentos estão em uma; o Chat lista cada documento com sua contagem de chunks
- **Acesso** – O Chat alcança os stores que você possui e os compartilhados com você diretamente ou por uma equipe, e os pesquisa pelo mesmo endpoint de pesquisa do Heym Work
- **As descrições importam** – A cada turno, o Chat vê o nome e os primeiros 200 caracteres da descrição de até 50 stores (ele lista o restante sob demanda), então uma breve descrição do que um store contém o ajuda a escolher o certo

## Usando em Workflows

Em um [nó RAG](../nodes/rag-node.md), selecione o vector store pelo nome. O nó recupera os chunks relevantes e aumenta o contexto do LLM com eles.

## Relacionados

- [Aba Credentials](./credentials-tab.md) – Configuração de credential de vector store (Qdrant, Postgres ou embeddings personalizados)
- [Nó RAG](../nodes/rag-node.md) – Referência do nó
- [Aba Workflows](./workflows-tab.md) – Crie workflows que usam RAG
- [Contextual Showcase](../reference/contextual-showcase.md) – Guia compacto de páginas para superfícies do dashboard
