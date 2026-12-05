# Gmail Gönder

**Gmail Gönder** düğümü, Gmail veya Google Workspace hesabından Gmail API aracılığıyla e-posta gönderir ve [Gmail Trigger](./gmail-trigger-node.md) ile aynı `gmail` credential'ını kullanır. [E-posta Gönder](./send-email-node.md) düğümünün tüm alanlarına (To, Cc, Bcc, Subject, Body ve Drive ekleri) sahiptir ve ayarlanacak bir App Password veya SMTP sunucusu yoktur. Gönderilen e-posta, hesabın **Gönderilenler** posta kutusunda görünür.

## Genel Bakış

| Özellik | Değer |
|----------|-------|
| Girişler | 1 |
| Çıkışlar | 1 |
| Çıkış | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## Parametreler

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail` credential (Google OAuth) |
| `fromAddress` | expression | İsteğe bağlı. Hesabın **E-postaları şu adresten gönder** adreslerinden biri. Boş bırakılırsa hesap olarak, Gmail'in hesap için gösterdiği adla gönderilir |
| `to` | expression | Alıcı(lar). Birden fazla için virgülle ayırın; `"Doe, John" <john@example.com>` gibi alıntılı bir ad tek alıcı sayılır |
| `cc` | expression | Bilgi (carbon-copy) alıcı(lar) |
| `bcc` | expression | Gizli bilgi (blind carbon-copy) alıcı(lar). Diğer alıcılardan gizlenir |
| `subject` | expression | E-posta konusu |
| `emailBody` | expression | E-posta gövdesi. `<p>`, `<div>`, `<table>` veya `<br>` gibi HTML etiketleri içeren bir gövde, düz metin alternatifiyle birlikte HTML olarak gönderilir |
| `attachments` | expression | Eklenecek virgülle ayrılmış [Drive](./drive-node.md) dosya ID'leri. Yalnızca workflow sahibine ait veya ekiplerinden biriyle paylaşılan dosyalar eklenebilir |

Boş bırakılan konu veya gövde boş kalır. Her metin alanı `$` ifadelerini kabul eder ve düğüm bir tool olarak eklendiğinde her biri bir [Agent](./agent-node.md) düğümüne bırakılabilir.

## Kurulum Kılavuzu

1. [Gmail Trigger kurulumu](./gmail-trigger-node.md#setup-guide) bölümünde açıklandığı gibi bir `gmail` credential'ı oluşturun. Aynı credential hem okur hem gönderir: `gmail.modify` ikisini de kapsar, bu nedenle bir Gmail Trigger'ı zaten çalıştıran bir credential yeniden bağlanmadan gönderebilir.
2. **Gmail Gönder** düğümünü tuvale sürükleyin ve credential'ı seçin.
3. Hesap olarak göndermek için **From** alanını boş bırakın veya altında gösterilen hesap adreslerinden birine tıklayın. Liste, birincil adresi ve Gmail ayarlarında tanımlanmış **E-postaları şu adresten gönder** takma adlarını içerir.
4. **To**, **Subject** ve **Body** alanlarını, isteğe bağlı olarak **Cc**, **Bcc** ve **Attachments** alanlarını doldurun.

## Gönderen Adresi

Gmail yalnızca hesabın sahip olduğu bir adres olarak gönderir: birincil adresi veya doğrulanmış bir **E-postaları şu adresten gönder** takma adı. **From** başka bir adresi gösterdiğinde, Gmail sessizce birincil adresten göndermek yerine düğüm herhangi bir şey gönderilmeden önce net bir hatayla başarısız olur.

## Örnek

Çalıştırmayı `supportGmail` etiketiyle bir Gmail Trigger'ın başlattığı bir e-postayı yanıtlayın:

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

## Notlar

- Gmail, ekler dahil 35 MB'a kadar mesaj kabul eder.
- `message_id` ve `thread_id`, gönderilen e-posta için Gmail'in id'leridir; e-postayı daha sonra etiketleyen veya arayan bir düğüm içindir.
- Ekleri olan bir çalıştırma, Drive dosyalarının depolandığı bir cluster'ın main instance'ında çalışır. Ekleri yoksa herhangi bir instance'ta çalışabilir.
- Diğer e-posta sağlayıcıları için [E-posta Gönder](./send-email-node.md) kullanın.

## İlgili

- [Gmail Trigger](./gmail-trigger-node.md): yeni Gmail e-postasında bir workflow başlatın
- [Outlook Gönder](./outlook-send-node.md): Outlook ve Microsoft 365 için aynı düğüm
- [E-posta Gönder](./send-email-node.md): herhangi bir SMTP sunucusu üzerinden gönderin
- [Üçüncü Taraf Entegrasyonları](../reference/integrations.md#gmail-oauth2): Gmail credential kurulumu
- [Kimlik Bilgisi Paylaşımı](../reference/credentials-sharing.md#gmail-mailbox-access): bir Gmail credential'ını paylaşmanın neleri sağladığı
