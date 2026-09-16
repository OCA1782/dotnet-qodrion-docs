## QODR-0074 — Çoklu Custom Policy Pack + YAML İçe/Dışa Aktarma

Tür: Feature
Öncelik: High
Tahmini efor: 1 gün
Parent: QODR-0073 (Sprint 12 planı)
Bağımlılık: Sprint 5 (Policy Lite & Governance, QODR-0036-0040)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/PolicyLite/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
v6.1 bölüm 10'un Sprint 5'te bilinçli olarak MVP dışı bırakılan üç
kabiliyeti: "kuruma özel pack varyantları", "custom YAML editor" ve
"policy import/export". Bu görev, tenant başına yalnızca tek bir
built-in pack'in seed edildiği mevcut modeli, tenant başına **birden
fazla pack** tutabilen ve bunlardan birini aktif edebilen bir modele
genişletir; bir pack YAML olarak içe/dışa aktarılabilir hale gelir.

Mevcut durum (araştırmadan netleşen):
- `PolicyPack`/`PolicyRule` şeması zaten çoklu pack'i destekliyor
  (`PolicyPack.ContentYaml` alanı hep vardı ama hiç kullanılmadı) —
  şema değişikliği gerekmez, yalnızca yeni davranış eklenir.
- `PolicyEndpoints.GetActivePackAsync`, aktif pack'i **TenantId
  filtresi olmadan** sorguluyor (`Where(p => p.IsActive)`) — tek
  tenant'lık MVP'de sorun çıkarmadı, ama çoklu pack + aktivasyon
  eklenince bu artık düzeltilmesi gereken bir varsayım.
- Proje ayrımı ilkesi gereği (QODR-0008/0012), `PolicyRule.RuleJson`
  Api'nin kendi bağımsız kural kopyasıdır; içe aktarılan bir pack'in
  kuralları Worker'ın `RuleCatalog`'una referans veremez — YAML'daki
  her kural kendi Category/Severity/Title'ını taşımalı.

Kapsam:
- **NuGet paketi**: `YamlDotNet` eklenir (YAML parse/serialize için).
- **YAML şeması** (yeni, bu görevde tasarlanıyor — dokümanda tanımlı
  değil): pack seviyesinde `name`/`version`, rule listesinde her
  eleman için `ruleId`/`category`/`severity`/`title`/`enabled`
  (opsiyonel, varsayılan `true`).
- **`POST /api/policies/packs`** (Admin-only): YAML gövdesi alır,
  parse+şema doğrulaması yapar (pack adı/versiyon boş olamaz, en az 1
  kural, `ruleId` tekrarsız, `category`/`severity` mevcut enum
  değerleriyle eşleşmeli), yeni bir `PolicyPack` (`IsActive=false`,
  `ContentYaml` = ham gövde) + `PolicyRule`larını oluşturur. Parse/
  şema hatası → `400` + insan-okunur, alana özgü hata mesajı (ham
  exception/stack trace asla sızmaz).
- **`GET /api/policies/packs`** (Admin-only): tenant'ın tüm pack'lerini
  (built-in dahil), hangisinin aktif olduğu bilgisiyle listeler.
- **`POST /api/policies/packs/{id}/activate`** (Admin-only): hedef
  pack'i aktive eder, aynı tenant'taki önceki aktif pack'i pasifleştirir
  (tek bir transaction/SaveChanges içinde — iki pack'in aynı anda aktif
  görünmesi mümkün olmamalı). Built-in pack da dahil her pack aktive
  edilebilir.
- **`GET /api/policies/packs/{id}/export`**: bir pack'i YAML olarak
  döner — built-in pack için de çalışır (import edilmemiş olsa bile,
  mevcut kural listesinden aynı şemayla üretilir), round-trip
  edilebilir (dışa aktarılan YAML tekrar içe aktarılabilir).
- **`GetActivePackAsync` düzeltmesi**: artık `TenantId`'ye göre
  filtrelenir (bu görevde tanıtılan tüm yeni sorgular da aynı şekilde).
- **Audit event'leri**: `PolicyPackImported`, `PolicyPackActivated`
  (mevcut `IAuditLogger` deseniyle, QODR-0038'deki gibi).

Kapsam dışı:
- Onay akışı (rule toggle/pack activation hâlâ anında uygulanır) —
  ayrı görev (QODR-0075).
- Cross-tenant pack paylaşımı/registry.
- Custom gate threshold editor (Risk modülü, bu görevin kapsamı dışı).
- Pack silme (yalnızca oluşturma/listeleme/aktive etme/dışa aktarma —
  silme ihtiyacı ortaya çıkarsa ayrı bir küçük görev olarak eklenir).

Kabul kriterleri:
1. Geçerli bir YAML pack `POST /api/policies/packs` ile gönderildiğinde
   yeni, inaktif bir `PolicyPack` + kuralları oluşturulur ve
   `GET /api/policies/packs` listesinde görünür.
2. Şema/parse hatası içeren YAML (`ruleId` tekrarı, boş isim, bilinmeyen
   `category`/`severity`, geçersiz YAML sözdizimi) `400` döner; ham
   exception/stack trace hiçbir zaman HTTP yanıtına sızmaz.
3. `POST /api/policies/packs/{id}/activate` sonrası `GET
   /api/policies/active`, yeni pack'i döner; önceki aktif pack artık
   pasif görünür (aynı tenant içinde her zaman tam olarak bir aktif
   pack vardır).
4. Aktif (veya herhangi bir) pack `GET .../export` ile YAML olarak
   dışa aktarılabilir; bu YAML tekrar `POST /api/policies/packs` ile
   içe aktarıldığında aynı kural kümesini üretir (round-trip testi).
5. Import/activate işlemleri `AuditLog`'da görünür.
6. Admin olmayan roller (Reviewer/Approver/Viewer) yeni endpoint'lerin
   hepsinde `403` alır (mevcut Admin-only desenle tutarlı).
7. `GetActivePackAsync` ve ilgili sorgular artık `TenantId`'ye göre
   filtrelenir (regresyon: mevcut tek-tenant testleri hâlâ geçer,
   ayrıca iki farklı tenant'ın pack'lerinin birbirine karışmadığını
   kanıtlayan yeni bir test eklenir).

Doğrulama:
- `dotnet test` — `PolicyEndpointsTests.cs`/`PolicyPackTests.cs`'e yeni
  senaryolar eklenir; mevcut testler regresyonsuz geçer.
- Gerçek Podman stack: `podman compose build/up api`, gerçek bir YAML
  pack `curl` ile import edilir, aktive edilir, `GET /api/policies/active`
  ile doğrulanır, sonra export edilip round-trip kanıtlanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

### Uygulanan

- **NuGet paketi**: `YamlDotNet` v18.1.0 (nuget.org'daki en güncel
  sürüm, `dotnet package search` ile doğrulandı).
- **YAML şeması** (`PolicyPackYamlSerializer.cs`, bu görevde sıfırdan
  tasarlandı): `name`/`version` + `rules` listesi (`ruleId`/`category`/
  `severity`/`title`/`enabled`). `Parse(string)` şema doğrulaması yapar
  (boş isim/versiyon, en az 1 kural, tekrarsız `ruleId`, geçerli
  `FindingCategory`/`FindingSeverity` enum değerleri) ve başarısızlıkta
  insan-okunur bir hata döner — `YamlException` dahil hiçbir ham
  exception/stack trace çağırana sızmaz. `ToYaml(PolicyPack)`, aynı
  şemayla dışa aktarım yapar (round-trip garantili).
- **4 yeni endpoint** (`PolicyEndpoints.cs`, hepsi Admin-only):
  `POST /api/policies/packs` (YAML gövdesi → yeni, inaktif pack),
  `GET /api/policies/packs` (tenant'ın tüm pack'leri), `POST
  /api/policies/packs/{id}/activate` (hedef pack'i aktive eder, aynı
  tenant'taki öncekini pasifleştirir — built-in pack dahil her pack
  aktive edilebilir), `GET /api/policies/packs/{id}/export` (YAML).
- **`GetActivePackAsync` düzeltmesi**: artık `TenantId` parametresi
  alıyor ve sorguyu buna göre filtreliyor. Önceki hâli
  (`Where(p => p.IsActive)`, TenantId filtresi yok,
  `OrderByDescending(CreatedAtUtc)`) tek-tenant MVP'de sorun
  çıkarmıyordu, ama çoklu pack + aktivasyon eklenince gerçek bir
  riskti: farklı bir tenant'ın daha yeni aktive edilmiş pack'i yanlışlıkla
  dönebilirdi. Bu görevde kullanılan tenant çözümleme deseni, projedeki
  diğer tüm endpoint'lerle (ör. `AiEndpoints.PersistPromptRunAsync`,
  `ProjectEndpoints`, `UserEndpoints`) **tutarlı** tutuldu: gerçek
  claim-bazlı çoklu tenant kimlik doğrulaması icat edilmedi (bu, kapsam
  dışı bırakılan ayrı ve büyük bir mimari değişiklik olurdu — bkz.
  QODR-0070'in de not ettiği "multi-tenant düzeltmesi" bilinen boşluğu);
  bunun yerine `db.Tenants.FirstAsync()` ile çözülen "tek" tenant artık
  her PolicyPack sorgusuna doğru şekilde FK ile geçiriliyor.
- **Audit event'leri**: `PolicyPackImported`, `PolicyPackActivated`.
- 12 yeni test (`PolicyPackImportExportTests.cs`): geçerli import,
  3 şema-ihlali senaryosu (tekrarlanan `ruleId`, geçersiz `category`,
  boş `name`), bozuk YAML sözdizimi (exception sızıntısı yok), activate
  (önceki pack pasifleşiyor), export→import round-trip (kural sayısı
  eşleşiyor), audit log doğrulaması, Admin-olmayan roller için 403,
  ve **regresyon testi**: başka bir tenant'ın daha yeni oluşturulmuş
  aktif pack'i, çağıranın kendi tenant'ının `GET /api/policies/active`
  yanıtını etkilemiyor (düzeltilen `TenantId` filtresi olmasaydı bu
  test başarısız olurdu — `OrderByDescending(CreatedAtUtc)` diğer
  tenant'ın pack'ini seçerdi).

### Doğrulama

- `dotnet build`: 0 hata.
- `dotnet test tests/Qodrion.Api.Tests`: **212/212** geçti (regresyonsuz;
  +12 yeni test, önceki 200'e ek).
- Gerçek Podman stack: `podman compose build/up api`, gerçek bir YAML
  pack `curl` ile import edildi (`Manual Verify Pack`, 1 kural),
  `POST .../activate` ile aktive edildi, `GET /api/policies/active`
  yeni pack'i doğru döndü, `GET .../export` aynı şemayla YAML'i geri
  verdi, `PolicyPackImported`/`PolicyPackActivated` audit log'larında
  göründü. Doğrulama sonrası built-in pack tekrar aktive edildi ve
  geçici test pack'i (kuralları + audit kayıtlarıyla birlikte)
  veritabanından temizlendi.

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Geçerli YAML → yeni inaktif pack, listede görünür | ✅ testle + gerçek Podman stack'te doğrulandı |
| 2 | Şema/parse hatası → `400`, exception sızmaz | ✅ 4 senaryoyla testle doğrulandı |
| 3 | Activate sonrası tam olarak bir aktif pack | ✅ testle + gerçek stack'te doğrulandı |
| 4 | Export→import round-trip | ✅ testle + gerçek stack'te doğrulandı |
| 5 | Import/activate audit'e yazılır | ✅ testle + gerçek stack'te doğrulandı |
| 6 | Admin olmayan roller `403` | ✅ testle doğrulandı |
| 7 | `TenantId` filtresi (regresyon + izolasyon) | ✅ yeni testle doğrulandı |

### Ortam notu — Podman machine bağlantı kopması

Doğrulama sırasında `podman compose build/up` bir ara `ssh: handshake
failed` hatasıyla başarısız oldu (WSL arka plan bağlantısı koptu, `wsl
-l -v` makineyi hâlâ "Running" gösteriyordu ama Podman soketine
bağlanamıyordu). Çözüm: `wsl --shutdown` + `podman machine start` ile
temiz bir yeniden başlatma; sonrasında build/up normal şekilde
tamamlandı. Bu, kod/config ile ilgisi olmayan, bu oturuma özgü bir
ortam sorunuydu.
