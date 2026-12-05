# Çalıştırma Geçmişi Şifreleme

Çalıştırma geçmişi şifreleme, bir workflow'un çalıştırmalarının girdilerini, çıktılarını ve node sonuçlarını bekleme durumunda şifreli tutar. Varsayılan olarak kimse onları görmez; workflow sahibi ve instance yöneticileri de dahil. Birinin bir çalıştırmaya ihtiyacı olduğunda, kişi onun kilidini [Execution History](./execution-history.md) içinde açar, sunucu yalnızca o istek için şifresini çözer ve kilit açma [denetim günlüğüne](./audit.md) yazılır.

## Ne zaman kullanılır

Formlardan, sohbetlerden ve gelen kutularından gelen kişisel veriler, İK ve bordro adımları, hasta veya müşteri kayıtları, ödeme bilgileri gibi çalıştırmaları insanların göz atmasının uygun olmadığı veriler taşıyan production workflow'ları için kullanın. Workflow çalışmaya ve geçmişini tutmaya devam eder; yalnızca içerik mühürlenir ve açmak, herkesin yapabileceği bir tıklama yerine kaydedilen bir karardır.

[Workflow Analizi](./workflow-analysis.md) raporu, bir workflow'un kişisel veri işlediği veya başkalarıyla paylaşıldığı göründüğünde bunu açmayı önerir.

## Etkinleştirme

Workflow'u açın, tüm düğümlerin seçimini kaldırın ve workflow düzeyindeki **Properties** panelinde **Encrypt run history** seçeneğini açın. Bunu yalnızca workflow sahibi değiştirebilir; işbirlikçiler durumunu görür. Her değişiklik `workflow.run_history_encryption` olarak `enabled=true` veya `enabled=false` ile denetlenir.

Ayar o andan itibaren geçerlidir:

- Açıkken yazılan çalıştırmalar şifrelenir; onları ne başlatmış olursa olsun: webhook'lar, trigger'lar, cron, MCP, Portal, board'lar, dashboard widget'ları ve tuvaldeki editör test çalıştırmaları.
- Şifrelenmiş bir çalıştırmanın başlattığı sub-workflow çalıştırmaları da şifrelenir.
- Kapatmak hiçbir şeyin şifresini çözmez. Açıkken kaydedilen çalıştırmalar şifreli kalır.

## Neler saklanır

| Çalıştırmanın parçası | Saklanma biçimi |
|-----------------|-----------|
| Girdiler, çıktılar | Şifreli |
| Node çıktıları, hatalar, tool çağrıları, inceleme ayrıntıları | Şifreli |
| Hangi node'ların çalıştığı, durumları ve süreleri | Düz, böylece zaman çizelgeleri, analitik ve uyarılar çalışmaya devam eder |
| Durum, başlangıç zamanı, süre, trigger, instance | Her çalıştırmada olduğu gibi düz |

Bir çalıştırma hâlâ sürerken, diğer instance'ların onu okuduğu registry satırı, girdilerini ve node sonuçlarını aynı şekilde mühürlenmiş olarak tutar.

Bir [eşzamanlılık kuyruğunda](./webhooks.md#concurrency-limit-and-queued-runs) bekleyen veya [Yük Dağıtımı](./cluster.md) üzerinden geçen bir çalıştırma da arkasında bir kuyruk satırı bırakır. Girdileri ve sonucunun çıktılar kısmı aynı anahtarla mühürlenir ve onu çalıştıran instance bunların şifresini bellekte çözer.

Ayar çalıştırma geçmişini kapsar. LLM ve Agent çağrıları ayrıca [Trace'ler](../tabs/traces-tab.md) olarak kaydedilir ve bunlar çalıştırma geçmişinden ayrı tutulur.

Şifreleme AES-256-GCM'dir. Her çalıştırma, workflow sahibine ait ve o kullanıcı için tutulan rastgele bir sırdan türetilen bir anahtarla mühürlenir. Sır, sunucunun `ENCRYPTION_KEY` değeriyle sarılır, hiçbir API tarafından döndürülmez ve credential'lar gibi [anahtar rotasyonu](./security.md#rotating-the-key) ile yeniden şifrelenir. Her şifreli metin kendi çalıştırmasına bağlanır, bu nedenle başka bir çalıştırmaya kopyalanamaz.

## Bir çalıştırmanın kilidini açma

Şifrelenmiş çalıştırmalar her iki geçmiş iletişim kutusunda bir kilit simgesi gösterir. Birini seçmek, verilerinin yerine **Encrypted run** gösterir.

1. **Unlock**'a tıklayın.
2. İletişim kutusunda onaylayın. Hesabınızın, workflow'un, çalıştırmanın ve zamanın denetim günlüğüne yazılacağını size söyler.
3. Çalıştırma, oturumun geri kalanı boyunca girdileri, çıktıları ve node sonuçlarıyla açılır.

Geçmiş iletişim kutuları, şifrelenmiş bir çalıştırmanın verilerini kilidi açılana kadar asla almaz, bu nedenle veriler önceden ağ üzerinden gitmez. Kilit açma, workflow'a en az okuma erişimi gerektirir ve sahipler, işbirlikçiler ve yöneticiler için aynı şekilde `workflow.history_unlock` olarak `permission` ve `owned` alanlarıyla denetlenir. Reddedilen bir kilit açma `outcome=denied` ile denetlenir.

Kilitli bir çalıştırma, kilidi açılana kadar **Bring to Canvas** ile veya çift tıklanarak tuvale getirilemez. Kilitli bir çalıştırmaya giden bir execution bağlantısı önce **Open this encrypted run?** diye sorar ve onaylamak aynı denetlenen kilit açmadır.

Geçmiş araması sunucuda çalışır ve şifrelenmiş bir çalıştırmayı yalnızca workflow'u, durumu ve trigger'ı ile eşleştirir. Bu oturumda kilidini açtığınız çalıştırmalar, her iki geçmiş iletişim kutusunda tarayıcınızda içerikleriyle de eşleştirilir.

## Çalışan bir çalıştırmayı izleme

Tuval, böyle bir workflow'un hâlâ süren veya bir [inceleme](./human-in-the-loop.md) bekleyen bir çalıştırmasına **Open live**, bir execution bağlantısı veya birini takip etme yoluyla bağlandığında, önce **Watch this encrypted run?** diye sorar (duraklamış bir çalıştırma için **Open this encrypted run?**). Editörde başlattığınız ve inceleme için duraklayan bir çalıştırma da tuval onu izlemeye devam etmeden önce sorar. Siz onaylayana kadar hiçbir şey akış halinde gelmez. Onay `workflow.live_run_unlock` olarak denetlenir ve çalıştırma ardından girdileri ve node sonuçlarıyla, nihai sonucu dahil akış halinde gelir. Editörde bir çalıştırma başlatan kişi onu doğrudan izler.

[Heym Work](./heym-work.md), şifrelenmiş çalıştırmaları Activity ve Quick Drawer'da aynı şekilde gösterir ve aynı denetlenen adımla kilitlerini açar.

## Şifrelenmiş çalıştırmaları neler atlar

Çalıştırma içeriğini okuyan diğer her şey, şifrelenmiş çalıştırmaları dışarıda bırakır ve kaç tanesini dışarıda bıraktığını söyler:

| Okuyucu | Davranış |
|--------|----------|
| Chat `get_workflow_run_history` (ayrıca MCP üzerinden `heym_chat`) | Çalıştırmaları şifrelenmiş olanlar olmadan listeler, `encrypted_runs_skipped` ekler; şifrelenmiş bir çalıştırmanın ayrıntısını reddeder |
| Chat `get_recent_executions` | Şifrelenmiş çalıştırmaları dışarıda bırakır, `encrypted_runs_skipped` ekler |
| [Heym düğümü](../nodes/heym-node.md) **Get Execution History** | Şifrelenmiş çalıştırmaları `executions` dışında bırakır, `encrypted_skipped` ekler |
| Çalıştırma durumu URL'si ve MCP `heym_execution_status` | Çıktıları yalnızca çalıştırmayı başlatan çağırana, kuyruğa alınmış yanıtının döndürdüğü `status_token` (MCP: `run_token`) ile döndürür; diğer herkes durumu `encrypted: true` ile ve çıktı olmadan alır |
| [Evals](../tabs/evals-tab.md) örnek girdileri | Şifrelenmemiş en son çalıştırmayı kullanır |
| Geçmiş araması | Şifrelenmiş çalıştırmaların workflow adı, durumu ve trigger'ıyla eşleşir, içerikleriyle asla |

Sayımlar ve süreler şifrelenmiş çalıştırmaları yine de içerir, bu nedenle [Analytics](../tabs/analytics-tab.md), [Alerts](../tabs/alerts-tab.md) ve durum dökümleri değişmez. Duraklamış bir çalıştırmayı sürdüren işler, örneğin bir [Human-in-the-Loop](./human-in-the-loop.md) devamı veya bir [Board](../tabs/board-tab.md) zinciri, devam etmek için sunucuda şifresini çözer ve verileri asla göstermez.

## İlgili

- [Execution History](./execution-history.md)
- [Denetim Günlüğü](./audit.md)
- [Güvenlik](./security.md)
- [Workflow Analizi](./workflow-analysis.md)
