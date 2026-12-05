# Outlook Gönder

**Outlook Gönder** düğümü, Outlook.com veya Microsoft 365 (iş veya okul) posta kutusundan Microsoft Graph aracılığıyla e-posta gönderir. [E-posta Gönder](./send-email-node.md) düğümünün tüm alanlarına (To, Cc, Bcc, Subject, Body ve Drive ekleri) sahiptir ve [Outlook Trigger](./outlook-trigger-node.md) ile aynı `outlook` credential'ını kullanır. Microsoft, SMTP için parola ile oturum açmayı kullanımdan kaldırıyor, bu nedenle bir Microsoft posta kutusundan göndermenin yolu budur. Gönderilen e-posta, posta kutusunun **Gönderilmiş Öğeler** klasöründe görünür.

## Genel Bakış

| Özellik | Değer |
|----------|-------|
| Girişler | 1 |
| Çıkışlar | 1 |
| Çıkış | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## Parametreler

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook` credential (Microsoft OAuth) |
| `fromAddress` | expression | İsteğe bağlı. Gönderilecek başka bir adres: hesabın bir takma adı veya adına gönderme izni olan paylaşılan bir posta kutusu. Boş bırakılırsa oturum açmış hesap olarak gönderilir |
| `to` | expression | Alıcı(lar). Birden fazla için virgülle ayırın; `"Doe, John" <john@example.com>` gibi alıntılı bir ad tek alıcı sayılır |
| `cc` | expression | Bilgi (carbon-copy) alıcı(lar) |
| `bcc` | expression | Gizli bilgi (blind carbon-copy) alıcı(lar). Diğer alıcılardan gizlenir |
| `subject` | expression | E-posta konusu |
| `emailBody` | expression | E-posta gövdesi. `<p>`, `<div>`, `<table>` veya `<br>` gibi HTML etiketleri içeren bir gövde HTML olarak, diğer her şey metin olarak gönderilir |
| `attachments` | expression | Eklenecek virgülle ayrılmış [Drive](./drive-node.md) dosya ID'leri. Yalnızca workflow sahibine ait veya ekiplerinden biriyle paylaşılan dosyalar eklenebilir |

Boş bırakılan konu veya gövde boş kalır. Her metin alanı `$` ifadelerini kabul eder ve düğüm bir tool olarak eklendiğinde her biri bir [Agent](./agent-node.md) düğümüne bırakılabilir.

## Kurulum Kılavuzu

1. [Outlook Trigger kurulumu](./outlook-trigger-node.md#setup-guide) bölümünde açıklandığı gibi bir `outlook` credential'ı oluşturun. Gönderme, `Mail.ReadWrite`, `User.Read` ve `offline_access` yanında Microsoft Graph delegated `Mail.Send` iznini gerektirir.
2. **Outlook Gönder** düğümünü tuvale sürükleyin ve credential'ı seçin.
3. Hesap olarak göndermek için **From** alanını boş bırakın veya başka bir adres girin. Hesabın kendi adresleri alanın altında gösterilir.
4. **To**, **Subject** ve **Body** alanlarını, isteğe bağlı olarak **Cc**, **Bcc** ve **Attachments** alanlarını doldurun.

### Outlook Gönder'den önce bağlanmış credential'lar

Bu düğüm var olmadan önce bağlanmış bir Outlook credential'ına yalnızca `Mail.ReadWrite` izni verilmişti ve bu izin gönderme yapamaz. Trigger'ları çalışmaya devam eder. Onunla göndermek için uygulamanın API izinlerine `Mail.Send` ekleyin, ardından **Credentials** bölümünde credential'ı açıp yeniden **Bağlan**'a tıklayın. O zamana kadar düğüm credential'ın altında bir hatırlatıcı gösterir ve bir çalıştırma göndermeden önce başarısız olur.

### Exchange Server (şirket içi)

Bir organizasyonun kendi Exchange Server'ına oturum açan `outlook` credential'ı, Exchange Web Services aracılığıyla gönderir ve Gönderilmiş Öğeler'de bir kopya tutar. `Mail.Send` izni veya yeniden bağlanma söz konusu değildir; bkz. [Exchange Server oturum açma](../reference/integrations.md#exchange-server-on-premises).

## Gönderen Adresi

Exchange kimin hangi adres olarak gönderebileceğine karar verir. Bir takma addan gönderme, organizasyon izin verdiğinde çalışır ve paylaşılan bir posta kutusundan gönderme, o posta kutusunda **Farklı Gönder** izni gerektirir. Microsoft From adresini reddettiğinde düğüm, Microsoft'un gerekçesiyle başarısız olur.

## Örnek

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

## Notlar

- Büyük ekler (3 MB ve üzeri) parçalar halinde yüklenir, böylece bir mesaj posta kutusunun izin verdiği kadar büyük olabilir (Microsoft 365'te varsayılan olarak 35 MB).
- Ekleri olan bir çalıştırma, Drive dosyalarının depolandığı bir cluster'ın main instance'ında çalışır. Ekleri yoksa herhangi bir instance'ta çalışabilir.
- Diğer e-posta sağlayıcıları için [E-posta Gönder](./send-email-node.md) kullanın.

## İlgili

- [Outlook Trigger](./outlook-trigger-node.md): yeni Outlook e-postasında bir workflow başlatın
- [Gmail Gönder](./gmail-send-node.md): Gmail için aynı düğüm
- [E-posta Gönder](./send-email-node.md): herhangi bir SMTP sunucusu üzerinden gönderin
- [Üçüncü Taraf Entegrasyonları](../reference/integrations.md#outlook-mail-oauth2): Outlook credential kurulumu
- [Kimlik Bilgisi Paylaşımı](../reference/credentials-sharing.md#outlook-mailbox-access): bir Outlook credential'ını paylaşmanın neleri sağladığı
