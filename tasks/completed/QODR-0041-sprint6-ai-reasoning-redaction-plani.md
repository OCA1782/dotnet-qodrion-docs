## QODR-0041 — Sprint 6: AI Reasoning & Redaction (Sprint Planı / İndeks)

Tür: Feature (çok parçalı / dalga bazlı — tek session'da bitmez)
Öncelik: High
Tahmini efor: 1 sprint (v6.1 Sprint 6)
Kaynak: v6.1 doküman — bölüm 1.1/1.1.1/1.1.2 (AI Katmanı — kapsam, bileşenler,
kesin sınırlar), bölüm 2 (PRD-002, PRD-006A), bölüm 3 (MVP kapsamı), bölüm 4
(RBAC — örtük), bölüm 12.4 (AI Orchestration API), bölüm 13 (retention —
Prompt metadata/redacted snippet), bölüm 15 (Security/Privacy), bölüm 17.1
(AI kabul kriterleri), bölüm 18 (Sprint Backlog tablosu, Sprint 6 satırı).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

### v6.1 Sprint 6 Definition of Done
"AI context maskelenmiş ve minimum." (bölüm 18 Sprint Backlog tablosu —
Ana işler: "Prompt templates, sanitizer, context slicing, explanation.")

### AI Katmanının net sınırı (bölüm 1.1 — "net karar")
"AI, Qodrion'un karar motoru değildir. AI; kanıta dayalı bulguları
anlaşılır hale getiren, çözüm önerisi ve rapor dili üreten, kontrollü ve
denetlenebilir destek katmanıdır. Risk skoru, gate kararı, policy
sonucu ve kod değişikliği onayı deterministic engine + insan onayı ile
yönetilir."

### AI kullanım alanları (bölüm 1.1, 6 kullanım — bu sprintte hepsi ele alınmaz)
| Kullanım | Bu sprintte | Not |
|---|---|---|
| Finding explanation | ✅ | `POST /api/ai/explain-finding` |
| Risk explanation | ⚠️ Ayrı endpoint yok (dokümanda da yok) | `explain-finding`'e bir mod/parametre olarak katlanır |
| Remediation suggestion | ✅ | `POST /api/ai/suggest-remediation` |
| Report narrative | ✅ (yalnızca endpoint) | Gerçek Report Center entegrasyonu (QODR-0032/0033/0034'ün statik `ReportContentBuilder`'ına AI metni enjekte etmek) **kapsam dışı** — ayrı bir gelecek görev |
| Legacy modernization roadmap | ❌ Kapsam dışı | Faz 2+ (bu sprintte ele alınmayacak kadar geniş) |
| Patch/diff draft | ❌ Kapsam dışı | Faz 2+ ("ana branch'e yazmaz" kısıtı zaten var, ama draft üretimi bu sprintte yok) |

### AI'ın yetkisi olmayan alanlar (bölüm 1.1.2 — kesin sınırlar, tasarımı bağlar)
Risk skoru hesaplama, Security/Policy Gate kararı, secret değerini açık
gösterme, ana branch değişikliği, otomatik merge, critical business
logic (auth/payment/order/invoice/transaction boundary) remediation,
evidence dışı iddia üretme — hiçbiri AI'a bırakılmaz.

### Mimari bileşenler (bölüm 1.1.1, 6 bileşen)
| Bileşen | Bu sprintteki karşılığı |
|---|---|
| Prompt Template Registry | `PromptTemplateRegistry` — versiyonlu, sabit şablonlar (QODR-0044) |
| Context Builder | `AiContextBuilder` — Finding/Evidence/RiskScore'dan minimum bağlam (QODR-0043) |
| Redaction Middleware | `RedactionMiddleware` — secret/token/connection string/PII maskeleme (QODR-0043) |
| AST Context Slicer | **Kapsam dışı** (bkz. aşağıdaki mimari not) |
| Response Validator | `AiResponseValidator` — evidence dışı iddia/yasak remediation kontrolü (QODR-0044) |
| AI Audit Logger | `PromptRun` entity + audit alanları (QODR-0042) |

### Kararlaştırılmış teknik notlar
- **AI sağlayıcı**: Dokümanda somut bir sağlayıcı/model belirtilmiyor,
  yalnızca soyut bir "Model Router" (OpenAI/Claude/local arasında geçiş)
  tanımlanıyor. **Kullanıcı kararı**: bu sprintte gerçek bir LLM
  entegrasyonu YAPILMAYACAK; `IAiProvider` soyutlaması + deterministic,
  API key gerektirmeyen bir `StubAiProvider` inşa edilecek. Gerçek
  OpenAI/Claude entegrasyonu, kullanıcı API key sağladığında ayrı
  (opsiyonel) bir görev olarak eklenecek.
- **AST Context Slicer kapsam dışı**: Dokümandaki tasarım, AI'a
  gönderilecek bağlamın Roslyn/AST ile kaynak koddan kesilmesini
  varsayıyor — ama bu, `Qodrion.Api`'nin proje kaynak dosyalarına asla
  erişmediği (yalnızca `Qodrion.Worker`'ın eriştiği, QODR-0008 kararı)
  mimariyle çelişiyor. `Finding` entity'si zaten yalnızca metadata
  taşıyor (RuleId, Title, FilePath, LineStart/End, EvidenceType,
  EvidenceHash — ham kod içeriği yok; secret değerleri Worker
  analyzer'ları tarafından zaten Title'dan çıkarılmış durumda, bkz.
  QODR-0013). Bu nedenle AI context'i zaten minimal/redakte hâlde
  DB'de duruyor; ek bir AST dilimleme katmanına bu sprintte gerek/imkan
  yok. Redaction Middleware, savunma derinliği (defense-in-depth) için
  yine de tüm serbest metin alanlarını (Title, RemediationHint) AI'a
  göndermeden önce bir kez daha tarar.
- **Veri modeli**: Bölüm 13'te `PromptRun`/AI log entity'si tanımlı
  değil (bölüm 12.4 `GET /api/ai/prompt-runs/{id}` gerektirdiği hâlde) —
  Sprint 5'teki Policy API durumuyla aynı: bu sprintte sıfırdan
  tasarlanacak. Alanlar bölüm 1.1.1/13'ten çıkarılıyor: `Id, TenantId,
  FindingIds, TemplateId, TemplateVersion, Model, TokenCount,
  ContextHash, ResponseHash, RedactionApplied, Status
  (Ok/NeedsReview), CreatedAtUtc`. **Tam prompt/response metni
  saklanmaz** (yalnızca hash'ler) — bu, dokümanın "Tam prompt değil;
  template_id/context_hash/response_hash" ilkesiyle birebir tutarlı.
  Retention: 90 gün (bölüm 13).
- **API — dokümanda endpoint listesi var ama request/response şeması
  yok**: 5 endpoint (bölüm 12.4) sıfırdan tasarlanacak (Sprint 5'teki
  gibi).
- **RBAC — dokümanda belirtilmemiş, kod tabanındaki mevcut desenlerle
  tutarlı olacak şekilde karar verildi**:
  | Endpoint | Policy | Gerekçe |
  |---|---|---|
  | `POST /api/ai/explain-finding` | Authenticated (Viewer+) | Finding görüntüleme zaten Viewer+ |
  | `POST /api/ai/suggest-remediation` | `AdminOrReviewer` | Remediation plan oluşturma Reviewer aksiyonu |
  | `POST /api/ai/generate-report-narrative` | `AdminOrReviewer` | Rapor oluşturma zaten `AdminOrReviewer` (QODR-0034) |
  | `GET /api/ai/prompt-runs/{id}` | `AdminOrApprover` | Audit log okuma zaten `AdminOrApprover` (QODR-0010) |
  | `POST /api/ai/prompt-runs/{id}/mark-review` | `AdminOrApprover` | Governance aksiyonu, audit ile aynı yetki |
- **Maliyet/rate limit/consent**: Dokümanda hiçbir cost/rate-limit
  tasarımı yok; stub sağlayıcıyla bu sprintte anlamsız (gerçek maliyet
  yok). Consent, genel "privacy notice" (proje import ekranı) ile
  örtük kabul ediliyor — ayrı bir AI-özel onay akışı bu sprintte
  eklenmeyecek (Faz 2+).

### Alt görevler (bağımlılık sırasına göre)

| # | Task ID | Başlık | Bağımlılık | Durum |
|---|---|---|---|---|
| 1 | QODR-0042 | PromptRun DB Şeması + AI Sağlayıcı Mimarisi (IAiProvider + StubAiProvider) | Sprint 5 | ✅ completed |
| 2 | QODR-0043 | Redaction Middleware + AI Context Builder | QODR-0042 | ✅ completed |
| 3 | QODR-0044 | Prompt Template Registry + Response Validator | QODR-0043 | ✅ completed |
| 4 | QODR-0045 | AI Endpoint'leri (explain-finding, suggest-remediation, generate-report-narrative, prompt-runs) | QODR-0044 | ✅ completed |
| 5 | QODR-0046 | PromptRun Retention Temizleme Job'u (90 gün) | QODR-0042 | ✅ completed |

Önerilen çalışma sırası: **0042 → 0043 → 0044 → 0045 → 0046** (0046,
yalnızca DB şemasına bağımlı olduğu için son adım olarak, düşük öncelikle
bırakıldı — `ReportRetentionJob`/`SuppressionExpiryJob` deseniyle
tutarlı).

### Kapsam dışı (bu sprint'te yapılmayacak)
- Gerçek OpenAI/Claude/local model entegrasyonu (kullanıcı API key
  sağladığında ayrı görev).
- AST Context Slicer (yukarıda gerekçelendirildi — Api'nin kaynak koda
  erişimi yok).
- Legacy modernization roadmap, patch/diff draft üretimi (Faz 2+, bölüm
  1.1'deki 6 kullanımdan 2'si).
- AI-üretilmiş anlatının gerçek rapor içeriğine (`ReportContentBuilder`)
  enjekte edilmesi — yalnızca `generate-report-narrative` endpoint'i bu
  sprintte var, Report Center entegrasyonu ayrı bir görev.
- Secure AI Coding Gateway (bölüm 3'te ayrı, MVP dışı bir özellik —
  Sprint 6 ile karıştırılmamalı).
- AI-özel kullanıcı onay/opt-out akışı, cost/rate limiting (Faz 2+).

### Ortak kabul kriterleri (sprint genelinde)
1. `POST /api/ai/explain-finding` bir finding için AI (stub) açıklaması
   üretir; yanıt yalnızca o finding'in evidence/rule_id'sine dayanır.
2. AI'a gönderilen context'te secret/token/connection string/PII
   bulunmaz (`RedactionMiddleware` testleriyle kanıtlanır).
3. Her AI çağrısı bir `PromptRun` kaydı üretir (`template_id`,
   `template_version`, `model`, `token_count`, `context_hash`,
   `response_hash`, `redaction_applied`) — **tam prompt/response metni
   DB'de saklanmaz**.
4. `AiResponseValidator`, evidence dışı iddia veya yasak remediation
   (critical business logic alanları) içeren bir yanıtı `needs_review`
   olarak işaretler.
5. `GET /api/ai/prompt-runs/{id}` ve `POST
   /api/ai/prompt-runs/{id}/mark-review` yalnızca Admin/Approver'a açık.
6. 90 günden eski `PromptRun` kayıtları retention job'u tarafından
   temizlenir.
7. Bu sprint'te de fixture/entegrasyon testleriyle doğrulama yapılır
   (Sprint 1-5'teki desenle tutarlı, gerçek/dış bir AI servisi
   gerekmeden — stub sağlayıcı sayesinde deterministic).

### Doğrulama stratejisi
- `dotnet test` — Api projesinde yeni testler (şema, redaction, context
  builder, template registry, validator, endpoint'ler, retention).
- Mümkünse gerçek Podman stack üzerinde `podman compose build/up api`
  ile temiz başlama doğrulaması.

### Git izinleri
- Değişiklik: Evet
- Commit: Evet (her alt görev tamamlandığında, kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Not
Bu plan dosyası bir indekstir; her alt görev kendi `QODR-00XX` dosyasında
detaylandırılmıştır (`tasks/backlog/`).

## Sonuç (2026-09-14) — Sprint 6 Kapanışı

Durum: VERIFIED

Sprint 6'nın 5 alt görevinin tamamı tamamlandı:

| Görev | Konu | Kümülatif test sayısı |
|---|---|---|
| QODR-0042 | PromptRun DB Şeması + AI Sağlayıcı Mimarisi | 157 (104 Api + 53 Worker) |
| QODR-0043 | Redaction Middleware + AI Context Builder | 168 (115 Api + 53 Worker) |
| QODR-0044 | Prompt Template Registry + Response Validator | 181 (128 Api + 53 Worker) |
| QODR-0045 | AI Endpoint'leri | 188 (135 Api + 53 Worker) |
| QODR-0046 | PromptRun Retention Temizleme Job'u | **190** (137 Api + 53 Worker) |

**Toplam: 190 otomatik test, hepsi geçiyor (Sprint 5 kapanışındaki
151'den +39 test).**

Ortak kabul kriterlerinin durumu:
1. ✅ `explain-finding`, yalnızca finding'in evidence/rule_id'sine
   dayanan bir açıklama üretir (`AiContextBuilder` + `AiResponseValidator`).
2. ✅ AI'a gönderilen context'te secret/token/connection string/PII
   bulunmaz (`RedactionMiddleware`, 8 test).
3. ✅ Her AI çağrısı yalnızca hash/metadata içeren bir `PromptRun`
   kaydı üretir — tam prompt/response metni DB'de saklanmaz.
4. ✅ `AiResponseValidator`, evidence dışı iddia/yasak remediation
   içeren yanıtları `NeedsReview` olarak işaretler.
5. ✅ `prompt-runs` GET/mark-review yalnızca Admin/Approver'a açık.
6. ✅ 90 günden eski `PromptRun` kayıtları retention job'u tarafından
   temizlenir.
7. ✅ Fixture/entegrasyon testleriyle doğrulama yapıldı — `StubAiProvider`
   sayesinde dış bir AI servisi gerekmeden tamamen deterministic; her
   alt görev sonrası canlı Podman stack'te temiz başlama doğrulandı.

Önemli notlar:
- **Stub-first mimari**: Kullanıcı kararıyla gerçek bir LLM entegrasyonu
  yapılmadı; tüm pipeline `IAiProvider`/`StubAiProvider` üzerine inşa
  edildi. Gerçek OpenAI/Claude entegrasyonu, kullanıcı bir API key
  sağladığında ayrı bir görev olarak eklenebilir — mevcut mimari bunu
  `IAiProvider`'ın DI kaydını değiştirmekten ibaret hâle getiriyor.
- **AST Context Slicer kapsam dışı**: v6.1'in bu bileşeni, Api'nin
  hiçbir zaman erişmediği kaynak koda (Roslyn/AST ile) erişim
  varsayıyordu — QODR-0008'deki Worker/Api ayrımıyla çelişiyor.
  `Finding` zaten minimal/redakte metadata taşıdığı için ek bir katmana
  gerek yoktu.
- **API tasarım notu**: v6.1 dokümanı 5 AI endpoint'inin adını/amacını
  listeliyordu ama hiçbir request/response şeması vermiyordu; hepsi bu
  sprintte sıfırdan tasarlandı (Sprint 5'teki Policy API'yle aynı durum).
- **Namespace çakışması dersi** (QODR-0037'den devam eden bir tema):
  Bu sprintte `Ai/` klasörü baştan doğru isimle açıldığı için benzer bir
  çakışma yaşanmadı.
- **Kapsam dışı bırakılanlar, açıkça belgelendi**: gerçek LLM
  entegrasyonu, AST slicer, legacy modernization roadmap, patch/diff
  draft üretimi, AI anlatısının gerçek rapor dosyalarına enjeksiyonu,
  Secure AI Coding Gateway (ayrı, MVP dışı bir özellik), AI-özel
  consent/rate-limit akışı.
- **Yan görev (kullanıcı talebiyle)**: RabbitMQ'nun host portu, başka
  bir projeyle çakışmayı önlemek için `5672`'den `5773`'e taşındı
  (QODR-0043 session'ında).

Açık kalan tek nokta (Sprint 1'den beri devam eden): canlı Podman
stack'teki admin kullanıcısının şifresi bu ortamda bilinmiyor; gerçek
HTTP tarayıcı/manuel doğrulaması kullanıcıya kalmıştır.

Sonraki adım: v6.1 yol haritasındaki Sprint 7/8 (bkz. bölüm 18) veya
gerçek bir AI sağlayıcı entegrasyonu (kullanıcı API key sağladığında) —
kullanıcı onayıyla planlanacak.
