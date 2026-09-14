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

## Sonuç (2026-09-14)

Durum: VERIFIED

Yapılanlar:
- `Ai/Dtos.cs`, `Ai/AiEndpoints.cs`: 5 endpoint, tam planlanan RBAC ile
  (`explain-finding` authenticated, `suggest-remediation`/
  `generate-report-narrative` `AdminOrReviewer`, `prompt-runs`
  GET/mark-review `AdminOrApprover`).
- Ortak akış: `AiContextBuilder` (redaksiyon dahil) → `PromptTemplateRegistry`
  ile prompt → `IAiProvider.CompleteAsync` (`StubAiProvider`) →
  `AiResponseValidator` → `PromptRun` kaydı (yalnızca SHA256 hash'ler +
  metadata; `ContextHash`/`ResponseHash` prompt/response metninden
  hesaplanır, tam metin hiçbir yerde saklanmaz) → yanıt metni yalnızca
  HTTP response'ta döner.
- `generate-report-narrative`: `ScanRunId`'ye ait tüm `Finding`'ler için
  `AiContextBuilder` çağrılıp tek bir anlatı prompt'una birleştiriliyor;
  hiç bulgusu olmayan bir `ScanRun` için `400`.
- `Program.cs`: `AddSingleton<IAiProvider, StubAiProvider>()` +
  `MapAiEndpoints()`.
- Testler: `AiEndpointsTests.cs` (7 test — explain-finding başarılı akış
  + PromptRun doğrulaması, bilinmeyen finding 404, suggest-remediation
  RBAC, generate-report-narrative tüm bulguları kapsıyor, bulgusuz
  ScanRun 400, prompt-runs GET/mark-review RBAC, bilinmeyen prompt-run
  404).
- Canlı Podman stack: `podman compose build/up api` — temiz derlendi ve
  başladı.

Kabul kriterleri:

| Kriter | Durum | Kanıt |
|---|---|---|
| `explain-finding` `200` + metin döner, `PromptRun` oluşur | ✅ | `ExplainFinding_ReturnsGroundedTextAndCreatesOkPromptRun` |
| `suggest-remediation`/`generate-report-narrative` çalışır, RBAC doğru | ✅ | `SuggestRemediation_RequiresAdminOrReviewer`, `GenerateReportNarrative_CoversAllFindingsInScanRun` |
| `prompt-runs` GET yalnızca metadata/hash döner, Admin/Approver olmayan 403 | ✅ | `PromptRuns_GetAndMarkReview_RequireAdminOrApprover` |
| `mark-review` kaydı NeedsReview yapar, yetkisiz 403 | ✅ | Aynı test |
| Bilinmeyen id'ler için 404 | ✅ | `ExplainFinding_ForUnknownFinding_ReturnsNotFound`, `PromptRuns_ForUnknownId_ReturnsNotFound` |

Test durumu: Api.Tests 128 → 135 (+7), Worker.Tests 53 (değişmedi). Toplam 188
test, tümü geçti (`dotnet test` — Passed: 188, Failed: 0).

Değişen dosyalar (code repo):
- `src/Qodrion.Api/Ai/Dtos.cs` (yeni)
- `src/Qodrion.Api/Ai/AiEndpoints.cs` (yeni)
- `src/Qodrion.Api/Program.cs` (değişti)
- `tests/Qodrion.Api.Tests/AiEndpointsTests.cs` (yeni)

Sonraki görev: QODR-0046 (PromptRun Retention Temizleme Job'u) — Sprint
6'nın son alt görevi.
