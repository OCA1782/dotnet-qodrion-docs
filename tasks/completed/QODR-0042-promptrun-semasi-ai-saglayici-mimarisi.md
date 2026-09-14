## QODR-0042 — PromptRun DB Şeması + AI Sağlayıcı Mimarisi

Tür: Task
Öncelik: High (temel altyapı — diğer Sprint 6 görevleri buna bağımlı)
Tahmini efor: 0.5-1 gün
Parent: QODR-0041 (Sprint 6 planı)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 1.1.1, 13):
- `PromptRun` entity: `Id, TenantId, FindingIds (JSON dizi), TemplateId,
  TemplateVersion, Model, TokenCount, ContextHash, ResponseHash,
  RedactionApplied, Status (Ok/NeedsReview), CreatedAtUtc`. Tam
  prompt/response metni saklanmaz.
- `IAiProvider` soyutlaması ("Model Router" karşılığı): tek bir
  sağlayıcı arayüzü, DI ile takılabilir. Bu sprintte yalnızca
  `StubAiProvider` (deterministic, API key gerektirmeyen) implementasyonu.

Mevcut durum:
- AI ile ilgili hiçbir entity/servis yok.

Kapsam:
- `Data/Entities/PromptRunStatus.cs` (Ok, NeedsReview).
- `Data/Entities/PromptRun.cs` + `QodrionDbContext` DbSet + config
  (indeks `(TenantId, CreatedAtUtc)`).
- Migration: `AddPromptRuns`.
- `Ai/IAiProvider.cs`: `Task<AiCompletionResult> CompleteAsync(string
  prompt, CancellationToken)` — `AiCompletionResult(string Text, string
  Model, int TokenCount)`.
- `Ai/StubAiProvider.cs`: girdi prompt'unu deterministic bir şekilde
  işleyip (ör. prompt içindeki `RuleId`/`Title` gibi anahtar bilgileri
  yansıtan sabit kalıplı bir metin üretir), sabit bir `Model="stub-v1"`
  ve tahmini token sayısı (`prompt.Length / 4` gibi basit bir yaklaşıklık)
  döner. Gerçek bir dış servise bağlanmaz.
- **Mimari karar kaydı** (`docs/qodrion/architecture/ai-saglayici-ve-context-mimarisi.md`):
  neden stub-first gidildiği, `IAiProvider`'ın nasıl gerçek bir sağlayıcıyla
  (OpenAI/Claude) değiştirilebileceği, ve AST Context Slicer'ın neden bu
  sprintte kapsam dışı bırakıldığı (Api'nin kaynak koda erişimi yok).

Kapsam dışı:
- Redaction/context building (QODR-0043), prompt template'leri/validator
  (QODR-0044), endpoint'ler (QODR-0045).
- Gerçek OpenAI/Claude entegrasyonu.

Kabul kriterleri:
1. `dotnet build` başarılı, migration hatasız üretilir.
2. `StubAiProvider`, aynı girdi için deterministic (tekrar üretilebilir)
   bir çıktı döner (test edilebilirlik için).
3. Mimari karar dokümanı, stub-first kararının ve AST slicer'ın kapsam
   dışı bırakılma gerekçesinin kaydını tutuyor.

Doğrulama:
- `dotnet build`, `dotnet ef migrations add`.
- Birim testleri (`PromptRun` entity ilişkileri InMemory DB ile,
  `StubAiProvider`'ın deterministic çıktı ürettiği).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç (2026-09-14)

Durum: VERIFIED

Yapılanlar:
- `Data/Entities/PromptRunStatus.cs` (Ok, NeedsReview),
  `Data/Entities/PromptRun.cs` (talep edilen tüm alanlarla —
  `FindingIdsJson` olarak, bir çağrının birden fazla Finding'e referans
  verebilmesi için).
- `QodrionDbContext`: DbSet + config (FK `Tenant` cascade delete,
  `(TenantId, CreatedAtUtc)` indeksi).
- Migration: `20260914112546_AddPromptRuns` — canlı Postgres'e uygulandı.
- `Ai/IAiProvider.cs` (+ `AiCompletionResult` record), `Ai/StubAiProvider.cs`:
  deterministic, dış servise bağlanmayan sahte sağlayıcı — prompt'un ilk
  birkaç satırını yansıtarak (RuleId gibi anahtar bilgileri doğal olarak
  koruyarak) yanıt üretir, token sayısını prompt uzunluğundan tahmin
  eder.
- Mimari karar dokümanı: `docs/qodrion/architecture/ai-saglayici-ve-context-mimarisi.md`
  — stub-first kararının gerekçesi ve AST Context Slicer'ın Api'nin
  kaynak koda erişimi olmadığı için kapsam dışı bırakılma gerekçesi
  kayıt altına alındı.
- Testler: `PromptRunTests.cs` (2 test — ilişki/persist, tenant silindiğinde
  cascade), `StubAiProviderTests.cs` (4 test — determinism, model adı,
  context'i yansıtma, token sayısı tahmini).
- Canlı Podman stack: `podman compose build/up api` — temiz derlendi ve
  başladı.

Kabul kriterleri:

| Kriter | Durum | Kanıt |
|---|---|---|
| `dotnet build` başarılı, migration hatasız üretilir | ✅ | Build succeeded; `dotnet ef migrations add AddPromptRuns` → hatasız |
| `StubAiProvider` deterministic çıktı döner | ✅ | `StubAiProviderTests.CompleteAsync_IsDeterministic_ForSameInput` |
| Mimari karar dokümanı gerekçeleri kaydediyor | ✅ | `architecture/ai-saglayici-ve-context-mimarisi.md` |

Test durumu: Api.Tests 98 → 104 (+6), Worker.Tests 53 (değişmedi). Toplam 157
test, tümü geçti (`dotnet test` — Passed: 157, Failed: 0).

Not: Bu görevde bir önceki (QODR-0040) rebuild denemesi arka planda
beklenmedik şekilde uzun sürmüştü (muhtemelen geçici bir ortam sorunu);
bu görevde yeni bir deneme sorunsuz ve hızlı tamamlandı, `podman ps` ile
Podman'ın aslında yanıt verir durumda olduğu doğrulandı.

Değişen dosyalar (code repo):
- `src/Qodrion.Api/Data/Entities/PromptRunStatus.cs` (yeni)
- `src/Qodrion.Api/Data/Entities/PromptRun.cs` (yeni)
- `src/Qodrion.Api/Data/QodrionDbContext.cs` (değişti)
- `src/Qodrion.Api/Data/Migrations/20260914112546_AddPromptRuns*.cs` (yeni)
- `src/Qodrion.Api/Data/Migrations/QodrionDbContextModelSnapshot.cs` (değişti)
- `src/Qodrion.Api/Ai/IAiProvider.cs` (yeni)
- `src/Qodrion.Api/Ai/StubAiProvider.cs` (yeni)
- `tests/Qodrion.Api.Tests/PromptRunTests.cs` (yeni)
- `tests/Qodrion.Api.Tests/StubAiProviderTests.cs` (yeni)

Değişen dosyalar (docs repo):
- `docs/qodrion/architecture/ai-saglayici-ve-context-mimarisi.md` (yeni)

Sonraki görev: QODR-0043 (Redaction Middleware + AI Context Builder).
