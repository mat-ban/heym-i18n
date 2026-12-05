# Heym

**Heym** düğümü; workflow'ları, yürütme geçmişini ve [kanban board'larını](../tabs/board-tab.md) okur ve [Heym Chat](../tabs/chat-tab.md) uygulamasına mesaj gönderir. Instance envanterleri, yürütme özetleri veya board'daki kartlar hakkında raporlar oluşturmak ya da bir workflow'dan Heym asistanına görev devretmek için kullanın.

## Genel Bakış

| Özellik | Değer |
|----------|-------|
| Girişler | 1 |
| Çıkışlar | 1 veya 2 (OUT ve QUESTION) — Send Chat Message yanıtı beklerken ve sohbet geçmişini kaydederken |
| İşlemler | `listWorkflows`, `getWorkflow`, `getExecutionHistory`, `getBoard`, `getBoardColumn`, `getBoardCardId`, `sendChatMessage` |
| Credential | Gerekli değil |

## Parametreler

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `heymOperation` | Select | Hangi okumanın gerçekleştirileceği |
| `heymWorkflowId` | UUID | Hedef workflow. `getWorkflow` ve `getExecutionHistory` için gereklidir. Erişebildiğiniz her workflow'u okumak için `getExecutionHistory` üzerinde `all` olarak ayarlayın. Expression destekler. |
| `heymLimit` | String | Döndürülecek maksimum satır sayısı. **Her şeyi döndürmek için boş bırakın veya `0` girin** — varsayılan budur. Expression destekler. |
| `heymStatus` | String | `getExecutionHistory` için isteğe bağlı durum filtresi. Expression destekler. |
| `heymSinceDays` | String | `getExecutionHistory` için isteğe bağlı gün cinsinden geriye bakış. Expression destekler. |
| `heymBoardId` | UUID | `getBoard` için **Board ID**. Board sekmesi URL'sindeki board UUID'sini kullanın. |
| `heymBoardColumnId` | UUID | `getBoardColumn` için **Column ID**. `getBoard` çıktısındaki bir sütun UUID'sini kullanın. |
| `heymBoardCardId` | UUID | `getBoardCardId` için **Card ID**. `getBoardColumn` çıktısındaki bir kart UUID'sini veya kart URL'sinin son bölümünü kullanın. |
| `heymChatMessage` | String | `sendChatMessage` için **Message**. Gerekli, en fazla 20.000 karakter. Expression destekler. |
| `heymChatNoHistory` | Boolean | **Don't save chat history**. Varsayılan olarak kapalı. |
| `heymChatContinue` | Boolean | **Continue a conversation**. Varsayılan olarak kapalı. **Don't save chat history** ile birlikte açık olamaz. |
| `heymChatConversationId` | UUID | Devam ettirilecek **Conversation ID**. **Continue a conversation** açıkken gösterilir. Expression destekler. |
| `heymChatFireAndForget` | Boolean | **Don't wait for the reply**. Varsayılan olarak kapalı. |

Workflow seçici, erişebildiğiniz her workflow'u listeleyen aranabilir bir açılır menüdür. Get Execution History için ilk öğesi **All workflows**'tur.

Adıyla erişilebilir bir board seçmek için aranabilir seçiciyi kullanın. Bir sütun veya kart için önce board'unu seçin, ardından sütunu adıyla ya da kartı başlığıyla seçin. Seçim, ilgili ID alanını doldurur. UUID veya bir expression'ı doğrudan bu alana da yazabilirsiniz. Heym bir Agent aracı olarak bağlıyken, agent'ın çalışma zamanında sağlaması için ID'nin yanındaki Agent simgesini kullanın.

## Erişim Kapsamı

Sonuçlar, **çalıştırmanın ait olduğu kullanıcıya** göre kapsamlandırılır — credential'larının ve global değişkenlerinin çözümlendiği aynı kullanıcıya:

- **Workflow'u birileri çalıştırır.** Canvas'tan, API'den, bir yürütme token'ından, Chat'ten veya MCP'den başlatılan bir çalıştırma, onu başlatan kişinin erişimiyle okur. Paylaşılan bir workflow'u çalıştıran bir iş arkadaşı, sahibinin değil, kendi açabildiği workflow'ları görür.
- **Kimse çalıştırmaz.** Cron, portal, platform olayı, anonim webhook ve diğer tetiklenen çalıştırmalar **workflow sahibine** aittir; bu nedenle düğüm sahibin erişimiyle okur.

Bu kullanıcı için görünür küme şunlardır:

- sahip olduğu workflow'lar,
- doğrudan onunla paylaşılan workflow'lar,
- üyesi olduğu bir ekiple paylaşılan workflow'lar,
- [instance yöneticisi](../tabs/workflows-tab.md#instance-administration) olduğunda instance'taki her workflow.

Bu nedenle aynı workflow, kimin çalıştırdığına bağlı olarak farklı sonuçlar döndürebilir. Bu düğüm üzerine kurulu zamanlanmış bir rapor her Cron çalıştırmasında sahibin görünümünü döndürürken, onu editörden test eden bir ekip arkadaşı kendi görünümünü görür.

> **Write erişimi tetiklenen çalıştırmalara ulaşır.** Bir workflow üzerinde **Write** yetkisi olan herkes, bir Heym düğümünün önüne Cron veya başka bir trigger koyabilir. Bu çalıştırma sahibe aittir; bu nedenle sahibin erişimiyle okur ve çıktısı, iş arkadaşlarının açabileceği workflow çalıştırma geçmişine düşer. Erişebildiklerinize erişmemesi gereken kişilere **Read** verin, bkz. [Workflow'ları Paylaşma](../reference/workflow-organization.md#sharing-workflows). Bir workflow'un çalıştırma verilerini her Heym düğümünün dışında tutmak için [Çalıştırma Geçmişi Şifreleme](../reference/run-history-encryption.md) özelliğini açın: şifrelenmiş çalıştırmalar sayılır ancak hiçbir zaman listelenmez. Sırları düğüm alanlarına yapıştırmak yerine credential'larda tutun, çünkü **Get Workflow** düğüm yapılandırmasını kaydedildiği haliyle döndürür.

Erişemediğiniz bir workflow ile var olmayan bir workflow aynı hata mesajını üretir; böylece düğüm, workflow ID'lerini yoklamak için kullanılamaz.

Board işlemleri board izinlerini kullanır. Çalıştırmanın kullanıcısı, sahip olduğu veya doğrudan ya da bir ekip aracılığıyla paylaşılan board'ları okuyabilir. Sütunlar ve kartlar erişimi üst board'larından devralır.

**Send Chat Message** aynı kuralı izler: mesaj, workflow'u çalıştıran kişinin Chat'ine, Cron, portal, olay veya diğer tetiklenen çalıştırmalarda ise workflow sahibinin Chat'ine gider. Paylaşılan bir workflow'u çalıştıran iş arkadaşı, kendi varsayılan modeliyle kendi Chat'ine yazar, asla sahibin Chat'ine değil. Bir **Write** iş arkadaşı düğümün önüne trigger koyabildiği için, tıpkı tetiklenen çalıştırmaların sahibin credential'larını kullanması gibi, sahibin Chat'ini workflow oluşturma dahil harekete geçirebilir. Erişmemesi gerekenlere **Read** paylaşın.

## İşlemler

### Workflow'ları Listele

Çalıştırmanın kullanıcısının erişebildiği her workflow'u, en son güncellenenden başlayarak döndürür.

| Expression | Açıklama |
|------------|-------------|
| `$nodeLabel.workflows` | Workflow özetleri dizisi |
| `$nodeLabel.workflows[0].id` | Workflow UUID'si |
| `$nodeLabel.workflows[0].name` | Workflow adı |
| `$nodeLabel.workflows[0].description` | Açıklama veya `null` |
| `$nodeLabel.workflows[0].active` | Workflow'un etkin olup olmadığı |
| `$nodeLabel.workflows[0].folder_id` | Klasör UUID'si veya `null` |
| `$nodeLabel.workflows[0].updated_at` | Son kaydetmenin ISO zaman damgası |
| `$nodeLabel.workflows[0].node_count` | Workflow'un içerdiği düğüm sayısı |
| `$nodeLabel.total` | Limit uygulanmadan **önceki** tam erişilebilir sayı |

`total` kasıtlı olarak sınırsız sayıdır; böylece döndürülen satırları sınırladığınızda bile `$inventory.total` gerçek boyutu bildirir. **Limit**'i temizlemek veya `0` olarak ayarlamak her workflow'u döndürür — bu varsayılandır.

### Workflow Getir

Bir workflow'un kimliğini ve yapısını döndürür.

| Expression | Açıklama |
|------------|-------------|
| `$nodeLabel.id`, `$nodeLabel.name`, `$nodeLabel.description` | Workflow kimliği |
| `$nodeLabel.active`, `$nodeLabel.folder_id`, `$nodeLabel.updated_at` | Workflow meta verileri |
| `$nodeLabel.node_count` | Düğüm sayısı |
| `$nodeLabel.nodes` | `{ id, type, label, position, data }` dizisi |
| `$nodeLabel.edges` | `{ id, source, target, sourceHandle, targetHandle }` dizisi |

`data`, **tam düğüm yapılandırmasıdır** — kaydedildiği haliyle her alan. Denetimi mümkün kılan şey budur: bir düğüm, birinin bir alana yapıştırdığı bir API anahtarı için workflow'u taramanıza izin vermiyorsa tarama yapamazsınız.

Bu, çalıştırmanın kullanıcısının zaten sahip olmadığı hiçbir erişim sağlamaz. Düğüm, o kullanıcının zaten editörde açabildiği workflow'larla kapsamlandırılmıştır (tetiklenen çalıştırmada sahibin) ve saklanan credential sırları hâlâ burada değildir: düğüm verisi yalnızca credential **ID'lerini** tutar; sırların kendisi ise credentials tablosunda şifrelenmiş olarak yaşar.

### Sabit kodlanmış sırları tarama

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

Agent'a `$detail.nodes` verin ve canlı bir anahtar veya token gibi görünen herhangi bir `data` değerini işaretlemesini isteyin. İzlenmeye değer alanlar serbest metin olanlardır — HTTP düğümlerindeki `curl`, LLM ve Agent düğümlerindeki `userMessage` ve `systemInstruction` ile Python tool gövdeleri — çünkü bir credential ID zararsız bir UUID'dir, ancak yapıştırılmış bir `sk-…` değildir.

### Yürütme Geçmişini Al

Bir workflow için veya **All workflows** seçildiğinde erişebildiğiniz her workflow için yürütme geçmişi girdilerini en yeniden en eskiye doğru döndürür.

| Expression | Açıklama |
|------------|-------------|
| `$nodeLabel.executions` | Geçmiş girdilerinin dizisi |
| `$nodeLabel.executions[0].id` | Yürütme UUID'si |
| `$nodeLabel.executions[0].status` | `success`, `error` vb. |
| `$nodeLabel.executions[0].started_at` | ISO zaman damgası |
| `$nodeLabel.executions[0].execution_time_ms` | Gerçek geçen süre |
| `$nodeLabel.executions[0].trigger_source` | Çalıştırmayı başlatan şey, örneğin `cron` veya `heym_event` |
| `$nodeLabel.executions[0].recovered` | Çalıştırmanın bir çökmeden sonra kurtarılıp kurtarılmadığı |
| `$nodeLabel.executions[0].inputs` | Çalıştırmanın aldığı şey - trigger payload'ı veya çağıranın girdisi |
| `$nodeLabel.executions[0].outputs` | O çalıştırma için workflow'un çıktısı |
| `$nodeLabel.workflow_id`, `$nodeLabel.workflow_name` | Geçmişin ait olduğu Workflow veya **All workflows** ile `null` |
| `$nodeLabel.executions[0].workflow_id`, `$nodeLabel.executions[0].workflow_name` | **All workflows** ile her çalıştırmanın ait olduğu Workflow |
| `$nodeLabel.total` | Limit **öncesindeki** eşleşen toplam yürütme sayısı |
| `$nodeLabel.by_status` | Duruma göre anahtarlanmış sayımlar, örneğin `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | Pencerenin başlangıcı veya tam geçmiş için `null` |
| `$nodeLabel.encrypted_skipped` | Workflow'u [çalıştırma geçmişini şifrelediği](../reference/run-history-encryption.md) için `executions` dışında bırakılan çalıştırmalar |

Girdiler hem `inputs` hem de `outputs` taşır - çalıştırmanın ne aldığı ve ne yanıtladığı - ancak asla `node_results` taşımaz: düğüm başına iz, tablodaki en büyük sütundur ve aşağı yöndeki her şeyi gölgede bırakır. Tam iz gerektiğinde API üzerinden tek bir yürütme alın.

`total` ve `by_status` her zaman eşleşen **tüm** geçmişi tanımlar, **Limit** döndürülen girdileri sınırlasa bile — böylece en son beş çalıştırmayı çekip yine de doğru bir hata sayısı raporlayabilirsiniz.

Her şeyi kapsamak için **Since (days)** alanını boş bırakın, her durumu dahil etmek için **Status filter** alanını boş bırakın ve her girdiyi döndürmek için **Limit** alanını boş veya `0` bırakın.

**All workflows**, [List Workflows](#list-workflows) ile aynı kümeyi kapsar; `total` ve `by_status` o zaman tüm bu küme genelinde çalıştırmaları sayar. Son bir günde kaç çalıştırmanın başarısız olduğu gibi instance çapındaki soruları, önce workflow listesinde döngü yapmadan tek bir düğümde yanıtlar.

### Board okumaları

| İşlem | Sonuç |
|-----------|--------|
| **Get Board** (`getBoard`) | Board'un `id`, `name`, `description`, `auto_advance` ve board sırasına göre `columns` değerleri. Her sütunda `id`, `board_id`, `name`, `position` ve `color` bulunur. |
| **Get Board Column** (`getBoardColumn`) | Sütunun alanları, `ai_instructions` ve sütun sırasına göre `cards`. Her kartta `id`, `board_id`, `column_id`, `title`, `position`, `run_status` ve `path` bulunur. Boş bir sütun `cards: []` döndürür. |
| **Get Board Card by ID** (`getBoardCardId`) | Kartın alanları artı `content`, `card_metadata`, `created_at` ve `updated_at`. `fields` nesnesi `assignee_user_id`, `priority`, `due_date` ve `labels` içerir. |

Örneğin, `board` etiketli bir düğümde **Board ID** değerini `$input.board_id` olarak ayarlayın. `column` etiketli sonraki Heym düğümünde **Column ID** değerini `$board.columns[0].id` olarak ayarlayın. Sütunda kartlar varsa `$column.cards[0].id` değerini **Get Board Card by ID** işlemine geçirin. Kartla doğrudan bağlantı kurmak için döndürülen `path` değerini Heym adresinizle kullanın.

Sütun adı için `$board.columns[0].name`, kartın görünen adı için `$column.cards[0].title` kullanın.

### Chat Mesajı Gönder

Tek bir mesajı [Heym Chat](../tabs/chat-tab.md) uygulamasına gönderir — Chat sekmesi, MCP `heym_chat` ve A2A ile aynı asistan. Yanıtlayabilir, araçlarını kullanabilir, workflow çalıştırabilir ve oluşturabilir: workflow'ları kaydedebilir, test edebilir ve bitirebilir, beceriler oluşturabilir. Tur, çalıştırmanın ait olduğu kullanıcının **Chat default model** modelini kullanır; bu nedenle düğümün model veya credential alanı yoktur. Bu modeli Chat sekmesinde seçin; model olmadan düğüm başarısız olur ve bunu bildirir.

| Anahtar | Kapalı (varsayılan) | Açık |
|--------|---------------|----|
| **Don't save chat history** | Tur, Chat sekmesinde bir konuşma olarak kaydedilir ve workflow simgesiyle gösterilir | Tur, hiçbir zaman listelenmeyen ve tur bitince silinen geçici bir konuşmada çalışır |
| **Continue a conversation** | Yeni bir konuşma başlar | Mesaj, **Conversation ID** alanındaki konuşmaya yazılır |
| **Don't wait for the reply** | Düğüm yanıtı bekler | Mesaj kabul edilir edilmez düğüm döner; tur arka planda tamamlanır |

**Don't save chat history** ve **Continue a conversation** aynı anda açık olamaz: devam ettirilen bir konuşma kaydedilir.

**Continue a conversation** ile silinmiş, var olmayan veya başkasına ait bir konuşma, düğümü `Conversation not found or not accessible` ile başarısız kılar. Düğüm bunun yerine asla yeni bir konuşma başlatmaz. Hâlâ çalışan bir konuşma da düğümü başarısız kılar. **Don't wait for the reply** ile bu kontroller düğüm dönmeden önce yine de yapılır.

**Çıkışlar.** Düğüm yanıtı beklerken ve sohbet geçmişini kaydederken iki çıkışı vardır:

| Tur şununla biter | Çıkış | `status` |
|--------------------|--------|----------|
| Bir yanıt | OUT | `completed` |
| Düğüm beklerken Chat sekmesinde durdurma | OUT | `canceled` |
| Açıklayıcı bir soru | QUESTION | `input_required` |
| Doldurulacak bir credential formu | QUESTION | `auth_required` |

QUESTION çıkışı çalıştırmayı duraklatmaz. Onu bir kişiye soran bir düğüme, örneğin Slack veya e-postaya bağlayın ve sonraki bir çalıştırmada **Continue a conversation** ile aynı `conversation_id` kullanarak yanıtlayın.

**Don't wait for the reply** ile yanıt düğüme asla ulaşmaz, **Don't save chat history** ile konuşma silinir; bu yüzden bir soru daha sonra yanıtlanamaz. Her iki durumda da düğümde yalnızca OUT vardır: beklemeden `status: "started"` ile ve geçmiş olmadan, `input_required` dahil her `status` ile tetiklenir. Anahtarlardan birinin açılması QUESTION'dan çıkan kenarları kaldırır.

| Expression | Açıklama |
|------------|-------------|
| `$nodeLabel.conversation_id` | Mesajın gönderildiği konuşma veya geçmiş olmadan `null` |
| `$nodeLabel.status` | `completed`, `canceled`, `input_required`, `auth_required` veya `started` |
| `$nodeLabel.reply` | Asistanın yanıtı |
| `$nodeLabel.questions` | QUESTION durumunda sorduğu açıklayıcı sorular; her biri `id`, `text` (sorunun kendisi) ve `type` ile, seçenek sunduğunda `options` ile; aksi hâlde `[]` |
| `$nodeLabel.tool_names` | Turun kullandığı araçlar |
| `$nodeLabel.verified` | Tur, en son test çalıştırması geçen bir workflow kaydettiğinde `true` |
| `$nodeLabel.workflow_links` | Turun kaydettiği her workflow için `{ name, url }` |
| `$nodeLabel.eval_suite_links` | Turun kaydettiği her eval suite için `{ name, url }` |
| `$nodeLabel.credential_form_urls` | `auth_required` durumunda Heym'de açılacak credential formları |

Beklemeden çıktı yalnızca `conversation_id` ve `status: "started"` olur.

**Durdurma ve zaman aşımları.** Düğüm beklerken çalıştırmayı durdurmak veya workflow zaman aşımına ulaşmak da sohbet turunu durdurur. **Don't wait for the reply** ile başlatılan bir tur, workflow bittikten sonra çalışmaya devam eder. Sohbet geçmişi kaydedildiğinde, konuşmasının göründüğü Chat sekmesinden durdurun. **Don't save chat history** de açıksa konuşma hiçbir zaman listelenmez, bu yüzden tur sonuna kadar çalışır.

**Döngüler.** Bir sohbet turu, yeniden chat mesajı gönderen bir workflow çalıştırabilir. Bu tür her atlama ve her sub-workflow çağrısı 5 sınırına sayılır; sonraki mesaj `Max Heym Chat call depth exceeded` ile başarısız olur.

**Clusters.** Bu işlemi içeren bir workflow ana instance üzerinde çalışır.

## Örnek Workflow

**Günlük instance özeti**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- `inventory` olarak etiketlenmiş **Heym** `listWorkflows`
- `$inventory.workflows` üzerinde **Loop**
- `heymWorkflowId` loop öğesinin `id` değerine, `heymSinceDays` değeri `1`'e ve `heymLimit` değeri `5`'e ayarlanmış **Heym** `getExecutionHistory`
- **LLM**, toplanan çalıştırmaları ve durum sayımlarını okunabilir bir özete dönüştürür

## Notlar

- Credential gerekmez; düğüm, Heym'in üzerinde çalıştığı aynı veritabanını okur. Send Chat Message, çalıştırmanın kullanıcısının Chat default model modelini kullanır.
- **Limit**, her iki listeleme işlemi için de aynı alandır ve her ikisinde de aynı anlama gelir: boş veya `0` her şeyi döndürür.
- Düğüm normal bir girdi alır ve bir Agent düğümüne araç olarak eklenebilir, böylece bir agent Heym instance'ınız hakkındaki soruları yanıtlayabilir — veya onu denetleyebilir.
- `getWorkflow` payload'ları workflow ile birlikte büyür: uzun prompt'lar ve Python araç gövdeleri `data` içinde taşınır.
- Bir zamanlamaya göre yoklama yapmak yerine workflow değişikliklerine gerçekleştikçe tepki vermek için [Heym Trigger](./heym-trigger-node.md) ile eşleştirin.

## İlgili

- [Heym Trigger](./heym-trigger-node.md) – Platform olaylarından bir workflow başlatın
- [Execute](./execute-node.md) – Bir workflow'u tanımlamak yerine çalıştırın
- [Loop](./loop-node.md) – Döndürülen workflow listesi üzerinde yineleyin
