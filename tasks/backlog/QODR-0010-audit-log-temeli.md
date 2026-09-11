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
