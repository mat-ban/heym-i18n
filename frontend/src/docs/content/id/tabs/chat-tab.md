# Tab Chat

Tab **Chat** menyediakan antarmuka chat LLM langsung. Gunakan untuk menguji model, mengajukan pertanyaan, menjalankan Workflow yang sudah ada, atau membuat Workflow baru dari permintaan berbahasa alami.

<video src="/features/showcase/chat.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/chat.webm">▶ Tonton demo Chat</a></p>

## Penyiapan

1. Pilih [credential](./credentials-tab.md) (API key untuk OpenAI, Google, dll.)
2. Pilih model dari dropdown (model dimuat dari credential yang dipilih)
3. Mulai mengetik untuk mengirim pesan

Anda juga dapat memulai percakapan dari kotak chat pada [tab Workflows](./workflows-tab.md). Kotak tersebut mengirim pesan pertama Anda dan membuka percakapan baru di sini dengan jawaban yang sudah mulai streaming.

## Fitur

- **Konteks Global Variables** – [Global Variables](../reference/global-variables.md) Anda tersedia bagi LLM, sehingga Anda dapat menanyakan atau merujuk nilai yang tersimpan
- **Konteks template Workspace** – Template Workflow dan Node yang dibagikan di Workspace Anda disertakan sebagai konteks, sehingga Chat dapat menjawab pertanyaan tentang template yang tersedia
- **Agen berjalan lama** – Chat tetap bekerja di backend meskipun browser ditutup, sehingga Anda dapat kembali dari perangkat lain dan melanjutkan percakapan yang sama
- **Pembuatan Workflow** – Mintalah Chat membuat atau menyiapkan Workflow, dan Chat menggunakan mesin Workflow AI Builder yang sama dengan asisten editor untuk menghasilkan dan menyimpan Workflow
- **Pembuatan tugas Kanban** – Mintalah secara alami untuk menambahkan tugas atau membuat kartu. Chat menambahkannya ke kolom pertama board yang diminta; ketika Anda memiliki beberapa board dan tidak menyebutkan salah satunya, Chat menampilkan pemilih board sebelum membuat kartu
- **Tindak lanjut dalam antrean** – Kirim lebih banyak pesan saat jawaban sedang streaming. Pesan dalam antrean disimpan secara persisten, dapat diedit atau dihapus sebelum dimulai, dan dijalankan secara berurutan setelah respons aktif
- **Kanban boards** – Ask naturally to add, assign, move, update or comment on a task, list your overdue tasks or what waits for a review, or create and arrange boards and columns. When you have multiple boards and do not name one, Chat presents a board picker before creating a card. See [Board › From Chat and MCP](./board-tab.md#from-chat-and-mcp)
- **Send now** – Click **Send now** beside a queued message to stop the active reply and send that message immediately. The partial reply stays in the conversation, followed by your message and the new answer. The message keeps its files and chosen model; the other queued messages remain and resume in order afterward
- **Changing direction** – After **Send now**, your latest message controls the task. A cancelled question stays as context and is not another pending job. Interrupted requests appear as **cancelled** in Traces and run history, including ones stopped before the model answers
- **Jeda perencanaan** – Ketika Chat memerlukan detail perencanaan, Chat mengajukan pertanyaan klarifikasi dan menjeda tindak lanjut dalam antrean hingga Anda menjawab. Setelah jawaban perencanaan selesai, pesan dalam antrean dilanjutkan
- **Credentials** – Ketika Workflow yang dibuat atau diedit oleh Chat memerlukan credential, Chat menanyakan credential mana yang akan digunakan, menawarkan untuk membuat yang baru dalam percakapan, atau memungkinkan Anda melanjutkan tanpa credential. Anda juga dapat meminta Chat membuat credential atau memperbarui credential yang Anda miliki; Chat membuka formulir credential dalam percakapan. Model hanya melihat nama dan tipe credential, tidak pernah nilainya, baik untuk credential yang Anda miliki maupun yang dibagikan kepada Anda. Node LLM dan Agent yang ditambahkan Chat berjalan dengan credential dan model yang dipilih untuk chat, termasuk credential bersama; saat Chat mengedit workflow, node LLM dan Agent yang ada tetap mempertahankan credential dan modelnya. Lihat [AI Assistant › Credentials](../reference/ai-assistant.md#credentials)
- **Dashboards** – Tanyakan [dashboards](./dashboard-tab.md) apa saja yang Anda miliki, apa yang ada di dalamnya, atau di dasbor mana sebuah workflow berada. Minta Chat untuk menambahkan widget baru ke dasbor (menempatkan widget kosong di sana, lalu membangun dan menguji workflow-nya), menempatkan workflow yang ada ke dasbor sebagai widget, mengganti nama atau menghapus widget, atau merapikan tata letak dasbor. Heym Work menampilkan dasbor ini sebagai halamannya. Lihat [Dashboard › Dari Chat dan MCP](./dashboard-tab.md#dari-chat-dan-mcp)
- **Tabel data** – Ketika workflow yang dibuat atau diedit oleh Chat menyimpan catatan, Chat menanyakan [tabel data](./datatable-tab.md) mana yang akan digunakan atau menawarkan untuk membuat yang baru dengan kolom yang diperlukan. Ini juga dapat memeriksa baris, menambah atau menghapus kolom, dan menyisipkan, memperbarui, atau menghapus baris secara langsung pada tabel yang Anda miliki atau dapat diedit. Berikan nama tabel atau tautan DataTable. Penghapusan kolom dan pengosongan semua baris meminta konfirmasi; penambahan kolom mempertahankan data yang ada. Lihat [Asisten AI › Tabel data](../reference/ai-assistant.md#data-tables)
- **Memori agent** – Minta Chat menambahkan catatan, fakta, atau dokumen ke memori agent, seperti "tambahkan fakta produk ini ke memori agent dukungan". Model agent itu sendiri mengekstrak entitas dan relasi ke [grafik memori persistennya](../reference/agent-persistent-memory.md#dari-chat-dan-mcp), paling banyak 24.000 karakter per penyisipan. Jika Anda meminta tanpa memberikan teksnya, Chat memintanya dalam pertanyaan teks bebas. Jika memori persisten agent nonaktif, penyisipan mengaktifkannya seperti penyimpanan normal
- **Basis pengetahuan** – Ajukan pertanyaan yang dijawab dokumen Anda, seperti "apa yang dikatakan kebijakan pengembalian kami tentang barang digital?", dan Chat sebelum menjalankan workflow menelusuri [vector store](./vectorstores-tab.md#dari-chat-dan-mcp) yang nama atau deskripsinya cocok, lalu menjawab dari bagian yang cocok dengan menyebutkan dokumen yang digunakan. Ia menelusuri store yang Anda miliki dan yang dibagikan kepada Anda secara langsung atau melalui tim, dengan cara yang sama seperti penelusuran di tab Vector Stores. Anda juga dapat bertanya basis pengetahuan apa yang Anda miliki atau dokumen apa yang ada di salah satunya. Deskripsi yang baik pada setiap store membantu Chat memilih yang tepat. Lihat [Vector Stores › Dari Chat dan MCP](./vectorstores-tab.md#dari-chat-dan-mcp)
- **Respons streaming** – Lihat output model saat di-streaming
- **Hentikan respons** – Hentikan jawaban yang sedang streaming kapan saja; menghentikan juga menghapus pesan dalam antrean untuk percakapan tersebut
- **Rendering Markdown** – Respons mendukung pemformatan markdown, termasuk gambar inline
- **Tampilan gambar** – Gambar yang disematkan dalam respons (misalnya dari pembuatan gambar LLM) muncul secara inline; klik gambar mana pun untuk melihatnya layar penuh. Tekan **Esc** atau tombol kembali (seluler) untuk menutup tampilan layar penuh
- **Waktu pesan** – Di bawah setiap pesan terdapat waktu Anda mengirimnya atau jawaban tiba, dalam zona waktu dan bahasa browser Anda, seperti `14:32`, `Kemarin 14:32`, atau `27 Nov 14:32`. Jawaban juga menunjukkan berapa lama setelah pesan Anda, seperti `14:33 · 48s`. Arahkan kursor ke waktu untuk melihat tanggal lengkap dengan detik dan zona waktu. Chat Heym Work menampilkan waktu yang sama
- **Salin pesan** – Salin pesan apa pun ke clipboard
- **Bersihkan chat** – Mulai percakapan baru
- **Input suara** – Gunakan tombol mikrofon untuk speech-to-text (didukung browser). Ketika perekaman berhenti, Heym dapat sedikit merapikan transkrip sebelum Anda mengirimnya
- **Workflow terjadwal** – Tanyakan kapan Workflow cron berjalan (hari ini, minggu ini, bulan ini, atau rentang tanggal khusus). Asisten menggunakan data jadwal yang sama dengan tab [Scheduled](./scheduled-tab.md) dan dapat membatasi hasil pada Workflow yang Anda miliki atau menyertakan yang dibagikan kepada Anda
- **Riwayat eksekusi Workflow** – Tanyakan tentang satu Workflow ("berapa kali laporan harian berjalan?", "apakah gagal?", "kapan terakhir berjalan?"). Chat mencari Workflow berdasarkan ID-nya dan menjawab dari jumlah eksekusi, rincian status, waktu eksekusi pertama dan terakhir, serta durasi rata-rata. Tanyakan mengapa suatu eksekusi gagal atau apa yang dikembalikannya, dan Chat kemudian membuka eksekusi tunggal tersebut untuk membaca input, output, dan error per-Node
- **Di mana eksekusi gagal dan mengapa lambat** – Tanyakan di mana workflow Anda gagal atau mengapa lambat dan Chat menyebutkan workflow yang paling sering berjalan, paling banyak gagal, dan paling lambat, serta tipe node yang paling banyak memakan waktu (rata-rata per panggilan dan total), paling sering gagal, dan paling banyak berjalan, angka yang sama seperti pada tab [Analytics](./analytics-tab.md). Tipe node dihitung untuk eksekusi sejak rilis yang menambahkan analitik node. Tanyakan tentang satu jam terakhir, 3 atau 6 jam, 24 jam, 7 atau 30 hari, atau sepanjang waktu; jendela jam dimulai tepat pada jamnya, jadi "satu jam terakhir" pada pukul 15:20 mencakup 14:00 hingga sekarang.
- **Status eksekusi langsung** – Tanyakan apa yang sedang berjalan saat ini dan Chat menjawab dengan jumlah, nama Workflow, berapa lama setiap eksekusi berjalan, Node mana yang sedang diproses, dan tautan langsung ke eksekusi langsung
## Menggunakan Chat dari MCP Client

Engine Chat juga dapat diakses dari luar browser. Aktifkan **Heym Agent** di [tab MCP / A2A](./mcp-tab.md) dan klien MCP (Claude, Cursor, dan alat lain apa pun yang mendukung MCP) mendapatkan satu alat `heym_chat` yang menjalankan engine yang sama ini beserta seluruh kemampuannya. Centang juga **Aktifkan A2A** agar agen lain dapat mengiriminya tugas melalui [A2A](../reference/a2a.md); percakapan tersebut menampilkan ikon jaringan dalam daftar. Sebuah workflow juga dapat mengirim pesan ke mesin ini, melalui operasi **Send Chat Message** [node Heym](../nodes/heym-node.md); percakapan tersebut menampilkan ikon workflow.

Percakapan tersebut tersimpan dalam riwayat tab ini, ditandai dengan ikon plug pada daftar percakapan. Buka salah satunya untuk membaca apa yang diminta oleh client, melihat tool card yang dipicu, dan melanjutkan thread tersebut sendiri. Menjawab pertanyaan klarifikasi bekerja dengan cara yang sama, baik giliran dimulai dari sini maupun dari MCP client.

Melalui MCP, Chat tidak menampilkan, memilih, atau membuat credential. Workflow yang dibangunnya akan membiarkan kolom credential kosong, dan balasannya akan menyebutkan Node yang memerlukan credential agar Anda dapat mengaturnya di editor.

Data table juga berfungsi melalui MCP: Chat menampilkan daftar table Anda, membuat yang baru, dan menghubungkannya ke dalam workflow yang dibangunnya. Pertanyaan tentang table muncul sebagai teks dalam hasil, jadi jawablah dengan `conversation_id` yang sama.

Basis pengetahuan juga berfungsi melalui MCP: ajukan pertanyaan kepada `heym_chat` yang dijawab dokumen Anda, dan ia menelusuri basis pengetahuan yang cocok serta membalas dengan jawaban dan dokumen sumbernya.

Memori agent juga berfungsi melalui MCP. Saat teks yang akan disisipkan tidak ada, klien yang mendukung elicitation formulir MCP memintanya di kolom teks bebas; klien lain menerima pertanyaan itu dalam hasil. Lihat [Tab MCP › Memori agent](./mcp-tab.md#memori-agent).

## Batas Konteks

Chat menyimpan hingga 25 pesan terbaru dalam konteks. Pesan yang lebih lama dipangkas agar tetap berada dalam batas model.

## Membuat Workflow

Ketika Anda meminta Chat untuk membuat, membangun, menghasilkan, atau menyiapkan sebuah workflow, Chat akan membuat workflow tersimpan baru dengan nama dan deskripsi yang dihasilkan. Responsnya mencakup pratinjau canvas read-only dari Node dan edge yang dihasilkan, serta tautan **Open workflow** yang membuka editor workflow di tab browser baru. Gunakan tombol **Run** pada kartu pratinjau ketika Anda ingin menjalankan workflow tersebut.

Umpan balik lanjutan dalam chat yang sama akan mengedit workflow tersebut alih-alih membuat yang baru. Misalnya, setelah Chat membuat workflow, Anda dapat mengatakan "add an approval step", "change the output format", atau "şöyle yap" dan Chat akan memperbarui workflow tersimpan serta menyegarkan pratinjaunya.

Ini paling cocok untuk permintaan di mana Anda ingin pekerjaan tersebut diselesaikan sebagai otomatisasi yang dapat digunakan kembali, bukan sekadar jawaban sekali pakai.

## Membuat Kanban Task

Minta kepada Chat dengan bahasa biasa, misalnya, "Add a task called Fix login bug" atau
"Create a new card Update documentation on the Launch board." Anda dapat menyertakan
deskripsi dalam permintaan yang sama. Chat selalu membuat card di kolom pertama
board yang dipilih.

Jika workspace Anda memiliki beberapa board dan Anda tidak menyebutkan salah satunya, Chat akan berhenti dengan
pemilih board pilihan tunggal. Pilih sebuah board untuk menyelesaikan pembuatan card. Tidak diperlukan slash command
atau format pesan khusus.

## Bertanya tentang Heym Work

Saat [Heym Work](../reference/heym-work.md) terhubung, Chat dapat menjawab darinya atas nama Anda. Bertanyalah dengan bahasa biasa, misalnya "berapa flow yang saya miliki, dan bagaimana mereka terakhir berjalan?", "apa yang ada di sudut Orders dunia saya?", "berapa skill yang saya miliki, dan mana yang dibagikan kepada saya?", "apa yang ditemukan penelusuran Discover terakhir saya?" atau "mulai penelusuran Discover untuk skill yang membaca faktur".

| Anda bertanya tentang | Chat menjawab dengan |
|---------------|-------------------|
| **World** | Sudut-sudut dunia industri Anda, dengan tabel data atau workflow di balik masing-masing. Untuk baris di tabel sebuah sudut, Chat membaca [tabel data](./datatable-tab.md) itu di Heym, sehingga Heym memeriksa ulang akses Anda. |
| **Flows** | Berapa flow yang Anda miliki (semuanya dihitung aktif, karena trigger masing-masing aktif), trigger, langkah, dan eksekusi terakhir setiap flow. Untuk flow yang sedang berjalan, Chat menanyakan [apa yang sedang berjalan](#menanyakan-apa-yang-sedang-berjalan). |
| **Skills** | Berapa skill yang Anda miliki, berapa milik Anda dan berapa yang dibagikan kepada Anda, jumlah per folder, dan detail satu skill: `SKILL.md`-nya, file-nya, dan apa yang dikatakan Discover tentangnya. |
| **Discover** | Penelusuran terbaru Anda dan apa yang ditemukan masing-masing, serta penelusuran baru dari tautan atau deskripsi. Penelusuran berjalan di latar belakang di Heym Work; tanyakan lagi untuk membaca hasilnya, dan impor hasil di layar Discover Heym Work. |
| **Documentation** | Artikel Heym Work sendiri, dengan tautan ke Heym Work. |

Heym Work menerapkan peran Heym Work Anda, sama seperti di layarnya: Viewer dapat bertanya tentang dunia dan dokumentasi, sedangkan Flows, Skills, dan Discover memerlukan Editor atau Owner. Seseorang yang bukan anggota Heym Work, atau instalasi yang lisensinya tidak aktif, hanya dapat menelusuri dokumentasi Heym Work. Akun Heym yang dinonaktifkan tidak mendapatkan apa pun. Jika Heym Work tidak menjawab, Chat mengatakannya alih-alih menebak.

## Menanyakan Apa yang Sedang Berjalan

Tanyakan dengan bahasa biasa — "what is running?", "how many workflows are active right now?",
"which node is the nightly report on?" — dan Chat akan melaporkan gambaran langsungnya:

- **Berapa banyak** eksekusi yang sedang berlangsung, terbagi menjadi running dan awaiting human review
- **Workflow mana** yang terkait, berdasarkan nama
- **Berapa lama** setiap run telah berjalan (misalnya `1m 35s`, `3h 25m`)
- **Node mana** yang sedang dieksekusi saat ini, berdasarkan label canvas-nya, plus Node terakhir yang selesai
- **Tautan** ke setiap live run, yang membuka canvas dengan eksekusi tersebut diputar ulang

Run yang dijeda untuk [Human-in-the-Loop](../reference/human-in-the-loop.md) atau Codex review dilaporkan sebagai
menunggu Anda, bukan sebagai running. Ini adalah data yang sama dengan badge active-runs di header,
sehingga Chat dan badge tersebut tidak pernah berbeda. Untuk run yang sudah selesai, tanyakan recent executions
saja — itu akan membaca [Execution History](../reference/execution-history.md).

## Menanyakan Tentang Eksekusi

Pilih eksekusi Workflow di [Execution History](../reference/execution-history.md#ask-ai), dari editor atau dari All History, lalu klik **Tanya AI** di sebelah judul dialog. Chat membuka percakapan baru dengan dua chip di atas kotak pesan:

- **Workflow:** nama Workflow
- **Execution:** karakter pertama dari id eksekusi yang dipilih

Hapus chip dengan tanda **×** untuk mengecualikannya. Kemudian ajukan pertanyaan Anda, misalnya “mengapa eksekusi ini memakan waktu begitu lama?”, “apa yang gagal di sini?” atau “dapatkah Anda memperbaikinya?”. Chip yang tersisa dilampirkan ke pesan tersebut dengan id lengkap, sehingga Chat langsung membaca input, output, dan trace per node eksekusi alih-alih mencari Workflow. Untuk memperbaiki Workflow, Chat menyimpan, menguji, dan memverifikasi perubahan seperti yang dijelaskan dalam [Membuat Workflow](#membuat-workflow).

Pesan yang dikirim menampilkan chip di bawah pertanyaan Anda. Chip hanya milik pesan tersebut; pertanyaan lanjutan dalam percakapan yang sama mempertahankan konteks dari riwayat.

## Menanyakan Tentang Alert

Chat dapat menjawab pertanyaan tentang [alert](./alerts-tab.md) yang telah Anda definisikan:

- **Apa yang ada** — "what alerts do I have?", "is there an alert on the invoice workflow?",
  "which alerts are firing right now?"
- **Bagaimana sebuah alert diatur** — "what is the threshold on the cost alert?", "how is that configured?"
- **Mengapa dan kapan alert tersebut terpicu** — "why did the cost alert fire?", "when did this last trigger?"

Untuk pertanyaan "why did it fire", Chat akan membaca catatan firing dan mengutip nilai aktual yang teramati,
threshold, dan window persis yang dievaluasi, plus detail kontribusinya:
execution id yang gagal dan pesan error untuk error alert, pengeluaran per-model untuk cost alert, atau
rincian sumber trigger untuk execution-count alert. Chat melaporkan apa yang benar saat alert tersebut
terpicu alih-alih menghitung ulang window, karena window tersebut sudah lewat dan perhitungan baru
dapat memberikan jawaban yang berbeda.

## User Rules

[User Rules](../reference/user-settings.md) (dikonfigurasi di Settings) secara otomatis disuntikkan ke setiap percakapan Chat sebagai instruksi tingkat sistem. Atur sekali untuk menerapkan preferensi persisten ke semua permintaan chat.

## Bekerja dengan Evals

Chat dapat membuat, mengubah, dan menjalankan suite di [Evals](./evals-tab.md), baik suite prompt maupun suite agent:

- **Suite prompt**: "buat suite prompt untuk prompt balasan dukungan saya dengan 8 kasus uji dan bandingkan gpt-4o dengan gpt-4.1-mini". Chat menulis kasus uji beserta jawaban yang diharapkan, memilih metode penilaian, dan menyimpan suite.
  - Sebelum membuat suite, Chat menentukan kredensial LLM dan model mana yang akan digunakan. Dengan tepat satu kredensial LLM, Chat menggunakannya dan memberitahukannya; jika tidak, Chat akan bertanya.
  - Untuk penilaian LLM-as-Judge, Chat juga menanyakan apakah penilai terpisah harus menilai jawabannya.
- **Suite agent**: "periksa apakah agen dukungan saya selalu mencari di dokumen dan tidak pernah mengirim email". Chat menemukan agen dan menyimpan pemeriksaan alat serta ambang batasnya. Saat Anda memintanya, Chat menjalankan workflow, menghasilkan input berbeda untuk setiap eksekusi.
  - Eksekusi suite agent adalah eksekusi workflow yang sebenarnya, sehingga efek sampingnya benar-benar terjadi. Chat menyebutkan berapa banyak eksekusi yang dimulai.
- **Baseline**: Chat dapat bekerja dengan garis dasar agen dalam tiga cara:
  - Melaporkannya dari eksekusi terbaru agen.
  - Membangunnya dari eksekusi yang dimulainya ("jalankan 5 kali dan gunakan itu sebagai baseline").
  - Menyimpan angka yang Anda berikan ("atur baseline ke 3 detik p95 dan $0,01 per eksekusi").
- **Eksekusi**: Chat menunggu hingga satu menit untuk sebuah eksekusi, lalu melaporkan hasilnya:
  - Untuk suite prompt: jumlah kelulusan setiap model dan kasus yang gagal.
  - Untuk suite agent: tingkat kelulusan, pemeriksaan yang gagal, dan penyimpangan dari baseline.
  - Eksekusi yang lebih lama terus berjalan di Evals; minta Chat untuk memeriksanya lagi.

Setelah Chat membuat atau mengubah suite, balasannya menampilkan kartu dengan nama suite, tipenya, dan tombol **Buka di Evals**, seperti kartu workflow yang disimpan. Melalui MCP, hasil `heym_chat` mencantumkan tautan setiap suite yang disimpan dalam panggilan tersebut.

Hal yang sama berfungsi dari klien MCP melalui `heym_chat` (lihat [Menggunakan Chat dari Klien MCP](#menggunakan-chat-dari-klien-mcp)). Alat evaluasi tetap berada di dalam `heym_chat`; klien MCP tidak melihatnya sebagai alat terpisah.

Asisten AI editor tidak membuat suite.

## Bekerja dengan Evals

Chat dapat membuat, mengubah, dan menjalankan suite di [Evals](./evals-tab.md), baik suite prompt maupun suite agent:

- **Suite prompt**: "buat suite prompt untuk prompt balasan dukungan saya dengan 8 kasus uji dan bandingkan gpt-4o dengan gpt-4.1-mini". Chat menulis kasus uji beserta jawaban yang diharapkan, memilih metode penilaian, dan menyimpan suite.
  - Sebelum membuat suite, Chat menentukan kredensial LLM dan model mana yang akan digunakan. Dengan tepat satu kredensial LLM, Chat menggunakannya dan memberitahukannya; jika tidak, Chat akan bertanya.
  - Untuk penilaian LLM-as-Judge, Chat juga menanyakan apakah penilai terpisah harus menilai jawabannya.
- **Suite agent**: "periksa apakah agen dukungan saya selalu mencari di dokumen dan tidak pernah mengirim email". Chat menemukan agen dan menyimpan pemeriksaan alat serta ambang batasnya. Saat Anda memintanya, Chat menjalankan workflow, menghasilkan input berbeda untuk setiap eksekusi.
  - Eksekusi suite agent adalah eksekusi workflow yang sebenarnya, sehingga efek sampingnya benar-benar terjadi. Chat menyebutkan berapa banyak eksekusi yang dimulai.
- **Baseline**: Chat dapat bekerja dengan garis dasar agen dalam tiga cara:
  - Melaporkannya dari eksekusi terbaru agen.
  - Membangunnya dari eksekusi yang dimulainya ("jalankan 5 kali dan gunakan itu sebagai baseline").
  - Menyimpan angka yang Anda berikan ("atur baseline ke 3 detik p95 dan $0,01 per eksekusi").
- **Eksekusi**: Chat menunggu hingga satu menit untuk sebuah eksekusi, lalu melaporkan hasilnya:
  - Untuk suite prompt: jumlah kelulusan setiap model dan kasus yang gagal.
  - Untuk suite agent: tingkat kelulusan, pemeriksaan yang gagal, dan penyimpangan dari baseline.
  - Eksekusi yang lebih lama terus berjalan di Evals; minta Chat untuk memeriksanya lagi.

Setelah Chat membuat atau mengubah suite, balasannya menampilkan kartu dengan nama suite, tipenya, dan tombol **Buka di Evals**, seperti kartu workflow yang disimpan. Melalui MCP, hasil `heym_chat` mencantumkan tautan setiap suite yang disimpan dalam panggilan tersebut.

Hal yang sama berfungsi dari klien MCP melalui `heym_chat` (lihat [Menggunakan Chat dari Klien MCP](#menggunakan-chat-dari-klien-mcp)). Alat evaluasi tetap berada di dalam `heym_chat`; klien MCP tidak melihatnya sebagai alat terpisah.

Asisten AI editor tidak membuat suite.

## Terkait

- [Tab MCP / A2A](./mcp-tab.md) – Ekspos engine ini ke klien MCP sebagai tool `heym_chat`
- [Pengaturan](../reference/user-settings.md) – Tetapkan User Rules yang berlaku untuk semua permintaan chat
- [Tab Credentials](./credentials-tab.md) – Tambahkan dan kelola API key
- [Tab Variables](./global-variables-tab.md) – Variabel global yang tersedia untuk Chat
- [Node Types](../reference/node-types.md) – Node LLM dan Agent untuk workflow
- [Node Agent](../nodes/agent-node.md) – AI Agent dengan pemanggilan tool
- [AI Assistant](../reference/ai-assistant.md) – Asisten editor yang didukung oleh workflow builder DSL yang sama
- [Execution History](../reference/execution-history.md) – Lihat riwayat eksekusi (tombol History di header)
- [Tab Scheduled](./scheduled-tab.md) – Kalender jadwal cron mendatang (data yang sama dapat diringkas oleh Chat)
- [Tab Alerts](./alerts-tab.md) – Alert ambang batas yang dapat didaftar dan dijelaskan oleh Chat
- [Contextual Showcase](../reference/contextual-showcase.md) – Orientasi dalam aplikasi yang ringkas untuk halaman ini
- [Chat Voice (TTS & STT)](../reference/chat-voice.md) – Bacakan pesan dengan suara dan bicara tanpa menggunakan tangan dengan ElevenLabs

## Pemanggilan tool dan ukuran konteks

Setiap kali asisten memanggil sebuah tool (menjalankan workflow, mendaftar eksekusi, membangun workflow baru), sebuah kartu yang dapat dilipat akan muncul dalam percakapan. Kartu tersebut otomatis terbuka saat tool berjalan, menampilkan argumen secara persis. Ketika tool selesai, kartu akan terlipat menjadi ringkasan satu baris beserta waktu yang dibutuhkan. Klik kartu mana pun untuk membuka kembali argumen dan ringkasan respons.

Sebuah badge cincin kecil di bawah input menampilkan penggunaan konteks saat ini sebagai persentase dari window model (misalnya `12% · ~9.2k`). Arahkan kursor ke badge untuk melihat rinciannya: system prompt, AGENTS.md, blok workflow, user rules, riwayat, dan draf input Anda. Ketika penggunaan melewati 80% cincin berubah menjadi kuning; pada 95% berubah menjadi merah.

Jika penggunaan mendekati batas, Heym secara otomatis memadatkan pesan-pesan lama menjadi ringkasan singkat menggunakan mekanisme yang sama dengan yang digunakan Node agent. Sebuah kartu "Context compressed" akan muncul secara inline untuk menunjukkan apa yang terjadi.
