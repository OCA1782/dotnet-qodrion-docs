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
