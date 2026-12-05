# Enkripsi Riwayat Eksekusi

Enkripsi riwayat eksekusi menjaga input, output, dan hasil Node dari eksekusi sebuah workflow tetap terenkripsi saat disimpan. Tidak ada yang melihatnya secara default, termasuk pemilik workflow dan administrator instance. Saat seseorang membutuhkan sebuah eksekusi, ia membuka kuncinya di [Riwayat Eksekusi](./execution-history.md), server mendekripsinya hanya untuk permintaan itu, dan pembukaan kunci ditulis ke [log audit](./audit.md).

## Kapan menggunakannya

Gunakan untuk workflow produksi yang eksekusinya membawa data yang tidak boleh dilihat orang lain: data pribadi dari formulir, chat, dan kotak masuk, langkah HR dan penggajian, catatan pasien atau pelanggan, detail pembayaran. Workflow tetap berjalan dan tetap menyimpan riwayatnya; hanya kontennya yang disegel, dan membukanya adalah keputusan yang tercatat, bukan klik yang dapat dilakukan siapa saja.

Laporan [Analisis Workflow](./workflow-analysis.md) menyarankan mengaktifkannya saat sebuah workflow tampak memproses data pribadi atau dibagikan kepada orang lain.

## Mengaktifkannya

Buka workflow, batalkan pilihan semua node, dan aktifkan **Encrypt run history** di panel **Properties** tingkat workflow. Hanya pemilik workflow yang dapat mengubahnya; kolaborator melihat statusnya. Setiap perubahan diaudit sebagai `workflow.run_history_encryption` dengan `enabled=true` atau `enabled=false`.

Pengaturan berlaku sejak saat itu:

- Eksekusi yang ditulis saat opsi aktif akan terenkripsi, apa pun yang memulainya: webhook, trigger, cron, MCP, Portal, board, widget dashboard, dan eksekusi uji editor di kanvas.
- Eksekusi sub-workflow yang dimulai oleh eksekusi terenkripsi juga terenkripsi.
- Menonaktifkannya tidak mendekripsi apa pun. Eksekusi yang tercatat saat opsi aktif tetap terenkripsi.

## Apa yang disimpan

| Bagian dari eksekusi | Disimpan sebagai |
|-----------------|-----------|
| Input, output | Terenkripsi |
| Output Node, error, panggilan alat, detail tinjauan | Terenkripsi |
| Node mana yang berjalan, status dan durasinya | Polos, sehingga timeline, analitik, dan alert tetap berfungsi |
| Status, waktu mulai, durasi, trigger, instance | Polos, seperti pada setiap eksekusi |

Saat eksekusi masih berlangsung, baris registry tempat instance lain membacanya menyimpan input dan hasil Node-nya tersegel dengan cara yang sama.

Eksekusi yang menunggu di [antrean konkurensi](./webhooks.md#concurrency-limit-and-queued-runs) atau melewati [Distribusi Beban](./cluster.md) juga meninggalkan baris antrean. Input-nya dan bagian output dari hasilnya disegel dengan kunci yang sama, dan instance yang menjalankannya mendekripsi keduanya di memori.

Pengaturan ini mencakup riwayat eksekusi. Panggilan LLM dan Agent juga dicatat sebagai [Traces](../tabs/traces-tab.md), yang disimpan terpisah dari riwayat eksekusi.

Enkripsi menggunakan AES-256-GCM. Setiap eksekusi disegel dengan kunci milik pemilik workflow yang diturunkan dari secret acak yang disimpan untuk pengguna tersebut. Secret ini dibungkus dengan `ENCRYPTION_KEY` server, tidak pernah dikembalikan oleh API mana pun, dan dienkripsi ulang oleh [rotasi kunci](./security.md#rotating-the-key) seperti kredensial. Setiap ciphertext terikat ke eksekusinya sendiri, sehingga tidak dapat disalin ke eksekusi lain.

## Membuka kunci sebuah eksekusi

Eksekusi terenkripsi menampilkan ikon kunci di kedua dialog riwayat. Memilihnya menampilkan **Encrypted run** menggantikan datanya.

1. Klik **Unlock**.
2. Konfirmasikan di dialog. Dialog memberi tahu bahwa akun, workflow, eksekusi, dan waktu Anda akan ditulis ke log audit.
3. Eksekusi terbuka dengan input, output, dan hasil Node-nya selama sisa sesi.

Dialog riwayat tidak pernah menerima data eksekusi terenkripsi sampai kuncinya dibuka, sehingga data tidak berpindah melalui jaringan sebelumnya. Membuka kunci memerlukan setidaknya akses baca ke workflow dan diaudit sebagai `workflow.history_unlock` untuk pemilik, kolaborator, dan administrator dengan cara yang sama, dengan field `permission` dan `owned`. Pembukaan kunci yang ditolak diaudit dengan `outcome=denied`.

Eksekusi yang terkunci tidak dapat dibawa ke kanvas, baik melalui **Bring to Canvas** maupun dengan mengklik dua kali, sampai kuncinya dibuka. Tautan eksekusi ke eksekusi yang terkunci terlebih dahulu menanyakan **Open this encrypted run?**, dan mengonfirmasinya adalah pembukaan kunci yang sama yang diaudit.

Pencarian riwayat berjalan di server, yang mencocokkan eksekusi terenkripsi hanya berdasarkan workflow, status, dan triggernya. Eksekusi yang kuncinya sudah Anda buka dalam sesi ini juga dicocokkan berdasarkan kontennya, di browser Anda, di kedua dialog riwayat.

## Memantau eksekusi yang sedang berjalan

Saat kanvas terhubung ke eksekusi workflow semacam itu yang masih berjalan atau menunggu [tinjauan](./human-in-the-loop.md), melalui **Open live**, tautan eksekusi, atau mengikuti seseorang, kanvas terlebih dahulu menanyakan **Watch this encrypted run?** (atau **Open this encrypted run?** untuk eksekusi yang dijeda). Eksekusi yang Anda mulai di editor dan dijeda untuk tinjauan juga menanyakannya sebelum kanvas terus mengikutinya. Tidak ada yang dialirkan sampai Anda mengonfirmasi. Konfirmasi diaudit sebagai `workflow.live_run_unlock`, dan eksekusi kemudian dialirkan dengan input dan hasil Node-nya, termasuk hasil akhirnya. Orang yang memulai eksekusi di editor memantaunya secara langsung.

[Heym Work](./heym-work.md) menampilkan eksekusi terenkripsi dengan cara yang sama di **Activity** dan Quick Drawer, serta membuka kuncinya melalui langkah yang sama yang diaudit.

## Apa yang melewati eksekusi terenkripsi

Semua hal lain yang membaca konten eksekusi mengecualikan eksekusi terenkripsi dan menyebutkan berapa banyak yang dikecualikan:

| Pembaca | Perilaku |
|--------|----------|
| Chat `get_workflow_run_history` (juga `heym_chat` melalui MCP) | Mencantumkan eksekusi tanpa yang terenkripsi, menambahkan `encrypted_runs_skipped`; menolak detail eksekusi terenkripsi |
| Chat `get_recent_executions` | Mengecualikan eksekusi terenkripsi, menambahkan `encrypted_runs_skipped` |
| [Node Heym](../nodes/heym-node.md) **Get Execution History** | Mengecualikan eksekusi terenkripsi dari `executions`, menambahkan `encrypted_skipped` |
| URL status eksekusi dan MCP `heym_execution_status` | Mengembalikan output hanya kepada pemanggil yang memulai eksekusi, dengan `status_token` (MCP: `run_token`) yang dikembalikan respons antreannya; semua orang mendapat status dengan `encrypted: true` dan tanpa output |
| Input sampel [Evals](../tabs/evals-tab.md) | Menggunakan eksekusi terbaru yang tidak terenkripsi |
| Pencarian riwayat | Mencocokkan nama workflow, status, dan trigger eksekusi terenkripsi, tidak pernah kontennya |

Jumlah dan durasi tetap mencakup eksekusi terenkripsi, sehingga [Analytics](../tabs/analytics-tab.md), [Alerts](../tabs/alerts-tab.md), dan rincian status tidak berubah. Pekerjaan yang melanjutkan eksekusi yang dijeda, seperti kelanjutan [Human-in-the-Loop](./human-in-the-loop.md) atau rantai [Board](../tabs/board-tab.md), mendekripsi di server untuk melanjutkan dan tidak pernah menampilkan datanya.

## Terkait

- [Riwayat Eksekusi](./execution-history.md)
- [Pencatatan Audit](./audit.md)
- [Keamanan](./security.md)
- [Analisis Workflow](./workflow-analysis.md)
