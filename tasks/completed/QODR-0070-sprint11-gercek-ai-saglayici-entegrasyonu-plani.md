## QODR-0070 — Sprint 11: Gerçek AI Sağlayıcı Entegrasyonu (Plan / İndeks)

Tür: Feature (çok parçalı)
Öncelik: High
Tahmini efor: ~0.5 sprint (2 alt görev)
Kaynak: Sprint 6 (QODR-0041/0042, AI Reasoning & Redaction) planlama
kararı — "önce stub/sahte sağlayıcıyla inşa et" onayı alınmış, gerçek
OpenAI/Claude entegrasyonu "kullanıcı API key sağladığında ayrı bir
göreve" bırakılmıştı (bkz. `docs/qodrion/sessions/2026/09/
QODR-0041-2026-09-14.md`). Bu, **Faz 3**'ün ilk sprint'idir — Faz 2
(Web Console UI, Sprint 9-10, QODR-0061-0069) tamamen kapandıktan
sonra kullanıcıyla yapılan planlama görüşmesinde seçilen öncelik alanı.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Ai/`)
- Docs: `C:/PROJECTS/docs/qodrion`

### Neden şimdi gerçek AI sağlayıcısı?

Sprint 6'da kurulan AI Reasoning modülü (`IAiProvider`, `AiContextBuilder`,
`RedactionMiddleware`, `PromptTemplateRegistry`, `AiResponseValidator`,
`PromptRun` + retention) tamamen çalışır durumda ama tek kayıtlı
implementasyon `StubAiProvider` — deterministik, sahte bir yanıt üretir
(promptun ilk 6 satırını yankılar). `explain-finding`/
`suggest-remediation`/`generate-report-narrative` endpoint'leri bu
yüzden şu an gerçek bir değer üretmiyor. Faz 3 planlama görüşmesinde
kullanıcı bu alanı öncelik olarak seçti; sağlayıcı olarak **Anthropic
(Claude)** onaylandı. Kullanıcının şu an bir API anahtarı **yok** —
bu sprint bilinçli olarak altyapıyı (config, DI, gerçek provider
implementasyonu, response safety hardening) `StubAiProvider` ile test
edilebilir şekilde kurar; gerçek Anthropic API çağrısıyla uçtan uca
doğrulama, kullanıcı anahtarı sağladığında ayrı, kısa bir doğrulama
adımı olarak yapılacaktır (bkz. her iki alt görevin "Doğrulama" bölümü).

### Mevcut mimari (Sprint 6'dan — değişmeyecek kısım)

`IAiProvider.CompleteAsync(string prompt, CancellationToken)` →
`AiCompletionResult(Text, Model, TokenCount)` tek metotluk temiz bir
arayüz — bir sağlayıcı değişimi yalnızca bu arayüzün yeni bir
implementasyonunu gerektirir. `AiContextBuilder` (context oluşturma +
`RedactionMiddleware` ile giden metni redaksiyon), `PromptTemplateRegistry`
(3 template: ExplainFinding/SuggestRemediation/GenerateReportNarrative),
`PromptRun` (yalnızca hash/metadata saklar, ham metin asla DB'ye
yazılmaz, 90 gün retention) — bunların hiçbiri bu sprintte değişmez.

### Bilinen boşluklar (bu sprintte netleşen, araştırmadan)

- **Config altyapısı yok**: `appsettings.json`'da bir "Ai" section'ı
  yok; `RabbitMqOptions`/`ReportsOptions` deseniyle tutarlı bir
  `AiOptions` (Provider/ApiKey/Model) bu sprintte eklenir.
- **NuGet paketi yok**: Anthropic .NET SDK'sı henüz referans değil.
- **`AiResponseValidator`'ın "evidence grounding" kontrolü stub-şekilli**:
  yalnızca yanıtın `RuleId`'yi ham metin olarak içerip içermediğine
  bakıyor — stub'ın promptu birebir yankılamasıyla trivially geçiyor.
  Gerçek bir model paraphrase yapabilir; bu kontrol gerçek model
  çıktısı için gevşetilmeli/yeniden düşünülmeli (QODR-0072).
- **Giden yanıt asla redakte edilmiyor**: `RedactionMiddleware` yalnızca
  prompta giren `AiContext` metnine uygulanıyor; modelin ürettiği
  yanıt (`AiCompletionResult.Text`) hiçbir redaksiyondan geçmeden
  doğrudan HTTP yanıtına yazılıyor. Gerçek bir modelin context'teki
  (zaten redakte edilmiş) metni tekrar üretmesi teorik olarak mümkün,
  ama daha önemlisi model halüsinasyonla farklı bir "secret-benzeri"
  string üretebilir — bu, ikinci bir savunma katmanı gerektirir
  (QODR-0072).
- **`StubAiProviderTests.cs`'in determinism testleri** yalnızca stub'a
  özgü — `StubAiProvider` silinmeyecek (config ile seçilebilir bir
  "Stub/Test" sağlayıcı olarak kalacak, testlerin/CI'ın gerçek bir API
  anahtarına ihtiyaç duymaması için), bu testler dokunulmadan kalır.

### Alt görevler

| # | Task ID | Başlık | Bağımlılık | Durum |
|---|---|---|---|---|
| 1 | QODR-0071 | Anthropic Claude Provider + Config Altyapısı | Sprint 6 (AI Reasoning) | completed |
| 2 | QODR-0072 | AI Response Safety Hardening (giden yanıt redaksiyonu + grounding kontrolü) | QODR-0071 | completed |

Önerilen çalışma sırası: sıralı (0071 → 0072) — 0072, 0071'in
kurduğu gerçek sağlayıcı seçeneğiyle test edilir (Stub ile de test
edilebilir, API anahtarı zorunlu değildir).

### Kapsam dışı (bu sprintte yapılmayacak)

- Gerçek Anthropic API'ye canlı bir çağrı ile tam uçtan uca doğrulama
  — kullanıcının API anahtarı hazır olduğunda ayrı, kısa bir doğrulama
  turu olarak yapılacak (bu iki görev tamamlandığında "kodca hazır,
  gerçek çağrı bekliyor" durumunda kapatılacak).
- OpenAI veya yerel/self-hosted model desteği (kullanıcı yalnızca
  Anthropic'i onayladı; `IAiProvider` soyutlaması ileride başka
  sağlayıcılar eklemeyi zaten kolaylaştırıyor, ama bu sprintte
  yalnızca Anthropic + Stub kayıtlı olacak).
- AI narrative'in gerçek `ReportContentBuilder`'a enjekte edilmesi
  (Sprint 6'da da kapsam dışı bırakılmıştı, hâlâ ayrı bir görev).
- Prompt/response streaming, çoklu mesaj geçmişi (arayüz tek seferlik
  tamamlama işlemi olarak kalır).
- Multi-tenant düzeltmesi (`AiEndpoints.PersistPromptRunAsync`'in
  `db.Tenants.FirstAsync()` varsayımı) — bu sprintin kapsamı dışında,
  ayrı bir not olarak bırakılır.

### Doğrulama stratejisi (sprint genelinde)

- `dotnet test` — mevcut `AiEndpointsTests`/`AiContextBuilderTests`/
  `AiResponseValidatorTests`/`RedactionMiddlewareTests` regresyonsuz
  geçmeli; yeni sağlayıcı ve response-safety davranışı için yeni
  testler eklenir.
- `StubAiProvider` ile (API anahtarı gerekmeden) uçtan uca manuel
  doğrulama: `POST /api/ai/explain-finding` vb. gerçek Podman stack
  üzerinden çağrılır, config'te `Ai:Provider: "Stub"` iken davranış
  değişmediği doğrulanır.
- Gerçek Anthropic sağlayıcısı: API anahtarı olmadan yalnızca kod/
  config/DI seviyesinde doğrulanabilir (birim testlerle, mock HTTP
  client veya benzeri); gerçek bir canlı API çağrısı, kullanıcı
  anahtarı sağladığında ayrı bir adımda yapılacak.

### Git izinleri

- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Not

Bu plan dosyası bir indekstir; her alt görev kendi `QODR-00XX`
dosyasında detaylandırılmıştır (`tasks/backlog/`).
