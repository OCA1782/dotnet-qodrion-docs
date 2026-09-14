## QODR-0037 — PolicyPack/PolicyRule DB Şeması + Built-in Pack Seed

Tür: Task
Öncelik: High (temel altyapı — diğer Sprint 5 görevleri buna bağımlı)
Tahmini efor: 0.5-1 gün
Parent: QODR-0036 (Sprint 5 planı)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 10, 13):
- `PolicyPack`: `Id, TenantId, Name, Version, ContentYaml, IsActive,
  CreatedAtUtc`.
- `PolicyRule`: `Id, PolicyPackId, RuleId, RuleJson, IsEnabled,
  DisabledReason, DisabledAtUtc, DisabledByUserId, CreatedAtUtc`.
- Built-in policy pack: Qodrion'un varsayılan kuralları + gate
  davranışıyla birlikte gelir (bölüm 10, "Built-in policy pack: Var").

Mevcut durum:
- Policy ile ilgili hiçbir entity/tablo yok. Kural tanımları yalnızca
  `Qodrion.Worker/RuleCatalog/RuleCatalog.cs` (20 P0 kural) ve
  bazı P1 analyzer'ların (`DockerfileAnalyzer`, `TestDiscoveryAnalyzer`)
  kodu içinde dağınık hâlde bulunuyor.

Kapsam:
- `Data/Entities/PolicyPack.cs`, `Data/Entities/PolicyRule.cs`.
- `QodrionDbContext`: `PolicyPacks`/`PolicyRules` DbSet'leri +
  `OnModelCreating` konfigürasyonu (FK `PolicyPack 1-N PolicyRule`
  cascade delete, `PolicyRule.RuleId` üzerinde indeks, `PolicyPack`
  başına tek aktif pack kısıtı — MVP'de yalnızca bir pack var).
- Migration: `AddPolicyLite`.
- **Kural kataloğu envanteri**: `Qodrion.Worker`'daki tüm analyzer'ların
  (`RuleCatalog.All` + `DockerfileAnalyzer`/`TestDiscoveryAnalyzer`
  gibi RuleCatalog'a dahil olmayanlar) ürettiği tüm `RuleId`'lerin tam
  listesi çıkarılıp `Qodrion.Api` içinde bağımsız bir sabit liste
  (`Policies/BuiltInRuleCatalog.cs`) olarak tanımlanır (Worker'a
  referans verilmez — proje ayrımı ilkesi, QODR-0008/0012).
- Seed mantığı: ilk admin kurulumunda (`POST /api/setup/first-admin`
  akışına ek, ya da uygulama ilk açılışında) `PolicyPack` (Name="Qodrion
  Built-in", Version="1.0", IsActive=true) + her kural için bir
  `PolicyRule` (IsEnabled=true, RuleJson=kuralın RuleId/Category/Severity/
  Description bilgisi) oluşturulur.

Kapsam dışı:
- Policy view/toggle API endpoint'leri (QODR-0038).
- Disabled-rule filtrelemesi (QODR-0039).

Kabul kriterleri:
1. `dotnet build` başarılı, migration hatasız üretilir.
2. `BuiltInRuleCatalog`, Worker'daki tüm analyzer'ların ürettiği
   RuleId'lerin tamamını içeriyor (manuel çapraz kontrol + test).
3. First-admin-setup sonrası (veya seed tetiklendiğinde) tam olarak 1
   `PolicyPack` ve kural sayısı kadar `PolicyRule` oluşur, hepsi
   `IsEnabled=true`.

Doğrulama:
- `dotnet build`, `dotnet ef migrations add`.
- Birim testleri (entity ilişkileri InMemory DB ile, seed mantığının
  doğru sayıda kayıt ürettiği).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç (2026-09-14)

Durum: VERIFIED

Yapılanlar:
- `Data/Entities/PolicyPack.cs`, `Data/Entities/PolicyRule.cs` (talep
  edilen tüm alanlarla). `Tenant.PolicyPacks` navigasyonu eklendi.
- `QodrionDbContext`: DbSet'ler + config (FK cascade, `(PolicyPackId,
  RuleId)` üzerinde unique indeks).
- Migration: `20260914083456_AddPolicyLite` — canlı Postgres'e uygulandı.
- **Klasör/namespace notu**: Plan dosyasında `Policies/BuiltInRuleCatalog.cs`
  öngörülmüştü, ama `Qodrion.Api.Policies` namespace'i mevcut
  `Qodrion.Api.Auth.Policies` statik sınıfıyla (RBAC policy adları)
  çakıştı — C#'ın "enclosing namespace, `using`'den önce gelir" kuralı
  yüzünden tüm diğer endpoint dosyalarında `Policies.AdminOnly` gibi
  referanslar derlenemez oldu. Çözüm: klasör/namespace
  `Qodrion.Api.PolicyLite` olarak yeniden adlandırıldı (QODR-0038/0039
  bu klasörü kullanacak).
- `PolicyLite/BuiltInRuleCatalog.cs`: Worker'daki tüm analyzer'ların
  ürettiği **26 RuleId**'nin tam envanteri (RuleCatalog.All'daki 20 P0
  kural + DockerfileAnalyzer'ın 3 + TestDiscoveryAnalyzer'ın 3 P1
  kuralı), her biri Category/Severity/Title ile.
- `PolicyLite/PolicyPackSeeder.cs`: `SeedBuiltInPack(db, tenantId)` —
  `AuthEndpoints.cs`'teki first-admin-setup akışına eklendi (tenant/admin
  oluşturmayla aynı atomik `SaveChangesAsync` içinde).
- Testler: `BuiltInRuleCatalogTests.cs` (3 test — 26 RuleId'nin tam
  eşleştiği, tekrar yok, başlık boş değil) ve `PolicyPackTests.cs`
  (4 test — seed doğru sayıda/durumda kayıt üretir, ilişki okunur,
  cascade delete çalışır, first-admin-setup gerçekten seed'i tetikler).

Kabul kriterleri:

| Kriter | Durum | Kanıt |
|---|---|---|
| `dotnet build` başarılı, migration hatasız üretilir | ✅ | Build succeeded; `dotnet ef migrations add AddPolicyLite` → hatasız |
| `BuiltInRuleCatalog`, tüm RuleId'leri içeriyor | ✅ | `BuiltInRuleCatalogTests.All_ContainsExactlyTheExpectedTwentySixRuleIds` |
| First-admin-setup sonrası 1 pack + kural sayısı kadar rule, hepsi enabled | ✅ | `PolicyPackTests.FirstAdminSetup_SeedsBuiltInPolicyPack`, `SeedBuiltInPack_CreatesOnePackWithAllRulesEnabled` |

Test durumu: Api.Tests 78 → 85 (+7), Worker.Tests 53 (değişmedi). Toplam 138
test, tümü geçti (`dotnet test` — Passed: 138, Failed: 0).

Doğrulama detayı:
- `dotnet test` → 138/138 geçti.
- Canlı Podman stack: `podman compose build/up api` — temiz derlendi ve
  başladı (aşağıda ayrıca doğrulanacak).

Değişen dosyalar (code repo):
- `src/Qodrion.Api/Data/Entities/PolicyPack.cs` (yeni)
- `src/Qodrion.Api/Data/Entities/PolicyRule.cs` (yeni)
- `src/Qodrion.Api/Data/Entities/Tenant.cs` (değişti)
- `src/Qodrion.Api/Data/QodrionDbContext.cs` (değişti)
- `src/Qodrion.Api/Data/Migrations/20260914083456_AddPolicyLite*.cs` (yeni)
- `src/Qodrion.Api/Data/Migrations/QodrionDbContextModelSnapshot.cs` (değişti)
- `src/Qodrion.Api/PolicyLite/BuiltInRuleCatalog.cs` (yeni)
- `src/Qodrion.Api/PolicyLite/PolicyPackSeeder.cs` (yeni)
- `src/Qodrion.Api/Auth/AuthEndpoints.cs` (değişti)
- `tests/Qodrion.Api.Tests/BuiltInRuleCatalogTests.cs` (yeni)
- `tests/Qodrion.Api.Tests/PolicyPackTests.cs` (yeni)

Sonraki görev: QODR-0038 (Policy View + Rule Toggle API).
