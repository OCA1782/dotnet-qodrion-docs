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
