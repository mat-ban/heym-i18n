# HTTP

**HTTP** düğümü, cURL sözdizimini kullanarak HTTP istekleri gerçekleştirir. Bir workflow başlangıç noktası olabilir (gelen kenar yok) veya yukarı akış düğümlerinden girdi alabilir.

## Genel Bakış

| Özellik | Değer |
|----------|-------|
| Girdiler | 0 veya 1 |
| Çıktılar | 1 |
| Çıktı | `$nodeLabel.status`, `$nodeLabel.body`, `$nodeLabel.headers` |

## Parametreler

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `label` | string | Düğüm tanımlayıcısı (camelCase) |
| `curl` | string | cURL komutu (örn. `curl -X GET https://api.example.com`) |

## Yanıt Formatı

```json
{
  "status": 200,
  "headers": { "content-type": "application/json", ... },
  "body": "response body or parsed JSON",
  "request": { "method": "POST", "url": "...", "headers": {...} }
}
```

## Yanıta Erişim

- `$httpNode.status` – HTTP durum kodu
- `$httpNode.body` – Yanıt gövdesi (string veya ayrıştırılmış JSON)
- `$httpNode.body.fieldName` – JSON alanlarına erişim
- `$httpNode.headers` – Yanıt başlıkları

## Örnek

```json
{
  "type": "http",
  "data": {
    "label": "fetchApi",
    "curl": "curl -X GET https://api.example.com/data"
  }
}
```

Başlıklar için `-H`, POST gövdesi için `-d` vb. ile cURL sözdizimini kullanın. curl'de olduğu gibi `-XDELETE`, `-X DELETE` olarak okunur ve kısa seçenekler birleşir: `-fsSL` yönlendirmeleri izler ve `-sXPOST`, `-s -X POST` anlamına gelir. `-L` ile başka bir şemaya, ana bilgisayara veya bağlantı noktasına izlenen bir yönlendirme yalnızca komutun `Accept`, `Content-Type` ve `User-Agent` başlıklarını taşır; `-H`, `-b`, `-u` veya bir credential'dan gelen başlıklar ilk origin'de kalır. İlk origin'e yapılan yönlendirme hepsini korur; aynı ana bilgisayarda http'den https'ye yükseltme ve başka bir origin'i ziyaret ettikten sonra geri dönen yönlendirme dahil olmak üzere, sunucunun çalıştırma sırasında ayarladığı çerezleri `-b` çereziyle birlikte gönderir. `--location-trusted` yönlendirmeleri izler ve komutun başlıklarını curl'ün yaptığı gibi her ana bilgisayara gönderir; yalnızca bu kimlik bilgilerine güvendiğiniz ana bilgisayarlar için kullanın. 307 veya 308 yönlendirmesi aynı yöntemi ve gövdeyi yeni konuma, başka bir origin dahil gönderir; 301, 302 ve 303 bir POST'u gövdesiz olarak GET'e dönüştürür. İfadeler curl string'inin herhangi bir yerinde kullanılabilir; URL, bir başlık veya tam bir başlık satırı dahil. Bir [Header credential](../reference/credentials.md) `key: value` biçimine çözümlenir, böylece `-H "$credentials.MyApiKey"` tam başlığı gönderir:

```
curl -X GET "https://api.example.com/search?q=$query.body.text.urlEncode()" -H "$credentials.MyApiKey"
```

`-u user:password` (Stripe, Twilio ve Mailgun'un API'lerini belgelediği şekilde) HTTP Basic kimlik doğrulaması gönderir; açık bir `-H "Authorization: ..."` önceliklidir ve çıktı bir Basic başlığını `Basic **` olarak gösterir. `--json '{...}'` bir JSON gövdesi gönderir ve komut bunları ayarlamadıkça `Content-Type` ile `Accept` başlıklarını `application/json` olarak ayarlar. Bir JSON gövdesi (`application/json` veya herhangi bir `application/*+json` türü), ifadeleri JSON açısından güvenli biçimde işler; böylece tırnak veya satır sonu içeren bir değer geçerli JSON olarak kalır. `+json` türlerinde, tırnak dışındaki ve kendisi JSON olan bir metin değeri olduğu gibi eklenir; böylece `-d '$json'` hazır bir JSON belgesini yine de iletebilir:

```
curl https://api.stripe.com/v1/customers -u "$credentials.Stripe:"
curl https://api.example.com/users --json '{"name": "$input.body.name"}'
```

Tekrarlanan `-d` seçenekleri curl'ün yaptığı gibi `&` ile birleştirilir; böylece `-d name=$input.body.name -d email=$input.body.email` her iki alanı da gönderir. `--data-urlencode "name=value"` ifadeleri doldurulduktan sonra ilk `=` sonrasındaki kısmı yüzde kodlamasıyla kodlar; böylece bir değerdeki `+`, `&` veya `#` o değerde kalır. `-G` verileri gövde yerine bir GET isteğinin URL sorgu dizesi olarak gönderir, tıpkı Stripe'ın liste endpoint'lerini belgelediği gibi; açık bir `-X` yine de yöntemi ayarlar. `-A`, `-b 'name=value'` ve `-e` `User-Agent`, `Cookie` ve `Referer` başlıklarını ayarlar ve `-H` ile verilen aynı başlık önceliklidir:

```
curl -G https://api.stripe.com/v1/customers -u "$credentials.Stripe:" -d limit=3
curl -G "https://quickbooks.api.intuit.com/v3/company/$input.body.realm/query" --data-urlencode "query=SELECT * FROM Customer WHERE PrimaryEmailAddr = '$input.body.email'"
```

`-I` (`--head`), `-X` yöntemi ayarlamadıkça bir `HEAD` isteği gönderir; curl gibi `-d`, `--data` veya `--json` seçeneklerini reddeder (`-G` ile veriler sorgu dizesine girer). `-x` (`--proxy`, `--proxy1.0`) kullanılmaz: düğüm URL'ye doğrudan bağlanır.

Bir ifade içindeki tırnak işaretleri ve boşluklar cURL komutuna değil, ifadeye aittir; bu nedenle string argüman alan metotlar satır içinde çalışır:

```
curl "https://r.jina.ai/$url.text.replaceAll("\n", "").strip()" -H "Authorization: $credentials.Jina"
```

## Credential ile Kimlik Doğrulama

`$credentials.Name`, her [credential](../reference/credentials.md) türü için farklı bir değere çözümlenir; bu nedenle başlık satırı türe bağlıdır:

| Credential türü | `$credentials.Name` şuna çözümlenir | Başlık |
|-----------------|---------------------------------|--------|
| Bearer | `Bearer <token>` | `-H "Authorization: $credentials.Name"` |
| Header | `<Header-Name>: <value>` | `-H "$credentials.Name"` |
| OpenAI, Custom, Cohere | Ham API anahtarı | `-H "Authorization: Bearer $credentials.Name"` |
| Google | Ham API anahtarı | `-H "x-goog-api-key: $credentials.Name"` |
| ElevenLabs | Ham API anahtarı | `-H "xi-api-key: $credentials.Name"` |
| Google Sheets, Google Drive | Süresi dolduğunda yenilenen taze bir OAuth access token | `-H "Authorization: Bearer $credentials.Name"` |
| GitHub, Notion, Sentry | Token | `-H "Authorization: Bearer $credentials.Name"` |

Bir Bearer credential zaten `Bearer ` önekini taşır; bu nedenle bir tane daha eklemek `Bearer Bearer …` gönderir. Google Sheets ve Google Drive credential'ları, credential'ın verildiği kapsamlar dahilinde, düğümünün kapsamadığı Google API'lerini çağırmanıza olanak tanır; örneğin bir spreadsheet'e sekme ekleme. Bir ad düz bir tanımlayıcı olmadığında (`-` içerdiğinde, bir rakamla başladığında veya ayrılmış bir sözcük olduğunda), köşeli parantez biçimini kullanın: `-H "Authorization: $credentials["my-api-key"]"`.

[AI Assistant](../reference/ai-assistant.md) veya [Chat](../tabs/chat-tab.md), kimlik doğrulama gerektiren ve hizmeti kapsayan özel bir düğümün bulunmadığı bir HTTP isteği oluşturduğunda, hangi credential'ın kullanılacağını sorar. Birini seçin, API farklı bir ad bekliyorsa önceden doldurulmuş başlık adını değiştirin; başlık satırını sizin için yazar. Asistan credential adlarını ve türlerini görür, değerlerini asla görmez. Uygun bir credential'ınız yoksa, soru bir tane oluşturmayı önerir. Gönderilen `request.headers` gibi düğümün çıktısına ulaşan gizli bilgiler, çalıştırma sonuçlarında maskelenir.

## Çıkış Güvenliği

- Varsayılan olarak URL, `http://` veya `https://` kullanmalı ve yalnızca genel adreslere çözümlenmelidir. Loopback, private, link-local, multicast ve cloud-metadata hedefleri engellenir.
- Heym, çözümlenen adresleri doğrular ve DNS rebinding'i önlemek için bağlantı hedefini sabitler. Koruma etkinken ortam proxy'leri devre dışı bırakılır. Yönlendirmeler varsayılan olarak izlenmez; bunları izlemek için cURL'ün `-L` seçeneğini ekleyin. Etkinleştirildiğinde, her yönlendirme adımı aynı genel adres politikasına göre denetlenir ve bağlanmadan önce sabitlenir.
- Dahili hizmetlere kasıtlı olarak bağlanan güvenilir self-hosted dağıtımlar `HEYM_HTTP_ALLOW_PRIVATE_URLS=true` ayarını yapabilir. Barındırılan veya çok kiracılı dağıtımlarda varsayılanı koruyun.

**v0.0.105 için yükseltme notu:** bu örnek genelinde geçerli politika artık Jira, Sentry, GitHub, Grist, Supabase, ClickHouse, özel LLM yürütme ve model keşfi, AI assistant, guardrails ve RAG embeddings tarafından kullanılan credential kaynaklı hedefleri de korur. Loopback, private veya link-local adreslere işaret eden mevcut credential'lar, güvenilir bir self-hosted örnekte `HEYM_HTTP_ALLOW_PRIVATE_URLS=true` etkinleştirilmediği sürece reddedilir. Koruma açıkken, korunan HTTP istemcileri `HTTP_PROXY` ve `HTTPS_PROXY` değişkenlerini yok sayar; devre dışı bırakma seçeneğinin etkinleştirilmesi bunları geri getirir. `SSL_CERT_FILE` veya `SSL_CERT_DIR` aracılığıyla yapılandırılan operatör CA paketleri desteklenmeye devam eder. ClickHouse, bağlantı açılmadan önce denetlenir ancak dial anında sabitlenmez; çünkü clickhouse-connect kendi urllib3 taşıma katmanını getirir.

## İlgili

- [Node Types](../reference/node-types.md) – Tüm düğüm türlerine genel bakış
- [Triggers](../reference/triggers.md) – Workflow giriş noktası olarak HTTP
- [Credentials Tab](../tabs/credentials-tab.md) – Kimlik doğrulamalı istekler için API anahtarları ekleme
