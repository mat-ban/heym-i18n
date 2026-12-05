# Output Grafik

Node **Chart Output** adalah node terminal dari workflow [widget dashboard](../tabs/dashboard-tab.md). Node ini mengambil baris yang dihasilkan oleh node-node upstream dan mengubahnya menjadi payload chart terstandardisasi yang dirender oleh dashboard.

## Ikhtisar

| Properti | Nilai |
|----------|-------|
| Input | 1 |
| Output | 0 (terminal) |
| Output | Payload chart terstandardisasi |

Tempatkan node ini **terakhir** dalam workflow widget dashboard. Untuk entity relationship, node sebelumnya menghasilkan objek graf (lihat [Entity relationships](#entity-relationships-db)). Diagram berbasis data lainnya menggunakan array objek baris, misalnya:

```json
[
  { "month": "Jan", "revenue": 120 },
  { "month": "Feb", "revenue": 150 }
]
```

Ketika Anda hanya memiliki data contoh/sampel (tanpa sumber nyata), hasilkan baris-baris ini dengan node **Set** menggunakan `$array(dict(...), dict(...))` — misalnya `$array(dict(month="Jan", revenue=120), dict(month="Feb", revenue=150))`. **Jangan** gunakan `${...}` atau literal objek `{...}` polos; Heym hanya membangun objek dengan `dict(key=value)`.

## Parameter

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `label` | string | Pengidentifikasi node (camelCase) |
| `chartType` | string | `pie`, `bar`, `line`, `area`, `table`, `numeric`, `gauge`, `scatter`, `proportion`, `barGauge`, `gantt`, `erDiagram`, `text`, `html`, atau `hitl` |
| `orientation` | string | `vertical` atau `horizontal` (hanya untuk bar chart) |
| `dataPath` | string | Jalur bertitik (dot path) ke array baris (atau objek graf untuk `erDiagram`) di dalam output upstream (misalnya `data` atau `result.items`). Biarkan kosong untuk deteksi otomatis. |
| `labelField` | string | Kunci baris yang digunakan sebagai label kategori (pie/bar/line) |
| `valueField` | string | Kunci baris yang digunakan sebagai nilai numerik (pie/bar/line/numeric/gauge) |
| `series` | array | Definisi multi-series opsional `[{ "name": "Sent", "field": "sent" }]` untuk bar/line (menimpa `valueField`) |
| `columns` | array | Daftar kolom opsional untuk `table` (default-nya adalah kunci dari baris pertama) |
| `statusColumn` | string | Kolom `table` opsional yang dirender sebagai [chip status](#status-chips) berwarna. Harus merupakan salah satu kolom yang ditampilkan. |
| `statusTones` | object | Pemetaan opsional dari nilai status ke nada warna (`success`, `attention`, `failure`, `waiting`, `neutral`) untuk nilai yang tidak tercakup oleh default |
| `linkColumn` | string | Kolom `table` opsional yang selnya berisi URL, ditampilkan sebagai [tombol tautan](#link-buttons) yang membukanya di tab baru. Harus salah satu kolom yang ditampilkan. |
| `linkLabel` | string | Teks opsional untuk tombol tautan. Jika dikosongkan, tombol hanya menampilkan ikon tautan. |
| `xField` / `yField` | string | Kunci baris untuk sumbu X dan Y numerik (scatter) |
| `min` / `max` | number | Rentang numerik untuk `gauge` (default `0` / `100`) |
| `unit` | string | Unit opsional yang ditampilkan di samping nilai `numeric` atau `gauge` |
| `text` | string | Pesan markdown statis untuk tipe chart `text` (tanpa ekspresi). Biarkan kosong dan setel `valueField` untuk merender pesan dinamis yang diambil dari data upstream. |
| `html` | string | Template HTML untuk tipe chart `html`. Ekspresi `$nodeLabel.field` diisi seperti pada [HTML output mapper](./html-output-mapper-node.md). Biarkan kosong dan setel `valueField` untuk menampilkan HTML yang dihasilkan upstream. |
| `title` | string | Judul chart opsional |
| `hitlWorkflowId` | string | Hanya `hitl`. Hanya menampilkan review dari Workflow ini. Jika dikosongkan, widget menampilkan semua review. |
| `hitlNodeId` | string | Hanya `hitl`. Mempersempit `hitlWorkflowId` ke satu langkah: Agent dengan review manusia, atau langkah persetujuan, tombol, atau formulir Slack. |

### Ekspresi dalam pengaturan

`title`, `url`, `dataPath`, `labelField`, `valueField`, `xField`, `yField`, `min`, `max`, `unit`, `statusColumn`, `linkColumn` dan `linkLabel` menerima referensi `$`, yang diisi saat widget berjalan, seperti halnya `html`. Misalnya `"title": "Orders for $page.record"` pada halaman detail, atau gauge `max` sebesar `$stats.target` dari node Set upstream bernama `stats`, yang tetap dibaca sebagai angka. Teks yang bukan referensi, seperti `$5` atau `$PATH`, tetap seperti ditulis.

`text` adalah pengecualian: ini pesan markdown statis dan tidak menerima ekspresi, karena kotak centang widget teks mengeditnya. Untuk menampilkan pesan yang dibangun upstream, biarkan `text` kosong dan setel `valueField`.

## Tipe chart

- **bar / line / area / pie** — chart kategorikal yang digerakkan oleh `labelField` + `valueField` (atau `series` untuk bar/line/area multi-series). `area` adalah chart tren terisi.
- **table** — baris mentah yang dirender sebagai tabel yang dapat digulir menggunakan `columns`. Satu kolom dapat dirender sebagai [chip status](#status-chips), dan baris dapat membuka [halaman detail](../tabs/dashboard-tab.md#detail-pages).
- **numeric** — satu nilai KPI dari baris pertama, dengan `unit` opsional.
- **gauge** — satu nilai yang ditampilkan terhadap rentang `min`–`max` (misalnya persentase). Menggunakan `valueField`.
- **scatter** — titik X/Y dari `xField` dan `yField` untuk plot korelasi.
- **proportion** — satu bar horizontal yang dibagi menjadi beberapa bagian dengan legenda persentase (misalnya rincian bahasa). Menggunakan `labelField` + `valueField`.
- **barGauge** — satu gauge horizontal per baris dengan gradien merah→hijau dan sebuah nilai (misalnya ruang disk kosong). Menggunakan `labelField` + `valueField`, `unit` opsional dan `max` (default-nya adalah nilai baris terbesar).
- **gantt** — jadwal tugas dengan tanggal, progres, dan dependensi; lihat [Jadwal Gantt](#gantt-schedules).
- **erDiagram** — entitas database, field, kunci, dan relasi; lihat [Entity relationships](#entity-relationships-db).
- **text** — pesan markdown (misalnya catatan status seperti "Last execution at 19:47"). Letakkan markdown di `text` untuk pesan statis, atau biarkan `text` kosong dan setel `valueField` untuk merender string yang dihasilkan upstream. Mendukung heading, bold/italic, [daftar](../nodes/chart-output-node.md#interactive-task-lists), tautan, dan inline code.
- **html**: HTML, CSS, dan JavaScript Anda sendiri, dirender dalam frame tersandbox; lihat [Widget HTML](#html-widgets).
- **hitl** — carousel tinjauan manusia (human review) Anda yang tertunda. Header menampilkan `1/n pending`; panah kiri dinonaktifkan pada kartu pertama dan panah kanan pada kartu terakhir. Nama workflow membuka run tersebut di canvas. **Approve**, **Request changes**, dan **Reject** menyelesaikannya, dan ikon riwayat di samping judul widget membuka run tersebut di dialog riwayat pada halaman yang sama. Tipe chart ini mengabaikan baris upstream, sehingga workflow widget hanya berupa node Chart Output. Setiap orang yang masuk akan melihat tinjauan pada workflow yang mereka miliki. Pilih **Workflow** (dan **Select agent** jika memiliki beberapa langkah review) di properti node atau pengaturan widget untuk menampilkan review Workflow tersebut, kepada semua orang yang dapat membukanya; lihat [widget HITL](../tabs/dashboard-tab.md#hitl-widgets).

### Jadwal Gantt

Pilih **Gantt** (`gantt`) untuk jadwal proyek dan linimasa tugas. Tetapkan `dataPath` ke array tugas, seperti `tasks`. Baris menggunakan nama field tetap:

```json
{
  "tasks": [
    { "id": "design", "label": "Design", "start": "2026-10-01", "end": "2026-10-05", "progress": 100 },
    { "id": "build", "label": "Build", "start": "2026-10-05", "end": "2026-10-14", "progress": 40, "dependencies": ["design"] }
  ]
}
```

`start` dan `end` menerima tanggal atau datetime ISO. Nilai tanpa zona waktu menggunakan UTC; offset zona waktu dikonversi ke UTC. `end` harus jatuh pada atau setelah `start`. `progress` bersifat opsional (0–100, default 0); `dependencies` berisi ID tugas yang ada. ID harus unik. Arahkan kursor ke tugas untuk membaca tanggal lengkap, progres, dan dependensi. Diagram besar dapat digulir di dalam widget. Maksimal 500 tugas diterima.

Untuk data sampel, pemetaan Set bernama `tasks` dapat menggunakan `$array(dict(id="design", label="Design", start="2026-10-01", end="2026-10-05", progress=60))`. Hubungkan ke Chart Output dengan `chartType: "gantt"` dan `dataPath: "tasks"`. Petakan kolom sumber ke nama tetap ini dengan node Set; `labelField` dan `valueField` tidak digunakan.

### Entity relationships (DB)

Pilih **Entity relationships (DB)** (`erDiagram`) untuk skema database dan koneksi entitas. Tetapkan `dataPath` ke **objek** graf, seperti `graph`, yang berisi kedua array:

```json
{
  "graph": {
    "entities": [
      { "id": "customers", "label": "Customers", "fields": [{ "name": "id", "type": "uuid", "key": "PK" }] },
      { "id": "orders", "label": "Orders", "fields": [{ "name": "customer_id", "type": "uuid", "key": "FK" }] }
    ],
    "relations": [
      { "source": "customers", "target": "orders", "sourceField": "id", "targetField": "customer_id", "cardinality": "one-to-many", "label": "places" }
    ]
  }
}
```

Field memiliki `name`, `type` opsional, dan `key` opsional (`PK`, `FK`, `PK/FK`, atau kosong). Relasi merujuk pada ID entitas yang ada; `sourceField` dan `targetField` opsional menambatkan koneksi ke field bernama. `cardinality` menerima `one-to-one`, `one-to-many` (default), `many-to-one`, atau `many-to-many`. ID entitas dan nama field dalam setiap entitas harus unik. Maksimal 100 entitas, 100 field per entitas, dan 500 relasi diterima.

Dengan node Set, buat `graph` dengan `$dict(entities=array(dict(...)), relations=array(dict(...)))`; gunakan `chartType: "erDiagram"` dan `dataPath: "graph"`. Ini adalah visualisasi skema yang Anda berikan; tidak memeriksa database aktif secara otomatis.

Kedua jenis muncul di **Tambah widget** dengan pratinjau dan di pemilih jenis diagram node kanvas. Heym Work dapat menyarankan jenis ini saat Anda mendeskripsikan jadwal atau skema database, menggambar pratinjau tugas atau entitas yang diusulkan sebelum Anda membuat halaman.

### Daftar tugas interaktif

Gunakan sintaks daftar tugas markdown bergaya GitHub di field `text` statis:

```markdown
- [x] Option 1
- [ ] Option 2
- [ ] Option 3
```

Pada [Dashboard](../tabs/dashboard-tab.md), kotak centang dirender sebagai kontrol yang dapat diklik (ramah untuk mode gelap dan terang). Mengalihkan kotak centang akan memperbarui field `text` workflow widget (pada halaman detail, daftar periksa record tersebut) dan tetap tersimpan setelah refresh.

**Pengeditan inline:** klik ganda label item tugas untuk mengeditnya di tempat. Tekan Enter atau klik di luar untuk menyimpan; tekan Escape untuk membatalkan. Kosongkan label sepenuhnya untuk menghapus item tersebut dari daftar.

**Tautan dalam item tugas:** ketika label berisi tautan markdown (`[title](url)`), mengklik tautan akan membuka URL tanpa mengalihkan kotak centang. Klik di tempat lain pada baris untuk mengalihkan.

**Hanya teks statis:** interaktivitas memerlukan sintaks daftar tugas GFM (`- [ ]` / `- [x]`). Pesan status dinamis biasa tanpa item tugas tetap hanya-baca. Pada dashboard yang dibuka tanpa record, ketika markdown berasal dari `valueField`, pengalihan pertama akan menyalinnya ke field `text` statis agar perubahan tetap tersimpan.

**Pada halaman detail:** pada dashboard yang dibuka dengan sebuah record (lihat [Halaman detail](#detail-pages-pagerecord)), centang dan editan disimpan hanya untuk record tersebut. Centang pertama pada sebuah record dimulai dari apa yang ditampilkan halamannya, termasuk centang yang sudah tersimpan di `text`; setelah itu record menampilkan daftar periksanya sendiri alih-alih markdown yang dihitung, baik yang berasal dari `text` maupun `valueField`. Field `text` dan `valueField` workflow tidak berubah, sehingga dashboard tanpa record dan setiap record lainnya tetap menampilkan apa yang mereka tampilkan. Record yang belum pernah dicentang siapa pun menampilkan hal yang sama seperti sebelumnya.

Heym menyimpan daftar periksa ini pada node Chart Output sebagai `recordData`, satu entri per record (`{"ACME-1": {"text": "- [x] Call"}}`). Hanya centang dan editan kotak centang yang menulisnya: penyimpanan dari canvas, fine-tune AI, revert, atau Edit History mempertahankan nilai tersimpan, dan workflow yang dibaca AI tidak menyertakannya.

### Daftar bernomor

Widget teks merender markdown dengan **nomor baris eksplisit yang dipertahankan**. Awali setiap baris dengan nomor yang ingin ditampilkan (misalnya `9.`, `8.`, `7.`). Heym tidak menomori ulang baris untuk Anda.

**Mengapa nomor eksplisit?** Daftar berurutan markdown standar (`1.`, `2.`, `3.`) menjadi daftar HTML `<ol>`, yang hanya menghitung **naik** dari nomor pertama. Daftar yang ditulis sebagai `9.` / `8.` / `7.` akan ditampilkan sebagai `9`, `10`, `11` pada perender markdown biasa. Mengawali setiap baris dengan nomor yang dimaksud menghindari hal tersebut.

**Daftar menurun (misalnya terbaru lebih dulu):** bangun markdown dalam loop workflow dan hitung nomor tampilan per item:

```
${loop.total - loop.index}. [${item.title}](https://example.com/watch?v=${item.id})
```

Pola umum:

1. Ambil atau bangun array item (misalnya HTTP → `body.videos`).
2. [Loop](./loop-node.md) melalui array; di dalam body, gunakan [Variable](./variable-node.md) dengan `.add()` untuk menambahkan satu baris bernomor per iterasi.
3. Setelah cabang **done** dari loop, [Set](./set-node.md) `join("\n")` pada array yang terakumulasi (atau yang setara) menjadi satu string markdown.
4. Arahkan **Chart Output** `valueField` ke string tersebut (atau set `text` statis).

Contoh ekspresi baris di dalam loop (label `processVideos`, item dengan `title` dan `id`):

```
$processVideos.total - $processVideos.index + ". [" + $processVideos.item.title + "](https://www.youtube.com/watch?v=" + $processVideos.item.id + ")"
```

Markdown yang dihasilkan:

```markdown
9. [Latest video](https://www.youtube.com/watch?v=abc)
8. [Previous video](https://www.youtube.com/watch?v=def)
1. [Oldest video](https://www.youtube.com/watch?v=xyz)
```

Untuk daftar menaik sederhana yang dimulai dari 1, awali setiap baris (`1.`, `2.`, `3.`) atau gunakan loop dengan `$loop.index + 1`. Gunakan [daftar bullet](#interactive-task-lists) (`- item`) ketika Anda tidak memerlukan nomor.

## Widget HTML

Pilih **HTML** (`html`) untuk kartu yang tidak dapat digambar oleh tipe chart lain. Letakkan markup di `html`. Ekspresi `$nodeLabel.field` di dalamnya diselesaikan persis seperti pada node [HTML output mapper](./html-output-mapper-node.md), sehingga template dapat dipindahkan antara halaman dan widget tanpa perubahan. Untuk menampilkan HTML yang dibangun upstream, seperti jawaban node [LLM](./llm-node.md), biarkan `html` kosong dan setel `valueField` (dengan `dataPath` ketika barisnya bersarang).

```json
{
  "type": "chartOutput",
  "data": {
    "label": "summaryCard",
    "chartType": "html",
    "html": "<style>.n{font-size:32px;font-weight:600}</style><div class=\"n\">$stats.open</div><div>open tickets</div>",
    "title": "Summary"
  }
}
```

### Output Action

Chart Output HTML awal memiliki satu koneksi **Action** di sisi kanan. Hubungkan ke langkah pertama yang harus berjalan ketika seseorang berinteraksi dengan kartu. Node Chart Output yang dicapai melalui cabang tersebut harus menggunakan tipe HTML dan mengakhiri jalurnya.

Untuk kartu berlabel `colorChanger`, hubungkan **Action → Switch**. Hubungkan kasus `color_change` ke **HTTP → Chart Output (HTML)** dan kasus `redraw` langsung ke Chart Output HTML miliknya sendiri. Di template HTML, kirim event dari handler klik tombol Anda.

```html
<button id="change">Change color</button>
<script>
  const button = document.getElementById("change");
  button.addEventListener("click", async () => {
    button.disabled = true;
    try {
      await window.heym.action("color_change", { color: "blue", request: 1 });
    } finally {
      button.disabled = false;
    }
  });
</script>
```

- `message` adalah teks pilihan Anda, maksimal 1.024 karakter. Tempatkan **Switch** tepat setelah koneksi Action dan gunakan `$colorChanger.message` untuk merutekan pesan seperti `color_change` dan `redraw` ke jalurnya masing-masing.
- `data` dapat berupa objek, array, string, angka, boolean, atau `null`. Bacalah sebagai `$colorChanger.data`, atau gunakan `$colorChanger.data.color` untuk sebuah properti. Panggil `window.heym.action(null, data)` untuk mengirim data saja. Server menerima hingga 64 KiB data JSON.
- Node [HTTP](./http-node.md) menjalankan permintaan di server dengan credential workflow. Chart Output HTML dapat menampilkan respons menggunakan `$request.body` jika node HTTP bernama `request`. Tombol di HTML yang dikembalikan mengirim event kembali ke koneksi Action chart awal. Cabang yang tidak mengembalikan HTML membiarkan kartu seperti semula.

Dalam JSON workflow, setel `sourceHandle` pada edge yang keluar dari node HTML awal.

```json
{
  "id": "color-action",
  "source": "colorChanger",
  "sourceHandle": "action",
  "target": "typeSwitch"
}
```

Cabang Action hanya dimulai pada sebuah action. Membuka atau menyegarkan dashboard menjalankan render awal. Setiap action memulai eksekusi baru menggunakan akses workflow pemilik dashboard. Respons action ditampilkan kepada penonton yang mengirimnya. Pada halaman detail, cabang tersebut juga menerima `$page.record`. Perlakukan message dan data sebagai input dari penonton.

### Sandbox

Dashboard menampilkan HTML dalam `<iframe sandbox="allow-scripts">` dengan Content Security Policy-nya sendiri. Konten widget dapat berasal dari data yang dikendalikan orang lain, seperti baris tabel, respons HTTP, atau jawaban LLM, sehingga frame menjauhkannya dari orang yang melihat dashboard:

| Berfungsi | Diblokir |
|-------|---------|
| `<style>`, `<script>`, dan SVG inline | Cookie, localStorage, dan session Heym: frame memiliki origin buram |
| Gaya, skrip, gambar, dan font melalui URL `https:` dan `data:` | `fetch`, XHR, WebSocket, EventSource, dan beacon |
| Tautan, yang terbuka di tab baru (hanya URL http(s) dan path di dalam Heym) | Formulir, popup, dialog, unduhan, dan navigasi tab Heym |
| Animasi dan timer | Frame bersarang, worker, plugin, dan `<base>` |

Frame mendapatkan nilai awalnya melalui ekspresi seperti `$stats.open`. [Cabang Action](#action-output) dapat memasok HTML terbaru setelah interaksi di dashboard Heym. Frame mengikuti tema terang atau gelap dashboard melalui `color-scheme`, memiliki latar belakang transparan, dan dapat digulir ketika konten lebih tinggi daripada widget. Aturan sandbox yang sama berlaku pada halaman [Heym Work](../reference/heym-work.md).

## Chip status

Sebuah `table` dapat menampilkan satu kolom sebagai chip berwarna. Atur **Status column** di properti node (atau `statusColumn` di DSL) ke nama kolom. Setiap nilai mendapatkan salah satu dari lima nada warna, dan kata-kata umum mendapatkannya secara otomatis tanpa konfigurasi:

| Nada | Kata default |
|------|---------------|
| `success` | success, successful, succeeded, done, complete, completed, approved, active, ok, paid, passed, healthy, resolved, won, delivered, published |
| `attention` | warning, attention, review, needs review, at risk, partial, degraded, overdue, unpaid, expiring |
| `failure` | failed, failure, error, errored, rejected, declined, blocked, lost, expired |
| `waiting` | pending, waiting, queued, running, in progress, processing, scheduled, draft, new, open |
| `neutral` | apa pun lainnya |

Pencocokan mengabaikan huruf besar/kecil, `_`, dan `-`, sehingga `IN_PROGRESS` dan `in-progress` keduanya menjadi `waiting`. Tambahkan **Status tones** untuk nilai lainnya; entri akan menimpa default untuk nilai tersebut:

```json
{
  "type": "chartOutput",
  "data": {
    "label": "invoices",
    "chartType": "table",
    "dataPath": "rows",
    "columns": ["invoice", "customer", "state"],
    "statusColumn": "state",
    "statusTones": { "Disputed": "failure" }
  }
}
```

Server menerjemahkan setiap nilai ke nada warnanya, sehingga Heym dan Heym Work menampilkan warna yang sama.

## Tombol tautan

Sebuah `table` dapat mengubah satu kolom menjadi tombol yang membuka tautan. Atur **Link column** di properti node (atau `linkColumn` di DSL) ke kolom yang selnya berisi URL, dan secara opsional **Link button text** (`linkLabel`). Setiap sel menjadi tombol yang membuka URL-nya di tab baru. Tanpa teks tombol, tombol hanya menampilkan ikon tautan:

| Nilai sel | Membuka |
|------------|-------|
| `https://jira.example.com/browse/T-1` | Situs lain, di tab baru |
| `/dashboards` | Halaman di dalam Heym, di tab baru |

Hanya alamat `http://` dan `https://` serta path yang diawali satu `/` yang menjadi tombol. Nilai lain apa pun, seperti `javascript:` atau `//host`, tetap berupa teks biasa, dan sel kosong tidak menampilkan apa pun.

```json
{
  "type": "chartOutput",
  "data": {
    "label": "tickets",
    "chartType": "table",
    "dataPath": "rows",
    "columns": ["ticket", "owner", "url"],
    "linkColumn": "url",
    "linkLabel": "Open ticket"
  }
}
```

Tombol ini bekerja berdampingan dengan [tautan baris](../tabs/dashboard-tab.md#detail-pages): mengeklik tombol membuka tautannya di tab baru, dan mengeklik bagian lain pada baris tetap membuka halaman detail.

## Halaman detail: `$page.record`

Dasbor yang dibuka dengan `?record=<value>` menjalankan setiap Workflow widget dengan nilai tersebut sebagai `$page.record`. Tautan baris tabel membuka halaman semacam itu; lihat [Halaman detail](../tabs/dashboard-tab.md#detail-pages). Pada dasbor yang dibuka tanpa record, dan di dialog ekspresi, `$page.record` bernilai null. Node berlabel `page` lebih diprioritaskan daripada nilai ini.

Gunakan nilai ini untuk mengambil satu record yang menjadi topik halaman tersebut, misalnya di dalam node [HTTP](./http-node.md):

```
https://crm.example.com/api/customers?id=$page.record
```

`$page.record` adalah nilai dari baris yang diklik itu sendiri, seperti `V-1002`, bukan objek dengan field. Untuk menemukan record tersebut di [DataTable](./datatable-node.md), filter kolom record-nya berdasarkan nilai tersebut: operasi `find` dengan filter `{"vendor_id": "$page.record"}`. Path seperti `$page.record.id` tidak menghasilkan apa pun, sehingga widget yang dibuat atau disempurnakan oleh AI akan membuang field tersebut dan membaca `$page.record` sebagai gantinya.

Nilai ini berasal dari URL yang dapat diedit oleh siapa saja. Dasbor hanya menerima nilai dalam format record-nya (huruf, angka, `-`, `_`, dan `.` secara default), tetapi tetap perlakukan sebagai input yang tidak tepercaya: teruskan di tempat node melakukan escape pada nilai, seperti parameter kueri HTTP atau nilai filter [DataTable](./datatable-node.md) atau ClickHouse, dan jangan pernah membuat teks kueri dengan menggabungkan string dengannya. Widget tetap berjalan sebagai pemilik dasbor, siapa pun yang membuka halaman.

## Bagaimana data diselesaikan

1. Jika `dataPath` diatur, node mengikuti dot path tersebut ke output upstream.
2. Jika tidak, node mencari array: daftar tingkat atas, array `data`, atau field bernilai daftar pertama.
3. Baris yang berasal langsung dari node [Data Table](./datatable-node.md) (`{id, data, created_at}`) dibaca dengan kolom-kolomnya di tingkat teratas di samping `id`, sehingga `labelField`, `valueField`, dan `columns` menyebutkan kolom milik tabel itu sendiri.
4. Untuk `table`, setiap baris menjadi baris tabel menggunakan `columns` (atau key dari baris pertama). Dengan `statusColumn`, payload juga membawa nada warna dari setiap nilai di kolom tersebut, dan dengan `linkColumn` payload juga membawa kolom tautan serta teks tombol.
5. Untuk `numeric` dan `gauge`, nilai berasal dari `valueField` pada baris pertama (atau field numerik pertama).
6. Untuk `scatter`, setiap baris menjadi titik `[xField, yField]`.
7. Untuk `text`, pesan diambil dari `valueField` pada baris pertama jika diatur, jika tidak dari konfigurasi `text` statis (jika tidak, dari field string pertama pada baris pertama).
8. Untuk `html`, markup-nya adalah template `html` ketika diatur, jika tidak `valueField` pada baris pertama. Berbeda dengan `text`, ia tidak pernah jatuh kembali ke field string lain.

## Contoh

```json
{
  "type": "chartOutput",
  "data": {
    "label": "revenueChart",
    "chartType": "bar",
    "orientation": "vertical",
    "dataPath": "data",
    "labelField": "month",
    "valueField": "revenue",
    "title": "Monthly revenue"
  }
}
```

Gauge (nilai tunggal vs. rentang):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "cpuGauge",
    "chartType": "gauge",
    "dataPath": "rows",
    "valueField": "value",
    "min": 0,
    "max": 100,
    "unit": "%"
  }
}
```

Scatter (titik X/Y):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "correlation",
    "chartType": "scatter",
    "dataPath": "rows",
    "xField": "x",
    "yField": "y"
  }
}
```

Proporsi (satu bar yang dibagi berdasarkan porsi + legenda persentase):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "languages",
    "chartType": "proportion",
    "dataPath": "rows",
    "labelField": "name",
    "valueField": "value",
    "title": "Most Used Languages"
  }
}
```

Area (tren multi-seri yang terisi):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "memCpu",
    "chartType": "area",
    "dataPath": "rows",
    "labelField": "time",
    "series": [
      { "name": "Memory", "field": "memory" },
      { "name": "CPU", "field": "cpu" }
    ],
    "title": "Memory / CPU"
  }
}
```

Bar gauge (gauge gradien per baris dengan nilai):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "freeDisk",
    "chartType": "barGauge",
    "dataPath": "rows",
    "labelField": "name",
    "valueField": "value",
    "unit": "GB",
    "title": "Free disk space"
  }
}
```

Text (pesan markdown statis — tidak memerlukan baris upstream):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "statusNote",
    "chartType": "text",
    "text": "**Last execution** at `19:47` — all checks passed ✅",
    "title": "Status"
  }
}
```

Text (dinamis — string pesan dihasilkan upstream dan diambil melalui `valueField`):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "lastRun",
    "chartType": "text",
    "dataPath": "rows",
    "valueField": "message"
  }
}
```

HTML (kartu khusus; nilainya berasal dari ekspresi upstream):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "releaseCard",
    "chartType": "html",
    "html": "<div style=\"padding:12px\"><h3 style=\"margin:0\">$release.name</h3><p>$release.passed of $release.total checks passed</p></div>"
  }
}
```

## Contoh prompt AI

Saat membuat widget dengan **AI**, prompt seperti berikut dapat dipetakan secara langsung ke setiap tipe:

- **Bar** — "Tampilkan pendapatan bulanan selama 6 bulan terakhir sebagai diagram batang vertikal dengan contoh data."
- **Line** — "Gambarkan pengguna aktif harian selama 14 hari terakhir sebagai diagram garis."
- **Area** — "Tampilkan penggunaan memori dan CPU selama 24 jam terakhir sebagai diagram area dengan dua seri. Gunakan contoh data."
- **Pie** — "Rincikan status eksekusi (sukses, error, dibatalkan) sebagai diagram pai."
- **Table** — "Tampilkan 10 Workflow teratas berdasarkan jumlah eksekusi sebagai tabel yang dapat digulir dengan kolom nama dan runs. Gunakan contoh data."
- **Numeric** — "Tampilkan total eksekusi Workflow hari ini sebagai satu KPI dengan unit 'runs'. Gunakan contoh data."
- **Gauge** — "Tampilkan penggunaan CPU saat ini sebagai gauge dari 0 hingga 100 persen."
- **Scatter** — "Gambarkan latensi permintaan versus ukuran payload sebagai diagram sebar dengan contoh data."
- **Proportion** — "Tampilkan bahasa yang paling banyak saya gunakan sebagai bar proporsi: Kotlin 49,64%, JavaScript 23,73%, TypeScript 11,64%, Java 8,92%, Python 6,06%. Gunakan contoh data."
- **Bar gauge** — "Tampilkan ruang disk kosong per volume (sda1 hingga sda7) sebagai bar gauge dalam GB. Gunakan contoh data."
- **HTML**: "Tambahkan kartu HTML dengan latar belakang gradien yang menampilkan kesiapan rilis 86% dengan progress bar serta 12 dari 14 pemeriksaan lulus. Gunakan contoh data."
- **Text** — "Tambahkan widget teks dengan daftar periksa markdown (satu item tercentang, dua tidak tercentang), atau daftarkan 5 video tutorial terbaru dalam urutan menurun (5. turun ke 1.) dengan tautan YouTube — awali setiap baris dengan angka eksplisit (`5. Title`, `4. Title`, …)."

## Terkait

- [Tab Dashboard](../tabs/dashboard-tab.md) — buat dan atur widget
- [Node output](output-node.md) — node terminal untuk Workflow reguler
