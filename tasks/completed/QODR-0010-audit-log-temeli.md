## QODR-0010 — Audit log temeli (AuditLog tablosu + ilk event'ler)

Tür: Task
Öncelik: Medium-High
Tahmini efor: 0.5 gün
Parent: QODR-0003 (Sprint 1 planı)
Bağımlılık: QODR-0004 (Data katmanı)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 13, 15):
- `AuditLog` entity: append-only, `id, tenant_id, actor_id, action,
  entity_type, entity_id, timestamp_utc, metadata_json`.
- Bu sprint'te en az `UserCreated`, `ProjectCreated` event'lerinin
  yazılması (diğer event'ler ilgili özellikler geldikçe eklenecek).
- `GET /api/audit-logs` (filter: project/user/event/date) — bu sprintte
  yalnızca temel listeleme, gelişmiş filtreleme ileride.

Mevcut durum:
- Audit log mekanizması yok.

Kapsam:
- `AuditLog` entity'si ve migration.
- Basit bir `IAuditLogger` servisi (`LogAsync(action, entityType, entityId,
  actorId, metadata)`).
- QODR-0005/0006 (User) ve QODR-0007 (Project) akışlarına entegrasyon
  noktaları (event yazma çağrıları) — bu görev bittiğinde diğer görevler
  bu servisi kullanacak şekilde küçük eklemeler yapar.
- `GET /api/audit-logs` (Admin/Approver erişimi, v6.1 bölüm 4).

Kapsam dışı:
- `SecurityGateBypassed`, `RemediationApproved`, `AiPromptExecuted` gibi
  ileride gelecek event tipleri (ilgili özellik geldiğinde eklenir).

Kabul kriterleri:
1. `AuditLog` kaydı update/delete edilemez (append-only — DB seviyesinde
   veya en azından uygulama seviyesinde garanti edilir).
2. Kullanıcı/proje oluşturma sonrası ilgili `AuditLog` kaydı oluşur.
3. `GET /api/audit-logs` yalnızca Admin/Approver rolüne açıktır.

Doğrulama:
- `dotnet test`
- `.http` ile: kullanıcı oluştur → `/api/audit-logs`'ta kaydı gör.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

---

## Sonuç (2026-09-11)

Durum: **VERIFIED**

### Oluşturulanlar
- `Data/Entities/AuditLog.cs`: `Id, TenantId, ActorId (nullable), Action,
  EntityType, EntityId, MetadataJson (nullable), TimestampUtc`.
- `QodrionDbContext`: `AuditLogs` DbSet + `(TenantId, TimestampUtc)` index;
  `SaveChanges`/`SaveChangesAsync` override edilerek **append-only kuralı
  uygulama seviyesinde zorunlu kılındı** (Modified/Deleted state'teki
  `AuditLog` entry'leri `InvalidOperationException` fırlatır).
- `Audit/IAuditLogger.cs`, `Audit/AuditLogger.cs`: basit `LogAsync` servisi.
- `Audit/AuditEndpoints.cs`: `GET /api/audit-logs` — `AdminOrApprover`
  policy; filtreler: `actorId, action, entityType, from, to` + `skip/take`
  sayfalama.
- `Auth/Policies.cs`: yeni `AdminOrApprover` policy eklendi.
- `Auth/ClaimsPrincipalExtensions.cs`: `GetUserId()` — `/api/me`,
  `UserEndpoints` ve audit çağrılarında tekrarlanan claim okuma mantığı
  tek yerde toplandı.
- Entegrasyon: `first-admin-setup` ve `POST/PATCH /api/users/*`
  endpoint'leri artık gerçek `IAuditLogger` çağrıları yapıyor (QODR-0006'daki
  TODO'lar dolduruldu).
- Migration: `AddAuditLog`.

### Doğrulama sonuçları
| Kriter | Durum | Kanıt |
|---|---|---|
| 1. Append-only (update/delete edilemez) | ✅ VERIFIED | `AuditLogAppendOnlyTests` — 2 test (Modify ve Delete, ikisi de `InvalidOperationException`) |
| 2. Kullanıcı/proje oluşturma sonrası AuditLog oluşur | ✅ VERIFIED (kullanıcı tarafı) | `UserCreation_WritesAuditLogEntry` — first-admin-setup + admin-created user, 2 `UserCreated` kaydı |
| 3. `GET /api/audit-logs` yalnızca Admin/Approver | ✅ VERIFIED | `Reviewer_CannotAccessAuditLogs` → `403` |
| Rol/durum değişikliği event'i + actorId | ✅ VERIFIED | `RoleChange_WritesAuditLogEntry_WithActorId` |

Not: "Proje oluşturma sonrası AuditLog" kısmı henüz test edilmedi çünkü
Project API (QODR-0007) henüz yazılmadı; o görev bu `IAuditLogger`'ı
doğrudan kullanacak.

### Test özeti (kümülatif)
`dotnet test` → **12 Passed**, 0 Failed (7 önceki + 5 yeni: 3 audit log
davranış testi + 2 append-only testi).

### Sonraki görev
QODR-0007 (Project Import API) — plandaki sıradaki adım; `IAuditLogger`'ı
`ProjectCreated` event'i için kullanacak.
