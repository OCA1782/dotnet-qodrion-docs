# Veri Modeli — Sprint 1 (QODR-0004)

Kaynak: v6.1 doküman, bölüm 13 (Database Design). Bu not yalnızca Sprint 1
kapsamında oluşturulan entity'leri kapsar; `RepositorySnapshot`, `ScanRun`,
`Finding` vb. ilgili sprintlerde eklenecektir.

## Karar: Katman ayrımı

Entity'ler ve `DbContext`, ayrı `Domain`/`Infrastructure` projeleri yerine
doğrudan `Qodrion.Api` içinde `Data/` klasöründe tutuldu
(`Data/Entities/`, `Data/QodrionDbContext.cs`, `Data/Migrations/`).

**Gerekçe:** MVP aşamasında tek bir API projesi + Worker var; ayrı katman
projeleri şu an gerçek bir modülerlik faydası sağlamıyor (YAGNI). Analyzer
motoru ve daha fazla entity geldiğinde (Sprint 2+) katman ayrımı ihtiyacı
tekrar değerlendirilecek.

## Entity'ler

### Tenant
`Id, Name, Mode` — MVP'de tek local tenant; `Mode="local"` sabit.

### User
`Id, TenantId, DisplayName, Username, PasswordHash, Role, Status, CreatedAtUtc`
- `Role`: `Viewer | Reviewer | Approver | Admin` (string olarak saklanır).
- `Status`: `Active | Inactive`.
- `Username` unique index.

### Project
`Id, TenantId, Name, LocalPathHash, Domain, Criticality, TechStackJson, CreatedAtUtc`
- `LocalPathHash`: gerçek dosya sistemi path'i **asla** açık saklanmaz.
- `Domain`: `ECommerce | Fintech | InternalTool | PublicApi | Backoffice | Other`.
- `Criticality`: `Low | Normal | High | Critical`.
- `TechStackJson`: import anında `null`; `ProjectFingerprintJob` (QODR-0008)
  tarafından doldurulur.

## Migration
`20260911100326_InitialCreate` — `dotnet ef migrations add InitialCreate`
ile üretildi (bu ortamda). Oluşturulduğu sırada (Sprint 1) `dotnet ef
database update` bu ortamda doğrulanamamıştı (local PostgreSQL yok,
Podman TLS sorunu — bkz. QODR-0002 session kaydı); **QODR-0022'de bu
TLS sorunu çözülüp gerçek Postgres'e karşı doğrulandı** (3 migration da
başarıyla uygulandı), ve bu şema o tarihten beri onlarca sonraki
migration'ın temelini oluşturuyor.
