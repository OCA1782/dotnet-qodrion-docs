## QODR-0048 — RemediationPlan/PatchRun DB Şeması + Remediation Uygunluk Kataloğu

Tür: Task
Öncelik: High (temel altyapı — diğer Sprint 7 görevleri buna bağımlı)
Tahmini efor: 0.5-1 gün
Parent: QODR-0047 (Sprint 7 planı)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 11, 13):
- `RemediationPlan`: `Id, TenantId, FindingIdsJson, Strategy, Status
  (PendingApproval/Approved/Rejected), RejectionReason,
  ApprovedByUserId, ApprovedAtUtc, CreatedAtUtc`.
- `PatchRun`: `Id, RemediationPlanId, Status (Queued/DryRunning/
  DryRunSucceeded/DryRunFailed/Failed), DiffRef, ValidationDiagnostics,
  CreatedAtUtc, CompletedAtUtc`.
- Remediation uygunluk kataloğu: hangi `RuleId`'lerin otomatik
  remediation'a uygun olduğu (bkz. QODR-0047 kapsam daraltması — 3
  şablon: `SecretPlaceholder`→`QD-DOTNET-SEC-001`,
  `DockerfileUser`→`QD-DOCKER-SEC-001`,
  `TestSkeleton`→`QD-DOTNET-TEST-001`/`002`).

Mevcut durum:
- Remediation ile ilgili hiçbir entity/tablo yok. `Finding` entity'sinde
  remediation uygunluğunu belirten bir alan yok.

Kapsam:
- `Data/Entities/RemediationPlanStatus.cs` (PendingApproval, Approved,
  Rejected), `Data/Entities/PatchRunStatus.cs` (Queued, DryRunning,
  DryRunSucceeded, DryRunFailed, Failed).
- `Data/Entities/RemediationPlan.cs`, `Data/Entities/PatchRun.cs`
  (`RemediationPlan 1-N PatchRun` — bir plan, reddedilip yeniden
  gönderilme senaryosunda birden fazla dry-run denemesine sahip
  olabilir).
- `QodrionDbContext`: DbSet'ler + config (FK cascade, indeksler).
- Migration: `AddRemediation`.
- `Remediation/RemediationRuleCatalog.cs`: 3 şablonun `RuleId`→
  `TemplateKey` eşlemesi. `PolicyLite/BuiltInRuleCatalog.cs`'ten
  bilinçli olarak ayrı tutulur (farklı bir kaygı — policy enable/disable
  değil, remediation uygunluğu).

Kapsam dışı:
- Plan API (QODR-0049), Worker şablonları/dry-run (QODR-0050), dry-run
  tetikleme/sonuç consumer (QODR-0051).

Kabul kriterleri:
1. `dotnet build` başarılı, migration hatasız üretilir.
2. `RemediationRuleCatalog`, tam olarak 3 `RuleId`'yi (kapsam
   daraltmasındaki) içeriyor; başka bir `RuleId` için uygunluk sorgusu
   `false` döner.
3. Entity ilişkileri (bir `RemediationPlan`'ın birden fazla `PatchRun`'a
   sahip olabilmesi) InMemory DB ile doğrulanıyor.

Doğrulama:
- `dotnet build`, `dotnet ef migrations add`.
- Birim testleri (entity ilişkileri, uygunluk kataloğu sorguları).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç (2026-09-14)

Durum: VERIFIED

Yapılanlar:
- `Data/Entities/RemediationPlanStatus.cs`, `Data/Entities/PatchRunStatus.cs`,
  `Data/Entities/RemediationPlan.cs`, `Data/Entities/PatchRun.cs` (talep
  edilen tüm alanlarla; `RemediationPlan 1-N PatchRun` ilişkisi).
- `QodrionDbContext`: DbSet'ler + config (FK cascade, `(TenantId,
  Status)` ve `(RemediationPlanId, Status)` indeksleri).
- Migration: `20260914142357_AddRemediation` — canlı Postgres'e
  uygulandı.
- `Remediation/RemediationRuleCatalog.cs`: 3 şablonun (`SecretPlaceholder`,
  `DockerfileUser`, `TestSkeleton`) `RuleId`→`TemplateKey` eşlemesi,
  `PolicyLite/BuiltInRuleCatalog`'tan bilinçli olarak ayrı.
- Testler: `RemediationRuleCatalogTests.cs` (2 test — uygun/uygun
  olmayan `RuleId`'ler), `RemediationEntityTests.cs` (3 test — birden
  fazla `PatchRun`, cascade delete, varsayılan `PendingApproval`
  durumu).
- Canlı Podman stack: `podman compose build/up api` — temiz derlendi ve
  başladı.

Kabul kriterleri:

| Kriter | Durum | Kanıt |
|---|---|---|
| `dotnet build` başarılı, migration hatasız üretilir | ✅ | Build succeeded; `dotnet ef migrations add AddRemediation` → hatasız |
| `RemediationRuleCatalog` tam olarak 3 RuleId'yi içeriyor | ✅ | `RemediationRuleCatalogTests` (2 test) |
| Entity ilişkileri InMemory DB ile doğrulanıyor | ✅ | `RemediationEntityTests` (3 test) |

Test durumu: Api.Tests 137 → 147 (+10), Worker.Tests 53 (değişmedi). Toplam 200
test, tümü geçti (`dotnet test` — Passed: 200, Failed: 0).

Değişen dosyalar (code repo):
- `src/Qodrion.Api/Data/Entities/{RemediationPlanStatus,PatchRunStatus,RemediationPlan,PatchRun}.cs` (yeni)
- `src/Qodrion.Api/Data/QodrionDbContext.cs` (değişti)
- `src/Qodrion.Api/Data/Migrations/20260914142357_AddRemediation*.cs` (yeni)
- `src/Qodrion.Api/Data/Migrations/QodrionDbContextModelSnapshot.cs` (değişti)
- `src/Qodrion.Api/Remediation/RemediationRuleCatalog.cs` (yeni)
- `tests/Qodrion.Api.Tests/{RemediationRuleCatalogTests,RemediationEntityTests}.cs` (yeni)

Sonraki görev: QODR-0049 (Remediation Plan API).
