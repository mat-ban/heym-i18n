# Outlook Trigger

Node **Outlook Trigger** memantau kotak surat Outlook.com atau Microsoft 365 (kerja atau sekolah) melalui Microsoft Graph dan memulai workflow satu kali untuk setiap email baru. Node ini melakukan semua yang dilakukan [IMAP Trigger](./imap-trigger-node.md), dengan output `email` yang sama, dan menambahkan hal-hal yang dimiliki Outlook: kotak masuk Fokus dan Lainnya, folder email, email yang ditandai, alias, serta tindakan yang dilakukan Heym pada email setelah run-nya dimulai, seperti menandainya sebagai telah dibaca.

## Ikhtisar

| Properti | Nilai |
|----------|-------|
| Input | 0 |
| Output | 1 |
| Output | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parameter

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `credentialId` | UUID | Kredensial `outlook` (Microsoft OAuth) |
| `pollIntervalMinutes` | Integer | Seberapa sering Heym memeriksa kotak surat. Minimum dan default `1` |
| `outlookMailbox` | String | Email mana yang memulai run. Lihat [Kotak Surat](#mailboxes). Default `inbox` |
| `outlookFolderId` | String | ID folder email saat `outlookMailbox` bernilai `folder`. `outlookFolderName` menyimpan jalurnya, seperti `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Hanya email yang ditandai**. Hanya email yang ditandai di kotak surat yang memulai run. Lihat [Email yang ditandai](#flagged-email). Nonaktif secara default |
| `outlookAliases` | String[] | Hanya email yang dikirim atau dikirimkan ke salah satu alamat ini yang memulai run. Kosong berarti alamat apa pun |
| `outlookAfterAction` | String | Apa yang dilakukan Heym pada email setelah run-nya dimulai. Lihat [Setelah run dimulai](#after-the-run-starts). Default `none` |
| `outlookDownloadAttachments` | Boolean | **Unduh lampiran ke Drive**. Menyimpan setiap lampiran ke Heym Drive milik pemilik workflow selama run. Nonaktif secara default |

Field ini menyimpan nilai biasa, bukan ekspresi: poller membacanya sebelum run mana pun ada.

## Panduan Penyiapan

### 1. Buat Kredensial `outlook`

1. Di [Microsoft Entra admin center](https://entra.microsoft.com), buka **App registrations → New registration**. Di bawah **Supported account types**, pilih akun yang harus terhubung: organisasi mana pun plus akun Microsoft pribadi, atau hanya organisasi Anda.
2. Tambahkan URI pengalihan **Web**: `https://your-heym-domain/api/credentials/outlook/oauth/callback`. Untuk pengembangan lokal, gunakan asal Heym browser Anda dengan jalur yang sama.
3. Di bawah **API permissions**, tambahkan izin delegated Microsoft Graph `Mail.ReadWrite`, `Mail.Send`, `User.Read`, dan `offline_access`. Jika organisasi Anda tidak mengizinkan pengguna menyetujui aplikasi, administrator mengklik **Grant admin consent**.
4. Di bawah **Certificates & secrets**, buat client secret dan salin **Value**-nya.
5. Buka **Dashboard → Credentials → Baru → Outlook Mail (OAuth2)**, masukkan nama, **Application (client) ID**, client secret, dan **Tenant**, lalu klik **Hubungkan** dan masuk dengan kotak surat yang akan dipantau.

| Tenant | Siapa yang dapat terhubung |
|--------|-----------------|
| `common` (default) | Akun Microsoft kerja, sekolah, dan pribadi |
| `organizations` | Akun kerja atau sekolah mana pun |
| `consumers` | Hanya akun Outlook.com, Hotmail, dan Live |
| ID tenant atau domain, seperti `contoso.com` | Akun dari satu organisasi tersebut |

Token dienkripsi dalam penyimpanan dan diperbarui secara otomatis. `Mail.ReadWrite` memungkinkan Heym membaca email, menandainya sebagai telah dibaca, dan memindahkannya antar folder, sedangkan `Mail.Send` memungkinkan [Kirim Outlook](./outlook-send-node.md) mengirim dari kotak surat. Heym tidak pernah menghapus email secara permanen. Kredensial menampilkan alamat yang terhubung setelah terhubung.

### 2. Tambahkan Node ke Workflow Anda

1. Seret **Outlook Trigger** ke kanvas dan pilih kredensial `outlook` Anda.
2. Pilih **Kotak Surat**. Untuk **Sebuah folder…**, pilih salah satu folder akun dari daftar; folder bertingkat menampilkan jalurnya.
3. Aktifkan **Hanya email yang ditandai** agar run hanya dimulai untuk email yang Anda tandai.
4. Secara opsional, cantumkan alamat di bawah **Hanya email yang dikirim ke**. Alamat milik akun (alamat utama dan aliasnya) muncul sebagai chip yang dapat Anda klik.
5. Pilih apa yang terjadi **Setelah run dimulai**, dan aktifkan **Unduh lampiran ke Drive** saat node berikutnya membutuhkan file tersebut.

### Exchange Server (on-premises)

Untuk organisasi yang menjalankan Exchange Server sendiri alih-alih Microsoft 365, pilih **Masuk dengan → Exchange Server (on-premises)** pada kredensial `outlook` dan masukkan alamat email serta kata sandi Windows; nama pengguna (kosong berarti masuk dengan alamat email) dan server bersifat opsional. Heym membaca kotak surat melalui Exchange Web Services; lihat [masuk Exchange Server](../reference/integrations.md#exchange-server-on-premises). Semua kotak surat berfungsi kecuali **Fokus** dan **Lainnya**, yang tidak dimiliki Exchange Server. Jika Exchange menolak kata sandi, trigger berhenti melakukan poll hingga kredensial diperbarui.

## Kotak Surat

| `outlookMailbox` | Memulai run untuk |
|------------------|------------------|
| `inbox` | Setiap email yang diterima di kotak masuk |
| `focused` | Email kotak masuk di **Fokus** |
| `other` | Email kotak masuk di **Lainnya** |
| `important` | Email yang ditandai penting tinggi, di folder mana pun yang menerima email |
| `sent` | Email yang dikirim akun (Item Terkirim) |
| `all` | Semua email yang diterima, termasuk yang diarsipkan dan difilekan. Item Terkirim, Draf, Item Terhapus, Email Sampah, dan Kotak Keluar tidak disertakan |
| `folder` | Email di folder yang dipilih, misalnya folder tempat aturan Outlook memfilekan email |

Run dimulai saat email diterima ke kotak surat. Email yang difilekan aturan Outlook ke sebuah folder dihitung untuk folder tersebut. Memindahkan email lama ke folder secara manual tidak memulai run; gunakan **Hanya email yang ditandai** saat Anda ingin memilih email lama sendiri.

## Email yang ditandai

Dengan **Hanya email yang ditandai** (`outlookFlaggedOnly`) aktif, hanya email yang ditandai di kotak surat yang dipilih yang memulai run:

- Menandai email memulai run-nya pada poll berikutnya, berapa pun usia email tersebut.
- Email yang tiba dalam keadaan sudah ditandai (misalnya oleh aturan) juga memulai run.
- Email yang ditandai sebelum trigger diaktifkan tidak memulai run.
- Menghapus tanda email lalu menandainya lagi memulai run lain. Menandai tanda sebagai selesai dihitung sebagai menghapus tanda.

Ini bergabung dengan setiap kotak surat: **Kotak Masuk** plus **Hanya email yang ditandai** bereaksi terhadap tanda di kotak masuk, **Semua email** terhadap tanda di mana pun. Trigger mengikuti hingga 1.000 email yang ditandai per kotak surat.

## Alias

Dengan alamat di **Hanya email yang dikirim ke** (`outlookAliases`), email hanya memulai run saat salah satu alamat tersebut ada di antara alamat `To`, `Cc`, `Delivered-To`, `X-Original-To`, atau `X-Forwarded-To` miliknya. Pencocokan mengabaikan huruf besar/kecil.

Gunakan untuk:

- alias Microsoft 365 (alamat tambahan kotak surat), seperti `sales@contoso.com`,
- alamat plus seperti `me+invoices@contoso.com`. Alamat plus hanya cocok dengan dirinya sendiri.

## Setelah run dimulai

| `outlookAfterAction` | Efek di Outlook |
|----------------------|-------------------|
| `none` | Tidak ada. Email tetap seperti apa adanya (default) |
| `markRead` | Menandai email sebagai telah dibaca |
| `archive` | Memindahkannya ke folder Arsip |
| `markReadAndArchive` | Keduanya |
| `delete` | Memindahkannya ke Item Terhapus, tempatnya tetap dapat dipulihkan |

Heym menerapkan tindakan setelah run email dimulai, apa pun hasil run-nya, juga saat run menunggu tinjauan manusia atau berjalan di [instance](../reference/cluster.md) lain. Jika run sama sekali tidak dapat dimulai, email dibiarkan. Tindakan yang ditolak Outlook (misalnya **Arsip** pada kotak surat tanpa folder Arsip) dicatat dan email berikutnya tetap diproses. Heym tidak pernah menghapus email secara permanen.

## Semantik Trigger

- Poll pertama mencatat posisi kotak surat dan **tidak** memutar ulang email lama.
- Setiap email baru memulai run terpisah dengan `trigger_source = "outlook"`, paling banyak sekali, juga pada instalasi multi-worker dan multi-instance.
- Email yang muncul di kotak surat hingga 10 menit setelah diterima tetap memulai run-nya.
- Satu poll menjalankan paling banyak 50 email; sisanya berjalan pada poll berikutnya.
- Mengubah akun, kotak surat, folder, atau **Hanya email yang ditandai** mencatat posisi kotak surat lagi tanpa memulai run.
- Menonaktifkan lalu mengaktifkan kembali trigger memulai dari kotak surat sebagaimana adanya saat itu.

## Field Output

Payload `email` memiliki field yang sama dengan [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), tanpa `uid` IMAP, ditambah:

| Ekspresi | Deskripsi |
|------------|-------------|
| `$nodeLabel.email.id` | ID pesan Outlook (tetap sama saat email berpindah antar folder) |
| `$nodeLabel.email.conversationId` | ID percakapan Outlook |
| `$nodeLabel.email.folderId` | ID folder tempat email berada |
| `$nodeLabel.email.categories` | Kategori Outlook email, misalnya `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal`, atau `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` atau `other` |
| `$nodeLabel.email.flagged` | Apakah email ditandai |
| `$nodeLabel.email.isRead` | Apakah email telah dibaca saat poll melihatnya |
| `$nodeLabel.email.webLink` | Tautan yang membuka email di Outlook di web |
| `$nodeLabel.email.snippet` | Pratinjau singkat Outlook untuk isi email |
| `$nodeLabel.attachments` | Satu item per lampiran, sesuai urutan email |
| `$nodeLabel.file_ids` | ID file Drive dari lampiran yang disimpan; `[]` saat toggle nonaktif |
| `$nodeLabel.triggered_at` | Timestamp ISO untuk eksekusi workflow |

## Lampiran di Heym Drive

**Unduh lampiran ke Drive** bekerja seperti pada [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): field item `attachments` dan nilai `skipped_reason` yang sama, paling banyak 10 lampiran per email, masing-masing dalam batas ukuran file Drive. Heym mengambil ulang email berdasarkan id Outlook-nya selama run, sehingga email yang dipindahkan ke Arsip atau Item Terhapus oleh tindakan setelah run tetap dapat dibaca. Run ini tetap berada di [instance utama](../reference/cluster.md), tempat file Drive berada.

## Contoh Workflow

**Kotak masuk Fokus → ringkas → tandai telah dibaca**

```
outlookTrigger → llm → slack
```

- Label **Outlook Trigger** `supportOutlook`, Kotak Surat **Kotak Masuk Fokus**, Setelah run dimulai **Tandai sebagai telah dibaca**
- Pesan pengguna **LLM**: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**Tandai email → buat tugas tindak lanjut**

```
outlookTrigger (Flagged email only) → agent → linear
```

- Label **Outlook Trigger** `flaggedOutlook`, Kotak Surat **Kotak Masuk**, **Hanya email yang ditandai** aktif
- Pesan pengguna **Agent**: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Folder faktur → baca PDF → arsipkan**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- Label **Outlook Trigger** `invoiceOutlook`, Kotak Surat **Sebuah folder…** `Inbox / Invoices`, **Tandai sebagai telah dibaca dan pindahkan ke Arsip**
- Pesan pengguna **Agent**: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Catatan

- Gunakan [Gmail Trigger](./gmail-trigger-node.md) untuk Gmail dan [IMAP Trigger](./imap-trigger-node.md) untuk penyedia email lain. Microsoft 365 tidak lagi menerima kata sandi melalui IMAP, jadi utamakan node ini untuk kotak surat Outlook.
- Trigger membaca kotak surat milik pengguna yang masuk itu sendiri.
- Isi lampiran tidak pernah masuk ke input workflow atau riwayat eksekusi; hanya metadata yang masuk.
- Workflow yang memantau `sent` dan juga mengirim email melalui akun yang sama akan memulai dirinya sendiri lagi. Filter berdasarkan penerima atau subjek terlebih dahulu.

## Terkait

- [Trigger](../reference/triggers.md): setiap titik masuk workflow
- [Integrasi Pihak Ketiga](../reference/integrations.md#outlook-mail-oauth2): penyiapan kredensial Outlook
- [Berbagi Kredensial](../reference/credentials-sharing.md#outlook-mailbox-access): apa yang memungkinkan saat kredensial Outlook dibagikan
- [Kirim Outlook](./outlook-send-node.md): balas dari kotak surat Outlook yang sama
- [Kirim Email](./send-email-node.md): balas atau teruskan email masuk melalui SMTP
