## QODR-0004 — Data katmanı: EF Core + Tenant/User/Project + ilk migration

Tür: Task
Öncelik: High
Tahmini efor: 0.5-1 gün
Parent: QODR-0003 (Sprint 1 planı)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
- `Qodrion.Api` projesine EF Core (Npgsql provider) eklenmesi.
- v6.1 bölüm 13'teki minimum alanlarla `Tenant`, `User`, `Project` entity'leri
  ve `QodrionDbContext` oluşturulması.
- İlk migration'ın oluşturulup `docker-compose.yml`'daki `postgres`
  servisine karşı uygulanabilir olduğunun doğrulanması.

Mevcut durum:
- Solution'da yalnızca `Qodrion.Api` ve `Qodrion.Worker` projeleri var;
  hiçbir NuGet paketi (EF Core dahil) veya entity yok.

Kapsam:
- Yeni proje: `src/Qodrion.Domain` (entity'ler) ve/veya `src/Qodrion.Infrastructure`
  (DbContext, migration'lar) — katman ayrımı basit tutulacak, aşırı
  mühendislik yapılmayacak (MVP için `Qodrion.Api` içinde `Data/` klasörü de
  yeterli olabilir; karar bu görev sırasında verilecek).
- Entity alanları (v6.1 bölüm 13, minimum):
  - `Tenant`: id, name, mode
  - `User`: id, tenant_id, display_name, role, status
  - `Project`: id, tenant_id, name, local_path_hash, domain, criticality, tech_stack_json
- `dotnet ef migrations add InitialCreate`.

Kapsam dışı:
- `RepositorySnapshot`, `ScanRun`, `Finding`, `RiskScore`, `PolicyPack`,
  `RemediationPlan`, `Report` entity'leri (ileriki sprintlerde ilgili
  görevlerle eklenecek).
- `AuditLog`, `Suppression` (QODR-0010'da ele alınacak).

Kabul kriterleri:
1. `dotnet build` başarılı.
2. `dotnet ef migrations add InitialCreate` hatasız üretilir.
3. Podman compose ile ayağa kalkan PostgreSQL'e karşı
   `dotnet ef database update` başarıyla çalışır (podman TLS sorunu
   çözüldükten sonra kullanıcı tarafından doğrulanabilir; bu ortamda local
   PostgreSQL yoksa yalnızca migration üretimi doğrulanır).
4. Role alanı için enum (`Admin`, `Reviewer`, `Approver`, `Viewer`) tanımlı.

Doğrulama:
- `dotnet build`
- `dotnet ef migrations add InitialCreate` (çıktı/hata kontrolü)
- Mümkünse `dotnet ef database update` (gerçek Postgres bağlantısı varsa)

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

Dokümantasyon etkisi:
- Bu görev tamamlandığında `docs/qodrion/architecture/` altına kısa bir
  veri modeli notu eklenmesi önerilir.

---

## Sonuç (2026-09-11)

Durum: **PARTIALLY_VERIFIED → completed olarak kapatıldı** (gerekçe
aşağıda; kabul kriteri 3 zaten bu ortam kısıtını öngörmüştü).

### Karar
Ayrı `Qodrion.Domain`/`Qodrion.Infrastructure` projeleri yerine, entity'ler
ve `DbContext` doğrudan `Qodrion.Api/Data/` altında tutuldu (YAGNI —
gerekçe: `docs/qodrion/architecture/veri-modeli-sprint1.md`).

### Oluşturulan dosyalar
- `Data/Entities/{Tenant,User,UserRole,UserStatus,Project,ProjectDomain,ProjectCriticality}.cs`
- `Data/QodrionDbContext.cs`
- `Data/Migrations/20260911100326_InitialCreate.cs` (+ Designer + ModelSnapshot)
- `appsettings.json` içine `ConnectionStrings:Postgres` eklendi
- NuGet: `Npgsql.EntityFrameworkCore.PostgreSQL` 10.0.3,
  `Microsoft.EntityFrameworkCore.Design` 10.0.12
- Global tool: `dotnet-ef` 10.0.12 kuruldu

### Doğrulama sonuçları
| Kriter | Durum | Kanıt |
|---|---|---|
| 1. `dotnet build` başarılı | ✅ VERIFIED | 0 Warning(s), 0 Error(s) |
| 2. Migration hatasız üretilir | ✅ VERIFIED | `dotnet ef migrations add InitialCreate` → "Done." |
| 3. `dotnet ef database update` (gerçek Postgres) | ⚠️ NOT_VERIFIED | Bu ortamda local PostgreSQL yok, Podman TLS sorunu nedeniyle container da ayağa kalkmadı (bkz. QODR-0002 session). Kabul kriteri bu senaryoyu zaten öngörmüştü ("bu ortamda ... yalnızca migration üretimi doğrulanır"). |
| 4. Role enum tanımlı | ✅ VERIFIED | `UserRole { Viewer, Reviewer, Approver, Admin }` |

### Sonraki görev
QODR-0005 (Auth: first admin setup, login/logout, password hashing).
