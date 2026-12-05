# Kirim Gmail

Node **Kirim Gmail** mengirim email dari akun Gmail atau Google Workspace melalui Gmail API, menggunakan kredensial `gmail` yang sama dengan [Gmail Trigger](./gmail-trigger-node.md). Node ini memiliki setiap field dari node [Kirim Email](./send-email-node.md) (To, Cc, Bcc, Subject, Body, dan lampiran Drive), dan tidak ada App Password atau server SMTP yang perlu disiapkan. Email yang terkirim muncul di **Terkirim** pada akun.

## Ikhtisar

| Properti | Nilai |
|----------|-------|
| Input | 1 |
| Output | 1 |
| Output | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## Parameter

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `credentialId` | UUID | Kredensial `gmail` (Google OAuth) |
| `fromAddress` | expression | Opsional. Salah satu alamat **Kirim email sebagai** milik akun. Jika kosong, email dikirim sebagai akun tersebut, dengan nama yang ditampilkan Gmail untuk akun itu |
| `to` | expression | Penerima. Pisahkan dengan koma untuk beberapa penerima; nama dalam tanda kutip seperti `"Doe, John" <john@example.com>` dihitung sebagai satu penerima |
| `cc` | expression | Penerima carbon-copy |
| `bcc` | expression | Penerima blind carbon-copy. Disembunyikan dari penerima lain |
| `subject` | expression | Subjek email |
| `emailBody` | expression | Isi email. Isi dengan tag HTML seperti `<p>`, `<div>`, `<table>`, atau `<br>` dikirim sebagai HTML dengan alternatif teks biasa |
| `attachments` | expression | ID file [Drive](./drive-node.md) yang dipisahkan koma untuk dilampirkan. Hanya file yang dimiliki oleh pemilik workflow atau yang dibagikan ke salah satu timnya yang dapat dilampirkan |

Subjek atau isi yang kosong tetap kosong. Setiap field teks menerima ekspresi `$`, dan masing-masing dapat diserahkan kepada [Agent](./agent-node.md) saat node dilampirkan sebagai alat.

## Panduan Penyiapan

1. Buat kredensial `gmail` seperti dijelaskan di [penyiapan Gmail Trigger](./gmail-trigger-node.md#setup-guide). Kredensial yang sama membaca dan mengirim email: `gmail.modify` mencakup keduanya, sehingga kredensial yang sudah menjalankan Gmail Trigger dapat mengirim tanpa menghubungkan ulang.
2. Seret **Kirim Gmail** ke kanvas dan pilih kredensial.
3. Biarkan **From** kosong untuk mengirim sebagai akun, atau klik salah satu alamat akun yang ditampilkan di bawahnya. Daftar tersebut berisi alamat utama dan alias **Kirim email sebagai** yang disiapkan di pengaturan Gmail.
4. Isi **To**, **Subject**, dan **Body**, serta opsional **Cc**, **Bcc**, dan **Attachments**.

## Alamat Pengirim

Gmail hanya mengirim sebagai alamat yang dimiliki akun: alamat utamanya atau alias **Kirim email sebagai** yang terverifikasi. Saat **From** menunjuk alamat lain, node gagal dengan error yang jelas sebelum apa pun dikirim, alih-alih Gmail diam-diam mengirim dari alamat utama.

## Contoh

Balas email yang memulai run dengan label `supportGmail` dari Gmail Trigger:

```json
{
  "type": "gmailSend",
  "data": {
    "label": "replyByGmail",
    "credentialId": "gmail-credential-uuid",
    "fromAddress": "support@example.com",
    "to": "$supportGmail.email.fromAddresses[0].email",
    "subject": "Re: $supportGmail.email.subject",
    "emailBody": "<p>Hi,</p><p>$draftReply.text</p>",
    "attachments": "$drive.id"
  }
}
```

## Catatan

- Gmail menerima pesan hingga 35 MB, termasuk lampiran.
- `message_id` dan `thread_id` adalah id Gmail untuk email yang terkirim, untuk node berikutnya yang memberi label atau mencarinya.
- Run dengan lampiran berjalan di instance utama sebuah cluster, tempat file Drive disimpan. Tanpa lampiran, run dapat berjalan di instance mana pun.
- Gunakan [Kirim Email](./send-email-node.md) untuk penyedia email lain.

## Terkait

- [Gmail Trigger](./gmail-trigger-node.md): mulai workflow saat ada email Gmail baru
- [Kirim Outlook](./outlook-send-node.md): node yang sama untuk Outlook dan Microsoft 365
- [Kirim Email](./send-email-node.md): kirim melalui server SMTP apa pun
- [Integrasi Pihak Ketiga](../reference/integrations.md#gmail-oauth2): penyiapan kredensial Gmail
- [Berbagi Kredensial](../reference/credentials-sharing.md#gmail-mailbox-access): apa yang memungkinkan saat kredensial Gmail dibagikan
