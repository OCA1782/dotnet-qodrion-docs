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
