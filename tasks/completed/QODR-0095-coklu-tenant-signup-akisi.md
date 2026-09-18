## QODR-0095 — Çoklu Tenant Sign-up Akışı

Tür: Feature
Öncelik: Medium-High
Tahmini efor: 0.5 gün
Parent: QODR-0093 (Multi-Tenant Temel Altyapısı planı)
Bağımlılık: QODR-0094 (Claim-Bazlı Tenant Çözümlemesi)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Auth/`, `web/app/(auth)/login/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
QODR-0094, var olan tenant'ların doğru izole edilmesini garanti etti —
ama sistemde hâlâ ikinci bir tenant'ın **gerçekten oluşabileceği** bir
yol yok. `POST /api/setup/first-admin`, `db.Users.AnyAsync()` ile
**global** bir kontrol yapıyor (tenant'a özgü değil) ve ikinci
çağrıda her zaman `409` dönüyor. Bu görev, yeni bir tenant + o
tenant'ın ilk admin'ini oluşturan, gate'lenmemiş (her zaman izin
verilen) ayrı bir endpoint ekliyor.

Mevcut durum (araştırmadan netleşen):
- `AuthEndpoints.cs`'teki `POST /api/setup/first-admin`: `Tenant` +
  `Admin User` + `PolicyPackSeeder.SeedBuiltInPack` + varsayılan
  `GateThresholdConfig` oluşturma mantığının tamamı zaten burada —
  yalnızca en baştaki `if (await db.Users.AnyAsync()) return 409` gate'i
  bunun tekrar çağrılmasını engelliyor.
- `GET /api/auth/status`'un `setupRequired = !await db.Users.AnyAsync()`
  mantığı da global — bu, Web Console'un "İlk Admin Kurulumu" sihirbazını
  yalnızca gerçekten sıfır kullanıcı olan tam yeni bir kurulumda
  gösterebilmesi için **olduğu gibi kalmalı** (bu görevin kapsamı bunu
  bozmuyor — yalnızca YENİ bir ikinci giriş noktası ekliyor).
- `User.Username` **global olarak unique** (`HasIndex(u => u.Username).
  IsUnique()`, tenant'a özgü değil) — bu, `POST /api/auth/login`'in
  zaten tamamen tenant-agnostik ve doğru çalıştığı anlamına gelir
  (kullanıcı adına göre bulur, o kullanıcının kendi `TenantId`'siyle
  token üretir). **Login akışında hiçbir değişiklik gerekmiyor.**
- `web/app/(auth)/login/page.tsx`: `setupRequired` bayrağına göre ya
  "İlk Admin Kurulumu" formu ya da "Giriş Yap" formu gösteriyor; ikisi
  arasında başka bir seçenek yok.

Kapsam:
- **`POST /api/tenants`** (yeni, unauthenticated — `first-admin-setup`
  gibi, çünkü yeni tenant'ın henüz hiçbir kullanıcısı yok): `Tenant`
  + `Admin User` + `PolicyPackSeeder.SeedBuiltInPack` + varsayılan
  `GateThresholdConfig` oluşturur — **hiçbir gate/kontrol olmadan**,
  her zaman izin verilir. `first-admin-setup`'ın gövde mantığı (tenant/
  admin/pack/gate-threshold oluşturma), kod tekrarından kaçınmak için
  paylaşılan bir private yardımcı metoda (`CreateTenantAndAdminAsync`)
  çıkarılır; her iki endpoint de bunu çağırır. Aynı `FirstAdminSetupRequest`
  şeklini (`TenantName, DisplayName, Username, Password`) kullanır.
  Aynı validasyon (`Username`/`Password` boş olamaz — global unique
  index zaten aynı kullanıcı adının iki kez kullanılmasını engeller,
  `409`/uygun bir hata olarak yüzeye çıkarılır).
- **Audit**: `UserCreated` event'i `Source = "tenant-signup"` metadata'sıyla
  (mevcut `"first-admin-setup"`'tan ayırt edilebilir olması için).
- **Web Console**: `login/page.tsx`'e "Yeni Organizasyon Oluştur"
  bağlantısı/sekmesi eklenir — `setupRequired` durumundan bağımsız
  olarak **her zaman** görünür (mevcut "İlk Admin Kurulumu" formuyla
  aynı alanları kullanan, ama `POST /api/tenants`'a giden ayrı bir
  form/görünüm).

Kapsam dışı:
- `GET /api/auth/status`'un anlamının değiştirilmesi (hâlâ yalnızca
  "hiç kullanıcı yok mu" sorusuna cevap verir — global first-time-setup
  sihirbazı için).
- Tenant başına özel bir giriş URL'i/subdomain (kapsam dışı, bkz. Sprint
  planı).
- E-posta doğrulama, ödeme/plan seçimi gibi gerçek bir SaaS sign-up
  akışının diğer parçaları — yalnızca teknik olarak ikinci bir
  tenant'ın var olabilmesi bu görevin kapsamında.

Kabul kriterleri:
1. `POST /api/tenants`, var olan tenant sayısından bağımsız olarak
   her zaman yeni bir `Tenant` + `Admin` oluşturur (409 dönmez).
2. Yeni oluşturulan tenant'ın admin'i login olabilir; JWT'si doğru
   (yeni) `TenantId`'yi taşır.
3. İki farklı tenant'ın kullanıcıları birbirinin verisini (projeler,
   policy pack'ler, findings, vb.) göremez — QODR-0094'ün izolasyon
   düzeltmesiyle birlikte uçtan uca kanıtlanır (bu, projenin ilk kez
   **gerçek** iki-tenant senaryosuyla test edilmesi).
4. Aynı `Username`'i iki kez kullanmaya çalışmak (farklı tenant'larda
   bile) uygun bir hata döner (global unique index nedeniyle).
5. Web Console'da "Yeni Organizasyon Oluştur" akışı çalışır, yeni
   tenant'ın admin'i başarıyla giriş yapabilir.

Doğrulama:
- `dotnet test` — yeni `AuthEndpointsTests` senaryoları (birden fazla
  `POST /api/tenants` çağrısı, her biri bağımsız çalışır; iki tenant'ın
  admin'i birbirinin projelerini/policy pack'lerini göremez — QODR-0094'ün
  test altyapısını genişletir).
- `podman compose build web` + `podman compose build api` — 0 hata.
- Gerçek Podman stack: `curl` ile iki ayrı `POST /api/tenants` çağrısı
  yapılır, her ikisi de başarıyla login olabilir, projeleri birbirinden
  izole kalır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

**Kritik bulgu (implementasyon sırasında ortaya çıktı, kullanıcıyla
paylaşıldı)**: `POST /api/tenants`'ı yazmadan önce mevcut kodu
incelerken, `GET /api/projects` (liste) ve `GET /api/projects/{id}`'nin
**hiçbir tenant filtresi/kontrolü yapmadığı** ortaya çıktı — ve bu
desenin (kayıt var mı kontrolü var, tenant-sahiplik kontrolü yok)
`Scans`/`Findings`/`Reports`/`Remediation`/`PatchRuns` modüllerinde de
tekrarlandığı görüldü. Bu, ikinci bir tenant'ın gerçekten var olamadığı
QODR-0095 öncesinde zararsızdı; bu görev tam da bunu değiştirdiği için
gerçek bir sızıntı riskine dönüşüyordu. Kullanıcıya sunuldu; **Projects'i
bu görevde düzelt, kalanı ayrı görev yap** kararı verildi — yeni
`QODR-0096` görevi (`Sistemik Tenant İzolasyon Denetimi`) açıldı.

Uygulanan:
- **`Auth/AuthEndpoints.cs` refactor**: `POST /api/setup/first-admin`'in
  gövde mantığı (Tenant+Admin+PolicyPack+GateThresholdConfig oluşturma)
  paylaşılan bir `CreateTenantAndAdminAsync(request, db, audit, source)`
  yardımcı metoduna çıkarıldı (`(MeResponse? Result, IResult? Error)`
  döner — `Username`/`Password` boşsa `400`, `Username` zaten
  kullanılıyorsa `409` — bu son kontrol `first-admin-setup`'ın tek
  tenant'lı MVP'de hiç karşılaşmadığı ama `/tenants` için gerçek bir
  senaryo).
- **`POST /api/tenants`** (yeni, unauthenticated, gate'siz — her zaman
  izin verilir): paylaşılan yardımcı metodu `source: "tenant-signup"`
  ile çağırır (audit metadata'sında `"first-admin-setup"`'tan ayırt
  edilebilir).
- **`Projects/ProjectEndpoints.cs` düzeltmesi**: `GET /api/projects`
  artık `principal.GetTenantId()` ile filtrelenir; `GET /api/projects/{id}`
  artık `project.TenantId != tenantId` ise `404` döner (var olup
  olmadığını sızdırmamak için).
- **Web Console**: `login/page.tsx`'e üçüncü bir mod (`"signup"`)
  eklendi — "Yeni bir organizasyon mu kuruyorsunuz? Oluştur" bağlantısı
  (giriş formundan) ve "Zaten bir hesabın var mı? Giriş yap" (signup
  formundan), `setupRequired` durumundan bağımsız olarak her zaman
  erişilebilir.
- Test: `AuthEndpointsTests.cs`'e 3 yeni senaryo (birden fazla
  `POST /api/tenants` çağrısı bağımsız çalışır ve `409` dönmez, yeni
  tenant'ın admin'i login olup JWT'sinin doğru `TenantId`'yi taşıdığı,
  aynı `Username`'in ikinci bir tenant'ta kullanılamayacağı — `409`).
  `ProjectEndpointsTests.cs`'e 1 yeni izolasyon testi.

**Gerçek, canlı doğrulama (birim testlerin ötesinde)**: Podman stack'i
yeniden başlatıldıktan sonra `curl` ile **gerçekten ikinci bir tenant**
oluşturuldu (`POST /api/tenants`), login olundu, ve `GET /api/projects`
çağrıldı — kalıcı dev DB'deki (birçok önceki sprint'in projelerini/
scan'lerini içeren) orijinal tenant'ın **hiçbir** projesi görünmedi
(`[]` döndü). Bu, projenin tarihinde **ilk kez gerçek bir iki-tenant
senaryosunun** fiilen test edilmesi. Doğrulama sonrası test tenant'ı +
ilişkili tüm satırlar (`PolicyRules`, `PolicyPacks`, `GateThresholdConfigs`,
`AuditLogs`, `Users`, `Tenants`) doğrudan SQL ile temizlendi; dev DB
tek tenant'lı haline geri döndü (doğrulandı: `SELECT COUNT(*) FROM
"Tenants"` → 1).

Doğrulama:
- `dotnet build` / `dotnet test`: 0 hata, **361 toplam** test (271 Api +
  88 Worker + 2 WindowsAgent) — hepsi geçti (yeni 4 test dahil).
- `podman compose build --no-cache web` + `podman compose build api`:
  temiz build.
- Container restart (api, web): temiz başlangıç, log hatası yok.
- Gerçek Podman stack + `curl`: yukarıda anlatılan canlı iki-tenant
  doğrulaması yapıldı (bu sprintte ilk kez — QODR-0081'den beri
  biriken "gerçek tarayıcı/E2E yapılamadı" sınırlamasının aksine, bu
  kez gerçek bir uçtan uca senaryo fiilen çalıştırıldı ve doğrulandı).

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | `POST /api/tenants` her zaman başarılı, `409` dönmez | ✅ `CreateTenant_SucceedsRepeatedly_...` + canlı doğrulama |
| 2 | Yeni tenant'ın admin'i login olabilir, JWT doğru TenantId taşır | ✅ `CreateTenant_NewAdminCanLogin_...` + canlı doğrulama |
| 3 | İki tenant birbirinin verisini göremez (projeler, policy pack'ler, findings, vb.) | ⚠️ **Kısmen** — Projects (bu görevde düzeltildi) + Users/PolicyPack/PromptRun (QODR-0094'te düzeltildi) için ✅; Scans/Findings/Reports/PatchRuns için henüz değil (bkz. yukarıdaki kritik bulgu — QODR-0096'ya devredildi) |
| 4 | Aynı Username iki kez kullanılamaz | ✅ `CreateTenant_WithAlreadyUsedUsername_ReturnsConflict` |
| 5 | Web Console'da sign-up akışı çalışır | ✅ Kod incelemesi + type-check (gerçek tarayıcı yok, önceki sprintlerle aynı sınırlama) |
