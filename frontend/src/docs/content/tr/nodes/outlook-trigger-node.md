# Outlook Trigger

**Outlook Trigger** düğümü, Microsoft Graph aracılığıyla bir Outlook.com veya Microsoft 365 (iş veya okul) posta kutusunu izler ve her yeni e-posta için bir kez bir workflow başlatır. [IMAP Trigger](./imap-trigger-node.md) düğümünün yaptığı her şeyi aynı `email` çıkışıyla yapar ve Outlook'un sunduklarını ekler: Odaklanmış ve Diğer gelen kutusu, posta klasörleri, işaretlenmiş e-posta, takma adlar ve çalıştırma başladıktan sonra Heym'in e-posta üzerinde gerçekleştirdiği okundu olarak işaretleme gibi bir eylem.

## Genel Bakış

| Özellik | Değer |
|----------|-------|
| Girişler | 0 |
| Çıkışlar | 1 |
| Çıkış | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametreler

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook` credential (Microsoft OAuth) |
| `pollIntervalMinutes` | Integer | Heym'in posta kutusunu ne sıklıkla kontrol ettiği. Minimum ve varsayılan `1` |
| `outlookMailbox` | String | Hangi postanın bir çalıştırma başlatacağı. Bkz. [Posta Kutuları](#mailboxes). Varsayılan `inbox` |
| `outlookFolderId` | String | `outlookMailbox` değeri `folder` olduğunda posta klasörü id'si. `outlookFolderName`, `Inbox / Invoices` gibi yolunu korur |
| `outlookFlaggedOnly` | Boolean | **Yalnızca işaretlenmiş e-posta**. Posta kutusundaki yalnızca işaretlenmiş e-posta bir çalıştırma başlatır. Bkz. [İşaretlenmiş e-posta](#flagged-email). Varsayılan olarak kapalı |
| `outlookAliases` | String[] | Yalnızca bu adreslerden birine gönderilen veya teslim edilen e-posta bir çalıştırma başlatır. Boş, herhangi bir adres anlamına gelir |
| `outlookAfterAction` | String | Çalıştırma başladıktan sonra Heym'in e-posta üzerinde ne yapacağı. Bkz. [Çalıştırma başladıktan sonra](#after-the-run-starts). Varsayılan `none` |
| `outlookDownloadAttachments` | Boolean | **Ekleri Drive'a indir**. Her eki çalıştırma sırasında workflow sahibinin Heym Drive'ına kaydeder. Varsayılan olarak kapalı |

Bu alanlar ifade değil düz değerler tutar: poller bunları herhangi bir çalıştırma var olmadan önce okur.

## Kurulum Kılavuzu

### 1. Bir `outlook` Credential Oluşturun

1. [Microsoft Entra admin center](https://entra.microsoft.com) üzerinde **App registrations → New registration** yolunu açın. **Supported account types** altında bağlanması gereken hesapları seçin: herhangi bir organizasyon artı kişisel Microsoft hesapları veya yalnızca organizasyonunuz.
2. Bir **Web** yönlendirme URI'si ekleyin: `https://your-heym-domain/api/credentials/outlook/oauth/callback`. Yerel geliştirme için tarayıcınızın Heym origin'ini aynı yolla kullanın.
3. **API permissions** altında Microsoft Graph delegated izinlerini ekleyin: `Mail.ReadWrite`, `Mail.Send`, `User.Read` ve `offline_access`. Organizasyonunuz kullanıcıların uygulamalara onay vermesine izin vermiyorsa bir yönetici **Grant admin consent**'e tıklar.
4. **Certificates & secrets** altında bir client secret oluşturun ve **Value** değerini kopyalayın.
5. **Dashboard → Credentials → Yeni → Outlook Mail (OAuth2)** yolunu açın, bir ad, **Application (client) ID**, client secret ve **Tenant** girin, ardından **Bağlan**'a tıklayın ve izlenecek posta kutusuyla oturum açın.

| Tenant | Kimler bağlanabilir |
|--------|-----------------|
| `common` (varsayılan) | İş, okul ve kişisel Microsoft hesapları |
| `organizations` | Herhangi bir iş veya okul hesabı |
| `consumers` | Yalnızca Outlook.com, Hotmail ve Live hesapları |
| `contoso.com` gibi bir tenant id veya alan adı | Yalnızca o organizasyonun hesapları |

Token'lar depoda şifrelenir ve otomatik olarak yenilenir. `Mail.ReadWrite`, Heym'in postayı okumasına, okundu olarak işaretlemesine ve klasörler arasında taşımasına izin verir; `Mail.Send` ise [Outlook Gönder](./outlook-send-node.md) düğümünün posta kutusundan göndermesini sağlar. Heym postayı asla kalıcı olarak silmez. Credential bağlandığında bağlı adresi gösterir.

### 2. Düğümü Workflow'unuza Ekleyin

1. **Outlook Trigger** düğümünü tuvale sürükleyin ve `outlook` credential'ınızı seçin.
2. Bir **Posta Kutusu** seçin. **Bir klasör…** için hesabın klasörlerinden birini listeden seçin; iç içe klasörler yollarını gösterir.
3. Yalnızca işaretlediğiniz e-posta için çalıştırma başlatmak üzere **Yalnızca işaretlenmiş e-posta** seçeneğini açın.
4. İsteğe bağlı olarak **Yalnızca şu adrese gönderilen e-posta** altında adresleri listeleyin. Hesabın kendi adresleri (birincil adres ve takma adları) tıklayabileceğiniz chip'ler olarak görünür.
5. **Çalıştırma başladıktan sonra** ne olacağını seçin ve sonraki bir düğüm dosyalara ihtiyaç duyduğunda **Ekleri Drive'a indir** seçeneğini açın.

### Exchange Server (şirket içi)

Microsoft 365 yerine kendi Exchange Server'ını çalıştıran bir organizasyon için `outlook` credential'ında **Şununla oturum aç → Exchange Server (şirket içi)** seçeneğini seçin ve e-posta adresi ile Windows parolasını girin; kullanıcı adı (boş bırakılırsa e-posta adresiyle oturum açılır) ve sunucu isteğe bağlıdır. Heym posta kutusunu Exchange Web Services aracılığıyla okur; bkz. [Exchange Server oturum açma](../reference/integrations.md#exchange-server-on-premises). Exchange Server'da bulunmayan **Odaklanmış** ve **Diğer** dışında her posta kutusu çalışır. Exchange parolayı reddederse trigger, credential güncellenene kadar poll yapmayı durdurur.

## Posta Kutuları

| `outlookMailbox` | Şunun için bir çalıştırma başlatır |
|------------------|------------------|
| `inbox` | Gelen kutusuna alınan her e-posta |
| `focused` | **Odaklanmış** içindeki gelen kutusu e-postası |
| `other` | **Diğer** içindeki gelen kutusu e-postası |
| `important` | Posta alan herhangi bir klasörde yüksek önem derecesiyle işaretlenmiş e-posta |
| `sent` | Hesabın gönderdiği e-posta (Gönderilmiş Öğeler) |
| `all` | Alınan tüm e-posta, arşivlenenler ve dosyalananlar dahil. Gönderilmiş Öğeler, Taslaklar, Silinmiş Öğeler, Gereksiz E-posta ve Giden Kutusu hariç tutulur |
| `folder` | Seçilen klasördeki e-posta; örneğin bir Outlook kuralının postayı dosyaladığı klasör |

Bir çalıştırma, posta kutusuna bir e-posta alındığında başlar. Bir Outlook kuralının bir klasöre dosyaladığı posta o klasör için sayılır. Eski e-postayı elle bir klasöre taşımak bir çalıştırma başlatmaz; eski e-postayı kendiniz seçmek istediğinizde **Yalnızca işaretlenmiş e-posta** kullanın.

## İşaretlenmiş e-posta

**Yalnızca işaretlenmiş e-posta** (`outlookFlaggedOnly`) açıkken seçilen posta kutusundaki yalnızca işaretlenmiş e-posta bir çalıştırma başlatır:

- Bir e-postayı işaretlemek, e-posta ne kadar eski olursa olsun bir sonraki poll'da çalıştırmasını başlatır.
- Zaten işaretli olarak gelen bir e-posta (örneğin bir kural tarafından) da bir çalıştırma başlatır.
- Trigger açılmadan önce işaretlenmiş e-posta çalıştırma başlatmaz.
- Bir e-postanın işaretini kaldırıp yeniden işaretlemek başka bir çalıştırma başlatır. Bir işareti tamamlandı olarak işaretlemek, işareti kaldırmak sayılır.

Her posta kutusuyla birleşir: **Gelen Kutusu** artı **Yalnızca işaretlenmiş e-posta** gelen kutusundaki işaretlere, **Tüm posta** her yerdeki işaretlere tepki verir. Trigger, posta kutusu başına en fazla 1.000 işaretlenmiş e-postayı takip eder.

## Takma Adlar

**Yalnızca şu adrese gönderilen e-posta** (`outlookAliases`) altında adresler olduğunda, bir e-posta yalnızca bu adreslerden biri `To`, `Cc`, `Delivered-To`, `X-Original-To` veya `X-Forwarded-To` adresleri arasında olduğunda bir çalıştırma başlatır. Eşleştirme büyük/küçük harfi yok sayar.

Şunlar için kullanın:

- `sales@contoso.com` gibi bir Microsoft 365 takma adı (posta kutusunun ek adresi),
- `me+invoices@contoso.com` gibi bir artı adres. Bir artı adres yalnızca kendisiyle eşleşir.

## Çalıştırma başladıktan sonra

| `outlookAfterAction` | Outlook'taki etkisi |
|----------------------|-------------------|
| `none` | Hiçbir şey. E-posta olduğu gibi kalır (varsayılan) |
| `markRead` | E-postayı okundu olarak işaretler |
| `archive` | Arşiv klasörüne taşır |
| `markReadAndArchive` | İkisi birden |
| `delete` | Silinmiş Öğeler'e taşır; orada kurtarılabilir durumda kalır |

Heym eylemi, çalıştırmanın sonucu ne olursa olsun, e-postanın çalıştırması başladıktan sonra uygular; çalıştırma insan incelemesi için beklediğinde veya başka bir [instance](../reference/cluster.md) üzerinde çalıştığında da. Çalıştırma hiç başlatılamadıysa e-postaya dokunulmaz. Outlook'un reddettiği bir eylem (örneğin Arşiv klasörü olmayan bir posta kutusunda **Arşiv**) günlüğe yazılır ve sonraki e-posta yine çalışır. Heym postayı asla kalıcı olarak silmez.

## Trigger Semantiği

- İlk poll, posta kutusunun nerede olduğunu kaydeder ve eski e-postayı **yeniden oynatmaz**.
- Her yeni e-posta, `trigger_source = "outlook"` ile ayrı bir çalıştırma başlatır; çok worker'lı ve çok instance'lı kurulumlarda da en fazla bir kez.
- Alındıktan sonra 10 dakikaya kadar posta kutusunda görünen e-posta yine de çalıştırmasını başlatır.
- Bir poll en fazla 50 e-posta çalıştırır; geri kalanı bir sonraki poll'da çalışır.
- Hesabı, posta kutusunu, klasörü veya **Yalnızca işaretlenmiş e-posta** seçeneğini değiştirmek, çalıştırma başlatmadan posta kutusunun nerede olduğunu yeniden kaydeder.
- Trigger'ı kapatıp yeniden açmak, posta kutusunun o andaki durumundan başlar.

## Çıkış Alanları

`email` payload'ı, IMAP `uid` olmadan [IMAP Trigger](./imap-trigger-node.md#output-fields) ile aynı alanlara (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`) ve ayrıca şunlara sahiptir:

| İfade | Açıklama |
|------------|-------------|
| `$nodeLabel.email.id` | Outlook mesaj id'si (e-posta klasörler arasında taşındığında aynı kalır) |
| `$nodeLabel.email.conversationId` | Outlook konuşma id'si |
| `$nodeLabel.email.folderId` | E-postanın bulunduğu klasörün id'si |
| `$nodeLabel.email.categories` | E-postanın Outlook kategorileri, örneğin `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal` veya `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` veya `other` |
| `$nodeLabel.email.flagged` | E-postanın işaretli olup olmadığı |
| `$nodeLabel.email.isRead` | Poll e-postayı gördüğünde okunmuş olup olmadığı |
| `$nodeLabel.email.webLink` | E-postayı Outlook web'de açan bağlantı |
| `$nodeLabel.email.snippet` | Outlook'un gövde için kısa önizlemesi |
| `$nodeLabel.attachments` | Her ek için bir öğe, e-posta sırasına göre |
| `$nodeLabel.file_ids` | Kaydedilen eklerin Drive dosya id'leri; toggle kapalıyken `[]` |
| `$nodeLabel.triggered_at` | Workflow yürütmesi için ISO zaman damgası |

## Heym Drive'daki Ekler

**Ekleri Drive'a indir**, [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive) düğümündeki gibi çalışır: aynı `attachments` öğe alanları ve `skipped_reason` değerleri, e-posta başına en fazla 10 ek ve her biri Drive dosya boyutu sınırının içinde. Heym, e-postayı çalıştırma sırasında Outlook id'siyle yeniden getirir, böylece çalıştırma sonrası eylemle Arşiv'e veya Silinmiş Öğeler'e taşınan bir e-posta yine de okunabilir. Bu çalıştırmalar, Drive dosyalarının yaşadığı [main instance](../reference/cluster.md) üzerinde kalır.

## Örnek Workflow'lar

**Odaklanmış gelen kutusu → özetle → okundu olarak işaretle**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** etiketi `supportOutlook`, Posta Kutusu **Odaklanmış Gelen Kutusu**, Çalıştırma başladıktan sonra **Okundu olarak işaretle**
- **LLM** kullanıcı mesajı: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**Bir e-postayı işaretle → takip görevi oluştur**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** etiketi `flaggedOutlook`, Posta Kutusu **Gelen Kutusu**, **Yalnızca işaretlenmiş e-posta** açık
- **Agent** kullanıcı mesajı: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Fatura klasörü → PDF'leri oku → arşivle**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** etiketi `invoiceOutlook`, Posta Kutusu **Bir klasör…** `Inbox / Invoices`, **Okundu olarak işaretle ve Arşiv'e taşı**
- **Agent** kullanıcı mesajı: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Notlar

- Gmail için [Gmail Trigger](./gmail-trigger-node.md), diğer e-posta sağlayıcıları için [IMAP Trigger](./imap-trigger-node.md) kullanın. Microsoft 365 artık IMAP üzerinden parola kabul etmiyor, bu nedenle Outlook posta kutuları için bu düğümü tercih edin.
- Trigger, oturum açmış kullanıcının kendi posta kutusunu okur.
- Ek içerikleri asla workflow girdisine veya yürütme geçmişine girmez; yalnızca meta veriler girer.
- `sent` klasörünü izleyen ve aynı hesap üzerinden e-posta da gönderen bir workflow kendini yeniden başlatır. Önce alıcıya veya konuya göre filtreleyin.

## İlgili

- [Trigger'lar](../reference/triggers.md): her workflow giriş noktası
- [Üçüncü Taraf Entegrasyonları](../reference/integrations.md#outlook-mail-oauth2): Outlook credential kurulumu
- [Kimlik Bilgisi Paylaşımı](../reference/credentials-sharing.md#outlook-mailbox-access): bir Outlook credential'ını paylaşmanın neleri sağladığı
- [Outlook Gönder](./outlook-send-node.md): aynı Outlook posta kutusundan yanıtlayın
- [E-posta Gönder](./send-email-node.md): gelen e-postayı SMTP üzerinden yanıtlayın veya iletin
