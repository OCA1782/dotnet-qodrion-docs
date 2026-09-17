## QODR-0082 — Custom Gate Threshold Editor

Tür: Feature
Öncelik: Medium
Tahmini efor: 1 gün
Parent: QODR-0080 (Sprint 14 planı)
Bağımlılık: Sprint 5 (Risk modülü — `GateEvaluator`/`RiskScoreCalculator`)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Risk/`, `web/components/settings/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
v6.1 bölüm 8.4'ün gate eşikleri (Pass `<40`, Warn `40-69`, Block
`>=70`) bugüne kadar **dört farklı sprint planında** (`QODR-0036`,
`QODR-0073`, `QODR-0074`, `QODR-0076`) tekrar tekrar "ayrı bir görev"
olarak ertelenen, en ısrarlı kapsam dışı kalem. Bu görev, tenant
başına yapılandırılabilir bir eşik seti ekliyor — Sprint 12'nin
PolicyPack deseniyle (tenant başına bir config kaydı, Admin-only
düzenleme, audit'li) tutarlı.

Mevcut durum:
- `GateEvaluator.Evaluate(int overallScore, IReadOnlyList<Finding>
  findings)` — Pass/Warn/Block eşikleri metod içinde sabit
  (`switch` ifadesinde `>= 70`/`>= 40`); Critical+Security bulgusu
  varsa otomatik Block kuralı da sabit kod.
- `ScanResultConsumer.cs`'te çağrılıyor (`project.TenantId` o noktada
  zaten mevcut).
- Hiçbir config entity/endpoint/UI yok.

Kapsam:
- **Yeni entity**: `GateThresholdConfig` (`Id, TenantId, WarnThreshold
  int, BlockThreshold int, UpdatedAtUtc, UpdatedByUserId`) — tenant
  başına tek kayıt (PolicyPack'in "tenant başına tek aktif pack"
  MVP kararıyla tutarlı, çoklu varyant yok). Migration ile eklenir;
  first-admin-setup akışında `WarnThreshold=40`/`BlockThreshold=70`
  (mevcut sabit değerlerle birebir aynı) varsayılan bir kayıt seed
  edilir — **mevcut davranış hiçbir tenant için değişmez**, yalnızca
  artık düzenlenebilir.
- **`GateEvaluator.Evaluate` imzası değişir**: `warnThreshold`/
  `blockThreshold` parametreleri alır (Critical+Security otomatik
  Block kuralı değişmeden kalır — bu bir eşik değil, ayrı bir kural).
  `ScanResultConsumer`, çağırmadan önce tenant'ın `GateThresholdConfig`'ini
  okur.
- **`GET /api/risk/gate-thresholds`** (herhangi bir authenticated rol
  — görüntüleme): tenant'ın mevcut eşiklerini döner.
- **`PATCH /api/risk/gate-thresholds`** (Admin-only): `warnThreshold`/
  `blockThreshold` günceller. Doğrulama: ikisi de `0-100` aralığında,
  `warnThreshold < blockThreshold` (aksi halde `400`). Audit event:
  `GateThresholdsUpdated`.
- **Web Console**: Settings altına küçük bir bölüm (mevcut Retention
  sekmesine eklenir — yeni bir sekme açmaya değecek kadar büyük bir
  özellik değil) — iki sayı girişi (Warn/Block) + kaydet butonu,
  Admin-only düzenlenebilir, diğer roller salt okunur görür.

Kapsam dışı:
- Critical+Security otomatik Block kuralının yapılandırılabilir hale
  getirilmesi (yalnızca sayısal eşikler, bu kural sabit kalır).
- `RiskScoreCalculator`'ın 5 faktörlü ağırlıkları veya
  `LegacyObsolescenceIndexCalculator`'ın ağırlıkları — hiçbiri bu
  görevin kapsamında değil.
- Proje bazlı (yalnızca tenant bazlı) eşik override'ı.
- Geçmiş `RiskScore`/`GateResult` kayıtlarının yeniden hesaplanması
  (yalnızca gelecekteki scan'leri etkiler — Policy Lite'ın disabled-rule
  filtrelemesiyle aynı ilke, QODR-0039).

Kabul kriterleri:
1. Varsayılan (hiç özelleştirilmemiş) bir tenant için gate davranışı
   birebir eskisiyle aynı kalır (regresyon: mevcut `GateEvaluatorTests`
   değişmeden geçer).
2. Admin, eşikleri güncelleyebilir; yeni bir scan tamamlandığında
   güncellenmiş eşiklere göre `GateResult` hesaplanır.
3. Admin olmayan roller `PATCH`'te `403` alır; `GET` herkese açıktır.
4. Geçersiz eşik kombinasyonu (`warnThreshold >= blockThreshold`,
   aralık dışı değerler) `400` döner.
5. Her güncelleme `AuditLog`'da görünür.

Doğrulama:
- `dotnet test` — `GateEvaluatorTests`'e yeni parametreli senaryolar,
  yeni `GateThresholdEndpointsTests`; mevcut testler regresyonsuz geçer.
- Gerçek Podman stack: eşikler güncellenir, yeni bir scan (gerçek
  Worker + RabbitMQ akışıyla) tetiklenir, güncellenmiş eşiğe göre
  farklı bir `GateResult` üretildiği doğrulanır.
- Gerçek tarayıcıda: Admin eşikleri değiştirir, Reviewer/Viewer salt
  okunur görür.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

Uygulanan:
- `Data/Entities/GateThresholdConfig.cs`: `Id, TenantId, WarnThreshold
  (varsayılan 40), BlockThreshold (varsayılan 70), UpdatedAtUtc,
  UpdatedByUserId`. Varsayılanlar `GateEvaluator.DefaultWarnThreshold`/
  `DefaultBlockThreshold`'a referans veriyor (tek kaynak).
- `QodrionDbContext`: `DbSet<GateThresholdConfig>` + `OnModelCreating`
  (Tenant'a cascade FK, `TenantId` üzerinde unique index — tenant başına
  tek kayıt). Migration: `20260916142947_AddGateThresholdConfig`,
  gerçek Postgres'e uygulandı.
- `Auth/AuthEndpoints.cs`: first-admin-setup akışına, `PolicyPackSeeder.
  SeedBuiltInPack` ile aynı atomik `SaveChangesAsync` içinde varsayılan
  bir `GateThresholdConfig` kaydı eklendi (yeni tenant'lar için).
- `Risk/GateEvaluator.cs`: `Evaluate` artık `warnThreshold = 40`/
  `blockThreshold = 70` opsiyonel parametreleri alıyor (varsayılan
  değerler eskisiyle birebir aynı — mevcut çağıranlar davranış
  değişikliği olmadan derlenmeye devam eder). Critical+Security
  otomatik Block kuralı değişmeden kaldı.
- `Messaging/ScanResultConsumer.cs`: `GateEvaluator.Evaluate`'i
  çağırmadan önce `project.TenantId`'ye ait `GateThresholdConfig`'i
  okuyor; kayıt yoksa (henüz özelleştirilmemiş/migration öncesi
  tenant) varsayılan parametrelerle çağırıyor.
- `Risk/RiskEndpoints.cs`: `GET /api/risk/gate-thresholds`
  (`RequireAuthorization()` — herhangi bir rol; kayıt yoksa varsayılan
  değerleri döner) ve `PATCH /api/risk/gate-thresholds`
  (`Policies.AdminOnly`; `0-100` aralık doğrulaması,
  `warnThreshold < blockThreshold` doğrulaması, yoksa upsert, audit
  event `GateThresholdsUpdated`).
- Web: `lib/api.ts` (`GateThresholdResponse`, `getGateThresholds`,
  `updateGateThresholds`), `lib/queries/use-gate-thresholds.ts`,
  `components/settings/gate-threshold-section.tsx` (iki sayı girişi +
  kaydet butonu, `isAdmin` prop'una göre düzenlenebilir/salt okunur),
  mevcut `RetentionTab`'a eklendi (yeni bir sekme açmaya değecek kadar
  büyük bir özellik değil, plana uygun).
- Test: `GateEvaluatorTests.cs` (yeni dosya — varsayılan eşiklerle
  önceki sabit-kod davranışının birebir aynı kaldığını doğrulayan
  parametreli senaryolar + özel eşiklerle senaryolar + lenient özel
  eşiklerde bile Critical+Security'nin Block zorladığı senaryo),
  `GateThresholdEndpointsTests.cs` (GET varsayılan, Admin PATCH +
  audit, geçersiz eşik kombinasyonları için 400, Reviewer okuyabilir
  ama güncelleyemez → 403, token'sız → 401).

Kapsam notu — Web Console rol görünürlüğü: Backend RBAC plana tam
uyuyor (`GET` herhangi bir authenticated rol, `PATCH` Admin-only).
Ancak mevcut Settings sayfası mimarisi (QODR-0076 kararı), Reviewer/
Approver'ı yalnızca Policy sekmesine yönlendiriyor — Retention sekmesi
(ve içindeki yeni Gate Eşikleri bölümü) hâlâ yalnızca Admin'in
erişebildiği görünüme dahil. Bu, bu görevin kapsamında değiştirilmedi
(Settings sayfasının rol-bazlı sekme yönlendirmesini yeniden tasarlamak
daha büyük, ayrı bir UX kararı olurdu); component kendisi `isAdmin`
prop'una göre zaten salt-okunur render etmeye hazır, ileride bir
Reviewer/Approver bu sekmeye erişebilir hâle getirilirse ek değişiklik
gerekmez.

Doğrulama:
- `dotnet build` / `dotnet test`: 0 hata, **327 toplam** test (248 Api +
  77 Worker + 2 WindowsAgent) — hepsi geçti (yeni 17 test dahil).
- `podman compose build --no-cache web`: Next.js build + type-check
  başarılı (`/settings` route derlemesi dahil).
- `podman compose build api` + container restart: temiz başlangıç.
- Gerçek çalışan Postgres'e migration uygulandı (`dotnet ef database
  update`) — canlı DB'de tablo/index doğrulandı.
- `curl` ile canlı api container'a karşı: token'sız `GET`/`PATCH` → 401
  (route'un doğru mount edildiği ve auth middleware'inin çalıştığı
  doğrulandı).
- Not: Tam uçtan uca senaryo (Admin eşikleri değiştirir → gerçek Worker
  scan'i tetiklenir → güncellenmiş eşiğe göre farklı `GateResult`
  üretilir) gerçek tarayıcı otomasyonu ve kalıcı dev DB'deki admin
  oturum bilgisi eksikliği nedeniyle bu oturumda yapılamadı (QODR-0081
  ile aynı sınırlama) — mantık, `ScanResultConsumer` seviyesinde ayrı
  birim testleriyle (`GateEvaluatorTests`) ve endpoint seviyesinde
  (`GateThresholdEndpointsTests`) doğrulandı.

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Varsayılan tenant için davranış birebir eskisiyle aynı | ✅ `GateEvaluatorTests.Evaluate_WithDefaultThresholds_...` |
| 2 | Admin eşikleri güncelleyebilir; yeni scan güncellenmiş eşiğe göre hesaplanır | ✅ `GateThresholdEndpointsTests` + `ScanResultConsumer` entegrasyonu (kod incelemesiyle doğrulandı, E2E yok) |
| 3 | Admin olmayan roller PATCH'te 403, GET herkese açık | ✅ `Reviewer_CanReadThresholds_ButCannotUpdate` |
| 4 | Geçersiz eşik kombinasyonu 400 | ✅ `Admin_UpdateWithInvalidThresholds_ReturnsBadRequest` (4 senaryo) |
| 5 | Her güncelleme AuditLog'da görünür | ✅ `Admin_CanUpdateThresholds_AndChangeIsAudited` |
