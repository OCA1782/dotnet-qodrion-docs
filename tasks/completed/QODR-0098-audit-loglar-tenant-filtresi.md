## QODR-0098 — Audit Log'larda Tenant Filtresi

Tür: Bugfix (güvenlik)
Öncelik: High
Tahmini efor: <0.5 gün
Kaynak: QODR-0094'ten beri bilinçli olarak ertelenen tek açık kalem
("Kapsam dışı bırakılan" bölümünde her seferinde tekrar not edildi).
Multi-tenant zincirinin (0093→0097) kapanmasıyla artık ertelenecek bir
sonraki büyük iş kalmadığı için bu görev sırasıyla ele alınıyor.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Audit/AuditEndpoints.cs`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
`GET /api/audit-logs` hiçbir tenant filtresi yapmıyor — herhangi bir
Admin/Approver, TÜM tenant'ların denetim kaydını görebiliyor (aktör
ID'leri, hangi entity'nin ne zaman değiştirildiği vb.). `AuditLog`
entity'si zaten `TenantId` sütununa sahip (her `audit.LogAsync(tenantId,
...)` çağrısı bunu dolduruyor) — yalnızca okuma endpoint'i bunu hiç
kullanmıyor.

Kapsam:
- `GET /api/audit-logs`'a `ClaimsPrincipal principal` parametresi ve
  `principal.GetTenantId()` guard'ı eklenir; sorguya
  `.Where(a => a.TenantId == tenantId)` eklenir.

Kapsam dışı:
- Audit log yazma tarafı (`IAuditLogger.LogAsync`) — zaten doğru
  `tenantId` alıyor, değişiklik gerekmiyor.
- Audit log retention/temizleme job'ı — ayrı bir konu.

Kabul kriterleri:
1. `GET /api/audit-logs`, çağıranın tenant'ına ait olmayan kayıtları
   listede döndürmez.
2. Cross-tenant izolasyonu kanıtlayan bir regresyon testi eklenir.
3. Mevcut testler regresyona uğramaz.

Doğrulama:
- `dotnet test` — yeni izolasyon testi + mevcut testler regresyonsuz.
- Gerçek Podman stack: `curl` ile iki tenant oluşturulur, her biri
  kendi işlemini yapar (ör. proje oluşturur), diğerinin audit log'unu
  göremediği doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

`GET /api/audit-logs`'a `ClaimsPrincipal principal` parametresi ve
`principal.GetTenantId()` guard'ı eklendi; sorgu artık
`db.AuditLogs.Where(a => a.TenantId == tenantId)` ile başlıyor (diğer
tüm filtreler — `actorId`, `action`, `entityType`, `from`/`to` — bu
tabanın üzerine ekleniyor, değişmedi).

Uygulanan:
- `src/Qodrion.Api/Audit/AuditEndpoints.cs`: tek endpoint, tek satırlık
  kök değişiklik (`AsQueryable()` → `Where(a => a.TenantId == tenantId)`).
- `tests/Qodrion.Api.Tests/AuditLogTests.cs`: `SeedOtherTenantAdminAndLoginAsync`
  helper'ı eklendi (QODR-0094/0096'daki desenle birebir aynı); yeni test
  `GetAuditLogs_DoesNotIncludeAnotherTenantsEntries`.

Bu görevde, önceki QODR-0095/0096/0097'de tekrar tekrar karşılaşılan
"test fixture'ı ilgisiz bir rastgele tenant kullanıyor" hatası
**bulunmadı** — `AuditLogTests.cs`'teki mevcut testlerin hiçbiri DB'ye
doğrudan `AuditLog`/`Tenant` seed etmiyor, hepsi gerçek API çağrılarıyla
(tek tenant'lı senaryoda) log üretiyordu, bu yüzden regresyonsuz geçti.

Doğrulama:
- `dotnet test`: **374 toplam** (284 Api + 88 Worker + 2 WindowsAgent),
  hepsi geçti (yeni 1 test dahil, 0 regresyon).
- `podman compose build api` + container restart: temiz.
- **Gerçek Podman stack + `curl` ile canlı iki-tenant doğrulaması**:
  iki tenant (A, B) oluşturuldu; A bir proje oluşturdu (`ProjectCreated`
  audit log'u yazıldı); B'nin `GET /api/audit-logs`'u yalnızca kendi
  `UserCreated` (tenant-signup) kaydını gösterdi, A'nın
  `ProjectCreated` kaydını göstermedi. Test verisi sonrasında `psql`
  ile temizlendi (dev DB tek tenant'lı haline geri döndü).

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Başka tenant'ın kayıtları listede dönmez | ✅ canlı curl doğrulaması + test |
| 2 | Cross-tenant izolasyon testi eklendi | ✅ `GetAuditLogs_DoesNotIncludeAnotherTenantsEntries` |
| 3 | Mevcut testler regresyona uğramadı | ✅ 374/374 geçti |
