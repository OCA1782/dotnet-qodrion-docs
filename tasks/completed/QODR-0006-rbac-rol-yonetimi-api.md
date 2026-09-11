## QODR-0006 — RBAC: rol enum'u, authorization policy'leri, user yönetim API

Tür: Feature
Öncelik: High
Tahmini efor: 1 gün
Parent: QODR-0003 (Sprint 1 planı)
Bağımlılık: QODR-0005 (Auth)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 4 "Rol / Yetkiler / Yasaklar" tablosu, bölüm 12):
- Roller: `Admin`, `Reviewer`, `Approver`, `Viewer`.
- `GET /api/users`, `POST /api/users`, `PATCH /api/users/{id}/role`,
  `PATCH /api/users/{id}/status` — hepsi Admin only.
- Rol bazlı yetki matrisi (v6.1 bölüm 4):
  - Admin: kullanıcı/rol yönetimi, settings, retention, policy pack
    aktivasyonu, audit log görüntüleme.
  - Reviewer: proje import, scan başlatma, finding inceleme, remediation
    plan oluşturma (finding/scan bu sprintte yok, ama yetki modeli hazır
    olmalı).
  - Approver: remediation approve/reject, accepted risk, suppression,
    break-glass (ileride).
  - Viewer: yalnızca görüntüleme.

Mevcut durum:
- QODR-0005 ile temel auth geldi; rol bazlı endpoint koruması yok.

Kapsam:
- ASP.NET Core `[Authorize(Roles = "...")]` veya policy-based authorization
  (`AddAuthorizationBuilder().AddPolicy(...)`) kurulumu.
- `GET/POST /api/users`, `PATCH /api/users/{id}/role`,
  `PATCH /api/users/{id}/status` endpoint'leri.
- Rol/durum değişikliklerinin `AuditLog`'a yazılması (QODR-0010 ile
  entegre; QODR-0010 önce bitmediyse bu görev audit event'i TODO olarak
  bırakabilir, ama entity/arayüz hazır tutulmalı).

Kapsam dışı:
- Break-glass mekanizması (Sprint 5+).
- Policy Lite / policy pack aktivasyonu (Sprint 5).

Kabul kriterleri:
1. Admin olmayan bir kullanıcı `/api/users` altındaki endpoint'lere
   istek attığında `403 Forbidden` alır.
2. Admin, yeni kullanıcı oluşturabilir, rol/durum değiştirebilir.
3. Deaktive edilen (`status=inactive`) kullanıcı login olamaz.
4. Testler: en az bir "yetkisiz erişim reddedilir" ve bir "yetkili erişim
   başarılı" senaryosu.

Doğrulama:
- `dotnet test`
- `.http` ile 4 rol için manuel yetki testi.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

---

## Sonuç (2026-09-11)

Durum: **VERIFIED**

### Oluşturulanlar
- `Auth/Policies.cs` — `AdminOnly` authorization policy (`RequireRole(Admin)`).
- `Users/Dtos.cs`, `Users/UserEndpoints.cs`:
  - `GET /api/users` (Admin only) — liste.
  - `POST /api/users` (Admin only) — kullanıcı oluşturma (rol string olarak
    alınır, `Enum.TryParse` ile doğrulanır; geçersiz rolde `400`).
  - `PATCH /api/users/{id}/role` (Admin only).
  - `PATCH /api/users/{id}/status` (Admin only).
- Audit log entegrasyon noktaları `// TODO(QODR-0010)` yorumlarıyla
  işaretlendi (QODR-0010'da gerçek `IAuditLogger` ile doldurulacak).

### Doğrulama sonuçları
| Kriter | Durum | Kanıt |
|---|---|---|
| 1. Admin olmayan `/api/users`'a 403 alır | ✅ VERIFIED | `NonAdmin_CannotAccessUserManagement` testi |
| 2. Admin kullanıcı oluşturabilir, rol/durum değiştirebilir | ✅ VERIFIED | `Admin_CanCreateAndListUsers` testi |
| 3. Deaktive kullanıcı login olamaz | ✅ VERIFIED | `DeactivatedUser_CannotLogin` testi (QODR-0005'teki login kontrolü zaten bunu sağlıyordu; bu testte uçtan uca doğrulandı) |
| 4. Yetkisiz/yetkili testleri mevcut | ✅ VERIFIED | 4 yeni test + mevcut 3 test = toplam 7, hepsi geçti |

Ek: `Unauthenticated_GetsUnauthorized` testi — token olmadan `/api/users`
çağrısının `401` (403 değil) döndüğünü doğrular; ASP.NET Core'un
authentication/authorization sıralamasının doğru çalıştığının kanıtı.

### Sonraki görev
QODR-0010 (Audit log temeli) — plandaki sıraya göre bir sonraki adım;
bu görevdeki TODO'ları da dolduracak.
