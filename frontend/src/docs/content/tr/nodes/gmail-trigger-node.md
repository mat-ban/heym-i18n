# Gmail Trigger

**Gmail Trigger** düğümü, Gmail API aracılığıyla bir Gmail veya Google Workspace posta kutusunu izler ve her yeni e-posta için bir kez bir workflow başlatır. [IMAP Trigger](./imap-trigger-node.md) düğümünün yaptığı her şeyi aynı `email` çıkışıyla yapar ve yalnızca Gmail'in sunduklarını ekler: gelen kutusu sekmeleri (Birincil, Promosyonlar ve diğerleri), etiketler, takma adlar ve çalıştırma başladıktan sonra Heym'in e-posta üzerinde gerçekleştirdiği okundu olarak işaretleme gibi bir eylem.

## Genel Bakış

| Özellik | Değer |
|----------|-------|
| Girişler | 0 |
| Çıkışlar | 1 |
| Çıkış | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametreler

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail` credential (Google OAuth) |
| `pollIntervalMinutes` | Integer | Heym'in posta kutusunu ne sıklıkla kontrol ettiği. Minimum ve varsayılan `1` |
| `gmailMailbox` | String | Hangi postanın bir çalıştırma başlatacağı. Bkz. [Posta Kutuları](#mailboxes). Varsayılan `inbox` |
| `gmailLabelId` | String | `gmailMailbox` değeri `label` olduğunda Gmail etiket id'si. `gmailLabelName` görünen adını korur |
| `gmailAliases` | String[] | Yalnızca bu adreslerden birine gönderilen veya teslim edilen e-posta bir çalıştırma başlatır. Boş, herhangi bir adres anlamına gelir |
| `gmailAfterAction` | String | Çalıştırma başladıktan sonra Heym'in e-posta üzerinde ne yapacağı. Bkz. [Çalıştırma başladıktan sonra](#after-the-run-starts). Varsayılan `none` |
| `gmailDownloadAttachments` | Boolean | **Ekleri Drive'a indir**. Her eki çalıştırma sırasında workflow sahibinin Heym Drive'ına kaydeder. Varsayılan olarak kapalı |

Bu alanlar ifade değil düz değerler tutar: poller bunları herhangi bir çalıştırma var olmadan önce okur.

## Kurulum Kılavuzu

### 1. Bir `gmail` Credential Oluşturun

1. [Google Cloud Console](https://console.cloud.google.com) üzerinde **Gmail API**'yi etkinleştirin.
2. OAuth onay ekranını yapılandırın ve bir **Web uygulaması** OAuth istemcisi oluşturun. Uygulama test modundaysa Google hesabınızı test kullanıcısı olarak ekleyin.
3. `https://your-heym-domain/api/credentials/gmail/oauth/callback` adresini yetkili yönlendirme URI'si olarak kaydedin. Yerel geliştirme için tarayıcınızın Heym origin'ini aynı yolla kullanın.
4. **Dashboard → Credentials → Yeni → Gmail (OAuth2)** yolunu açın, bir ad, Client ID ve Client Secret girin, ardından **Bağlan**'a tıklayın ve izlenecek Gmail hesabıyla oturum açın.
5. Heym'in postanızı okumasına, göndermesine ve düzenlemesine izin verin (`gmail.modify`). Credential ardından bağlı adresi gösterir.

Token'lar depoda şifrelenir ve otomatik olarak yenilenir. `gmail.modify`, Heym'in postayı okumasına, etiketleri değiştirmesine ve postayı Çöp Kutusu'na taşımasına izin verir; ayrıca [Gmail Gönder](./gmail-send-node.md) düğümünün hesaptan göndermesini sağlar. Postayı kalıcı olarak silemez.

### 2. Düğümü Workflow'unuza Ekleyin

1. **Gmail Trigger** düğümünü tuvale sürükleyin ve `gmail` credential'ınızı seçin.
2. Bir **Posta Kutusu** seçin. **Bir etiket…** için hesabın etiketlerinden birini listeden seçin.
3. İsteğe bağlı olarak **Yalnızca şu adrese gönderilen e-posta** altında adresleri listeleyin. Hesabın kendi adresleri (birincil adres ve **E-postaları şu adresten gönder** takma adları) tıklayabileceğiniz chip'ler olarak görünür.
4. **Çalıştırma başladıktan sonra** ne olacağını seçin ve sonraki bir düğüm dosyalara ihtiyaç duyduğunda **Ekleri Drive'a indir** seçeneğini açın.

## Posta Kutuları

| `gmailMailbox` | Şunun için bir çalıştırma başlatır |
|----------------|------------------|
| `inbox` | Sekmesi ne olursa olsun gelen kutusundaki her e-posta |
| `primary` | **Birincil** sekmesindeki gelen kutusu e-postası; yani Sosyal, Promosyonlar, Güncellemeler veya Forumlar'da olmayan |
| `social`, `promotions`, `updates`, `forums` | O sekmedeki gelen kutusu e-postası |
| `important` | Gmail'in önemli olarak işaretlediği e-posta |
| `starred` | Yıldızladığınız e-posta |
| `sent` | Hesabın gönderdiği e-posta |
| `all` | Alınan tüm e-posta, arşivlenenler dahil (örneğin bir Gmail filtresinin gelen kutusunu atladığı posta). Hesabın kendi gönderdiği posta hariç tutulur |
| `label` | Seçilen etikete sahip e-posta |

Bir çalıştırma, e-posta posta kutusuna geldiğinde ve ayrıca daha sonra oraya taşındığında veya etiketlendiğinde başlar: bir e-postayı yıldızlamak bir `starred` çalıştırması başlatır, etiket uygulayan bir Gmail filtresi bir `label` çalıştırması başlatır. Posta kutusundan çıkıp geri gelen bir e-posta, tıpkı bir IMAP klasörüne geri taşınan bir mesaj gibi yeni bir çalıştırma başlatır. Taslaklar, Spam ve Çöp Kutusu asla çalıştırma başlatmaz.

## Takma Adlar

**Yalnızca şu adrese gönderilen e-posta** (`gmailAliases`) altında adresler olduğunda, bir e-posta yalnızca bu adreslerden biri `To`, `Cc`, `Delivered-To`, `X-Original-To` veya `X-Forwarded-To` adresleri arasında olduğunda bir çalıştırma başlatır. Eşleştirme büyük/küçük harfi yok sayar ve `gmail.com` adresleri için Gmail'in yok saydığı noktaları da yok sayar; böylece `jane.doe@gmail.com`, `janedoe@gmail.com` ile eşleşir.

Şunlar için kullanın:

- `sales@example.com` gibi bir **E-postaları şu adresten gönder** takma adı veya Google Workspace takma adı,
- `me+invoices@gmail.com` gibi bir artı adres. Bir artı adres yalnızca kendisiyle eşleşir: `me@gmail.com`, `me+invoices@gmail.com` adresine gönderilen postayla eşleşmez ve bunun tersi de geçerlidir.

## Çalıştırma başladıktan sonra

| `gmailAfterAction` | Gmail'deki etkisi |
|--------------------|-----------------|
| `none` | Hiçbir şey. E-posta olduğu gibi kalır (varsayılan) |
| `markRead` | E-postayı okundu olarak işaretler |
| `archive` | Gelen kutusundan kaldırır |
| `markReadAndArchive` | İkisi birden |
| `trash` | Çöp Kutusu'na taşır; Gmail orada 30 gün saklar |

Heym eylemi, çalıştırmanın sonucu ne olursa olsun, e-postanın çalıştırması başladıktan sonra uygular; çalıştırma insan incelemesi için beklediğinde veya başka bir [instance](../reference/cluster.md) üzerinde çalıştığında da. Çalıştırma hiç başlatılamadıysa e-postaya dokunulmaz. Gmail'in reddettiği bir eylem günlüğe yazılır ve sonraki e-posta yine çalışır. Heym postayı asla kalıcı olarak silmez.

Eylemi e-postayı posta kutusundan çıkaran bir trigger (arşivleme, Çöp Kutusu), aynı posta kutusundaki başka bir Gmail Trigger daha sonra poll yaparsa onun e-postayı kaçırmasına neden olabilir. Bu tür workflow'lara aynı trigger'ı verin veya bunun yerine `markRead` kullanın.

## Trigger Semantiği

- İlk poll, posta kutusunun nerede olduğunu kaydeder ve eski e-postayı **yeniden oynatmaz**.
- Her yeni e-posta, `trigger_source = "gmail"` ile ayrı bir çalıştırma başlatır; çok worker'lı ve çok instance'lı kurulumlarda da en fazla bir kez.
- Bir poll en fazla 50 e-posta çalıştırır; geri kalanı bir sonraki poll'da çalışır.
- Credential başka bir Google hesabına yeniden bağlandığında veya Gmail son poll'dan bu yana posta kutusu geçmişini artık tutmadığında (yaklaşık bir hafta kapalı kaldıktan sonra), trigger çalıştırma başlatmadan posta kutusunun nerede olduğunu yeniden kaydeder.
- Trigger'ı kapatıp yeniden açmak, posta kutusunun o andaki durumundan başlar.

## Çıkış Alanları

`email` payload'ı, IMAP `uid` olmadan [IMAP Trigger](./imap-trigger-node.md#output-fields) ile aynı alanlara (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`) ve ayrıca şunlara sahiptir:

| İfade | Açıklama |
|------------|-------------|
| `$nodeLabel.email.id` | Gmail mesaj id'si |
| `$nodeLabel.email.threadId` | Gmail thread id'si |
| `$nodeLabel.email.labelIds` | Mesajın Gmail etiketleri, örneğin `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | Gmail'in gövde için kısa önizlemesi |
| `$nodeLabel.attachments` | Her ek için bir öğe, e-posta sırasına göre |
| `$nodeLabel.file_ids` | Kaydedilen eklerin Drive dosya id'leri; toggle kapalıyken `[]` |
| `$nodeLabel.triggered_at` | Workflow yürütmesi için ISO zaman damgası |

## Heym Drive'daki Ekler

**Ekleri Drive'a indir**, [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive) düğümündeki gibi çalışır: aynı `attachments` öğe alanları ve `skipped_reason` değerleri, e-posta başına en fazla 10 ek ve her biri Drive dosya boyutu sınırının içinde. Heym, e-postayı çalıştırma sırasında Gmail id'siyle yeniden getirir, böylece çalıştırma sonrası eylemle Çöp Kutusu'na taşınan bir e-posta yine de okunabilir. Bu çalıştırmalar, Drive dosyalarının yaşadığı [main instance](../reference/cluster.md) üzerinde kalır.

## Örnek Workflow'lar

**Birincil gelen kutusu → özetle → okundu olarak işaretle**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger** etiketi `supportGmail`, Posta Kutusu **Birincil sekmesi**, Çalıştırma başladıktan sonra **Okundu olarak işaretle**
- **LLM** kullanıcı mesajı: `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**Fatura etiketi → PDF'leri oku → arşivle**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger** etiketi `invoiceGmail`, Posta Kutusu **Bir etiket…** `Invoices`, **Okundu olarak işaretle ve arşivle**
- **Agent** kullanıcı mesajı: `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## Notlar

- Gmail dışındaki e-posta sağlayıcıları için [IMAP Trigger](./imap-trigger-node.md) kullanın.
- Ek içerikleri asla workflow girdisine veya yürütme geçmişine girmez; yalnızca meta veriler girer.
- `sent` klasörünü izleyen ve aynı hesap üzerinden e-posta da gönderen bir workflow kendini yeniden başlatır. Önce alıcıya veya konuya göre filtreleyin.

## İlgili

- [Trigger'lar](../reference/triggers.md): her workflow giriş noktası
- [Üçüncü Taraf Entegrasyonları](../reference/integrations.md#gmail-oauth2): Gmail credential kurulumu
- [Kimlik Bilgisi Paylaşımı](../reference/credentials-sharing.md#gmail-mailbox-access): bir Gmail credential'ını paylaşmanın neleri sağladığı
- [Gmail Gönder](./gmail-send-node.md): aynı Gmail hesabından yanıtlayın
- [E-posta Gönder](./send-email-node.md): gelen e-postayı SMTP üzerinden yanıtlayın veya iletin
