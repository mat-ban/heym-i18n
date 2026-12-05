# Slack Trigger

**Slack Trigger** düğümü, Slack Events API webhook'larını alan ve bir workflow'u otomatik olarak başlatan sıfır girişli bir giriş noktasıdır. Slack'in URL doğrulama challenge'ını işler ve istek imzalarını bir signing secret ile doğrular.

## Genel Bakış

| Özellik | Değer |
|----------|-------|
| Girişler | 0 |
| Çıkışlar | 1 |
| Çıkış | `$nodeLabel.event`, `$nodeLabel.headers` |

## Parametreler

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `credentialId` | UUID | `slack_trigger` kimlik bilgisi veya signing secret içeren bir `slack_bot` kimlik bilgisi |
| `slackEventScope` | string | Bir çalıştırmayı ne başlatır: `all` (varsayılan, her olay), `messages` (bir kişinin kanaldaki veya DM'deki mesajı), `directMessages` (bota gönderilen DM'ler), `mentions` (bottan bahsedilir), `channel` (tek bir kanaldaki mesajlar) |
| `slackEventChannel` | string | `channel` kapsamı için kanal ID'si, ör. `C0123ABCD` |
| `slackEventFilesOnly` | boolean | **Yalnızca dosyalı mesajlar**: bir çalıştırma yalnızca mesaj dosya içerdiğinde başlar. Trigger'dan sonra dosyaları Heym Drive'a kaydetmek için **Download files** içeren bir [Slack](./slack-node.md) düğümü ekleyin. |

## Tek Slack uygulaması, çok sayıda workflow

Bir Slack uygulamasının Event Subscriptions altında tek bir Request URL'si vardır. Düğüm panelinde ve Slack Bot kimlik bilgisi iletişim kutusunda gösterilen kimlik bilgisi olay URL'sini, `<Heym URL>/api/slack/events/<credential id>`, kullanın. Kimlik bilgisini kullanan her Slack Trigger uygulamanın olaylarını duyar ve her biri yalnızca kendi kapsamı için başlar: bir workflow DM'lere yanıt verirken bir diğeri `#support` kanalını izleyebilir. Uygulamayı yalnızca o workflow'un duyması gerektiğinde düğümün kendi webhook URL'si çalışmaya devam eder.

## Doğrudan mesajlar

DM'lerde başlamak için uygulamanın `im:history` kapsamına, `message.im` bot olayına ve "Allow users to send Slash commands and messages from the messages tab" seçeneğiyle açılmış **Messages Tab**'a ihtiyacı vardır. Bir Slack Bot kimlik bilgisinden gelen manifest üçünü de ayarlar. Bir DM, `$nodeLabel.event.channel_type` değeri `im` olarak gelir ve `$nodeLabel.event.channel` adresine verilen yanıt aynı DM'de yanıtlar.

## Kurulum Kılavuzu

### 1. Bir `slack_trigger` Credential'ı Oluşturun

1. **Settings → Credentials → New Credential** yolunu izleyin
2. **Slack Trigger (Signing Secret)** türünü seçin
3. Slack App'inizden **Signing Secret**'ı yapıştırın:
   - Slack'te: **App settings → Basic Information → App Credentials → Signing Secret**
4. Credential'ı kaydedin

### 2. Düğümü Workflow'unuza Ekleyin

1. Workflow canvas'ını açın
2. **Slack Trigger**'ı düğüm panelinden canvas'a sürükleyin
3. Özellikler panelini açmak için düğüme tıklayın
4. `slack_trigger` credential'ınızı seçin
5. Panelde gösterilen **Webhook URL**'sini kopyalayın

### 3. Slack App'inizi Yapılandırın

1. Slack App ayarlarınızda **Event Subscriptions** bölümüne gidin
2. **Enable Events** seçeneğini açın
3. Webhook URL'sini **Request URL** alanına yapıştırın
4. Slack bir URL doğrulama challenge'ı gönderir — Heym milisaniyeler içinde otomatik olarak yanıt verir
5. Alan yeşile döner: ✓ Verified
6. İhtiyacınız olan **Bot Events**'e abone olun (örn. `message.channels`, `reaction_added`)
7. Değişikliklerinizi kaydedin ve istemde bulunulursa uygulamayı workspace'inize yeniden yükleyin

## Çıkış Alanları

Düğüm tetiklendikten sonra, aşağı akış düğümleri şunlara erişebilir:

| İfade | Açıklama |
|------------|-------------|
| `$nodeLabel.event` | Tam Slack event nesnesi |
| `$nodeLabel.event.type` | Event türü (örn. `"message"`, `"reaction_added"`) |
| `$nodeLabel.event.text` | Mesaj metni (uygun olduğunda) |
| `$nodeLabel.event.user` | Event'i tetikleyen Slack kullanıcı ID'si |
| `$nodeLabel.event.channel` | Kanal ID'si |
| `$nodeLabel.event.ts` | Event zaman damgası |
| `$nodeLabel.event.files` | Mesajla paylaşılan dosyalar, varsa |
| `$nodeLabel.headers` | Slack'ten gelen temizlenmiş HTTP header'ları |

## Örnek Workflow

**Slack mesajı → LLM yanıtı → Slack gönderimi:**

```
slackTrigger → llm → slack
```

- **slackTrigger** etiketi: `slackEvent`
- **LLM** kullanıcı mesajı: `"Reply to this Slack message: $slackEvent.event.text"`
- **Slack** mesajı: `$llm.text`

## Güvenlik

- İstekler, signing secret'ınız ile **HMAC-SHA256** kullanılarak doğrulanır
- **5 dakikadan** eski zaman damgaları reddedilir (replay attack önleme)
- Hassas header'lar (`x-slack-signature`, `authorization` vb.) aşağı akış düğümlerine ulaşmadan önce çıkarılır
- Hiçbir credential ayarlanmamışsa düğüm doğrulama olmadan çalışır — yalnızca yerel test için önerilir

## Notlar

- Heym hemen `200 OK` ile yanıt verir ve workflow'u arka planda çalıştırır — bu, Slack'in 3 saniyelik yanıt gereksinimini karşılar
- Webhook URL'si düğüm ID'sinden türetilir ve workflow yeniden adlandırılsa bile asla değişmez
- Workflow başına yalnızca bir `slackTrigger` düğümü gereklidir; farklı event türlerini yönlendirmek için aşağı akışta **Switch** veya **Condition** düğümlerini kullanın
