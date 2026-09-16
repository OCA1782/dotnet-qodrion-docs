## QODR-0072 — AI Response Safety Hardening

Tür: Feature
Öncelik: High
Tahmini efor: 0.5 gün
Parent: QODR-0070 (Sprint 11 planı)
Bağımlılık: QODR-0071 (Anthropic Claude Provider + Config Altyapısı)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Ai/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
Gerçek bir LLM'in çıktısı, `StubAiProvider`'ın deterministik/promptu
yankılayan çıktısından temelde farklıdır — bu görev, Sprint 6'da
kurulan güvenlik katmanlarının (redaksiyon, grounding kontrolü) gerçek
model çıktısı için de geçerli kalmasını sağlar.

Mevcut durum (araştırmadan netleşen iki somut boşluk):
- **Giden yanıt hiç redakte edilmiyor**: `RedactionMiddleware`
  yalnızca `AiContextBuilder`'da giden prompt'un `Title`/
  `RemediationHint` alanlarına uygulanıyor; modelin ürettiği
  `AiCompletionResult.Text`, hiçbir redaksiyondan geçmeden doğrudan
  `AiCompletionResponse.Text` olarak HTTP yanıtına yazılıyor.
- **`AiResponseValidator`'ın "evidence grounding" kontrolü kırılgan**:
  yanıtın ilgili `Finding`'in `RuleId`'sini ham metin olarak içerip
  içermediğine bakıyor (`responseText.Contains(c.RuleId, ...)`). Stub
  bunu promptu yankılayarak trivially geçiyor; gerçek bir model
  paraphrase edip RuleId'yi hiç tekrarlamayabilir (yanlış
  `NeedsReview` işaretlemesi) veya RuleId'yi context'te gördüğü için
  tekrarlayıp gerçekte alakasız/halüsine bir açıklama üretebilir
  (yanlış `Ok` işaretlemesi) — kontrol yalnızca yüzeysel bir substring
  eşleşmesi, semantik değil.

Kapsam:
- **Giden yanıt redaksiyonu**: `AiEndpoints.cs`'teki 3 completion
  akışına, `aiProvider.CompleteAsync(...)` çağrısından hemen sonra,
  `RedactionMiddleware.Redact(completion.Text)` uygulanır — hem HTTP
  yanıtına yazılan hem `ResponseHash`'i hesaplanan metin, redakte
  edilmiş metin olur. `RedactionApplied` bayrağı, giden context
  redaksiyonu VEYA gelen yanıt redaksiyonu true ise true olur (OR).
- **Grounding kontrolünün gevşetilmesi/genişletilmesi**: RuleId
  substring kontrolüne ek olarak (onu tamamen kaldırmadan — hâlâ
  faydalı bir sinyal), `Category`/`Severity` gibi context alanlarından
  en az birinin de yanıtta geçip geçmediği kontrol edilir (RuleId tek
  başına eşleşmezse bile Category/Severity eşleşiyorsa `Ok` kabul
  edilebilir bir esneklik payı) — kesin eşik/algoritma implementasyon
  sırasında netleştirilir, ama amaç: gerçek bir modelin makul bir
  paraphrase'i yanlışlıkla `NeedsReview`'e düşürmemek, tamamen
  konudan sapmış bir yanıtı da `Ok` olarak geçirmemek.
- **Forbidden-phrase kontrolü** (merge/auto-merge/push-to-main/
  auto-approve) olduğu gibi kalır — bu kontrol sağlayıcıdan bağımsız
  ve zaten sağlam.
- **Yeni bir `NeedsReview` nedeni**: yanıt metninde redaksiyon
  uygulandıysa (`RedactionApplied` yanıt tarafında true olduysa),
  `PromptRunStatus` otomatik olarak `NeedsReview` olarak işaretlenir
  — bir insanın, modelin neden secret-benzeri bir şey ürettiğini
  gözden geçirmesi için (gerçek bir secret olmasa bile, örn. bir
  email adresi yanlışlıkla üretilmiş olabilir).

Kapsam dışı:
- Prompt-injection'a karşı tam bir savunma (finding metninin kendisi
  zaten kullanıcı girdisi değil, Worker analyzer çıktısı — bu risk
  Sprint 6'da zaten değerlendirilmiş ve düşük öncelikli bulunmuştu).
- Risk skoru/severity gibi sayısal iddiaların modelin ürettiği metinle
  çapraz doğrulanması (ayrı, daha büyük bir "hallucination detection"
  özelliği — bu görevin kapsamı dışında).
- Yanıt uzunluğu/format zorlaması (ör. maksimum token limiti) —
  ayrı bir görev olarak değerlendirilebilir.

Kabul kriterleri:
1. Bir AI yanıtı bir e-posta adresi veya "password=..." benzeri bir
   dizge içeriyorsa, HTTP yanıtına yazılan metin ve `PromptRun`'a
   yazılan `ResponseHash` **redakte edilmiş** metne aittir (ham metin
   hiçbir yerde görünmez); `PromptRunStatus` `NeedsReview` olur.
2. Grounding kontrolü, RuleId'yi birebir içermeyen ama Category/
   Severity'yi doğru şekilde yansıtan makul bir yanıtı `NeedsReview`'e
   düşürmez (yeni bir testle kanıtlanır — gerçek model yerine elle
   yazılmış bir "paraphrase" örneğiyle).
3. Konudan tamamen sapmış (context'teki hiçbir alanla ilgisi olmayan)
   bir yanıt hâlâ `NeedsReview` olarak işaretlenir (regresyon yok).
4. Forbidden-phrase (merge/auto-merge/vb.) kontrolü değişmeden çalışır
   (mevcut testler regresyonsuz geçer).

Doğrulama:
- `dotnet test` — `AiResponseValidatorTests.cs`'e yeni senaryolar
  eklenir (paraphrase-ama-grounded, redaksiyon-tetikleyen-yanıt);
  `AiEndpointsTests.cs`'e giden yanıt redaksiyonunu doğrulayan yeni
  bir entegrasyon testi eklenir (ör. stub'ın yankıladığı context'e
  bilinçli olarak bir e-posta içeren bir `RemediationHint` koyup,
  hem prompt hem yanıt tarafında redaksiyonun ayrı ayrı uygulandığını
  doğrulamak — stub zaten context'i yankıladığından bu senaryo Stub
  ile de test edilebilir, gerçek API anahtarı gerekmez).
- Gerçek Podman stack'te `Ai:Provider=Stub` ile manuel doğrulama:
  bilinçli olarak bir e-posta içeren bir finding üzerinden
  `explain-finding` çağrılır, yanıtta e-postanın `[REDACTED]` olarak
  göründüğü doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

### Uygulanan

- **Giden yanıt redaksiyonu** (`AiEndpoints.cs`, yeni `ValidateAndRedactResponse`
  yardımcı metodu): 3 completion endpoint'inin tamamı artık
  `aiProvider.CompleteAsync(...)`'ten dönen ham metni doğrudan
  kullanmıyor — önce `RedactionMiddleware.Redact(...)`'ten geçiriyor.
  HTTP yanıtına yazılan `AiCompletionResponse.Text`, `PromptRun.
  ResponseHash`'in hesaplandığı metin ve `AiResponseValidator`'a
  verilen metin artık **hep aynı, redakte edilmiş metin**; ham metin
  hiçbir yere yazılmıyor/hash'lenmiyor. `PromptRun.RedactionApplied`,
  giden context redaksiyonu (`AiContextBuilder`'dan, Sprint 6) VEYA
  gelen yanıt redaksiyonu true ise true (OR).
- **Yeni `NeedsReview` nedeni**: yanıt tarafında redaksiyon
  tetiklendiyse (`responseRedaction.RedactionApplied`), grounding/
  forbidden-phrase kontrolünün sonucundan bağımsız olarak `Status`
  `NeedsReview`'e zorlanır.
- **Grounding kontrolü genişletildi** (`AiResponseValidator.cs`):
  RuleId'ye ek olarak, context'in `Category` veya `Severity`'sinden
  biri de yanıtta geçiyorsa "evidence içinde kalmış" kabul edilir
  (RuleId tek başına eşleşmese bile). Forbidden-phrase/critical-area
  kontrolü değişmedi.
- 3 yeni test: `AiResponseValidatorTests.
  Validate_ParaphrasedResponseMentioningCategoryAndSeverityNotRuleId_ReturnsOk`
  (kabul kriteri 2), mevcut
  `Validate_ResponseNotReferencingRuleId_ReturnsNeedsReview` regresyonsuz
  geçmeye devam ediyor (kabul kriteri 3, hiçbir alan eşleşmiyor);
  `AiEndpointsTests.
  GenerateReportNarrative_FilePathContainsEmail_ResponseIsRedactedAndNeedsReview`
  (kabul kriteri 1) — `FilePath` bilinçli olarak seçildi çünkü
  `AiContextBuilder` yalnızca `Title`/`RemediationHint`'i redakte
  ediyor; `FilePath` giden context'te asla redakte edilmediğinden,
  Stub'ın yankıladığı yanıtta e-posta **tamamen ham** olarak
  görünüyor — bu, yeni giden-yanıt redaksiyonunun gerçek, bağımsız bir
  ikinci katman olduğunu (yalnızca zaten redakte edilmiş bir metni
  gözlemlemediğini) kanıtlıyor.

### Doğrulama

- `dotnet build`: 0 hata.
- `dotnet test tests/Qodrion.Api.Tests`: **200/200** geçti (regresyonsuz;
  +2 yeni test, önceki 198'e ek).
- Gerçek Podman stack, `Ai:Provider=Stub`: geçici bir scan run + finding
  (`FilePath: "src/admin@example.com/Settings.cs"`) eklenip
  `POST /api/ai/generate-report-narrative` çağrıldı. Yanıt metninde
  `src/[REDACTED]/Settings.cs` göründü (ham e-posta hiçbir yerde yok),
  `status: "NeedsReview"`. `GET /api/ai/prompt-runs/{id}` ile
  `redactionApplied: true`, `status: "NeedsReview"` doğrulandı.
  Doğrulama sonrası geçici satırlar (`PromptRuns`/`Findings`/
  `ScanRuns`) veritabanından temizlendi.

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Redakte edilmiş metin HTTP yanıtı + `ResponseHash`'e yazılır, `NeedsReview` olur | ✅ gerçek Podman stack'te doğrulandı |
| 2 | Category/Severity eşleşen paraphrase `NeedsReview`'e düşmez | ✅ yeni testle doğrulandı |
| 3 | Tamamen konudan sapmış yanıt hâlâ `NeedsReview` | ✅ mevcut test regresyonsuz geçti |
| 4 | Forbidden-phrase kontrolü değişmeden çalışır | ✅ mevcut testler regresyonsuz geçti |

### Sprint 11 kapanışı

QODR-0071 ve QODR-0072'nin ikisi de tamamlandı — Sprint 11 (Faz 3'ün
ilk sprint'i, Gerçek AI Sağlayıcı Entegrasyonu) kodca tamamen kapandı.
Kalan tek açık kalem: kullanıcının gerçek bir Anthropic API anahtarı
sağlaması ve `Ai:Provider=Anthropic` ile canlı bir uçtan uca doğrulama
yapılması — bu, ayrı ve kısa bir doğrulama adımı olarak kullanıcı
anahtarı sağladığında yapılacak (QODR-0071'in Sonuç bölümünde de
belirtildi).
