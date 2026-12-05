# Separador Armazenamentos vetoriais

O separador **Armazenamentos vetoriais** gere os armazenamentos vetoriais utilizados pelos nós [RAG](../nodes/rag-node.md). Crie armazenamentos, carregue documentos e partilhe-os com a sua equipa.

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ Ver demonstração dos Armazenamentos vetoriais</a></p>

## Criar um Armazenamento vetorial

1. Clique em **Novo Armazenamento vetorial**
2. Introduza um nome e uma descrição opcional
3. Selecione uma **credencial** de armazenamento vetorial – *RAG: Qdrant + OpenAI* (servidor Qdrant externo), *RAG: Psql + OpenAI* (base de dados Postgres do próprio Heym via pgvector) ou *RAG: Custom Embeddings* (qualquer endpoint de embeddings compatível com OpenAI, direcionado a qualquer um dos backends). A credencial determina o backend do armazenamento.
4. Opcionalmente, defina um nome de coleção personalizado (por predefinição, é gerado automaticamente)
5. Guarde

> O backend de um armazenamento é fixado pela sua credencial no momento da criação. Num nó RAG, a lista pendente **Database** filtra os armazenamentos pelo backend correspondente.

## Carregar documentos

- **Upload files** – Drag and drop or pick several files. A store takes:
  - **Documents** – PDF, Word (DOCX), Excel (XLSX), Markdown, text, CSV and JSON
  - **Images** – PNG, JPEG, TIFF, WebP and BMP, read with the same Tesseract OCR as the
    [Converter](../nodes/converter-node.md) node, language detected automatically
  - **Audio** – mp3, wav, ogg, opus (WhatsApp voice notes) and flac, transcribed with the Converter's Whisper model on your
    own instance; each chunk keeps where it starts and ends in the recording
    (`start_seconds`, `end_seconds`)
  - **Any other plain-text file** – a file such as `notes` or `README` is read as text when
    it is valid UTF-8
- **Documentos Word** – o corpo é lido por ordem: parágrafos, linhas de tabela, controlos de conteúdo e caixas de texto. As alterações controladas contam como aceites. Cabeçalhos, rodapés, notas de rodapé e comentários ficam de fora
- **Pastas de trabalho Excel** – cada folha de cálculo é lida. A sua primeira linha não vazia dá nome às colunas, e cada linha seguinte torna-se um chunk, `Column: value | Column: value`, como uma linha CSV. Cada chunk mantém o seu `sheet` e o seu número de `row` tal como o Excel os mostra. Uma coluna sem nome é designada pela sua letra, e as fórmulas são lidas como o último valor guardado pelo Excel
- **Scanned PDFs** – pages without a text layer are read with OCR, up to 200 such pages per file
- **Background uploads** – audio and PDFs with scanned pages take minutes, so Heym reads them in
  the background. They show at the top of the store's items as *Transcribing* or *Reading scanned
  pages* and turn into a normal source when their chunks are in. A failed one shows why and can
  be dismissed. With **Override existing files**, the old version stays searchable until the new
  one is ready
- **Tratamento de duplicados** – Escolha substituir ou ignorar nomes de ficheiro duplicados
- **Progresso** – O progresso do carregamento é apresentado durante a ingestão

Uma imagem sem texto legível, um documento Word ou uma pasta de trabalho Excel sem texto, um ficheiro de áudio sem fala e um ficheiro binário de outro tipo são recusados com uma mensagem.

## Gerir conteúdo

- **Ver itens** – Consulte os grupos de origem e as contagens de documentos por armazenamento. Os ficheiros carregados agrupam-se
  sob o respetivo nome de ficheiro; os documentos que um [nó RAG](../nodes/rag-node.md) armazenou sem uma
  `source` própria agrupam-se sob **Added workflow: _name_**, indicando o workflow que
  os escreveu
- **Eliminar origens** – Remova ficheiros específicos ou grupos de origem de um armazenamento, incluindo
  tudo o que um workflow adicionou
- **Editar armazenamento** – Altere o nome, a descrição ou a credencial
- **Pesquisar** – `POST /api/vector-stores/{id}/search` com uma `query` (e um `limit` de 1 a 20,
  predefinição 5) devolve os chunks que a pesquisa de um nó RAG devolveria, melhor correspondência primeiro, cada um com a sua
  pontuação e origem. O ecrã RAG do Heym Work utiliza-o para testar a recuperação

## Partilha

O proprietário partilha um store com utilizadores por e-mail ou com uma equipa, e escolhe uma permissão para cada partilha:

| Permissão | O que o utilizador pode fazer |
|------------|----------------------|
| **Read** | Ver o store e os seus documentos, pesquisá-lo e usá-lo em operações RAG `search` |
| **Write** | Tudo o que Read permite, mais carregar documentos, eliminar documentos e chunks, ignorar carregamentos em segundo plano falhados e executar operações RAG `insert`, `upsert` e `delete` |

Alterar a permissão de uma partilha na lista pendente da caixa de diálogo, ou remover a partilha
Renomear, eliminar e partilhar o store continuam a pertencer ao proprietário
As partilhas criadas antes de existirem permissões são **Read**
Um utilizador que chega a um store através de várias partilhas obtém a mais forte
Os stores partilhados mostram a sua permissão no cartão (**Shared · Read** ou **Shared · Write**)
`POST /api/vector-stores/{id}/shares` e `/team-shares` aceitam `permission` (`read` ou `write`, predefinição `read`); voltar a publicar um utilizador ou equipa existente atualiza a sua permissão

## Do Chat e MCP

O [Chat](./chat-tab.md), o Chat do Heym Work, a [ferramenta MCP](./mcp-tab.md) `heym_chat` e o [A2A](../reference/a2a.md) tratam os seus vector stores como bases de conhecimento:

- **Fazer uma pergunta** – Quando o nome ou a descrição de um store se adequa a uma pergunta, como «o que diz a nossa política de reembolso sobre bens digitais?», o Chat pesquisa nesse store antes de executar um workflow e responde a partir dos chunks correspondentes, indicando os documentos que usou. Pode pesquisar até cinco stores num único passo e diz-o quando nenhum cobre a pergunta
- **Listar stores e documentos** – Pergunte quais bases de conhecimento tem, ou quais documentos estão numa; o Chat lista cada documento com o seu número de chunks
- **Acesso** – O Chat alcança os stores que possui e os partilhados consigo diretamente ou através de uma equipa, e pesquisa-os através do mesmo endpoint de pesquisa que o Heym Work
- **As descrições importam** – Cada turno mostra ao Chat o nome e os primeiros 200 caracteres da descrição de até 50 stores (lista os restantes a pedido), por isso uma breve descrição do que um store contém ajuda-o a escolher o certo

## Utilização em Workflows

Num [nó RAG](../nodes/rag-node.md), selecione o armazenamento vetorial pelo nome. O nó obtém os fragmentos relevantes e aumenta o contexto do LLM com eles.

## Relacionado

- [Separador Credenciais](./credentials-tab.md) – Configuração de credenciais de armazenamento vetorial (Qdrant, Postgres ou embeddings personalizados)
- [Nó RAG](../nodes/rag-node.md) – Referência do nó
- [Separador Workflows](./workflows-tab.md) – Crie workflows que utilizam RAG
- [Contextual Showcase](../reference/contextual-showcase.md) – Guia compacto das páginas do dashboard
