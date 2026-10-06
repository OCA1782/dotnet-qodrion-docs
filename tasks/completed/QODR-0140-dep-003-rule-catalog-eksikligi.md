## QODR-0140 — QD-DOTNET-DEP-003 Rule Catalog'da Eksikti

Tür: Bug
Öncelik: Medium
Kaynak: Bir arka plan araştırma ajanının (PRD v6.1 vs. implementation
yeniden-denetimi) raporladığı bulgu; `grep` ile bağımsız olarak
doğrulandı.

Repository: `C:/PROJECTS/dotnet-qodrion`

### Talep

`src/Qodrion.Worker/Analyzers/*.cs` içindeki tüm `RuleId` literal'leri
ile `src/Qodrion.Api/PolicyLite/BuiltInRuleCatalog.cs`'teki liste
karşılaştırıldı (`grep -oP '"QD-[A-Z0-9-]+"'` ile çıkarılıp `comm`
ile farklandı).

### Bulgu

`QD-DOTNET-DEP-003` (`NuGetDependencyAnalyzer`'ın QODR-0112'de eklenen
canlı OSV.dev sorgusunun ürettiği bulgu), analyzer tarafından QODR-0112'den
beri üretiliyordu ama `BuiltInRuleCatalog.cs`'e hiç eklenmemişti.

**Fonksiyonel etkisi** (yalnızca kozmetik/dokümantasyon değil):
`ScanResultConsumer.HandleMessageAsync`'teki Policy Lite filtreleme
mantığı, bir kuralın devre dışı bırakılabilmesi için önce
`PolicyPackSeeder`'ın onu tenant'ın `PolicyRules` tablosuna satır
olarak yazmış olmasını gerektirir — bu da yalnızca
`BuiltInRuleCatalog.All`'daki kurallar için olur. `DEP-003` katalogda
olmadığından, **hiçbir tenant bu kuralı Policy Lite üzerinden devre dışı
bırakamıyordu** — canlı, ağ bağımlı, potansiyel olarak gürültülü bir
dış servis sorgusunun bulguları, diğer 35 kuralın aksine, politika
yönetişiminin tamamen dışında kalıyordu.

### Kapsam

- `src/Qodrion.Api/PolicyLite/BuiltInRuleCatalog.cs` — `QD-DOTNET-DEP-003`
  eklendi (Critical, ConfigDependency); sınıf docstring'i 35→36 kural
  olarak güncellendi.
- `tests/Qodrion.Api.Tests/BuiltInRuleCatalogTests.cs` — beklenen
  kural listesine `QD-DOTNET-DEP-003` eklendi; test adı
  (`All_ContainsExactlyTheExpectedThirtyFiveRuleIds` →
  `All_ContainsExactlyTheExpectedRuleIds`) sayıyı adından çıkaracak
  şekilde yeniden adlandırıldı (gelecekte kural sayısı değiştiğinde
  isim güncellemesi gerekmesin diye).

### Bilinen, kalıcı sınırlama (yeni değil, SEC-002-005 ile aynı desen)

`PolicyPackSeeder.SeedBuiltInPack` yalnızca tenant'ın ilk-admin-setup
anında çalışır, startup'ta yeniden çalışmaz. Bu nedenle bu katalog
güncellemesi, **yalnızca BUNDAN SONRA oluşturulacak yeni tenant'ların**
`PolicyRules` tablosuna `DEP-003`'ü otomatik ekleyecek; mevcut
tenant'ların manuel bir migration/senkronizasyon adımına ihtiyacı
olacaktır (bu görevin kapsamı dışında — daha önce SEC-002-005 ve
QODR-0121'in 9 kuralı için de aynı kabul edilmiş sınırlama geçerliydi).

### Doğrulama

- `grep` tabanlı rule-id diff: emitted (36) vs catalog (35, artık 36)
  — tam eşleşme.
- `dotnet test tests/Qodrion.Api.Tests --filter
  FullyQualifiedName~Policy|FullyQualifiedName~BuiltInRuleCatalog` →
  önce 1 başarısız (beklenen sayı uyuşmazlığı, test düzeltmeden önce),
  düzeltme sonrası tüm testler geçti.
- `dotnet build --configuration Release` + `dotnet test --no-build
  --configuration Release` (tüm proje) → 464/464 geçti.

### Sonuç

Tamamlandı. Katalog artık analyzer'ların fiilen ürettiği tüm `RuleId`
değerleriyle (36) birebir eşleşiyor.

Git izinleri: Değişiklik yapıldı; commit/push kullanıcı onayı bekliyor.
