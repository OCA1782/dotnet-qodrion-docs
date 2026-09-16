## QODR-0078 — AI Destekli Modernizasyon Roadmap Endpoint'i

Tür: Feature
Öncelik: High
Tahmini efor: 0.5 gün
Parent: QODR-0077 (Sprint 13 planı)
Bağımlılık: Sprint 6 (AI Reasoning & Redaction), Sprint 11 (Anthropic Provider, QODR-0071/0072)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Ai/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
v6.1 bölüm 1.1'in AI Reasoning kullanım alanlarından biri olan
"Legacy modernization roadmap" — bir scan run'ın **Legacy** kategorisi
bulgularını (EOL Framework, WCF, WebForms, packages.config) girdi
alıp, öncelik sırasına konmuş, gerekçeli bir modernizasyon planı
üreten bağımsız bir AI endpoint'i. Mevcut `explain-finding`/
`suggest-remediation`/`generate-report-narrative` endpoint'leriyle
aynı güvenlik/governance altyapısını (redaksiyon, grounding kontrolü,
`PromptRun` audit trail) paylaşır.

Mevcut durum:
- `PromptTemplateRegistry`'de 3 şablon var (ExplainFinding/
  SuggestRemediation/GenerateReportNarrative); Legacy-özel bir
  şablon yok.
- `AiContextBuilder.BuildAsync`, tek bir `Finding`'den `AiContext`
  üretiyor; bu görevde birden fazla Legacy bulgusu için mevcut
  `GenerateReportNarrativeRequest` deseniyle aynı şekilde (ScanRunId
  bazlı, çoklu context) kullanılacak.
- `AiEndpoints.cs`'teki `TryCompleteAsync`/`ValidateAndRedactResponse`/
  `PersistPromptRunAsync` yardımcı metotları, tüm sağlayıcı hatası/
  redaksiyon/grounding mantığını zaten paylaşılabilir şekilde
  kapsüllüyor (QODR-0071/0072) — bu görevde yeniden yazılmaz, olduğu
  gibi kullanılır.

Kapsam:
- **Yeni prompt şablonu** (`PromptTemplateRegistry.
  BuildModernizationRoadmapPrompt`): girdi olarak Legacy kategorisi
  `AiContext` listesi + `LegacyObsolescenceIndex` skoru/kategorisi
  alır; AI'a "yalnızca verilen bulgulara dayan, öncelik sırasına
  koy, her adım için kısa bir gerekçe ve rollback notu ekle, otomatik
  uygulama/merge önerme" talimatını verir (mevcut şablonlardaki
  governance dilinin aynısı).
- **`POST /api/ai/generate-modernization-roadmap`** (`ScanRunId`
  gövdesi, `Policies.AdminOrReviewer` — diğer rapor/remediation
  odaklı AI endpoint'leriyle tutarlı): scan run'ın Legacy kategorisi
  bulgularını toplar (`AiContextBuilder.BuildAsync` her biri için),
  hiç Legacy bulgusu yoksa `400` (`"ScanRun has no Legacy findings to
  create a roadmap for."`), varsa şablonu doldurur, `TryCompleteAsync`
  ile sağlayıcıyı çağırır, `ValidateAndRedactResponse` ile
  redaksiyon/grounding uygular, `PersistPromptRunAsync` ile
  `PromptRun` kaydeder (`TemplateId = "ModernizationRoadmap"`).
- Yanıt şekli, diğer AI endpoint'leriyle aynı:
  `AiCompletionResponse(PromptRunId, Text, Status)`.

Kapsam dışı:
- Roadmap'in bir rapora enjekte edilmesi (ayrı görev, QODR-0079).
- Yapılandırılmış (JSON) adım listesi/efor tahmini — serbest metin.
- Yeni bir UI ekranı (bu endpoint, diğer AI endpoint'leri gibi
  şimdilik yalnızca API üzerinden çağrılabilir).

Kabul kriterleri:
1. Legacy bulgusu olan bir scan run için endpoint, bulgulara dayalı,
   önceliklendirilmiş bir metin döner; `PromptRun` doğru
   `TemplateId`/`ContextHash`/`ResponseHash` ile oluşturulur.
2. Legacy bulgusu olmayan bir scan run için `400` döner (gereksiz AI
   çağrısı yapılmaz).
3. Mevcut redaksiyon (giden context + gelen yanıt) ve grounding
   kontrolü bu endpoint için de çalışır (regresyon: mevcut
   `AiResponseValidator`/`RedactionMiddleware` davranışı değişmez,
   yalnızca yeni bir çağrı yolu eklenir).
4. Sağlayıcı hatası durumunda `502` döner, ham exception sızmaz
   (mevcut `TryCompleteAsync` davranışı, regresyon).
5. Admin olmayan/Reviewer olmayan roller (Approver, Viewer) `403`
   alır.

Doğrulama:
- `dotnet test` — yeni `AiEndpointsTests`/`AiResponseValidatorTests`
  senaryoları (Legacy bulgularıyla grounded roadmap, Legacy bulgusu
  yokken `400`); mevcut testler regresyonsuz geçer.
- Gerçek Podman stack, `Ai:Provider=Stub`: Legacy bulgusu içeren bir
  scan run üzerinden `curl` ile çağrılır, deterministik stub
  yanıtının Legacy `RuleId`/`Category`'yi içerdiği doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

### Uygulanan

- **`PromptTemplateRegistry.BuildModernizationRoadmapPrompt`** (yeni):
  Legacy `AiContext` listesi + Legacy Obsolescence Index skoru/
  kategorisini alır; mevcut şablonlardaki "yalnızca verilen kanıta
  dayan, otomatik uygula/merge etme" governance diliyle tutarlı bir
  prompt üretir. **Önemli bir tasarım detayı**: preamble bilinçli
  olarak kısa tutuldu (4 satır + LOI/Findings başlık satırı) —
  `StubAiProvider`'ın yalnızca ilk 6 non-empty satırı yankılaması
  (`SummaryLineCount = 6`) nedeniyle, uzun bir preamble finding
  satırlarını Stub'ın echo penceresinin dışına iterdi ve grounding
  kontrolü (RuleId/Category/Severity eşleşmesi) hiçbir zaman
  geçmezdi — bu, `GenerateReportNarrativePrompt`'un da aynı nedenle
  kısa tutulduğu, mevcut bir tasarım kısıtı.
- **`POST /api/ai/generate-modernization-roadmap`** (`AiEndpoints.cs`,
  `Policies.AdminOrReviewer`): scan run'ın Legacy kategorisi
  bulgularını toplar, hiç yoksa `400`, varsa `AiContextBuilder` +
  yeni şablon + mevcut `TryCompleteAsync`/`ValidateAndRedactResponse`/
  `PersistPromptRunAsync` yardımcı metotlarını (QODR-0071/0072'den,
  değiştirilmeden) kullanarak `PromptRun` (`TemplateId =
  "ModernizationRoadmap"`) oluşturur. Sıfır yeni kod tekrarı — tüm
  redaksiyon/grounding/hata-sınırı mantığı diğer AI endpoint'leriyle
  paylaşılıyor.
- 5 yeni test (`ModernizationRoadmapEndpointTests.cs`): Legacy
  bulgulu senaryoda grounded roadmap + doğru `TemplateId`, Legacy
  bulgusuz senaryoda `400`, bilinmeyen scan run'da `404`, Approver/
  Viewer için `403`.

### Doğrulama

- `dotnet build`: 0 hata.
- `dotnet test tests/Qodrion.Api.Tests`: **226/226** geçti
  (regresyonsuz; +5 yeni test, önceki 221'e ek).
- Gerçek Podman stack, `Ai:Provider=Stub`: geçici bir Legacy bulgusu
  (`QD-LEGACY-EOL-001`) eklenip `curl` ile çağrıldı — yanıt metni
  bulguyu ve LOI skorunu (`38, Orta`) içeriyordu, `status: "Ok"`,
  `PromptRun.templateId: "ModernizationRoadmap"` doğru kaydedildi.
  Doğrulama sonrası geçici bulgu ve `PromptRun` temizlendi.

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Legacy bulgulu roadmap üretimi + doğru `PromptRun` | ✅ testle + gerçek stack'te doğrulandı |
| 2 | Legacy bulgusuz `400` | ✅ testle doğrulandı |
| 3 | Redaksiyon/grounding regresyonsuz çalışır | ✅ testle doğrulandı (mevcut mekanizma, değiştirilmedi) |
| 4 | Sağlayıcı hatasında `502`, exception sızmaz | ✅ mevcut `TryCompleteAsync` regresyonsuz (paylaşılan kod) |
| 5 | Approver/Viewer `403` | ✅ testle doğrulandı |
