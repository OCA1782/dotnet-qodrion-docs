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
