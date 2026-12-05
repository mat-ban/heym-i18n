# Kirim Outlook

Node **Kirim Outlook** mengirim email dari kotak surat Outlook.com atau Microsoft 365 (kerja atau sekolah) melalui Microsoft Graph. Node ini memiliki setiap field dari node [Kirim Email](./send-email-node.md) (To, Cc, Bcc, Subject, Body, dan lampiran Drive) dan menggunakan kredensial `outlook` yang sama dengan [Outlook Trigger](./outlook-trigger-node.md). Microsoft menghentikan proses masuk dengan kata sandi untuk SMTP, sehingga ini adalah cara mengirim dari kotak surat Microsoft. Email yang terkirim muncul di **Item Terkirim** pada kotak surat.

## Ikhtisar

| Properti | Nilai |
|----------|-------|
| Input | 1 |
| Output | 1 |
| Output | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## Parameter

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `credentialId` | UUID | Kredensial `outlook` (Microsoft OAuth) |
| `fromAddress` | expression | Opsional. Alamat lain untuk mengirim: alias akun atau kotak surat bersama yang boleh dikirimi atas namanya. Jika kosong, email dikirim sebagai akun yang masuk |
| `to` | expression | Penerima. Pisahkan dengan koma untuk beberapa penerima; nama dalam tanda kutip seperti `"Doe, John" <john@example.com>` dihitung sebagai satu penerima |
| `cc` | expression | Penerima carbon-copy |
| `bcc` | expression | Penerima blind carbon-copy. Disembunyikan dari penerima lain |
| `subject` | expression | Subjek email |
| `emailBody` | expression | Isi email. Isi dengan tag HTML seperti `<p>`, `<div>`, `<table>`, atau `<br>` dikirim sebagai HTML, selain itu sebagai teks |
| `attachments` | expression | ID file [Drive](./drive-node.md) yang dipisahkan koma untuk dilampirkan. Hanya file yang dimiliki oleh pemilik workflow atau yang dibagikan ke salah satu timnya yang dapat dilampirkan |

Subjek atau isi yang kosong tetap kosong. Setiap field teks menerima ekspresi `$`, dan masing-masing dapat diserahkan kepada [Agent](./agent-node.md) saat node dilampirkan sebagai alat.

## Panduan Penyiapan

1. Buat kredensial `outlook` seperti dijelaskan di [penyiapan Outlook Trigger](./outlook-trigger-node.md#setup-guide). Pengiriman memerlukan izin delegated Microsoft Graph `Mail.Send` di samping `Mail.ReadWrite`, `User.Read`, dan `offline_access`.
2. Seret **Kirim Outlook** ke kanvas dan pilih kredensial.
3. Biarkan **From** kosong untuk mengirim sebagai akun, atau masukkan alamat lain. Alamat milik akun ditampilkan di bawah field.
4. Isi **To**, **Subject**, dan **Body**, serta opsional **Cc**, **Bcc**, dan **Attachments**.

### Kredensial yang terhubung sebelum Kirim Outlook

Kredensial Outlook yang terhubung sebelum node ini ada hanya diberi `Mail.ReadWrite`, yang tidak dapat mengirim. Trigger-nya tetap berfungsi. Untuk mengirim dengannya, tambahkan `Mail.Send` ke izin API aplikasi, lalu buka kredensial di **Credentials** dan klik **Hubungkan** lagi. Sampai saat itu, node menampilkan pengingat di bawah kredensial dan run gagal sebelum mengirim.

### Exchange Server (on-premises)

Kredensial `outlook` yang masuk ke Exchange Server milik organisasi sendiri mengirim melalui Exchange Web Services dan menyimpan salinan di Item Terkirim. Tidak ada izin `Mail.Send` atau koneksi ulang yang terlibat; lihat [masuk Exchange Server](../reference/integrations.md#exchange-server-on-premises).

## Alamat Pengirim

Exchange yang memutuskan siapa boleh mengirim sebagai alamat mana. Mengirim dari alias berfungsi saat organisasi mengizinkannya, dan mengirim dari kotak surat bersama memerlukan izin **Kirim Sebagai** pada kotak surat tersebut. Saat Microsoft menolak alamat From, node gagal dengan alasan dari Microsoft.

## Contoh

```json
{
  "type": "outlookSend",
  "data": {
    "label": "sendQuote",
    "credentialId": "outlook-credential-uuid",
    "to": "$crmLookup.body.contact_email",
    "cc": "sales@contoso.com",
    "subject": "Your quote $crmLookup.body.quote_number",
    "emailBody": "Hello $crmLookup.body.contact_name,\n\nYour quote is attached.\n\nBest regards",
    "attachments": "$quotePdf.id"
  }
}
```

## Catatan

- Lampiran besar (3 MB dan lebih) diunggah dalam bagian-bagian, sehingga pesan dapat sebesar yang diizinkan kotak surat (default 35 MB di Microsoft 365).
- Run dengan lampiran berjalan di instance utama sebuah cluster, tempat file Drive disimpan. Tanpa lampiran, run dapat berjalan di instance mana pun.
- Gunakan [Kirim Email](./send-email-node.md) untuk penyedia email lain.

## Terkait

- [Outlook Trigger](./outlook-trigger-node.md): mulai workflow saat ada email Outlook baru
- [Kirim Gmail](./gmail-send-node.md): node yang sama untuk Gmail
- [Kirim Email](./send-email-node.md): kirim melalui server SMTP apa pun
- [Integrasi Pihak Ketiga](../reference/integrations.md#outlook-mail-oauth2): penyiapan kredensial Outlook
- [Berbagi Kredensial](../reference/credentials-sharing.md#outlook-mailbox-access): apa yang memungkinkan saat kredensial Outlook dibagikan
