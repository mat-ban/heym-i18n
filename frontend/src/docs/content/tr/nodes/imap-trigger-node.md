# IMAP Trigger

**IMAP Trigger** düğümü, bir e-posta gelen kutusunu sabit aralıklarla yoklar ve yeni algılanan her mesaj için bir kez bir workflow başlatır. Destek triyajı, paylaşılan posta kutusu izleme ve onay posta kutuları gibi gelen e-posta otomasyonu için tasarlanmış, sıfır girişli bir trigger düğümüdür.

## Genel Bakış

| Özellik | Değer |
|----------|-------|
| Girişler | 0 |
| Çıkışlar | 1 |
| Çıkış | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametreler

| Parametre | Tür | Açıklama |
|-----------|-----|----------|
| `credentialId` | UUID | Sunucu, oturum açma bilgileri, posta kutusu ve SSL ayarlarını içeren `imap` credential |
| `pollIntervalMinutes` | Integer | Heym'in posta kutusunu yeni e-posta için ne sıklıkla kontrol edeceği |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. Çalıştırma sırasında her eki workflow sahibinin Heym Drive'ına kaydeder. Varsayılan olarak kapalı |

## Kurulum Kılavuzu

### 1. Bir `imap` Credential Oluşturun

1. **Settings → Credentials → New Credential** yolunu izleyin
2. **IMAP Email Inbox** türünü seçin
3. Şunları girin:
   - **IMAP Host** (örneğin `imap.gmail.com`)
   - **IMAP Port** (çoğu sağlayıcıda SSL/TLS için `993`)
   - **Username / Email**
   - **Password / App Password**
   - İsteğe bağlı **Mailbox** (varsayılan: `INBOX`)
4. Posta sunucunuz açıkça SSL olmayan IMAP gerektirmedikçe **Use SSL / TLS** seçeneğini etkin bırakın
5. Credential'ı kaydedin

### 2. Düğümü Workflow'unuza Ekleyin

1. **IMAP Trigger** düğümünü tuvale sürükleyin
2. Düğümü seçerek Properties panelini açın
3. `imap` credential'ınızı seçin
4. **Poll Interval (Minutes)** değerini `1`, `5` veya `15` gibi bir tamsayı değerine ayarlayın
5. Sonraki bir düğüm ekli dosyaların kendisine ihtiyaç duyduğunda, yalnızca adlarına değil, **Download attachments to Drive** seçeneğini açın

## Trigger Semantiği

- İlk yoklama, mevcut posta kutusu içeriğinin bir temel referansını oluşturur ve eski e-postaları **yeniden oynatmaz**.
- Sonraki yoklamalar, IMAP UID'si kaydedilen imleçten daha yeni olan her mesaj için bir kez tetiklenir.
- Posta kutusu `UIDVALIDITY` değeri değişirse, Heym yinelenen işlemeyi önlemek için imleci sıfırlar ve yeniden temel referans oluşturur.
- Trigger'ı farklı bir posta kutusuna yönlendirmek (credential, host, kullanıcı adı veya klasör) yeni bir başlangıç noktası oluşturur; böylece o posta kutusundaki mevcut mesajlar çalıştırılmaz.
- Her yeni e-posta, `trigger_source = "imap"` ile ayrı bir workflow yürütmesi başlatır.

## Çıkış Alanları

Düğüm tetiklendikten sonra, aşağı akış düğümleri şunlara erişebilir:

| İfade | Açıklama |
|------------|-------------|
| `$nodeLabel.email` | Tam olarak ayrıştırılmış e-posta payload'ı |
| `$nodeLabel.email.subject` | Çözümlenmiş konu |
| `$nodeLabel.email.from` | Ham `From` başlığı |
| `$nodeLabel.email.fromAddresses` | Ayrıştırılmış gönderen listesi |
| `$nodeLabel.email.toAddresses` | Ayrıştırılmış alıcı listesi |
| `$nodeLabel.email.ccAddresses` | Ayrıştırılmış CC listesi |
| `$nodeLabel.email.replyToAddresses` | Ayrıştırılmış reply-to listesi |
| `$nodeLabel.email.text` | Düz metin gövdesi |
| `$nodeLabel.email.html` | HTML gövdesi |
| `$nodeLabel.email.attachments` | Ek meta verileri dizisi (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Çözümlenmiş başlık nesnesi |
| `$nodeLabel.email.uid` | Yinelenenleri ayıklama veya günlükleme için IMAP UID |
| `$nodeLabel.attachments` | Ek başına bir öğe, e-postanın sırasına göre (aşağıya bakın) |
| `$nodeLabel.file_ids` | Kaydedilen eklerin Drive dosya kimlikleri; anahtar kapalıyken `[]` |
| `$nodeLabel.triggered_at` | Workflow yürütmesi için ISO zaman damgası |

## Heym Drive'daki ekler

**Download attachments to Drive** açıkken her ek, kaynak olarak IMAP Trigger ile workflow sahibinin [Drive](../tabs/drive-tab.md) alanına kaydedilir. `$nodeLabel.attachments` içindeki her öğe şunları içerir:

| Alan | Açıklama |
|-------|-------------|
| `id` | Drive dosya kimliği veya dosya kaydedilmediyse `null` |
| `filename` | Ekin dosya adı |
| `content_type` | MIME türü, örneğin `application/pdf` |
| `size_bytes` | Bayt cinsinden boyut |
| `download_url` | Drive indirme bağlantısı veya dosya kaydedilmediyse `null` |
| `skipped_reason` | Kaydedilen dosya için `null`, aksi halde `too_large`, `too_many` veya `unavailable` |

`$nodeLabel.file_ids`, Slack düğümünün `file_ids` değeriyle aynı biçime sahiptir. Bunları bir [Agent](./agent-node.md) düğümü kullanıcı mesajına koyun; ajan dosyaları dosya analiziyle açar veya bunları bir [Converter](./converter-node.md) ya da [Drive](./drive-node.md) düğümüne iletin.

Anahtar kapalıyken `$nodeLabel.attachments`, `$nodeLabel.email.attachments` ile aynı meta verileri (`filename`, `content_type`, `size_bytes`) içerir; böylece `attachments` okuyan ifadeler her iki modda da çalışır. `email.attachments` hiçbir zaman değişmez.

**Sınırlar:**

- Drive dosya boyutu sınırından büyük bir ek `too_large` ile atlanır; diğerleri yine de kaydedilir.
- E-posta başına en fazla 10 ek kaydedilir. Geri kalanlar `too_many` ile listelenir.
- Heym, çalıştırma başladığında e-postayı yeniden alır. E-posta silinmiş veya taşınmışsa ya da gelen kutusu yeniden oluşturulmuşsa (`UIDVALIDITY` değiştiyse), hiçbir şey kaydedilmez ve her öğe `unavailable` olur. Çalıştırma e-posta metniyle devam eder.
- Dolu disk gibi bir depolama hatası adımın başarısız olmasına yol açar ve kısmi dosya bırakmaz.
- E-posta okunmamış olarak kalır: Heym gelen kutusunu yalnızca okuma için açar.
- Bu çalıştırmalar, Drive dosyalarının bulunduğu [ana örnek](../reference/cluster.md) üzerinde kalır.

## Örnek Workflow

**Gelen destek e-postası → özetle → yönlendir**

```
imapTrigger → llm → condition → slack / sendEmail
```

- **IMAP Trigger** etiketi: `supportInbox`
- **LLM** kullanıcı mesajı: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**: `$supportInbox.email.subject.lower().contains("urgent")`

**Fatura gelen kutusu → PDF'i okuma → kaydetme**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- **IMAP Trigger** etiketi: `invoiceInbox`, **Download attachments to Drive** açık
- **Agent** kullanıcı mesajı: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** fatura başına bir satır ekler

## Notlar

- Birçok sağlayıcı IMAP erişimi için ana hesap parolası yerine **uygulama parolası** ister.
- Eklerin içeriği hiçbir zaman workflow girdisine veya çalıştırma geçmişine girmez; yalnızca meta veriler girer. Dosyaların kendisiyle çalışmak için **Download attachments to Drive** seçeneğini açın.
- İmza logosu gibi dosya adı olan satır içi görseller ek sayılır.
- Yeni e-postaları yönlendirmek veya kaydetmek için akışın aşağısında [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md) veya [DataTable](./datatable-node.md) düğümünü kullanın.

## İlgili

- [Triggers](../reference/triggers.md) – Tüm workflow giriş noktalarına genel bakış
- [Third-Party Integrations](../reference/integrations.md) – IMAP credential kurulumu
- [Credentials Tab](../tabs/credentials-tab.md) – `imap` credential'larını ekleyin ve yönetin
- [Send Email](./send-email-node.md) – Gelen mesajları yanıtlayın veya iletin
