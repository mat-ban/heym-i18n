# Kalender Outlook

Temukan waktu yang tersedia di kalender Outlook.com atau Microsoft 365 dan buat, perbarui, atau hapus undangan rapat dengan tautan Microsoft Teams, email peserta, dan waktu yang dipilih. Akun Microsoft yang terhubung memiliki acara tersebut; peserta menerima undangan Outlook melalui email. Ini berfungsi untuk akun pribadi Outlook.com, Hotmail, dan Live serta untuk kalender kerja atau sekolah di Microsoft 365 (Exchange Online).

## Hubungkan akun Anda

1. Di [Microsoft Entra admin center](https://entra.microsoft.com), buka **App registrations** dan pilih aplikasi yang Anda gunakan untuk [Outlook Mail](outlook-trigger-node.md), atau buat pendaftaran baru. Pilih jenis akun yang didukung sesuai dengan siapa yang akan terhubung.
2. Tambahkan URI pengalihan **Web** `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback`. Untuk pengembangan lokal, gunakan asal Heym browser Anda dengan jalur yang sama.
3. Di bawah **API permissions**, tambahkan izin delegated Microsoft Graph `Calendars.ReadWrite`, `User.Read`, dan `offline_access`. Berikan admin consent saat organisasi Anda mengharuskannya.
4. Di bawah **Certificates & secrets**, buat client secret dan salin **Value**-nya.
5. Buka **Dashboard → Credentials → Baru → Outlook Calendar (OAuth2)**, masukkan nama, Application (client) ID, client secret, dan tenant, lalu klik **Hubungkan** dan masuk dengan akun kalender tersebut. Pilih kredensial ini pada node.

**Tenant** secara default adalah `common`, yang menerima akun kerja, sekolah, dan pribadi. Masukkan `organizations`, `consumers`, atau ID tenant atau domain organisasi Anda (misalnya `contoso.com`) untuk mempersempit siapa yang dapat terhubung. Token dienkripsi dalam penyimpanan dan diperbarui secara otomatis. Ini adalah kredensial terpisah dari Outlook Mail, sehingga workflow kalender tidak pernah mendapat akses ke kotak surat.

## Operasi

| Operasi | Perilaku | Field wajib |
| --- | --- | --- |
| `read` | Mengembalikan interval tersedia dan sibuk untuk sebuah kalender | Kredensial |
| `create` | Membuat acara berjadwal, menambahkan rapat Teams, dan mengirim undangan melalui email | Judul, waktu mulai, waktu selesai |
| `update` | Menambal field acara yang diberikan dan memberi tahu tamu | ID acara dan setidaknya satu field yang diubah |
| `delete` | Menghapus acara dan memberi tahu tamu tentang pembatalan | ID acara |

## Konfigurasi

Field teks di bawah ini menerima ekspresi. Semua field, termasuk kedua kotak centang, dapat diisi oleh Agent saat node ini dilampirkan sebagai alat.

| Field | Default | Tujuan |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`, alamat yang terhubung, salah satu nama kalender Anda (seperti `Work`) atau ID kalender. Untuk `read`, juga alamat email orang lain |
| `ocTimeZone` | `UTC` | Zona IANA, seperti `Europe/Berlin`, yang digunakan untuk tanggal lokal dan waktu respons |
| `ocStartDate` | Waktu saat ini | Awal rentang baca, sebagai tanggal atau datetime ISO |
| `ocEndDate` | Hari pertama bulan berikutnya pukul tengah malam | Akhir rentang baca yang eksklusif; rentang maksimum adalah 60 hari kalender |
| `ocIncludeBusyDetails` | `false` | Hanya read: ikut menyertakan judul dan peserta acara di `busy_slots`; boolean, bukan field ekspresi |
| `ocEventId` | Kosong | ID acara untuk update/delete; gunakan `event_id` yang dikembalikan, bukan tautan Teams |
| `ocTitle` | Kosong | Judul undangan; wajib saat create |
| `ocDescription` | Kosong | Teks undangan |
| `ocStartTime` | Kosong | Mulai rapat, misalnya `2026-11-10T14:00:00+01:00` |
| `ocEndTime` | Kosong | Akhir rapat; harus setelah mulai |
| `ocAttendees` | Kosong | Email yang dipisahkan koma/titik koma/baris baru atau array JSON berisi string email |
| `ocLocation` | Kosong | Ruang atau alamat opsional di samping rapat Teams |
| `ocTeamsMeeting` | `true` | Hanya create: tambahkan rapat Teams saat kalender mengizinkannya; boolean, bukan field ekspresi |

### Kalender mana

- `primary` (atau alamat Anda sendiri) adalah kalender default akun.
- Nama kalender seperti `Work` atau `Family` memilih salah satu kalender Anda yang lain; nama dicocokkan tanpa membedakan huruf besar/kecil. Saat dua kalender memiliki nama yang sama, gunakan ID kalender.
- Alamat email orang lain hanya berfungsi untuk `read`. Heym membaca free/busy mereka melalui API jadwal Microsoft, tampilan yang sama dengan Asisten Penjadwalan Outlook. Di Microsoft 365, ini mencakup rekan kerja di organisasi Anda; di luarnya, orang tersebut harus membagikan kalendernya kepada Anda. Acara hanya dibuat di kalender milik akun yang terhubung.
- `update` dan `delete` menemukan acara berdasarkan ID-nya di kalender mana pun milik Anda, sehingga tidak menggunakan field ini.

### Slot waktu tersedia

Pada tanggal 6 November, pembacaan default mencakup waktu saat ini pada 6 November hingga **1 Desember, 00:00**, di zona waktu yang dipilih. Berikan `ocEndDate` untuk meminta tujuh hari, memperpanjang ke bulan berikutnya, atau memperpendek jendela. Rentang lebih dari 60 hari, rentang terbalik, atau tanggal tidak valid ditolak sebelum memanggil Microsoft.

Acara yang ditampilkan sebagai **Sibuk**, **Sementara**, **Di luar kantor**, atau dengan status tidak dikenal memblokir waktu. Acara **Senggang** dan **Bekerja di tempat lain** tidak, dan rapat yang dibatalkan tidak pernah memblokir. Rapat berulang diperluas menjadi kemunculannya masing-masing, dan acara sepanjang hari memblokir seluruh harinya di zona waktu yang dipilih. Interval sibuk digabungkan dan dikurangkan dari jendela yang diminta. `available_slots` berisi celah berkelanjutan dengan timestamp `start` dan `end`; nilainya tidak dipecah menjadi slot seukuran rapat atau menerapkan jam kerja.

Kalender atau rekan kerja yang ketersediaannya tidak dapat dibaca mengembalikan error, tidak pernah berupa daftar sibuk kosong. Membaca ketersediaan tidak memesan slot.

```json
{
  "type": "outlookCalendar",
  "data": {
    "label": "Availability",
    "credentialId": "YOUR_OUTLOOK_CALENDAR_CREDENTIAL_ID",
    "ocOperation": "read",
    "ocCalendarId": "primary",
    "ocTimeZone": "Europe/Berlin",
    "ocStartDate": "2026-11-06",
    "ocEndDate": "2026-11-13"
  }
}
```

### Sertakan Detail Acara Sibuk

Di bawah **Baca Slot Waktu Tersedia**, aktifkan **Sertakan Detail Acara Sibuk** (`ocIncludeBusyDetails: true`) untuk menambahkan `title` dan `attendees` setiap acara ke slot sibuk. Opsi ini **nonaktif secara default**: judul acara kemudian tidak diminta sama sekali dan slot sibuk tetap berbentuk `{start, end}`.

Saat diaktifkan, setiap acara yang memblokir menjadi slot sibuk tersendiri dengan `{start, end, title, attendees}`; acara yang tumpang tindih tetap terpisah sehingga masing-masing mempertahankan detailnya. `attendees` mencantumkan alamat email tamu tanpa ruang dan sumber daya lain, dan berupa daftar kosong untuk acara tanpa tamu. Untuk kalender orang lain, `title` hanya muncul saat organisasi mereka membagikan subjek acara dan bernilai `null` untuk acara privat, sedangkan `attendees` selalu `null`. `available_slots` dan `count` tetap sama dalam kedua kasus.

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

Untuk workflow pemesanan publik, biarkan opsi ini nonaktif kecuali Anda memang ingin menyertakan detail acara dalam output dan riwayat workflow.

### Pesan waktu dengan saya

1. Jalankan node `read` menggunakan kredensial pemilik workflow dan `ocCalendarId: "primary"`.
2. Tampilkan `available_slots` di antarmuka pemesanan Anda. Pengunjung memilih waktu mulai/selesai dan memasukkan alamat email.
3. Berikan `email`, `startTime`, dan `endTime` sebagai input workflow. Periksa kembali rentang yang dipilih sebelum membuat acara, karena ketersediaan mungkin telah berubah.
4. Jalankan `create` dengan **kredensial pemilik yang sama**. Pengunjung tidak perlu memiliki akun Microsoft; email mereka menjadi peserta dan menerima undangan Teams.

```json
{
  "type": "outlookCalendar",
  "data": {
    "label": "Booking",
    "credentialId": "YOUR_OUTLOOK_CALENDAR_CREDENTIAL_ID",
    "ocOperation": "create",
    "ocCalendarId": "primary",
    "ocTimeZone": "Europe/Berlin",
    "ocTitle": "Intro call",
    "ocDescription": "A meeting booked through Heym",
    "ocAttendees": "$input.email",
    "ocStartTime": "$input.startTime",
    "ocEndTime": "$input.endTime",
    "ocTeamsMeeting": true
  }
}
```

Outlook mengirim undangan melalui email saat acara dibuat, perubahan saat diperbarui, dan pembatalan saat dihapus, selama akun yang terhubung adalah penyelenggara rapat. Menghapus rapat yang diselenggarakan orang lain hanya menghapusnya dari kalender ini. Pemeriksaan free/busy dan pembuatan acara adalah permintaan terpisah, sehingga pemesanan bersamaan memerlukan koordinasi di aplikasi pemesanan.

### Rapat Teams

**Tambahkan rapat Teams** aktif secara default. Akun kerja dan sekolah mendapatkan rapat Teams dengan tautan bergabung di undangan. Akun Outlook.com pribadi tidak dapat membuat rapat Teams melalui Microsoft Graph, sehingga acara dibuat tanpa rapat tersebut dan `teams_status` bernilai `unavailable`. Nonaktifkan opsi ini untuk rapat tatap muka.

### Exchange Server (on-premises)

Kredensial `outlook_calendar` dapat masuk ke Exchange Server milik organisasi sendiri alih-alih akun Microsoft (**Masuk dengan → Exchange Server (on-premises)**: alamat email dan kata sandi Windows; nama pengguna dan server opsional). Setiap operasi bekerja dengan cara yang sama; free/busy rekan kerja berasal dari ketersediaan Exchange. Exchange Server tidak memiliki Teams, sehingga acara dibuat tanpa tautan dan `teams_status` bernilai `unavailable`.

### Pembaruan

Field yang kosong mempertahankan nilai yang sudah ada. Berikan waktu mulai dan selesai sekaligus untuk menjadwalkan ulang. Daftar peserta yang diberikan menggantikan tamu saat ini; gunakan string JSON `[]` untuk menghapus semuanya. Rapat Teams dipertahankan. Mengganti deskripsi rapat Teams menggantikan teks undangan, termasuk detail bergabung yang ditambahkan Teams ke dalamnya; `teams_url` tetap berfungsi.

## Output

| Operasi | Field output |
| --- | --- |
| `read` | `available_slots`, `busy_slots`, `count`, `calendar_id`, `time_zone`, `start`, `end` |
| `create` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event`, `calendar_id` |
| `update` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event` |
| `delete` | `event_id`, `deleted: true` |

`teams_status` bernilai `ready` saat tautan bergabung tersedia, `pending` saat Teams belum mengembalikannya, `unavailable` saat akun tidak dapat membuat rapat Teams, dan `off` saat acara tidak memilikinya. `web_link` membuka acara di Outlook di web. ID acara tetap sama saat acara dipindahkan ke kalender lain.

Gunakan `$Availability.available_slots` atau `$Booking.teams_url` di node berikutnya. Setiap operasi juga mengembalikan `status: "success"` dan `operation`-nya.

## Terkait

- [Google Meet](google-meet-node.md) untuk Google Calendar
- [Outlook Trigger](outlook-trigger-node.md)
- [Credentials](../reference/credentials.md)
- [Integrasi Pihak Ketiga](../reference/integrations.md)
- [Berbagi Kredensial](../reference/credentials-sharing.md)
- [Agent](agent-node.md)
