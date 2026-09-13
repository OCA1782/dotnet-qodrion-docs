## QODR-0024 — Scan & Finding DB Şeması

Tür: Task
Öncelik: High (temel altyapı — diğer Sprint 3 görevleri buna bağımlı)
Tahmini efor: 0.5-1 gün
Parent: QODR-0023 (Sprint 3 planı)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 11.3, 11.4):
- `ScanRun` entity: `Id, ProjectId, Status, Profile, StartedAtUtc,
  FinishedAtUtc, ScoreSummaryJson`.
- `Finding` entity (canonical schema, DB'ye taşınmış hâli — QODR-0012'deki
  in-memory record'un DB karşılığı): `Id, ScanRunId, RuleId, Title,
  Category, Severity, Confidence, FilePath, LineStart, LineEnd,
  EvidenceType, EvidenceHash, AnalyzerName, AnalyzerVersion,
  RemediationHint, LifecycleStatus, CreatedAtUtc`.
- `RiskScore` entity: `Id, ScanRunId, OverallScore, FactorsJson,
  GateResult` (Pass/Warn/Block).
- Scan durumları (v6.1 bölüm 6.3): `Queued, DiscoveryRunning,
  AnalyzerRunning, RiskScoring, Completed, PartialCompleted, Failed,
  Cancelled`.

Mevcut durum:
- `Qodrion.Worker/Analyzers/Finding.cs` yalnızca in-memory bir record;
  DB'ye hiç yazılmıyor. `ScanRun`/`RiskScore` entity'leri hiç yok.

Kapsam:
- `Data/Entities/{ScanRun,Finding,RiskScore}.cs` + `ScanStatus`,
  `FindingLifecycleStatus`, `GateResult` enum'ları.
- `QodrionDbContext`'e DbSet'ler + ilişkiler (`Project 1-N ScanRun`,
  `ScanRun 1-N Finding`, `ScanRun 1-1 RiskScore`).
- Migration: `AddScanFindingRiskScore`.
- Worker'ın in-memory `Finding` record'undan Api'nin DB `Finding`
  entity'sine mapping için ortak alan adları netleştirilir (JSON mesaj
  üzerinden taşınacağı için sözleşme QODR-0025'te kullanılacak).

Kapsam dışı:
- Scan orchestration'ın kendisi (QODR-0025).
- Risk skoru hesaplama mantığı (QODR-0027).

Kabul kriterleri:
1. `dotnet build` başarılı, migration hatasız üretilir.
2. Entity ilişkileri (foreign key'ler) doğru tanımlı.
3. `FindingLifecycleStatus` enum'u v6.1 bölüm 8.5'teki 7 durumu
   (Open, InReview, AcceptedRisk, Suppressed, Fixed, Reopened,
   FalsePositive) içeriyor.

Doğrulama:
- `dotnet build`, `dotnet ef migrations add`.
- Temel bir unit test (entity ilişkilerinin InMemory DB ile çalıştığını
  doğrulayan).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç (2026-09-13)

Durum: VERIFIED

Yapılanlar:
- `Data/Entities/` altına 6 yeni enum eklendi: `ScanStatus` (8 durum: Queued,
  DiscoveryRunning, AnalyzerRunning, RiskScoring, Completed, PartialCompleted,
  Failed, Cancelled), `FindingLifecycleStatus` (7 durum: Open, InReview,
  AcceptedRisk, Suppressed, Fixed, Reopened, FalsePositive), `GateResult`
  (Pass, Warn, Block), `FindingSeverity`, `FindingConfidence`,
  `FindingCategory`.
- 3 yeni entity eklendi: `ScanRun`, `Finding` (Worker'ın in-memory
  record'undan bilinçli olarak ayrı — bkz. sınıf üstü XML yorumu), `RiskScore`.
- `Project` entity'sine `ICollection<ScanRun> ScanRuns` navigasyonu eklendi.
- `QodrionDbContext`: 3 yeni `DbSet` + `OnModelCreating` konfigürasyonu
  (enum→string dönüşümleri, `MaxLength` sınırları, FK ilişkileri
  `DeleteBehavior.Cascade` ile, indeksler: `ScanRun(ProjectId,CreatedAtUtc)`,
  `Finding(ScanRunId,Severity)`, `Finding(ScanRunId,LifecycleStatus)`,
  `RiskScore(ScanRunId)` unique — 1:1 ilişki).
- Migration üretildi: `20260913192503_AddScanFindingRiskScore`.
- Yeni test dosyası: `tests/Qodrion.Api.Tests/ScanFindingRiskScoreTests.cs`
  — 2 test: (1) `ScanRun`→`Finding`→`RiskScore` ilişkilerinin InMemory DB'de
  doğru yazılıp `Include()` ile doğru okunduğunu doğrular; (2) `ScanRun`
  silindiğinde `Finding` ve `RiskScore` kayıtlarının cascade ile silindiğini
  doğrular.

Kabul kriterleri:

| Kriter | Durum | Kanıt |
|---|---|---|
| `dotnet build` başarılı, migration hatasız üretilir | ✅ | `dotnet build` → Build succeeded; `dotnet ef migrations add AddScanFindingRiskScore` → Done, hatasız |
| Entity ilişkileri (FK) doğru tanımlı | ✅ | `ScanFindingRiskScoreTests` — ilişki + cascade delete testleri geçti |
| `FindingLifecycleStatus` v6.1 §8.5'teki 7 durumu içeriyor | ✅ | Open, InReview, AcceptedRisk, Suppressed, Fixed, Reopened, FalsePositive |

Test durumu: Api.Tests 15 → 17 (+2), Worker.Tests 50 (değişmedi). Toplam 67
test, tümü geçti (`dotnet test` — Passed: 67, Failed: 0).

Değişen dosyalar (code repo):
- `src/Qodrion.Api/Data/Entities/ScanStatus.cs` (yeni)
- `src/Qodrion.Api/Data/Entities/FindingLifecycleStatus.cs` (yeni)
- `src/Qodrion.Api/Data/Entities/GateResult.cs` (yeni)
- `src/Qodrion.Api/Data/Entities/FindingSeverity.cs` (yeni)
- `src/Qodrion.Api/Data/Entities/FindingConfidence.cs` (yeni)
- `src/Qodrion.Api/Data/Entities/FindingCategory.cs` (yeni)
- `src/Qodrion.Api/Data/Entities/ScanRun.cs` (yeni)
- `src/Qodrion.Api/Data/Entities/Finding.cs` (yeni)
- `src/Qodrion.Api/Data/Entities/RiskScore.cs` (yeni)
- `src/Qodrion.Api/Data/Entities/Project.cs` (değişti — `ScanRuns` navigasyonu)
- `src/Qodrion.Api/Data/QodrionDbContext.cs` (değişti — DbSet'ler + konfigürasyon)
- `src/Qodrion.Api/Data/Migrations/20260913192503_AddScanFindingRiskScore*.cs` (yeni)
- `src/Qodrion.Api/Data/Migrations/QodrionDbContextModelSnapshot.cs` (değişti)
- `tests/Qodrion.Api.Tests/ScanFindingRiskScoreTests.cs` (yeni)

Sonraki görev: QODR-0025 (Scan Orchestration).
