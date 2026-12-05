# IMAP Trigger

Node **IMAP Trigger** melakukan polling pada kotak masuk email secara berkala dan memulai workflow satu kali untuk setiap pesan baru yang terdeteksi. Node ini merupakan node trigger tanpa input yang dirancang untuk otomatisasi email masuk seperti triase dukungan, pemantauan kotak surat bersama, dan kotak surat persetujuan.

## Ikhtisar

| Properti | Nilai |
|----------|-------|
| Input | 0 |
| Output | 1 |
| Output | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parameter

| Parameter | Tipe | Deskripsi |
|-----------|------|-----------|
| `credentialId` | UUID | Kredensial `imap` yang berisi server, login, kotak surat, dan pengaturan SSL |
| `pollIntervalMinutes` | Integer | Seberapa sering Heym memeriksa kotak surat untuk email baru |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. Menyimpan setiap lampiran ke Heym Drive milik pemilik workflow selama eksekusi. Nonaktif secara default |

## Panduan Penyiapan

### 1. Buat Kredensial `imap`

1. Buka **Settings → Credentials → New Credential**
2. Pilih tipe **IMAP Email Inbox**
3. Masukkan:
   - **IMAP Host** (misalnya `imap.gmail.com`)
   - **IMAP Port** (`993` untuk SSL/TLS pada sebagian besar penyedia)
   - **Username / Email**
   - **Password / App Password**
   - Opsional **Mailbox** (default: `INBOX`)
4. Biarkan **Use SSL / TLS** tetap aktif kecuali server email Anda secara eksplisit memerlukan IMAP non-SSL
5. Simpan kredensial

### 2. Tambahkan Node ke Workflow Anda

1. Seret **IMAP Trigger** ke kanvas
2. Pilih node untuk membuka panel Properties
3. Pilih kredensial `imap` Anda
4. Atur **Poll Interval (Minutes)** dengan nilai integer seperti `1`, `5`, atau `15`
5. Aktifkan **Download attachments to Drive** saat node berikutnya memerlukan file lampirannya, bukan hanya namanya

## Semantik Trigger

- Polling pertama menetapkan baseline dari isi kotak surat saat ini dan **tidak** memutar ulang email lama.
- Polling berikutnya memicu satu kali per pesan yang IMAP UID-nya lebih baru daripada kursor yang tersimpan.
- Jika `UIDVALIDITY` kotak surat berubah, Heym mengatur ulang kursor dan menetapkan baseline kembali untuk menghindari pemrosesan duplikat.
- Mengarahkan trigger ke kotak surat lain (credential, host, username, atau folder) menetapkan baseline baru sehingga pesan yang sudah ada di kotak surat tersebut tidak dijalankan.
- Setiap email baru memulai eksekusi workflow terpisah dengan `trigger_source = "imap"`.

## Field Output

Setelah node terpicu, node hilir dapat mengakses:

| Ekspresi | Deskripsi |
|------------|-------------|
| `$nodeLabel.email` | Payload email lengkap yang telah diurai |
| `$nodeLabel.email.subject` | Subjek yang telah didekode |
| `$nodeLabel.email.from` | Header `From` mentah |
| `$nodeLabel.email.fromAddresses` | Daftar pengirim yang telah diurai |
| `$nodeLabel.email.toAddresses` | Daftar penerima yang telah diurai |
| `$nodeLabel.email.ccAddresses` | Daftar CC yang telah diurai |
| `$nodeLabel.email.replyToAddresses` | Daftar reply-to yang telah diurai |
| `$nodeLabel.email.text` | Isi teks biasa |
| `$nodeLabel.email.html` | Isi HTML |
| `$nodeLabel.email.attachments` | Array metadata lampiran (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Objek header yang telah didekode |
| `$nodeLabel.email.uid` | IMAP UID untuk deduplikasi atau pencatatan log |
| `$nodeLabel.attachments` | Satu item per lampiran, sesuai urutan email (lihat di bawah) |
| `$nodeLabel.file_ids` | ID file Drive dari lampiran yang disimpan; `[]` saat tombol nonaktif |
| `$nodeLabel.triggered_at` | Timestamp ISO untuk eksekusi workflow |

## Lampiran di Heym Drive

Dengan **Download attachments to Drive** aktif, setiap lampiran disimpan ke [Drive](../tabs/drive-tab.md) milik pemilik workflow, dengan IMAP Trigger sebagai sumber. Setiap item di `$nodeLabel.attachments` memiliki:

| Field | Deskripsi |
|-------|-------------|
| `id` | ID file Drive, atau `null` saat file tidak disimpan |
| `filename` | Nama file lampiran |
| `content_type` | Tipe MIME, misalnya `application/pdf` |
| `size_bytes` | Ukuran dalam byte |
| `download_url` | Tautan unduhan Drive, atau `null` saat file tidak disimpan |
| `skipped_reason` | `null` untuk file yang disimpan, selain itu `too_large`, `too_many`, atau `unavailable` |

`$nodeLabel.file_ids` memiliki bentuk yang sama dengan `file_ids` node Slack. Letakkan di pesan pengguna node [Agent](./agent-node.md) dan agen akan membuka file dengan analisis file, atau teruskan ke node [Converter](./converter-node.md) atau [Drive](./drive-node.md).

Saat tombol nonaktif, `$nodeLabel.attachments` berisi metadata yang sama dengan `$nodeLabel.email.attachments` (`filename`, `content_type`, `size_bytes`), sehingga ekspresi yang membaca `attachments` berfungsi di kedua mode. `email.attachments` tidak pernah berubah.

**Batasan:**

- Lampiran yang lebih besar dari batas ukuran file Drive dilewati dengan `too_large`; sisanya tetap disimpan.
- Maksimal 10 lampiran per email disimpan. Sisanya dicantumkan dengan `too_many`.
- Heym mengambil ulang email saat eksekusi dimulai. Jika email dihapus atau dipindahkan, atau kotak masuk dibangun ulang (`UIDVALIDITY` berubah), tidak ada yang disimpan dan setiap item bernilai `unavailable`. Eksekusi berlanjut dengan teks email.
- Kesalahan penyimpanan, seperti disk penuh, membuat langkah gagal dan tidak meninggalkan file parsial.
- Email tetap belum dibaca: Heym membuka kotak masuk hanya untuk dibaca.
- Eksekusi ini tetap berada di [instans utama](../reference/cluster.md), tempat file Drive berada.

## Contoh Workflow

**Email dukungan masuk → ringkas → rutekan**

```
imapTrigger → llm → condition → slack / sendEmail
```

- Label **IMAP Trigger**: `supportInbox`
- Pesan pengguna **LLM**: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**: `$supportInbox.email.subject.lower().contains("urgent")`

**Kotak masuk faktur → membaca PDF → mencatatnya**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- Label **IMAP Trigger**: `invoiceInbox`, **Download attachments to Drive** aktif
- Pesan pengguna **Agent**: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** menyisipkan satu baris per faktur

## Catatan

- Banyak penyedia mewajibkan **kata sandi aplikasi** untuk akses IMAP, bukan kata sandi akun utama.
- Isi lampiran tidak pernah masuk ke input workflow atau riwayat eksekusi; hanya metadata. Aktifkan **Download attachments to Drive** untuk bekerja dengan file itu sendiri.
- Gambar sebaris dengan nama file, seperti logo tanda tangan, dihitung sebagai lampiran.
- Gunakan [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md), atau [DataTable](./datatable-node.md) di hilir untuk merutekan atau mencatat email baru.

## Terkait

- [Triggers](../reference/triggers.md) – Ikhtisar semua titik masuk workflow
- [Third-Party Integrations](../reference/integrations.md) – Penyiapan kredensial IMAP
- [Credentials Tab](../tabs/credentials-tab.md) – Menambahkan dan mengelola kredensial `imap`
- [Send Email](./send-email-node.md) – Membalas atau meneruskan pesan masuk
