# Heym

Node **Heym** membaca workflow, riwayat eksekusi, dan [board kanban](../tabs/board-tab.md), serta mengirim pesan ke [Heym Chat](../tabs/chat-tab.md). Gunakan node ini untuk membangun inventaris instance, ringkasan eksekusi, atau laporan tentang kartu di sebuah board, atau untuk menyerahkan tugas kepada asisten Heym dari sebuah workflow.

## Ikhtisar

| Properti | Nilai |
|----------|-------|
| Input | 1 |
| Output | 1, atau 2 (OUT dan QUESTION) dengan Send Chat Message saat node menunggu balasan dan menyimpan riwayat chat |
| Operasi | `listWorkflows`, `getWorkflow`, `getExecutionHistory`, `getBoard`, `getBoardColumn`, `getBoardCardId`, `sendChatMessage` |
| Credential | Tidak diperlukan |

## Parameter

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `heymOperation` | Select | Pembacaan mana yang akan dilakukan |
| `heymWorkflowId` | UUID | Workflow target. Diperlukan untuk `getWorkflow` dan `getExecutionHistory`. Atur ke `all` pada `getExecutionHistory` untuk membaca setiap workflow yang dapat Anda jangkau. Mendukung ekspresi. |
| `heymLimit` | String | Jumlah maksimum baris yang dikembalikan. **Biarkan kosong atau masukkan `0` untuk mengembalikan semuanya** — itulah nilai defaultnya. Mendukung ekspresi. |
| `heymStatus` | String | Filter status opsional untuk `getExecutionHistory`. Mendukung ekspresi. |
| `heymSinceDays` | String | Rentang lihat ke belakang opsional dalam satuan hari untuk `getExecutionHistory`. Mendukung ekspresi. |
| `heymBoardId` | UUID | **Board ID** untuk `getBoard`. Gunakan UUID board dari URL tab Board. |
| `heymBoardColumnId` | UUID | **Column ID** untuk `getBoardColumn`. Gunakan UUID kolom dari `getBoard`. |
| `heymBoardCardId` | UUID | **Card ID** untuk `getBoardCardId`. Gunakan UUID kartu dari `getBoardColumn` atau segmen terakhir dari URL kartu. |
| `heymChatMessage` | String | **Message** untuk `sendChatMessage`. Wajib, maksimal 20.000 karakter. Mendukung ekspresi. |
| `heymChatNoHistory` | Boolean | **Don't save chat history**. Nonaktif secara default. |
| `heymChatContinue` | Boolean | **Continue a conversation**. Nonaktif secara default. Tidak dapat diaktifkan bersamaan dengan **Don't save chat history**. |
| `heymChatConversationId` | UUID | **Conversation ID** untuk melanjutkan. Ditampilkan saat **Continue a conversation** aktif. Mendukung ekspresi. |
| `heymChatFireAndForget` | Boolean | **Don't wait for the reply**. Nonaktif secara default. |

Pemilih workflow adalah dropdown yang dapat dicari yang menampilkan setiap workflow yang dapat Anda jangkau. Untuk Get Execution History, item pertamanya adalah **All workflows**.

Gunakan pemilih yang dapat dicari untuk memilih board yang dapat diakses berdasarkan nama. Untuk kolom atau kartu, pilih board-nya terlebih dahulu, lalu pilih kolom berdasarkan nama atau kartu berdasarkan judul. Pilihan tersebut mengisi field ID yang sesuai. Anda juga dapat mengetik UUID atau ekspresi langsung ke field tersebut. Saat Heym terhubung sebagai tool Agent, gunakan ikon Agent di samping ID agar agent dapat mengisinya saat runtime.

## Cakupan Akses

Hasil dibatasi pada **pengguna tempat eksekusi ini berada**, pengguna yang sama yang menjadi acuan credential dan variabel globalnya:

- **Seseorang menjalankan workflow.** Eksekusi yang dimulai dari canvas, API, execution token, Chat, atau MCP membaca dengan jangkauan orang yang memulainya. Kolaborator yang menjalankan workflow bersama akan melihat workflow yang dapat mereka buka sendiri, bukan milik pemiliknya.
- **Tidak ada yang menjalankannya.** Eksekusi Cron, portal, event platform, webhook anonim, dan eksekusi lain yang dipicu termasuk milik **pemilik workflow**, sehingga node membaca dengan jangkauan pemilik.

Untuk pengguna tersebut, kumpulan yang terlihat adalah:

- workflow yang dimiliki pengguna tersebut,
- workflow yang dibagikan secara langsung kepada mereka,
- workflow yang dibagikan kepada tim tempat mereka menjadi anggota,
- setiap workflow pada instance saat mereka adalah [administrator instance](../tabs/workflows-tab.md#instance-administration).

Workflow yang sama dapat menghasilkan hasil berbeda tergantung siapa yang menjalankannya. Laporan terjadwal yang dibangun di atas node ini mengembalikan tampilan pemilik pada setiap eksekusi Cron, sedangkan rekan satu tim yang mengujinya dari editor akan melihat tampilan mereka sendiri.

> **Akses Write menjangkau eksekusi yang dipicu.** Siapa pun yang memiliki **Write** pada sebuah workflow dapat menempatkan Cron atau trigger lain di depan node Heym. Eksekusi tersebut menjadi milik pemilik, sehingga membaca dengan jangkauan pemilik, dan output-nya masuk ke riwayat eksekusi workflow, yang dapat dibuka oleh kolaborator. Berikan **Read** kepada orang-orang yang tidak seharusnya menjangkau apa yang Anda jangkau, lihat [Berbagi Workflow](../reference/workflow-organization.md#sharing-workflows). Untuk menjauhkan data eksekusi sebuah workflow dari setiap node Heym, aktifkan [Enkripsi riwayat eksekusi](../reference/run-history-encryption.md): eksekusi terenkripsi tetap dihitung tetapi tidak pernah ditampilkan. Simpan secret di credential alih-alih menempelkannya ke field node, karena **Get Workflow** mengembalikan konfigurasi node sebagaimana disimpan.

Workflow yang tidak dapat Anda jangkau dan workflow yang tidak ada akan menghasilkan pesan error yang sama, sehingga node tidak dapat digunakan untuk menyelidiki id workflow.

Operasi board menggunakan izin board. Pengguna eksekusi dapat membaca board yang mereka miliki atau yang dibagikan kepada mereka secara langsung atau melalui tim. Kolom dan kartu mewarisi akses dari board induknya.

**Send Chat Message** mengikuti aturan yang sama: pesan dikirim ke Chat orang yang menjalankan workflow, dan ke Chat pemilik workflow pada eksekusi Cron, portal, event, atau eksekusi yang dipicu lainnya. Kolaborator yang menjalankan workflow bersama menulis ke Chat mereka sendiri dengan model default mereka sendiri, tidak pernah ke milik pemilik. Karena kolaborator dengan akses **Write** dapat menempatkan trigger di depan node, mereka dapat membuat Chat pemilik bertindak, termasuk membangun workflow, sama seperti eksekusi yang dipicu menggunakan credential pemilik. Bagikan **Read** kepada orang-orang yang tidak seharusnya.

## Operasi

### List Workflows

Mengembalikan setiap workflow yang dapat dijangkau oleh pengguna eksekusi, dengan yang paling baru diperbarui di urutan pertama.

| Ekspresi | Deskripsi |
|------------|-------------|
| `$nodeLabel.workflows` | Array berisi ringkasan workflow |
| `$nodeLabel.workflows[0].id` | UUID workflow |
| `$nodeLabel.workflows[0].name` | Nama workflow |
| `$nodeLabel.workflows[0].description` | Deskripsi, atau `null` |
| `$nodeLabel.workflows[0].active` | Apakah workflow aktif |
| `$nodeLabel.workflows[0].folder_id` | UUID folder, atau `null` |
| `$nodeLabel.workflows[0].updated_at` | Timestamp ISO dari penyimpanan terakhir |
| `$nodeLabel.workflows[0].node_count` | Berapa banyak node yang dimuat workflow |
| `$nodeLabel.total` | Jumlah lengkap yang dapat diakses **sebelum** limit diterapkan |

`total` sengaja merupakan jumlah tanpa batas, sehingga `$inventory.total` tetap melaporkan ukuran sebenarnya ketika Anda membatasi baris yang dikembalikan. Mengosongkan **Limit**, atau mengisinya dengan `0`, akan mengembalikan setiap workflow — yang merupakan nilai defaultnya.

### Get Workflow

Mengembalikan identitas dan bentuk satu workflow.

| Ekspresi | Deskripsi |
|------------|-------------|
| `$nodeLabel.id`, `$nodeLabel.name`, `$nodeLabel.description` | Identitas workflow |
| `$nodeLabel.active`, `$nodeLabel.folder_id`, `$nodeLabel.updated_at` | Metadata workflow |
| `$nodeLabel.node_count` | Jumlah node |
| `$nodeLabel.nodes` | Array berisi `{ id, type, label, position, data }` |
| `$nodeLabel.edges` | Array berisi `{ id, source, target, sourceHandle, targetHandle }` |

`data` adalah **konfigurasi node secara lengkap** — setiap field sebagaimana disimpan. Inilah yang memungkinkan audit: Anda tidak dapat memindai workflow untuk mencari API key yang ditempelkan seseorang ke dalam sebuah field jika node menolak menampilkan field tersebut.

Ini tidak memberikan jangkauan yang belum dimiliki pengguna eksekusi. Node dibatasi pada workflow yang memang dapat dibuka pengguna tersebut di editor (pemilik, pada eksekusi yang dipicu), dan secret credential yang tersimpan tetap tidak ada di sini: data node hanya memuat **id** credential, sedangkan secret-nya sendiri tersimpan terenkripsi di tabel credentials.

### Memindai secret yang di-hardcode

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

Berikan `$detail.nodes` kepada agent dan minta agent menandai setiap nilai `data` yang tampak seperti key atau token yang masih aktif. Field yang perlu diperhatikan adalah field teks bebas — `curl` pada node HTTP, `userMessage` dan `systemInstruction` pada node LLM dan Agent, serta isi tool Python — karena id credential adalah UUID yang tidak berbahaya, tetapi `sk-…` yang ditempelkan tidaklah demikian.

### Dapatkan Riwayat Eksekusi

Mengembalikan entri riwayat eksekusi untuk satu workflow, atau untuk setiap workflow yang dapat Anda jangkau ketika Anda memilih **All workflows**, yang terbaru lebih dahulu.

| Ekspresi | Deskripsi |
|------------|-------------|
| `$nodeLabel.executions` | Array entri riwayat |
| `$nodeLabel.executions[0].id` | UUID eksekusi |
| `$nodeLabel.executions[0].status` | `success`, `error`, dan sebagainya |
| `$nodeLabel.executions[0].started_at` | Timestamp ISO |
| `$nodeLabel.executions[0].execution_time_ms` | Durasi wall-clock |
| `$nodeLabel.executions[0].trigger_source` | Apa yang memulai eksekusi, misalnya `cron` atau `heym_event` |
| `$nodeLabel.executions[0].recovered` | Apakah eksekusi dipulihkan setelah crash |
| `$nodeLabel.executions[0].inputs` | Apa yang diterima eksekusi - payload trigger atau input dari pemanggil |
| `$nodeLabel.executions[0].outputs` | Output workflow untuk eksekusi tersebut |
| `$nodeLabel.workflow_id`, `$nodeLabel.workflow_name` | Workflow tempat riwayat ini berada, atau `null` dengan **All workflows** |
| `$nodeLabel.executions[0].workflow_id`, `$nodeLabel.executions[0].workflow_name` | Dengan **All workflows**, workflow tempat setiap eksekusi berada |
| `$nodeLabel.total` | Total eksekusi yang cocok **sebelum** limit |
| `$nodeLabel.by_status` | Jumlah yang dikelompokkan berdasarkan status, misalnya `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | Awal jendela waktu, atau `null` untuk seluruh riwayat |
| `$nodeLabel.encrypted_skipped` | Eksekusi yang dikeluarkan dari `executions` karena workflow-nya [mengenkripsi riwayat eksekusinya](../reference/run-history-encryption.md) |

Entri membawa `inputs` dan `outputs` - apa yang diterima eksekusi dan apa yang dijawabnya - tetapi tidak pernah `node_results`: jejak per-node adalah kolom terbesar dalam tabel dan akan membuat semua data di hilirnya tampak kecil. Ambil satu eksekusi melalui API ketika Anda memerlukan jejak lengkap.

`total` dan `by_status` selalu menggambarkan **seluruh** riwayat yang cocok, bahkan ketika **Limit** membatasi entri yang dikembalikan — sehingga Anda dapat mengambil lima eksekusi terbaru dan tetap melaporkan jumlah kegagalan yang akurat.

Biarkan **Since (days)** kosong untuk mencakup semuanya, **Status filter** kosong untuk menyertakan setiap status, dan **Limit** kosong atau `0` untuk mengembalikan setiap entri.

**All workflows** mencakup kumpulan yang sama dengan [List Workflows](#list-workflows), dan `total` serta `by_status` kemudian menghitung eksekusi di seluruhnya. Ini menjawab pertanyaan tingkat instance dalam satu node, seperti berapa banyak eksekusi yang gagal dalam sehari terakhir, tanpa perlu melakukan loop atas daftar workflow terlebih dahulu.

### Pembacaan Board

| Operasi | Hasil |
|-----------|--------|
| **Get Board** (`getBoard`) | `id`, `name`, `description`, `auto_advance`, dan `columns` milik board dalam urutan board. Setiap kolom memiliki `id`, `board_id`, `name`, `position`, dan `color`. |
| **Get Board Column** (`getBoardColumn`) | Field kolom, `ai_instructions`, dan `cards` dalam urutan kolom. Setiap kartu memiliki `id`, `board_id`, `column_id`, `title`, `position`, `run_status`, dan `path`. Kolom kosong mengembalikan `cards: []`. |
| **Get Board Card by ID** (`getBoardCardId`) | Field kartu ditambah `content`, `card_metadata`, `created_at`, dan `updated_at`. Objek `fields` berisi `assignee_user_id`, `priority`, `due_date`, dan `labels`. |

Sebagai contoh, atur **Board ID** ke `$input.board_id` pada node berlabel `board`. Pada node Heym berikutnya, berlabel `column`, atur **Column ID** ke `$board.columns[0].id`. Jika kolom tersebut memiliki kartu, teruskan `$column.cards[0].id` ke **Get Board Card by ID**. Gunakan `path` yang dikembalikan bersama alamat Heym Anda untuk menautkan langsung ke kartu tersebut.

Gunakan `$board.columns[0].name` untuk nama kolom dan `$column.cards[0].title` untuk nama tampilan kartu.

### Send Chat Message

Mengirim satu pesan ke [Heym Chat](../tabs/chat-tab.md), asisten yang sama dengan tab Chat, MCP `heym_chat`, dan A2A. Asisten dapat menjawab, menggunakan tool-nya, menjalankan workflow, dan membangun: menyimpan, menguji, dan menyelesaikan workflow, serta membuat skill. Giliran percakapan menggunakan **Chat default model** milik pengguna tempat eksekusi berada, sehingga node tidak memiliki field model atau credential. Pilih model tersebut di tab Chat; tanpa model, node akan gagal dan memberitahukannya.

| Switch | Nonaktif (default) | Aktif |
|--------|---------------|----|
| **Don't save chat history** | Giliran percakapan disimpan sebagai percakapan di tab Chat, ditampilkan dengan ikon workflow | Giliran percakapan berjalan dalam percakapan sementara yang tidak pernah ditampilkan dan dihapus saat giliran berakhir |
| **Continue a conversation** | Percakapan baru dimulai | Pesan ditulis ke percakapan pada **Conversation ID** |
| **Don't wait for the reply** | Node menunggu balasan | Node kembali segera setelah pesan diterima; giliran percakapan selesai di latar belakang |

**Don't save chat history** dan **Continue a conversation** tidak dapat aktif bersamaan: percakapan yang dilanjutkan akan disimpan.

Dengan **Continue a conversation**, percakapan yang telah dihapus, tidak ada, atau milik orang lain akan menggagalkan node dengan `Conversation not found or not accessible`. Node tidak pernah memulai percakapan baru sebagai gantinya. Percakapan yang masih berjalan juga menggagalkan node. Dengan **Don't wait for the reply**, pemeriksaan ini tetap dilakukan sebelum node kembali.

**Output.** Saat node menunggu balasan dan menyimpan riwayat chat, node memiliki dua output:

| Giliran berakhir dengan | Output | `status` |
|--------------------|--------|----------|
| Balasan | OUT | `completed` |
| Stop di tab Chat saat node menunggu | OUT | `canceled` |
| Pertanyaan klarifikasi | QUESTION | `input_required` |
| Formulir credential untuk diisi | QUESTION | `auth_required` |

Output QUESTION tidak menjeda eksekusi. Hubungkan ke node yang bertanya kepada seseorang, misalnya Slack atau email, dan jawab pada eksekusi berikutnya dengan **Continue a conversation** dan `conversation_id` yang sama.

Dengan **Don't wait for the reply**, balasan tidak pernah mencapai node, dan dengan **Don't save chat history**, percakapan dihapus, sehingga pertanyaan tidak dapat dijawab nanti. Dalam kedua kasus, node hanya memiliki OUT: node terpicu dengan `status: "started"` tanpa menunggu, dan dengan setiap `status`, termasuk `input_required`, tanpa riwayat. Mengaktifkan salah satu switch menghapus edge yang keluar dari QUESTION.

| Ekspresi | Deskripsi |
|------------|-------------|
| `$nodeLabel.conversation_id` | Percakapan tujuan pesan dikirim, atau `null` tanpa riwayat |
| `$nodeLabel.status` | `completed`, `canceled`, `input_required`, `auth_required`, atau `started` |
| `$nodeLabel.reply` | Balasan asisten |
| `$nodeLabel.questions` | Pada QUESTION, pertanyaan klarifikasi yang diajukan, masing-masing dengan `id`, `text` (pertanyaan itu sendiri) dan `type`, ditambah `options` saat menawarkan pilihan; `[]` jika tidak ada |
| `$nodeLabel.tool_names` | Tool yang digunakan dalam giliran percakapan |
| `$nodeLabel.verified` | `true` ketika giliran percakapan menyimpan workflow yang uji terakhirnya lulus |
| `$nodeLabel.workflow_links` | `{ name, url }` untuk setiap workflow yang disimpan dalam giliran percakapan |
| `$nodeLabel.eval_suite_links` | `{ name, url }` untuk setiap eval suite yang disimpan dalam giliran percakapan |
| `$nodeLabel.credential_form_urls` | Formulir credential untuk dibuka di Heym, pada `auth_required` |

Tanpa menunggu, output hanya berisi `conversation_id` dan `status: "started"`.

**Menghentikan dan timeout.** Menghentikan eksekusi, atau mencapai timeout workflow, saat node menunggu juga menghentikan giliran percakapan. Giliran percakapan yang dimulai dengan **Don't wait for the reply** tetap berjalan setelah workflow berakhir. Dengan riwayat chat disimpan, hentikan dari tab Chat, tempat percakapannya muncul. Jika **Don't save chat history** juga aktif, percakapan tidak pernah ditampilkan, sehingga giliran percakapan berjalan sampai selesai.

**Loop.** Giliran percakapan dapat menjalankan workflow yang mengirim pesan chat lagi. Setiap lompatan seperti itu, dan setiap pemanggilan sub-workflow, dihitung terhadap batas 5; pesan berikutnya gagal dengan `Max Heym Chat call depth exceeded`.

**Cluster.** Workflow dengan operasi ini berjalan di instance utama.

## Contoh Workflow

**Digest instance harian**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** `listWorkflows` berlabel `inventory`
- **Loop** atas `$inventory.workflows`
- **Heym** `getExecutionHistory` dengan `heymWorkflowId` diatur ke `id` item loop, `heymSinceDays` bernilai `1`, dan `heymLimit` bernilai `5`
- **LLM** mengubah eksekusi yang terkumpul dan jumlah status menjadi ringkasan yang mudah dibaca

## Catatan

- Tidak diperlukan credential; node membaca database yang sama dengan yang dijalankan Heym. Send Chat Message menggunakan model default Chat milik pengguna eksekusi.
- **Limit** adalah field yang sama untuk kedua operasi list, dan artinya sama pada keduanya: kosong atau `0` mengembalikan semuanya.
- Node menerima input normal dan dapat dilampirkan ke node Agent sebagai tool, sehingga agent dapat menjawab pertanyaan tentang instance Heym Anda — atau mengauditnya.
- Payload `getWorkflow` bertambah besar seiring workflow: prompt panjang dan isi tool Python semuanya ikut dalam `data`.
- Pasangkan dengan [Heym Trigger](./heym-trigger-node.md) untuk bereaksi terhadap perubahan workflow saat terjadi alih-alih melakukan polling sesuai jadwal.

## Terkait

- [Heym Trigger](./heym-trigger-node.md) – Memulai workflow dari event platform
- [Execute](./execute-node.md) – Menjalankan workflow lain alih-alih mendeskripsikannya
- [Loop](./loop-node.md) – Melakukan iterasi atas daftar workflow yang dikembalikan
