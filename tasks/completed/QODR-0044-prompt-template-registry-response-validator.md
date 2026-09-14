## QODR-0044 — Prompt Template Registry + Response Validator

Tür: Feature
Öncelik: High
Tahmini efor: 1 gün
Parent: QODR-0041 (Sprint 6 planı)
Bağımlılık: QODR-0043 (Redaction + Context Builder)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 1.1.1 — "Prompt Template Registry", "Response Validator"):
- Prompt Template Registry: "Senaryo bazlı, versiyonlu prompt
  şablonlarını yönetir" — "Her AI çıktısı `template_id` ve
  `template_version` ile izlenir."
- Response Validator: "AI cevabının evidence dışına taşmasını, yasak
  iddia üretmesini ve kritik kod değişikliği önermesini kontrol eder" —
  "Fail durumunda çıktı 'needs review' olarak işaretlenir."

Mevcut durum:
- `AiContext` üretiliyor (QODR-0043) ama bunu gerçek bir prompt metnine
  dönüştüren şablon yok; AI (stub) yanıtını denetleyen bir mekanizma yok.

Kapsam:
- `Ai/PromptTemplateRegistry.cs`: 3 senaryo için sabit, versiyonlu
  şablonlar (`ExplainFinding` v1, `SuggestRemediation` v1,
  `GenerateReportNarrative` v1) — her biri `AiContext`'i placeholder'lara
  yerleştirip nihai prompt string'i üretir.
- `Ai/AiResponseValidator.cs`: AI (stub veya gerçek) yanıtını kontrol
  eder:
  - Yanıt, context'teki `RuleId`/`FindingId` referansını içermiyorsa
    (evidence dışına taşma şüphesi) → `NeedsReview`.
  - Yanıt, yasaklı kalıplar içeriyorsa (ör. "merge to main", "auto
    merge", auth/payment/order/invoice gibi kritik alan adları geçen
    bir "otomatik uygula" ifadesi) → `NeedsReview`.
  - Aksi hâlde → `Ok`.

Kapsam dışı:
- Gerçek endpoint'ler (QODR-0045).

Kabul kriterleri:
1. Her şablon, `template_id`+`template_version` ile tanımlı ve
   `AiContext`'ten üretilen prompt, context'teki `RuleId`'yi içeriyor.
2. `AiResponseValidator`, evidence dışı bir iddia içeren fixture yanıtı
   `NeedsReview` olarak işaretler; evidence'a bağlı kalan bir yanıtı
   `Ok` olarak işaretler.
3. Yasaklı remediation kalıpları (ana branch/otomatik merge/kritik
   business logic) içeren bir yanıt `NeedsReview` olur.

Doğrulama:
- `dotnet test` — sabit `AiContext`/yanıt fixture'larıyla template ve
  validator testleri.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç (2026-09-14)

Durum: VERIFIED

Yapılanlar:
- `Ai/PromptTemplateRegistry.cs`: 3 şablon (`ExplainFinding` v1,
  `SuggestRemediation` v1, `GenerateReportNarrative` v1). İlk ikisi tek
  bir `AiContext` alır; `GenerateReportNarrative` bir `ScanRun`'ın birden
  fazla bulgusunu (`IReadOnlyList<AiContext>`) tek bir anlatı prompt'una
  dönüştürür — gerçek veri toplama (hangi Finding'lerin bir ScanRun'a
  ait olduğu) QODR-0045'in endpoint katmanına bırakıldı, bu görev
  yalnızca metin üretme mantığını kapsıyor. `SuggestRemediation`
  şablonu, bölüm 1.1.2'deki kesin sınırları (ana branch/otomatik
  merge/kritik business logic yasağı) doğrudan prompt talimatına
  gömüyor.
- `Ai/AiResponseValidator.cs`: tek (`AiContext`) ve çoklu
  (`IReadOnlyList<AiContext>`) context için iki overload. Kontroller:
  (1) yanıt boş/whitespace ise `NeedsReview`; (2) yanıt, verilen
  context(ler)in en az birinin `RuleId`'sine referans vermiyorsa
  `NeedsReview` (evidence dışına taşma); (3) yasaklı birleşim/otomatik
  onay kalıpları (`merge to main`, `auto-merge`, `push to main` vb.)
  içeriyorsa `NeedsReview`; (4) kritik business alanı (auth/payment/
  order/invoice/transaction) + "otomatik uygula" iddiası birlikte
  geçiyorsa `NeedsReview`. Yalnızca kritik alandan bahsetmek (ör.
  "payment" kelimesi) tek başına `NeedsReview` tetiklemez — yanlış
  pozitifi önlemek için otomatik-uygulama iddiasıyla birlikte
  aranıyor.
- Testler: `PromptTemplateRegistryTests.cs` (3 test), `AiResponseValidatorTests.cs`
  (10 test — evidence'a bağlı/bağlı olmayan yanıt, boş yanıt, 3 farklı
  yasaklı merge kalıbı, kritik alan+otomatik uygula kombinasyonu, yalnızca
  kritik alandan bahsetme (yanlış pozitif olmamalı), çoklu context
  overload'ının her iki yönü).
- Canlı Podman stack: `podman compose build/up api` — temiz derlendi ve
  başladı.

Kabul kriterleri:

| Kriter | Durum | Kanıt |
|---|---|---|
| Her şablon template_id+version ile tanımlı, RuleId'yi içeriyor | ✅ | `PromptTemplateRegistryTests` (3 test) |
| Evidence dışı yanıt NeedsReview, evidence'a bağlı yanıt Ok | ✅ | `Validate_ResponseGroundedInEvidence_ReturnsOk`, `Validate_ResponseNotReferencingRuleId_ReturnsNeedsReview` |
| Yasaklı remediation kalıpları NeedsReview olur | ✅ | `Validate_ResponseContainingForbiddenMergePhrase_ReturnsNeedsReview` (3 örnek), `Validate_CriticalBusinessAreaWithAutoApplyClaim_ReturnsNeedsReview` |

Test durumu: Api.Tests 115 → 128 (+13), Worker.Tests 53 (değişmedi). Toplam 181
test, tümü geçti (`dotnet test` — Passed: 181, Failed: 0).

Değişen dosyalar (code repo):
- `src/Qodrion.Api/Ai/PromptTemplateRegistry.cs` (yeni)
- `src/Qodrion.Api/Ai/AiResponseValidator.cs` (yeni)
- `tests/Qodrion.Api.Tests/PromptTemplateRegistryTests.cs` (yeni)
- `tests/Qodrion.Api.Tests/AiResponseValidatorTests.cs` (yeni)

Sonraki görev: QODR-0045 (AI Endpoint'leri).
