## QODR-0045 — AI Endpoint'leri

Tür: Feature
Öncelik: High
Tahmini efor: 1 gün
Parent: QODR-0041 (Sprint 6 planı)
Bağımlılık: QODR-0044 (Prompt Template Registry + Response Validator)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 12.4 — endpoint listesi var, request/response şeması
yok; bu görevde tasarlanıyor):
- `POST /api/ai/explain-finding` — Authenticated (Viewer+).
- `POST /api/ai/suggest-remediation` — `AdminOrReviewer`.
- `POST /api/ai/generate-report-narrative` — `AdminOrReviewer`.
- `GET /api/ai/prompt-runs/{id}` — `AdminOrApprover`.
- `POST /api/ai/prompt-runs/{id}/mark-review` — `AdminOrApprover`.

Mevcut durum:
- `AiContextBuilder`, `PromptTemplateRegistry`, `AiResponseValidator`,
  `IAiProvider`/`StubAiProvider` hazır (QODR-0042/0043/0044); bunları
  bir araya getiren HTTP endpoint'i yok.

Kapsam:
- `Ai/Dtos.cs`: `ExplainFindingRequest(Guid FindingId)`,
  `SuggestRemediationRequest(Guid FindingId)`,
  `GenerateReportNarrativeRequest(Guid ScanRunId)`,
  `AiCompletionResponse(Guid PromptRunId, string Text, string Status)`,
  `PromptRunResponse(Guid Id, string TemplateId, string
  TemplateVersion, string Model, int TokenCount, string ContextHash,
  string ResponseHash, bool RedactionApplied, string Status, DateTime
  CreatedAtUtc)`.
- `Ai/AiEndpoints.cs`: 5 endpoint. Ortak akış: context oluştur (redaksiyon
  dahil) → şablonla prompt üret → `IAiProvider.CompleteAsync` çağır →
  `AiResponseValidator` ile doğrula → `PromptRun` kaydını yaz (yalnızca
  hash'ler + metadata, tam metin saklanmaz) → yanıt metnini HTTP
  response'ta döndür (kalıcı olarak saklanmaz).
- `mark-review`: mevcut bir `PromptRun`'ı `Status=NeedsReview` yapar
  (manuel inceleme talebi).
- `Program.cs`: `app.MapAiEndpoints()`.

Kapsam dışı:
- Retention job (QODR-0046).

Kabul kriterleri:
1. `POST /api/ai/explain-finding`, var olan bir finding için `200` ve
   metin döner; `PromptRun` kaydı oluşur.
2. `POST /api/ai/suggest-remediation`/`generate-report-narrative` aynı
   şekilde çalışır, doğru RBAC uygulanır (yetkisiz rol `403`).
3. `GET /api/ai/prompt-runs/{id}` yalnızca metadata/hash döner (tam
   prompt/response metni yok); Admin/Approver olmayan `403`.
4. `POST /api/ai/prompt-runs/{id}/mark-review`, kaydı `NeedsReview`
   yapar; Admin/Approver olmayan `403`.
5. Var olmayan `FindingId`/`ScanRunId`/`PromptRunId` için `404`.

Doğrulama:
- `dotnet test` — `WebApplicationFactory` + InMemory DB ile uçtan uca
  senaryolar (Sprint 1-5'teki desenle tutarlı, `StubAiProvider`
  sayesinde dış servis gerekmeden deterministic).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
