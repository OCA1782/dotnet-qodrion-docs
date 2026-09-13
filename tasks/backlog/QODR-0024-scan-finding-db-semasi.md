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
