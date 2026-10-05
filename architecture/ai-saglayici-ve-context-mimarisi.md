# AI Sağlayıcı ve Context Mimarisi (QODR-0042)

## Karar 1 — Stub-first: gerçek LLM entegrasyonu bu sprintte yok

v6.1 dokümanı somut bir sağlayıcı/model belirtmiyor; yalnızca soyut bir
"Model Router" (OpenAI/Claude/local model arasında geçiş yapabilen)
tanımlıyor. Kullanıcı ile netleştirildi (QODR-0041 planlama session'ı):
Sprint 6, tüm AI pipeline'ını (redaction, context building, prompt
template'leri, response validation, audit) **API key gerektirmeyen,
deterministic bir `StubAiProvider` üzerinden** inşa eder. Gerçek bir
OpenAI/Claude/local model entegrasyonu, kullanıcı bir API key
sağladığında ayrı, opsiyonel bir görev olarak eklenecektir.

### Gerekçe
- Bu projenin genel test felsefesiyle tutarlı: tüm önceki sprintlerde
  (Worker analyzer'ları, Api endpoint'leri) dış servislere bağımlı
  olmadan, fixture/InMemory veriyle %100 deterministic test edilebilirlik
  hedeflendi. Gerçek bir LLM'e bağımlı testler ne deterministic ne de
  CI-güvenli olurdu.
- `IAiProvider` arayüzü ("Model Router" karşılığı) tek bir sözleşme
  sunuyor: `Task<AiCompletionResult> CompleteAsync(string prompt,
  CancellationToken)`. Gerçek bir sağlayıcı eklemek, yalnızca bu
  arayüzü implemente edip DI kaydını (`Program.cs`'teki
  `AddSingleton<IAiProvider, ...>()` satırını) değiştirmek anlamına
  gelir — mevcut redaction/context/template/validator/audit katmanlarının
  hiçbiri değişmez.
- Şu an için "Model Router"ın literal anlamda birden fazla sağlayıcı
  arasında **çalışma zamanında** yönlendirme yapması (ör. bir istekte
  OpenAI, başka bir istekte Claude) YAGNI'dir — yalnızca tek bir
  sağlayıcı (`StubAiProvider`, ileride gerçek bir sağlayıcı) DI'da kayıtlı
  olacak şekilde tasarlandı. Gerçekten birden fazla sağlayıcı arasında
  seçim yapma ihtiyacı doğduğunda (ör. maliyet/gizlilik nedeniyle
  kullanıcı bazlı seçim), bu arayüzün üzerine ince bir yönlendirme
  katmanı eklenebilir.

## Karar 2 — AST Context Slicer kapsam dışı

v6.1 bölüm 1.1.1, AI'a gönderilecek bağlamın Roslyn/AST ile kaynak
koddan (ilgili class/method) kesilmesini öngören bir "AST Context
Slicer" bileşeni tanımlıyor. Bu, **Qodrion.Api'nin proje kaynak
dosyalarına hiçbir zaman erişmediği** (yalnızca `Qodrion.Worker`'ın,
kullanıcının yerel makinesinde/monte edilmiş konumda, buna erişimi
olduğu — QODR-0008 kararı) mimariyle doğrudan çelişiyor.

### Gerekçe ve mevcut durumun yeterliliği
`Finding` entity'si zaten yalnızca metadata taşıyor: `RuleId, Title,
Category, Severity, Confidence, FilePath, LineStart, LineEnd,
EvidenceType, EvidenceHash, AnalyzerName, AnalyzerVersion,
RemediationHint`. Ham kaynak kod içeriği hiçbir zaman DB'ye yazılmıyor.
Üstelik Worker analyzer'ları (ör. `GitleaksSecretScanner`, QODR-0013)
zaten secret değerlerini `Title`/`RemediationHint` alanlarına
yazmadan önce maskeliyor. Bu nedenle AI'a gönderilecek "context" zaten
minimal ve büyük ölçüde redakte edilmiş durumda DB'de duruyor — ek bir
AST tabanlı dilimleme katmanına bu sprintte ne ihtiyaç ne de imkan var.

`Ai/RedactionMiddleware.cs` (QODR-0043), savunma derinliği (defense-in-depth)
için yine de tüm serbest metin alanlarını (Title, RemediationHint)
AI'a göndermeden önce bir kez daha tarayacak.

## İlgili görevler
- QODR-0042 (bu karar, DB şeması, `IAiProvider`/`StubAiProvider`)
- QODR-0043 (Redaction Middleware + Context Builder)
- QODR-0044 (Prompt Template Registry + Response Validator)
- QODR-0045 (AI endpoint'leri)
- QODR-0046 (PromptRun retention job'u)
- QODR-0120 — Karar 2 (AST Context Slicer kapsam dışı), PRD boşluk
  denetiminde yeniden değerlendirildi ve değiştirilmeden TEYİT EDİLDİ
  (2026-09-23); gerekçe aynı kalıyor, kullanıcı kapsam dışı bırakılmasını
  tercih etti.
