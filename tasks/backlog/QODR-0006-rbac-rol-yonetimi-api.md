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
