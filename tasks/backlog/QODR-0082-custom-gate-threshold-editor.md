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
