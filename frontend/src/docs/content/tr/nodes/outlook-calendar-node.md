# Outlook Takvimi

Outlook.com veya Microsoft 365 takviminde uygun zamanı bulun ve Microsoft Teams bağlantıları, katılımcı e-postaları ve seçilen saatlerle toplantı davetleri oluşturun, güncelleyin veya silin. Bağlı Microsoft hesabı etkinliğin sahibidir; katılımcılar Outlook davetlerini e-posta ile alır. Kişisel Outlook.com, Hotmail ve Live hesaplarında ve Microsoft 365'teki (Exchange Online) iş veya okul takvimlerinde çalışır.

## Hesabınızı bağlama

1. [Microsoft Entra admin center](https://entra.microsoft.com) üzerinde **App registrations** yolunu açın ve [Outlook Mail](outlook-trigger-node.md) için kullandığınız uygulamayı seçin veya yeni bir kayıt oluşturun. Kimlerin bağlanacağına uyan desteklenen hesap türlerini seçin.
2. Bir **Web** yönlendirme URI'si ekleyin: `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback`. Yerel geliştirme için tarayıcınızın Heym origin'ini aynı yolla kullanın.
3. **API permissions** altında Microsoft Graph delegated izinlerini ekleyin: `Calendars.ReadWrite`, `User.Read` ve `offline_access`. Organizasyonunuz gerektirdiğinde admin consent verin.
4. **Certificates & secrets** altında bir client secret oluşturun ve **Value** değerini kopyalayın.
5. **Dashboard → Credentials → Yeni → Outlook Calendar (OAuth2)** yolunu açın, bir ad, Application (client) ID, client secret ve tenant girin, ardından **Bağlan**'a tıklayın ve takvimin hesabıyla oturum açın. Bu credential'ı düğümde seçin.

**Tenant** varsayılan olarak `common`'dur ve iş, okul ve kişisel hesapları kabul eder. Kimlerin bağlanabileceğini daraltmak için `organizations`, `consumers` veya organizasyonunuzun tenant ID'sini ya da alan adını (örneğin `contoso.com`) girin. Token'lar depoda şifrelenir ve otomatik olarak yenilenir. Bu, Outlook Mail'den ayrı bir credential'dır, bu nedenle bir takvim workflow'u posta kutusuna asla erişemez.

## İşlemler

| İşlem | Davranış | Gerekli alanlar |
| --- | --- | --- |
| `read` | Bir takvim için uygun ve meşgul aralıkları döndürür | Credential |
| `create` | Zamanlanmış bir etkinlik oluşturur, bir Teams toplantısı ekler ve e-posta davetleri gönderir | Başlık, başlangıç zamanı, bitiş zamanı |
| `update` | Verilen etkinlik alanlarını yamalar ve konukları bilgilendirir | Etkinlik ID'si ve en az bir değiştirilmiş alan |
| `delete` | Etkinliği siler ve konukları iptal hakkında bilgilendirir | Etkinlik ID'si |

## Yapılandırma

Aşağıdaki metin alanları ifadeleri kabul eder. İki onay kutusu dahil tüm alanlar, bu düğüm bir tool olarak eklendiğinde bir Agent tarafından sağlanabilir.

| Alan | Varsayılan | Amaç |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`, bağlı adres, takvim adlarınızdan biri (örneğin `Work`) veya bir takvim ID'si. `read` için başka bir kişinin e-posta adresi de kullanılabilir |
| `ocTimeZone` | `UTC` | Yerel tarihler ve yanıt süreleri için kullanılan IANA bölgesi, örneğin `Europe/Berlin` |
| `ocStartDate` | Geçerli saat | ISO tarih veya datetime olarak okuma aralığı başlangıcı |
| `ocEndDate` | Bir sonraki ayın ilk günü gece yarısı | Okuma aralığının hariç bitişi; maksimum aralık 60 takvim günüdür |
| `ocIncludeBusyDetails` | `false` | Yalnızca okuma: `busy_slots` içinde etkinlik başlıklarına ve katılımcılara izin ver; boolean, ifade alanı değil |
| `ocEventId` | Boş | Update/delete için etkinlik ID'si; Teams bağlantısını değil, döndürülen `event_id`'yi kullanın |
| `ocTitle` | Boş | Davet başlığı; create işleminde zorunludur |
| `ocDescription` | Boş | Davet metni |
| `ocStartTime` | Boş | Toplantı başlangıcı, örneğin `2026-11-10T14:00:00+01:00` |
| `ocEndTime` | Boş | Toplantı bitişi; başlangıçtan sonra olmalıdır |
| `ocAttendees` | Boş | Virgül/noktalı virgül/satır sonu ile ayrılmış e-postalar veya e-posta dizelerinden oluşan bir JSON dizisi |
| `ocLocation` | Boş | Teams toplantısının yanında isteğe bağlı oda veya adres |
| `ocTeamsMeeting` | `true` | Yalnızca create: takvim izin verdiğinde bir Teams toplantısı ekler; boolean, ifade alanı değil |

### Hangi takvim

- `primary` (veya kendi adresiniz) hesabın varsayılan takvimidir.
- `Work` veya `Family` gibi bir takvim adı, diğer takvimlerinizden birini seçer; adlar büyük/küçük harf farkı gözetilmeden eşleştirilir. İki takvim aynı adı paylaştığında takvim ID'sini kullanın.
- Başka bir kişinin e-posta adresi yalnızca `read` için çalışır. Heym onların free/busy bilgisini Microsoft'un schedule API'si aracılığıyla, Outlook'un Scheduling Assistant görünümüyle aynı şekilde okur. Microsoft 365'te bu, organizasyonunuzdaki iş arkadaşlarını kapsar; organizasyon dışında kişinin takvimini sizinle paylaşması gerekir. Etkinlikler yalnızca bağlı hesabın kendi takvimlerinde oluşturulur.
- `update` ve `delete`, etkinliği takvimlerinizden herhangi birinde ID'siyle bulur, bu nedenle bu alanı kullanmazlar.

### Uygun zaman aralıkları

6 Kasım'da varsayılan okuma, seçilen saat diliminde 6 Kasım'daki geçerli saatten **1 Aralık 00:00**'a kadar olan dönemi kapsar. Yedi gün istemek, bir sonraki aya uzanmak veya pencereyi kısaltmak için `ocEndDate` iletin. 60 günden uzun bir aralık, ters çevrilmiş bir aralık veya geçersiz bir tarih Microsoft çağrılmadan önce reddedilir.

**Meşgul**, **Geçici**, **Dışarıda** (ofis dışında) olarak gösterilen veya bilinmeyen durumdaki etkinlikler zamanı bloke eder. **Boş** ve **Başka yerde çalışıyor** etkinlikleri bloke etmez ve iptal edilmiş toplantılar asla bloke etmez. Yinelenen toplantılar tekrarlarına açılır ve tüm gün süren bir etkinlik, seçilen saat diliminde tüm günlerini bloke eder. Meşgul aralıklar birleştirilir ve istenen pencereden çıkarılır. `available_slots`, `start` ve `end` zaman damgalarına sahip sürekli boşluklar içerir; bunları toplantı boyutunda slotlara bölmez veya çalışma saatlerini uygulamaz.

Uygunluğu okunamayan bir takvim veya iş arkadaşı hata döndürür, asla boş bir meşgul listesi döndürmez. Uygunluğu okumak bir slot rezerve etmez.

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

### Meşgul etkinlik ayrıntılarını dahil etme

**Uygun Zaman Aralıklarını Oku** altında, her etkinliğin `title` ve `attendees` bilgilerini meşgul slotlara eklemek için **Meşgul Etkinlik Ayrıntılarını Dahil Et** (`ocIncludeBusyDetails: true`) seçeneğini etkinleştirin. Varsayılan olarak **kapalıdır**: bu durumda etkinlik başlıkları hiç istenmez ve meşgul slotlar `{start, end}` şeklini korur.

Etkinleştirildiğinde, engelleyen her etkinlik `{start, end, title, attendees}` ile kendi meşgul slotu olur; çakışan etkinlikler ayrı kalır, böylece her biri ayrıntılarını korur. `attendees`, konukların e-posta adreslerini odalar ve diğer kaynaklar olmadan listeler ve konuğu olmayan bir etkinlik için boş bir listedir. Başka bir kişinin takviminde `title` yalnızca organizasyonu etkinlik konularını paylaştığında görünür ve özel etkinlikler için `null` olur; `attendees` ise her zaman `null`'dur. `available_slots` ve `count` her iki durumda da aynıdır.

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

Genel bir rezervasyon workflow'u için, etkinlik ayrıntılarını workflow'un çıktısına ve geçmişine dahil etmeyi amaçlamıyorsanız seçeneği kapalı tutun.

### Benimle randevu alma

1. Workflow sahibinin credential'ı ve `ocCalendarId: "primary"` ile bir `read` düğümü çalıştırın.
2. `available_slots` alanını rezervasyon arayüzünüzde görüntüleyin. Ziyaretçi başlangıç/bitiş saatlerini seçer ve bir e-posta adresi girer.
3. `email`, `startTime` ve `endTime` değerlerini workflow girdileri olarak iletin. Uygunluk değişmiş olabileceğinden etkinliği oluşturmadan önce seçilen aralığı yeniden kontrol edin.
4. **Aynı sahibin credential'ıyla** `create` çalıştırın. Ziyaretçinin bir Microsoft hesabına ihtiyacı yoktur; e-postası bir katılımcıdır ve bir Teams daveti alır.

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

Outlook davetleri etkinlik oluşturulduğunda, değişiklikleri güncellendiğinde ve iptalleri silindiğinde e-posta ile gönderir; yeter ki toplantıyı bağlı hesap düzenlemiş olsun. Başkasının düzenlediği bir toplantıyı silmek onu yalnızca bu takvimden kaldırır. Free/busy kontrolü ve etkinlik oluşturma ayrı isteklerdir, bu nedenle eşzamanlı rezervasyonlar rezervasyon uygulamasında koordinasyon gerektirir.

### Teams toplantıları

**Teams toplantısı ekle** varsayılan olarak açıktır. İş ve okul hesapları, davete katılım bağlantısı eklenmiş bir Teams toplantısı alır. Kişisel Outlook.com hesapları Microsoft Graph aracılığıyla Teams toplantısı oluşturamaz, bu nedenle etkinlik toplantı olmadan oluşturulur ve `teams_status` değeri `unavailable` olur. Yüz yüze toplantılar için seçeneği kapatın.

### Exchange Server (şirket içi)

Bir `outlook_calendar` credential'ı, Microsoft hesabı yerine bir organizasyonun kendi Exchange Server'ına oturum açabilir (**Şununla oturum aç → Exchange Server (şirket içi)**: e-posta adresi ve Windows parolası; isteğe bağlı kullanıcı adı ve sunucu). Her işlem aynı şekilde çalışır; bir iş arkadaşının free/busy bilgisi Exchange availability'den gelir. Exchange Server'da Teams yoktur, bu nedenle etkinlikler bağlantı olmadan oluşturulur ve `teams_status` değeri `unavailable` olur.

### Güncellemeler

Boş alanlar mevcut değerlerini korur. Yeniden zamanlamak için hem başlangıç hem bitiş zamanlarını sağlayın. Sağlanan katılımcı listesi mevcut konukların yerini alır; hepsini kaldırmak için JSON dizesi `[]` kullanın. Teams toplantısı korunur. Bir Teams toplantısının açıklamasını değiştirmek, Teams'in ona eklediği katılım ayrıntıları dahil davet metnini değiştirir; `teams_url` çalışmaya devam eder.

## Çıktı

| İşlem | Çıktı alanları |
| --- | --- |
| `read` | `available_slots`, `busy_slots`, `count`, `calendar_id`, `time_zone`, `start`, `end` |
| `create` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event`, `calendar_id` |
| `update` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event` |
| `delete` | `event_id`, `deleted: true` |

`teams_status`, katılım bağlantısı mevcut olduğunda `ready`, Teams henüz döndürmediğinde `pending`, hesap Teams toplantıları oluşturamadığında `unavailable` ve etkinlikte toplantı yoksa `off` olur. `web_link`, etkinliği Outlook web'de açar. Etkinlik başka bir takvime taşındığında etkinlik ID'leri aynı kalır.

Aşağı akış düğümlerinde `$Availability.available_slots` veya `$Booking.teams_url` kullanın. Her işlem ayrıca `status: "success"` ve ilgili `operation` bilgisini döndürür.

## İlgili

- [Google Meet](google-meet-node.md) – Google Calendar için
- [Outlook Trigger](outlook-trigger-node.md)
- [Credentials](../reference/credentials.md)
- [Üçüncü Taraf Entegrasyonları](../reference/integrations.md)
- [Kimlik Bilgisi Paylaşımı](../reference/credentials-sharing.md)
- [Agent](agent-node.md)
