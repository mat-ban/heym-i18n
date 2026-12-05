# Grafik Çıkışı

**Grafik Çıkışı** (Chart Output) düğümü, bir [dashboard widget'ı](../tabs/dashboard-tab.md) workflow'unun terminal düğümüdür. Yukarı akış düğümlerinin ürettiği satırları alır ve dashboard'un işlediği standart bir grafik payload'ına dönüştürür.

## Genel Bakış

| Özellik | Değer |
|----------|-------|
| Girişler | 1 |
| Çıkışlar | 0 (terminal) |
| Çıktı | Standart grafik payload'ı |

Bu düğümü dashboard widget workflow'una **en son** yerleştirin. Entity relationships için önceki düğüm bir graph nesnesi üretir (bkz. [Varlık ilişkileri](#entity-relationships-db)). Diğer veri odaklı grafikler, satır nesnelerinden oluşan bir dizi kullanır, örneğin:

```json
[
  { "month": "Jan", "revenue": 120 },
  { "month": "Feb", "revenue": 150 }
]
```

Yalnızca örnek/numune veriniz olduğunda (gerçek kaynak yok), bu satırları bir **Set** düğümüyle `$array(dict(...), dict(...))` kullanarak üretin — örneğin `$array(dict(month="Jan", revenue=120), dict(month="Feb", revenue=150))`. `${...}` veya çıplak `{...}` nesne literal'lerini **kullanmayın**; Heym nesneleri yalnızca `dict(key=value)` ile oluşturur.

## Parametreler

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `label` | string | Düğüm tanımlayıcısı (camelCase) |
| `chartType` | string | `pie`, `bar`, `line`, `area`, `table`, `numeric`, `gauge`, `scatter`, `proportion`, `barGauge`, `gantt`, `erDiagram`, `text`, `html` veya `hitl` |
| `orientation` | string | `vertical` veya `horizontal` (yalnızca çubuk grafikler) |
| `dataPath` | string | Yukarı akış çıktısındaki satır dizisine (veya `erDiagram` için graph nesnesine) giden noktalı yol (örn. `data` veya `result.items`). Otomatik algılamak için boş bırakın. |
| `labelField` | string | Kategori etiketi olarak kullanılan satır anahtarı (pie/bar/line) |
| `valueField` | string | Sayısal değer olarak kullanılan satır anahtarı (pie/bar/line/numeric/gauge) |
| `series` | array | bar/line için isteğe bağlı çoklu seri tanımı `[{ "name": "Sent", "field": "sent" }]` (`valueField` değerini geçersiz kılar) |
| `columns` | array | `table` için isteğe bağlı sütun listesi (varsayılan olarak ilk satırın anahtarları) |
| `statusColumn` | string | Renkli [durum çipleri](#status-chips) olarak gösterilen isteğe bağlı `table` sütunu. Gösterilen sütunlardan biri olmalıdır. |
| `statusTones` | object | Varsayılanların kapsamadığı değerler için durum değerinden tona (`success`, `attention`, `failure`, `waiting`, `neutral`) isteğe bağlı eşleme |
| `linkColumn` | string | Hücreleri URL içeren ve [bağlantı düğmesi](#link-buttons) olarak gösterilip yeni sekmede açan isteğe bağlı `table` sütunu. Gösterilen sütunlardan biri olmalıdır. |
| `linkLabel` | string | Bağlantı düğmesinin isteğe bağlı metni. Boş bırakılırsa düğme yalnızca bir bağlantı simgesi gösterir. |
| `xField` / `yField` | string | X ve Y sayısal eksenleri için satır anahtarları (scatter) |
| `min` / `max` | number | `gauge` için sayısal aralık (varsayılan `0` / `100`) |
| `unit` | string | `numeric` veya `gauge` değerinin yanında gösterilen isteğe bağlı birim |
| `text` | string | `text` grafik türü için statik markdown mesajı (ifade yok). Dinamik, yukarı akış verisinden çekilen bir mesaj göstermek için boş bırakın ve `valueField` ayarlayın. |
| `html` | string | `html` grafik türü için HTML şablonu. `$nodeLabel.field` ifadeleri [HTML çıktı eşleyicisi](./html-output-mapper-node.md) düğümündeki gibi doldurulur. Yukarı akışta üretilen HTML'yi göstermek için boş bırakın ve `valueField` ayarlayın. |
| `title` | string | İsteğe bağlı grafik başlığı |
| `hitlWorkflowId` | string | Yalnızca `hitl`. Yalnızca bu workflow'un incelemelerini gösterin. Boş bırakılırsa widget tüm incelemeleri gösterir. |
| `hitlNodeId` | string | Yalnızca `hitl`. `hitlWorkflowId` değerini tek bir adıma daraltın: insan incelemeli bir Agent veya bir Slack onayı, düğmeler ya da form adımı. |

### Ayarlardaki ifadeler

`title`, `url`, `dataPath`, `labelField`, `valueField`, `xField`, `yField`, `min`, `max`, `unit`, `statusColumn`, `linkColumn` ve `linkLabel`; `html` gibi widget çalıştığında doldurulan `$` referanslarını kabul eder. Örneğin bir ayrıntı sayfasında `"title": "Orders for $page.record"` veya `stats` adlı yukarı akış Set düğümünden gelen ve yine sayı olarak okunan bir gauge `max` değeri olarak `$stats.target`. `$5` veya `$PATH` gibi referans olmayan metinler yazıldığı gibi kalır.

`text` istisnadır: statik bir markdown mesajıdır ve ifade kabul etmez, çünkü bir metin widget'ının onay kutuları onu düzenler. Yukarı akışta oluşturulan bir mesajı göstermek için `text` alanını boş bırakın ve `valueField` ayarlayın.

## Grafik türleri

- **bar / line / area / pie** — `labelField` + `valueField` ile yönetilen kategorik grafikler (çoklu seri bar/line/area için `series`). `area` doldurulmuş bir trend grafiğidir.
- **table** — ham satırlar, `columns` kullanılarak kaydırılabilir bir tablo olarak işlenir. Bir sütun [durum çipleri](#status-chips) olarak gösterilebilir ve satırlar bir [ayrıntı sayfası](../tabs/dashboard-tab.md#detail-pages) açabilir.
- **numeric** — ilk satırdan, isteğe bağlı `unit` ile tek bir KPI değeri.
- **gauge** — `min`–`max` aralığında gösterilen tek bir değer (örn. bir yüzde). `valueField` kullanır.
- **scatter** — korelasyon grafikleri için `xField` ve `yField` değerlerinden X/Y noktaları.
- **proportion** — yüzde açıklamalı, paylara bölünmüş tek bir yatay çubuk (örn. dil dağılımı). `labelField` + `valueField` kullanır.
- **barGauge** — kırmızıdan yeşile gradyanlı ve değerli, her satır için bir yatay gösterge (örn. boş disk alanı). `labelField` + `valueField`, isteğe bağlı `unit` ve `max` kullanır (varsayılan olarak en büyük satır değeri).
- **gantt** — tarihler, ilerleme ve bağımlılıklarla görev planları; bkz. [Gantt planları](#gantt-schedules).
- **erDiagram** — veritabanı varlıkları, alanlar, anahtarlar ve ilişkiler; bkz. [Varlık ilişkileri](#entity-relationships-db).
- **text** — bir markdown mesajı (örn. "Son yürütme 19:47'de" gibi bir durum notu). Statik bir mesaj için markdown'ı `text` alanına koyun veya `text` alanını boş bırakıp yukarı akışta üretilen bir dizeyi işlemek için `valueField` ayarlayın. Başlıkları, kalın/italik, [listeler](../nodes/chart-output-node.md#interactive-task-lists), bağlantılar ve satır içi kodu destekler.
- **html**: kendi HTML, CSS ve JavaScript'iniz, korumalı bir çerçevede işlenir; bkz. [HTML widget'ları](#html-widgets).
- **hitl** — bekleyen insan incelemelerinizden oluşan bir karusel. Başlık `1/n pending` gösterir; sol ok ilk kartta, sağ ok son kartta devre dışıdır. Workflow adı o çalıştırmayı canvas'ta açar. **Approve**, **Request changes** ve **Reject** incelemeyi çözer ve widget başlığının yanındaki geçmiş simgesi o çalıştırmayı aynı sayfadaki geçmiş iletişim kutusunda açar. Bu grafik türü yukarı akış satırlarını yok sayar, bu nedenle widget workflow'u yalnızca Chart Output düğümüdür. Oturum açmış her kişi, sahibi olduğu workflow'lardaki incelemeleri görür. Bunun yerine o workflow'un incelemelerini, açabilen herkese göstermek için düğümün özelliklerinde veya widget'ın Ayarlar'ında bir **Workflow** (ve birden çok inceleme adımı olduğunda **Select agent**) seçin; bkz. [HITL widget'ları](../tabs/dashboard-tab.md#hitl-widgets).

### Gantt planları

Proje planları ve görev zaman çizelgeleri için **Gantt** (`gantt`) seçin. `dataPath` değerini `tasks` gibi görev dizisine ayarlayın. Satırlar sabit alan adları kullanır:

```json
{
  "tasks": [
    { "id": "design", "label": "Design", "start": "2026-10-01", "end": "2026-10-05", "progress": 100 },
    { "id": "build", "label": "Build", "start": "2026-10-05", "end": "2026-10-14", "progress": 40, "dependencies": ["design"] }
  ]
}
```

`start` ve `end`, ISO tarihlerini veya tarih-saat değerlerini kabul eder. Saat dilimi olmayan değerler UTC kullanır; saat dilimi uzaklıkları UTC'ye dönüştürülür. `end`, `start` ile aynı veya daha sonra olmalıdır. `progress` isteğe bağlıdır (0–100, varsayılan 0); `dependencies` mevcut görev kimliklerini içerir. Kimlikler benzersiz olmalıdır. Tam tarihleri, ilerlemeyi ve bağımlılıkları okumak için bir görevin üzerine gelin. Büyük grafikler widget içinde kaydırılır. En fazla 500 görev kabul edilir.

Örnek veri için `tasks` adlı bir Set eşlemesi `$array(dict(id="design", label="Design", start="2026-10-01", end="2026-10-05", progress=60))` kullanabilir. Bunu `chartType: "gantt"` ve `dataPath: "tasks"` ile Chart Output'a bağlayın. Kaynak sütunları bir Set düğümüyle bu sabit adlara eşleyin; `labelField` ve `valueField` kullanılmaz.

### Varlık ilişkileri (DB)

Veritabanı şemaları ve varlık bağlantıları için **Entity relationships (DB)** (`erDiagram`) seçin. `dataPath` değerini her iki diziyi de içeren bir graph **nesnesine**, örneğin `graph`'a ayarlayın:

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

Alanlar bir `name`, isteğe bağlı `type` ve isteğe bağlı `key` (`PK`, `FK`, `PK/FK` veya boş) içerir. İlişkiler mevcut varlık kimliklerine başvurur; isteğe bağlı `sourceField` ve `targetField` bağlantıyı adlandırılmış alanlara sabitler. `cardinality` `one-to-one`, `one-to-many` (varsayılan), `many-to-one` veya `many-to-many` kabul eder. Varlık kimlikleri ve her varlık içindeki alan adları benzersiz olmalıdır. En fazla 100 varlık, varlık başına 100 alan ve 500 ilişki kabul edilir.

Bir Set düğümüyle `graph`'ı `$dict(entities=array(dict(...)), relations=array(dict(...)))` kullanarak oluşturun; `chartType: "erDiagram"` ve `dataPath: "graph"` kullanın. Bu, sağladığınız şemanın bir görselleştirmesidir; canlı bir veritabanını otomatik olarak incelemez.

Her iki tür de **Add widget** içinde bir önizlemeyle ve canvas düğümünün grafik türü seçicisinde görünür. Heym Work, bir plan veya veritabanı şeması tanımladığınızda sayfayı oluşturmadan önce önerilen görevleri veya varlıkları çizerek bu türleri önerebilir.

### Etkileşimli görev listeleri

Statik `text` alanında GitHub-flavored markdown görev listesi söz dizimini kullanın:

```markdown
- [x] Option 1
- [ ] Option 2
- [ ] Option 3
```

[Dashboard](../tabs/dashboard-tab.md) üzerinde onay kutuları tıklanabilir denetimler olarak işlenir (koyu ve açık moda uygun). Bir onay kutusunu değiştirmek widget workflow'unun `text` alanını günceller (ayrıntı sayfasında o kaydın kontrol listesini) ve yenilemeler arasında korunur.

**Satır içi düzenleme:** bir görev öğesinin etiketini yerinde düzenlemek için çift tıklayın. Kaydetmek için Enter'a basın veya dışarı tıklayın; iptal etmek için Escape'e basın. Öğeyi listeden kaldırmak için etiketi tamamen temizleyin.

**Görev öğelerindeki bağlantılar:** bir etiket markdown bağlantısı (`[title](url)`) içerdiğinde, bağlantıya tıklamak onay kutusunu değiştirmeden URL'yi açar. Değiştirmek için satırın başka bir yerine tıklayın.

**Yalnızca statik metin:** etkileşim için GFM görev listesi söz dizimi (`- [ ]` / `- [x]`) gerekir. Görev öğeleri olmayan düz dinamik durum mesajları salt okunur kalır. Kayıt olmadan açılan dashboard'da, markdown `valueField`'dan geldiğinde ilk değişiklik onu statik `text` alanına kopyalar, böylece değişiklikler kalıcı olur.

**Ayrıntı sayfasında:** bir kayıtla açılan dashboard'da (bkz. [Ayrıntı sayfaları](#detail-pages-pagerecord)), işaretlemeler ve düzenlemeler yalnızca o kayıt için kaydedilir. Bir kayıttaki ilk işaretleme, sayfasının gösterdiğiyle, `text` içinde zaten kaydedilmiş işaretlemeler dahil, başlar; bundan sonra kayıt, ister `text` ister `valueField`'dan gelmiş olsun, hesaplanan markdown yerine kendi kontrol listesini gösterir. Workflow'un `text` ve `valueField` değerleri değişmez, bu nedenle kayıtsız dashboard ve diğer tüm kayıtlar gösterdiklerini korur. Henüz kimsenin işaretlemediği bir kayıt öncekiyle aynı şeyi gösterir.

Heym bu kontrol listelerini Chart Output düğümünde `recordData` olarak tutar, kayıt başına bir giriş (`{"ACME-1": {"text": "- [x] Call"}}`). Bunu yalnızca onay kutusu işaretlemeleri ve düzenlemeler yazar: canvas'tan bir kaydetme, bir AI ince ayarı, bir geri alma veya Düzenleme Geçmişi saklanan değeri korur ve AI'ın okuduğu workflow bunu dışarıda bırakır.

### Numaralandırılmış listeler

Metin widget'ları markdown'ı **açık satır numaraları korunarak** işler. Gösterilmesini istediğiniz numarayı her satırın başına ekleyin (örn. `9.`, `8.`, `7.`). Heym satırları sizin için yeniden numaralandırmaz.

**Neden açık numaralar?** Standart markdown sıralı listeleri (`1.`, `2.`, `3.`) HTML `<ol>` listelerine dönüşür ve bunlar yalnızca ilk sayıdan **yukarı** sayar. `9.` / `8.` / `7.` olarak yazılan bir liste normal bir markdown işleyicisinde `9`, `10`, `11` olarak görünürdü. Her satırın başına amaçlanan numarayı koymak bundan kaçınır.

**Azalan listeler (örn. en yeniden eskiye):** markdown'ı bir workflow döngüsünde oluşturun ve her öğe için görüntülenecek numarayı hesaplayın:

```
${loop.total - loop.index}. [${item.title}](https://example.com/watch?v=${item.id})
```

Tipik kalıp:

1. Bir öğe dizisi alın veya oluşturun (örn. HTTP → `body.videos`).
2. Dizi üzerinde [Loop](./loop-node.md) kullanın; gövde içinde, her yinelemede bir numaralı satır eklemek için `.add()` ile bir [Variable](./variable-node.md) kullanın.
3. Döngünün **done** dalından sonra, biriktirilmiş diziye (veya eşdeğerine) `join("\n")` uygulayarak tek bir markdown dizesi elde etmek için [Set](./set-node.md) kullanın.
4. **Chart Output** `valueField` değerini bu dizeye yönlendirin (veya statik `text` ayarlayın).

Döngü içindeki satır ifadesi örneği (`processVideos` etiketi, `title` ve `id` içeren öğeler):

```
$processVideos.total - $processVideos.index + ". [" + $processVideos.item.title + "](https://www.youtube.com/watch?v=" + $processVideos.item.id + ")"
```

Ortaya çıkan markdown:

```markdown
9. [Latest video](https://www.youtube.com/watch?v=abc)
8. [Previous video](https://www.youtube.com/watch?v=def)
1. [Oldest video](https://www.youtube.com/watch?v=xyz)
```

1'den başlayan basit artan bir liste için ya her satırın başına numara koyun (`1.`, `2.`, `3.`) ya da `$loop.index + 1` ile bir döngü kullanın. Numaralara ihtiyaç duymadığınızda [madde işaretli listeler](#interactive-task-lists) (`- item`) kullanın.

## HTML widget'ları

Başka hiçbir grafik türünün çizmediği bir kart için **HTML** (`html`) seçin. İşaretlemeyi `html` alanına koyun. `$nodeLabel.field` ifadeleri tam olarak bir [HTML çıktı eşleyicisi](./html-output-mapper-node.md) düğümündeki gibi çözümlenir, böylece bir şablon sayfa ile widget arasında değişmeden taşınır. Yukarı akışta oluşturulan HTML'yi, örneğin bir [LLM](./llm-node.md) düğümünün yanıtını göstermek için `html` alanını boş bırakın ve `valueField` ayarlayın (satırlar iç içe olduğunda `dataPath` ile).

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

### Action çıktısı

İlk HTML Chart Output'un sağında bir **Action** bağlantısı vardır. Bunu, biri kartla etkileşime girdiğinde çalışması gereken ilk adıma bağlayın. Bu dal üzerinden ulaşılan Chart Output düğümleri HTML türünü kullanmalı ve yollarını sonlandırmalıdır.

`colorChanger` etiketli bir kart için **Action → Switch** bağlayın. `color_change` durumunu **HTTP → Chart Output (HTML)** düğümüne, `redraw` durumunu doğrudan kendi HTML Chart Output'una bağlayın. HTML şablonunda olayı düğmenizin click işleyicisinden gönderin.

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

- `message`, seçtiğiniz, en fazla 1.024 karakterlik metindir. Action bağlantısından hemen sonra bir **Switch** koyun ve `color_change` ile `redraw` gibi mesajları kendi yollarına yönlendirmek için `$colorChanger.message` kullanın.
- `data` bir nesne, dizi, dize, sayı, boolean veya `null` olabilir. Onu `$colorChanger.data` olarak veya bir özellik için `$colorChanger.data.color` ile okuyun. Yalnızca veri göndermek için `window.heym.action(null, data)` çağırın. Sunucu en fazla 64 KiB JSON verisi kabul eder.
- [HTTP düğümü](./http-node.md) isteği sunucuda workflow'un kimlik bilgileriyle çalıştırır. Bir HTML Chart Output, HTTP düğümü `request` olarak adlandırılmışsa `$request.body` kullanarak yanıtı gösterebilir. Döndürülen HTML'deki düğmeler olayları ilk grafiğin Action bağlantısına geri gönderir. HTML döndürmeyen bir dal kartı olduğu gibi bırakır.

Workflow JSON'unda, ilk HTML düğümünden çıkan kenarda `sourceHandle` ayarlayın.

```json
{
  "id": "color-action",
  "source": "colorChanger",
  "sourceHandle": "action",
  "target": "typeSwitch"
}
```

Action dalı yalnızca bir action ile başlar. Dashboard'u açmak veya yenilemek ilk render'ı çalıştırır. Her action, dashboard sahibinin workflow erişimini kullanarak yeni bir çalıştırma başlatır. Action yanıtı, onu gönderen görüntüleyiciye gösterilir. Ayrıntı sayfasında dal ayrıca `$page.record` alır. Mesajı ve veriyi görüntüleyici girdisi olarak değerlendirin.

### Sandbox

Dashboard, HTML'yi kendi Content Security Policy'siyle bir `<iframe sandbox="allow-scripts">` içinde gösterir. Widget içeriği başka birinin kontrol ettiği verilerden, örneğin bir tablo satırından, bir HTTP yanıtından veya bir LLM yanıtından gelebilir; bu nedenle çerçeve onu dashboard'u görüntüleyen kişiden uzak tutar:

| Çalışır | Engellenir |
|-------|---------|
| Satır içi `<style>`, `<script>` ve SVG | Heym'in tanımlama bilgileri, localStorage ve oturumu: çerçevenin opak bir kaynağı vardır |
| `https:` ve `data:` URL'leri üzerinden stiller, betikler, görseller ve yazı tipleri | `fetch`, XHR, WebSocket, EventSource ve beacon'lar |
| Yeni sekmede açılan bağlantılar (yalnızca http(s) URL'leri ve Heym içindeki yollar) | Formlar, açılır pencereler, iletişim kutuları, indirmeler ve Heym sekmesinde gezinme |
| Animasyonlar ve zamanlayıcılar | İç içe çerçeveler, worker'lar, eklentiler ve `<base>` |

Çerçeve ilk değerlerini `$stats.open` gibi ifadelerle alır. Bir [Action dalı](#action-output), Heym dashboard'unda bir etkileşimden sonra güncellenmiş HTML sağlayabilir. Çerçeve, `color-scheme` aracılığıyla dashboard'un açık veya koyu temasını izler, saydam bir arka plana sahiptir ve içerik widget'tan daha uzun olduğunda kaydırılır. Aynı sandbox kuralları [Heym Work](../reference/heym-work.md) sayfalarında da geçerlidir.

## Durum çipleri

Bir `table`, bir sütunu renkli çipler olarak gösterebilir. Düğümün özelliklerinde **Status column** alanını (veya DSL'de `statusColumn`) bir sütun adına ayarlayın. Her değer beş tondan birini alır ve yaygın kelimeler yapılandırma gerektirmeden bir ton alır:

| Ton | Varsayılan kelimeler |
|------|---------------|
| `success` | success, successful, succeeded, done, complete, completed, approved, active, ok, paid, passed, healthy, resolved, won, delivered, published |
| `attention` | warning, attention, review, needs review, at risk, partial, degraded, overdue, unpaid, expiring |
| `failure` | failed, failure, error, errored, rejected, declined, blocked, lost, expired |
| `waiting` | pending, waiting, queued, running, in progress, processing, scheduled, draft, new, open |
| `neutral` | diğer her şey |

Eşleştirme büyük/küçük harfi, `_` ve `-` karakterlerini yok sayar, bu yüzden `IN_PROGRESS` ve `in-progress` ikisi de `waiting` olur. Diğer değerler için **Status tones** ekleyin; bir giriş o değer için varsayılanı geçersiz kılar:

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

Sunucu her değeri tonuna çözümler, böylece Heym ve Heym Work aynı renkleri gösterir.

## Bağlantı düğmeleri

Bir `table`, bir sütunu bağlantı açan düğmelere dönüştürebilir. Düğümün özelliklerinde **Link column** değerini (veya DSL'de `linkColumn` değerini) hücreleri bir URL içeren bir sütuna ayarlayın ve isteğe bağlı olarak **Link button text** (`linkLabel`) belirleyin. Her hücre, URL'sini yeni sekmede açan bir düğme olur. Düğme metni yoksa düğme yalnızca bir bağlantı simgesi gösterir:

| Hücre değeri | Açar |
|------------|-------|
| `https://jira.example.com/browse/T-1` | Başka bir siteyi yeni sekmede |
| `/dashboards` | Heym içindeki bir sayfayı yeni sekmede |

Yalnızca `http://` ve `https://` adresleri ile tek bir `/` ile başlayan yollar düğme olur. `javascript:` veya `//host` gibi diğer değerler düz metin olarak kalır ve boş bir hücre hiçbir şey göstermez.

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

Düğme, bir [satır bağlantısının](../tabs/dashboard-tab.md#detail-pages) yanında çalışır: düğmeye tıklamak bağlantısını yeni sekmede açar ve satırın başka herhangi bir yerine tıklamak yine de ayrıntı sayfasını açar.

## Ayrıntı sayfaları: `$page.record`

`?record=<value>` ile açılan bir dashboard, her widget workflow'unu bu değerle `$page.record` olarak çalıştırır. Bir tablo satırı bağlantısı böyle bir sayfa açar; bkz. [Ayrıntı sayfaları](../tabs/dashboard-tab.md#detail-pages). Kayıt olmadan açılan dashboard'da ve ifade iletişim kutusunda `$page.record` null olur. `page` etiketli bir düğüm onun yerine geçer.

Sayfanın hakkında olduğu tek kaydı almak için kullanın, örneğin bir [HTTP](./http-node.md) düğümünde:

```
https://crm.example.com/api/customers?id=$page.record
```

`$page.record`, tıklanan satırın alanları olan bir nesne değil, kendi değeridir, örneğin `V-1002`. Bu kaydı bir [DataTable](./datatable-node.md) içinde bulmak için kayıt sütununu değere göre filtreleyin: `find` işlemi ve `{"vendor_id": "$page.record"}` filtresi. `$page.record.id` gibi bir yol hiçbir şeye çözümlenmez, bu nedenle AI'ın oluşturduğu veya ince ayar yaptığı bir widget'ta bu alanlar düşürülür ve bunun yerine `$page.record` okunur.

Değer, herkesin düzenleyebileceği bir URL'den gelir. Dashboard yalnızca kayıt biçimindeki değerleri kabul eder (varsayılan olarak harfler, rakamlar, `-`, `_` ve `.`), ancak yine de onu güvenilmeyen girdi olarak değerlendirin: değeri düğümün değerleri kaçırdığı yerlere, örneğin bir HTTP sorgu parametresine veya bir [DataTable](./datatable-node.md) ya da ClickHouse filtre değerine geçirin ve sorgu metnini asla onunla dizeleri birleştirerek oluşturmayın. Widget'lar sayfayı kim açarsa açsın yine dashboard sahibi olarak çalışır.

## Veriler nasıl çözümlenir

1. `dataPath` ayarlanmışsa düğüm, bu noktalı yolu yukarı akış çıktısında izler.
2. Aksi takdirde bir dizi arar: üst düzey bir liste, bir `data` dizisi veya liste değerli ilk alan.
3. Doğrudan bir [Data Table](./datatable-node.md) düğümünden (`{id, data, created_at}`) gelen satırlar, sütunları `id` yanında üst düzeyde olacak şekilde okunur; böylece `labelField`, `valueField` ve `columns` tablonun kendi sütunlarını adlandırır.
4. `table` için her satır, `columns` (veya ilk satırın anahtarları) kullanılarak bir tablo satırı olur. `statusColumn` ile payload ayrıca o sütundaki her değerin tonunu taşır ve `linkColumn` ile bağlantı sütununu ve düğme metnini taşır.
5. `numeric` ve `gauge` için değer, ilk satırdaki `valueField` değerinden (veya ilk sayısal alandan) gelir.
6. `scatter` için her satır bir `[xField, yField]` noktası olur.
7. `text` için mesaj, ayarlandığında ilk satırdaki `valueField` değerinden, aksi takdirde statik `text` yapılandırmasından (o da yoksa ilk satırın ilk dize alanından) alınır.
8. `html` için işaretleme, ayarlandığında `html` şablonudur, aksi takdirde ilk satırdaki `valueField` değeridir. `text`ten farklı olarak asla başka bir dize alanına geri düşmez.

## Örnek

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

Gauge (tek değer ile aralık karşılaştırması):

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

Scatter (X/Y noktaları):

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

Proportion (paylara bölünmüş tek çubuk + yüzde açıklaması):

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

Area (doldurulmuş çoklu seri trendi):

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

Bar gauge (değerlerle satır başına gradyan gösterge):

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

Text (statik markdown mesajı — yukarı akış satırı gerekmez):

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

Text (dinamik — mesaj dizesi yukarı akışta üretilir ve `valueField` ile çekilir):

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

HTML (özel kart; değerler yukarı akış ifadelerinden gelir):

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

## Örnek AI prompt'ları

Bir widget'ı **AI** ile oluştururken aşağıdaki gibi prompt'lar her türe temiz biçimde eşlenir:

- **Bar** — "Son 6 ayın aylık gelirini örnek verilerle dikey çubuk grafik olarak göster."
- **Line** — "Son 14 gündeki günlük aktif kullanıcıları çizgi grafik olarak çiz."
- **Area** — "Son 24 saatteki bellek ve CPU kullanımını iki serili alan grafiği olarak göster. Örnek veri kullan."
- **Pie** — "Yürütme durumunu (success, error, cancelled) pasta grafik olarak böl."
- **Table** — "Yürütme sayısına göre ilk 10 workflow'u name ve runs sütunlarıyla kaydırılabilir tablo olarak göster. Örnek veri kullan."
- **Numeric** — "Bugünkü toplam workflow yürütmesini 'runs' birimiyle tek bir KPI olarak göster. Örnek veri kullan."
- **Gauge** — "Mevcut CPU kullanımını 0 ile 100 yüzde arasında bir gauge olarak göster."
- **Scatter** — "İstek gecikmesini payload boyutuna karşı örnek verilerle scatter grafiği olarak çiz."
- **Proportion** — "En çok kullandığım dilleri oran çubuğu olarak göster: Kotlin %49,64, JavaScript %23,73, TypeScript %11,64, Java %8,92, Python %6,06. Örnek veri kullan."
- **Bar gauge** — "Her birim (sda1–sda7) için boş disk alanını GB cinsinden bar gauge olarak göster. Örnek veri kullan."
- **HTML**: "Yayın hazırlığını ilerleme çubuğuyla %86 ve 14 kontrolden 12'si geçti olarak gösteren, gradyan arka planlı bir HTML kart ekle. Örnek veri kullan."
- **Text** — "Bir markdown kontrol listesi (bir işaretli öğe, iki işaretsiz) içeren bir metin widget'ı ekle veya en yeni 5 öğretici videoyu azalan sırada (5.'ten 1.'e) YouTube bağlantılarıyla listele — her satırın başına açık bir numara koy (`5. Title`, `4. Title`, …)."

## İlgili

- [Dashboard sekmesi](../tabs/dashboard-tab.md) — widget'ları oluşturun ve düzenleyin
- [Output düğümü](output-node.md) — normal workflow'lar için terminal düğüm
