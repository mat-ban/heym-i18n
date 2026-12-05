# Gmail Trigger

Node **Gmail Trigger** memantau kotak surat Gmail atau Google Workspace melalui Gmail API dan memulai workflow satu kali untuk setiap email baru. Node ini melakukan semua yang dilakukan [IMAP Trigger](./imap-trigger-node.md), dengan output `email` yang sama, dan menambahkan hal-hal yang hanya dimiliki Gmail: tab kotak masuk (Utama, Promosi, dan lainnya), label, alias, serta tindakan yang dilakukan Heym pada email setelah run-nya dimulai, seperti menandainya sebagai telah dibaca.

## Ikhtisar

| Properti | Nilai |
|----------|-------|
| Input | 0 |
| Output | 1 |
| Output | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parameter

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `credentialId` | UUID | Kredensial `gmail` (Google OAuth) |
| `pollIntervalMinutes` | Integer | Seberapa sering Heym memeriksa kotak surat. Minimum dan default `1` |
| `gmailMailbox` | String | Email mana yang memulai run. Lihat [Kotak Surat](#mailboxes). Default `inbox` |
| `gmailLabelId` | String | ID label Gmail saat `gmailMailbox` bernilai `label`. `gmailLabelName` menyimpan nama tampilannya |
| `gmailAliases` | String[] | Hanya email yang dikirim atau dikirimkan ke salah satu alamat ini yang memulai run. Kosong berarti alamat apa pun |
| `gmailAfterAction` | String | Apa yang dilakukan Heym pada email setelah run-nya dimulai. Lihat [Setelah run dimulai](#after-the-run-starts). Default `none` |
| `gmailDownloadAttachments` | Boolean | **Unduh lampiran ke Drive**. Menyimpan setiap lampiran ke Heym Drive milik pemilik workflow selama run. Nonaktif secara default |

Field ini menyimpan nilai biasa, bukan ekspresi: poller membacanya sebelum run mana pun ada.

## Panduan Penyiapan

### 1. Buat Kredensial `gmail`

1. Di [Google Cloud Console](https://console.cloud.google.com), aktifkan **Gmail API**.
2. Konfigurasikan layar persetujuan OAuth dan buat klien OAuth **Aplikasi Web**. Tambahkan akun Google Anda sebagai pengguna uji jika aplikasi dalam mode pengujian.
3. Daftarkan `https://your-heym-domain/api/credentials/gmail/oauth/callback` sebagai URI pengalihan resmi. Untuk pengembangan lokal, gunakan asal Heym browser Anda dengan jalur yang sama.
4. Buka **Dashboard → Credentials → Baru → Gmail (OAuth2)**, masukkan nama, Client ID, dan Client Secret, lalu klik **Hubungkan** dan masuk dengan akun Gmail yang akan dipantau.
5. Izinkan Heym membaca, mengirim, dan mengatur email Anda (`gmail.modify`). Kredensial kemudian menampilkan alamat yang terhubung.

Token dienkripsi dalam penyimpanan dan diperbarui secara otomatis. `gmail.modify` memungkinkan Heym membaca email, mengubah label, dan memindahkan email ke Sampah, serta memungkinkan [Kirim Gmail](./gmail-send-node.md) mengirim dari akun. Izin ini tidak dapat menghapus email secara permanen.

### 2. Tambahkan Node ke Workflow Anda

1. Seret **Gmail Trigger** ke kanvas dan pilih kredensial `gmail` Anda.
2. Pilih **Kotak Surat**. Untuk **Sebuah label…**, pilih salah satu label akun dari daftar.
3. Secara opsional, cantumkan alamat di bawah **Hanya email yang dikirim ke**. Alamat milik akun (alamat utama dan alias **Kirim email sebagai**) muncul sebagai chip yang dapat Anda klik.
4. Pilih apa yang terjadi **Setelah run dimulai**, dan aktifkan **Unduh lampiran ke Drive** saat node berikutnya membutuhkan file tersebut.

## Kotak Surat

| `gmailMailbox` | Memulai run untuk |
|----------------|------------------|
| `inbox` | Setiap email di kotak masuk, apa pun tabnya |
| `primary` | Email kotak masuk di tab **Utama**, yaitu yang tidak ada di Sosial, Promosi, Pembaruan, atau Forum |
| `social`, `promotions`, `updates`, `forums` | Email kotak masuk di tab tersebut |
| `important` | Email yang ditandai Gmail sebagai penting |
| `starred` | Email yang Anda beri bintang |
| `sent` | Email yang dikirim akun |
| `all` | Semua email yang diterima, termasuk yang diarsipkan (misalnya email yang dilewati filter Gmail dari kotak masuk). Email yang dikirim akun sendiri tidak disertakan |
| `label` | Email dengan label yang dipilih |

Run dimulai saat email tiba di kotak surat, dan juga saat email dipindahkan atau diberi label ke sana nanti: memberi bintang pada email memulai run `starred`, dan filter Gmail yang menerapkan label memulai run `label`. Email yang keluar dari kotak surat lalu kembali memulai run baru, seperti pesan yang dipindahkan kembali ke folder IMAP. Draf, Spam, dan Sampah tidak pernah memulai run.

## Alias

Dengan alamat di **Hanya email yang dikirim ke** (`gmailAliases`), email hanya memulai run saat salah satu alamat tersebut ada di antara alamat `To`, `Cc`, `Delivered-To`, `X-Original-To`, atau `X-Forwarded-To` miliknya. Pencocokan mengabaikan huruf besar/kecil, dan untuk alamat `gmail.com` juga mengabaikan titik yang diabaikan Gmail, sehingga `jane.doe@gmail.com` cocok dengan `janedoe@gmail.com`.

Gunakan untuk:

- alias **Kirim email sebagai** atau alias Google Workspace, seperti `sales@example.com`,
- alamat plus seperti `me+invoices@gmail.com`. Alamat plus hanya cocok dengan dirinya sendiri: `me@gmail.com` tidak cocok dengan email yang dikirim ke `me+invoices@gmail.com`, dan sebaliknya.

## Setelah run dimulai

| `gmailAfterAction` | Efek di Gmail |
|--------------------|-----------------|
| `none` | Tidak ada. Email tetap seperti apa adanya (default) |
| `markRead` | Menandai email sebagai telah dibaca |
| `archive` | Menghapusnya dari kotak masuk |
| `markReadAndArchive` | Keduanya |
| `trash` | Memindahkannya ke Sampah, tempat Gmail menyimpannya selama 30 hari |

Heym menerapkan tindakan setelah run email dimulai, apa pun hasil run-nya, juga saat run menunggu tinjauan manusia atau berjalan di [instance](../reference/cluster.md) lain. Jika run sama sekali tidak dapat dimulai, email dibiarkan. Tindakan yang ditolak Gmail dicatat dan email berikutnya tetap diproses. Heym tidak pernah menghapus email secara permanen.

Trigger yang tindakannya memindahkan email keluar dari kotak surat (arsip, Sampah) dapat membuat Gmail Trigger lain pada kotak surat yang sama melewatkannya jika trigger itu melakukan poll lebih lambat. Berikan trigger yang sama kepada workflow semacam itu, atau gunakan `markRead` sebagai gantinya.

## Semantik Trigger

- Poll pertama mencatat posisi kotak surat dan **tidak** memutar ulang email lama.
- Setiap email baru memulai run terpisah dengan `trigger_source = "gmail"`, paling banyak sekali, juga pada instalasi multi-worker dan multi-instance.
- Satu poll menjalankan paling banyak 50 email; sisanya berjalan pada poll berikutnya.
- Saat kredensial dihubungkan ulang ke akun Google lain, atau Gmail tidak lagi menyimpan riwayat kotak surat sejak poll terakhir (setelah sekitar satu minggu nonaktif), trigger mencatat posisi kotak surat lagi tanpa memulai run.
- Menonaktifkan lalu mengaktifkan kembali trigger memulai dari kotak surat sebagaimana adanya saat itu.

## Field Output

Payload `email` memiliki field yang sama dengan [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), tanpa `uid` IMAP, ditambah:

| Ekspresi | Deskripsi |
|------------|-------------|
| `$nodeLabel.email.id` | ID pesan Gmail |
| `$nodeLabel.email.threadId` | ID thread Gmail |
| `$nodeLabel.email.labelIds` | Label Gmail pesan, misalnya `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | Pratinjau singkat Gmail untuk isi email |
| `$nodeLabel.attachments` | Satu item per lampiran, sesuai urutan email |
| `$nodeLabel.file_ids` | ID file Drive dari lampiran yang disimpan; `[]` saat toggle nonaktif |
| `$nodeLabel.triggered_at` | Timestamp ISO untuk eksekusi workflow |

## Lampiran di Heym Drive

**Unduh lampiran ke Drive** bekerja seperti pada [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): field item `attachments` dan nilai `skipped_reason` yang sama, paling banyak 10 lampiran per email, masing-masing dalam batas ukuran file Drive. Heym mengambil ulang email berdasarkan id Gmail-nya selama run, sehingga email yang dipindahkan ke Sampah oleh tindakan setelah run tetap dapat dibaca. Run ini tetap berada di [instance utama](../reference/cluster.md), tempat file Drive berada.

## Contoh Workflow

**Kotak masuk Utama → ringkas → tandai telah dibaca**

```
gmailTrigger → llm → slack
```

- Label **Gmail Trigger** `supportGmail`, Kotak Surat **Tab Utama**, Setelah run dimulai **Tandai sebagai telah dibaca**
- Pesan pengguna **LLM**: `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**Label faktur → baca PDF → arsipkan**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- Label **Gmail Trigger** `invoiceGmail`, Kotak Surat **Sebuah label…** `Invoices`, **Tandai sebagai telah dibaca dan arsipkan**
- Pesan pengguna **Agent**: `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## Catatan

- Gunakan [IMAP Trigger](./imap-trigger-node.md) untuk penyedia email selain Gmail.
- Isi lampiran tidak pernah masuk ke input workflow atau riwayat eksekusi; hanya metadata yang masuk.
- Workflow yang memantau `sent` dan juga mengirim email melalui akun yang sama akan memulai dirinya sendiri lagi. Filter berdasarkan penerima atau subjek terlebih dahulu.

## Terkait

- [Trigger](../reference/triggers.md): setiap titik masuk workflow
- [Integrasi Pihak Ketiga](../reference/integrations.md#gmail-oauth2): penyiapan kredensial Gmail
- [Berbagi Kredensial](../reference/credentials-sharing.md#gmail-mailbox-access): apa yang memungkinkan saat kredensial Gmail dibagikan
- [Kirim Gmail](./gmail-send-node.md): balas dari akun Gmail yang sama
- [Kirim Email](./send-email-node.md): balas atau teruskan email masuk melalui SMTP
