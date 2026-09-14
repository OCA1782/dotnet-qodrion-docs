## QODR-0029 — Finding Lifecycle + Suppression

Tür: Feature
Öncelik: High
Tahmini efor: 1 gün
Parent: QODR-0023 (Sprint 3 planı)
Bağımlılık: QODR-0026 (Finding listeleme)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 8.5):
- Durumlar: `Open, InReview, AcceptedRisk, Suppressed, Fixed, Reopened,
  FalsePositive`.
- Kurallar:
  - `Open` → `InReview`: sahip atanabilir.
  - `InReview` → `AcceptedRisk`: gerekçe (`reason`) ve `expiresAt`
    **zorunlu**.
  - `InReview` → `Suppressed`: gerekçe zorunlu, **max 90 gün**
    (`expiresAt` bu aralıkta olmalı).
  - `Suppressed`/`AcceptedRisk` süresi dolunca → `Reopened` (bu görev
    kapsamında bir `SuppressionExpiryJob` — Sprint 1'deki
    `AuditLogger`/scheduled job desenine benzer, günlük tetiklenen bir
    `IHostedService` veya basit bir zamanlayıcı).
  - Herhangi bir durumdan → `FalsePositive`.
  - `Fixed` bir sonraki scan'de aynı `rule_id`+`file_path` tekrar
    çıkarsa → `Reopened` (bu kısım QODR-0025'teki scan sonucu
    işleme mantığına küçük bir ekleme gerektirir).

Mevcut durum:
- `Finding.LifecycleStatus` alanı QODR-0024 ile DB'de var ama yalnızca
  varsayılan `Open` değerinde kalıyor; durum değiştiren bir endpoint yok.
- `Suppression` entity'si yok.

Kapsam:
- `Data/Entities/Suppression.cs`: `FindingId, Reason, ExpiresAt,
  ApproverId, NotifySentAt`.
- `Findings/FindingEndpoints.cs`'e `PATCH /api/findings/{findingId}/status`
  eklenir — body: `{status, reason?, expiresAt?}`; geçersiz geçişler
  (ör. gerekçesiz `AcceptedRisk`) `400` döner.
- `AcceptedRisk`/`Suppressed` → `Approver` rolü zorunlu (bkz. QODR-0006
  RBAC policy'leri; yeni bir `AdminOrApprover` zaten QODR-0010'da var).
- `SuppressionExpiryJob`: günlük (veya bu ortamda test edilebilir kısa
  bir aralıkla) çalışan `BackgroundService`; süresi dolan
  suppression/accepted-risk kayıtlarını bulup ilgili `Finding`'i
  `Reopened` yapar ve `AuditLog`'a yazar.
- Durum değişiklikleri `AuditLog`'a düşer (`FindingStatusChanged`,
  QODR-0010'daki `IAuditLogger` kullanılarak).

Kapsam dışı:
- E-posta/bildirim gönderimi ("7 gün önce bildirim" — v6.1'de var ama bu
  MVP'de sadece AuditLog'a yazılır, gerçek bildirim kanalı yok).

Kabul kriterleri:
1. Gerekçesiz `AcceptedRisk`/`Suppressed` isteği `400` döner.
2. 90 günden uzun `Suppressed` süresi isteği `400` döner.
3. Süresi dolmuş bir suppression, `SuppressionExpiryJob` tarafından
   `Reopened`'a çevrilir (test edilebilir kısa bir süre ile fixture'da
   doğrulanır — ör. "geçmişte" bir `expiresAt` ile oluşturup job'ı
   manuel tetiklemek).
4. Viewer rolü durum değiştiremez (`403`).
5. Her durum değişikliği `AuditLog`'da görünür.

Doğrulama:
- `dotnet test` — geçiş kuralları, yetki kontrolü, expiry job için
  entegrasyon testleri.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç (2026-09-13)

Durum: VERIFIED

Yapılanlar:
- `Data/Entities/Suppression.cs`: `FindingId, Reason, ExpiresAt,
  ApproverId, NotifySentAt, CreatedAtUtc`. Bir Finding'in birden fazla
  Suppression kaydı olabilir (en güncel kayıt `CreatedAtUtc` ile bulunur).
- `QodrionDbContext`: `Suppressions` DbSet'i + konfigürasyon (FK
  cascade, `(FindingId, CreatedAtUtc)` indeksi). Migration:
  `AddSuppressions`.
- `Policies.AdminOrReviewerOrApprover` eklendi (Viewer hariç herkes).
- `PATCH /api/findings/{findingId}/status` (`Findings/FindingEndpoints.cs`):
  - `Open → InReview`: durum kontrolü dışında ek koşul yok.
  - `InReview → AcceptedRisk`/`Suppressed`: `reason`+`expiresAt` zorunlu
    (yoksa `400`), yalnızca Admin/Approver (yoksa `403`); `Suppressed`
    için `expiresAt` gelecekte ve ≤90 gün olmalı (yoksa `400`).
  - Herhangi bir durumdan `FalsePositive`'e izin verilir.
  - Geçersiz hedef durum veya kural ihlali → `400`; tanımsız policy
    (Viewer) → `403` (ASP.NET yetkilendirme katmanında).
  - Her başarılı geçiş `AuditLog`'a `FindingStatusChanged` olarak yazılır
    (`IAuditLogger`, QODR-0010 deseniyle).
- `SuppressionExpiryJob` (`Findings/SuppressionExpiryJob.cs`):
  `BackgroundService`, günlük (24s aralık — test ortamında
  `RunOnceAsync` statik metoduyla DI/host olmadan manuel tetiklenebilir).
  Süresi dolan `Suppressed`/`AcceptedRisk` bulguları `Reopened` yapar ve
  `AuditLog`'a yazar (actorId=null, sistem tetikli).
- `ScanResultConsumer`e küçük bir ek: bir projenin `Fixed` olarak
  işaretlenmiş bulgusu, sonraki bir scan'de aynı `RuleId`+`FilePath` ile
  tekrar tespit edilirse `Reopened`'a çevrilir ve `AuditLog`'a yazılır
  (RabbitMQ gerektirdiği için otomatik testle doğrulanmadı — bkz. Open Items).
- Testler: `FindingLifecycleTests.cs` (9 test — Open→InReview + audit,
  gerekçesiz AcceptedRisk 400, 90 günden uzun Suppressed 400, Approver
  başarılı Suppress + Suppression kaydı, Reviewer 403, Viewer 403,
  herhangi bir durumdan FalsePositive, expiry job Reopened, expiry job
  süresi dolmamışı dokunmaz).

Kabul kriterleri:

| Kriter | Durum | Kanıt |
|---|---|---|
| Gerekçesiz AcceptedRisk/Suppressed → 400 | ✅ | `AcceptedRisk_WithoutReason_ReturnsBadRequest` |
| 90 günden uzun Suppressed → 400 | ✅ | `Suppressed_LongerThan90Days_ReturnsBadRequest` |
| Süresi dolmuş suppression → Reopened (job) | ✅ | `SuppressionExpiryJob_ReopensExpiredSuppression` |
| Viewer durum değiştiremez → 403 | ✅ | `Viewer_CannotChangeFindingStatus_ReturnsForbidden` |
| Her durum değişikliği AuditLog'da görünür | ✅ | `Admin_CanMoveOpenFindingToInReview_AndAuditLogIsWritten`, `SuppressionExpiryJob_ReopensExpiredSuppression` |

Test durumu: Api.Tests 46 → 55 (+9), Worker.Tests 53 (değişmedi). Toplam 108
test, tümü geçti (`dotnet test` — Passed: 108, Failed: 0).

Not: "Fixed → Reopened (yeniden tarama)" kuralı RabbitMQ üzerinden
`ScanResultConsumer` içinde uygulandı ama gerçek mesaj akışı gerektirdiği
için otomatik testlerde ayrıca doğrulanmadı (QODR-0025/0027'deki emsalle
tutarlı). Canlı Podman stack'te `podman compose build/up api` ile yeni
kodun (yeni `SuppressionExpiryJob` sorgusu dahil) temiz başladığı
doğrulandı.

Değişen dosyalar (code repo):
- `src/Qodrion.Api/Data/Entities/Suppression.cs` (yeni)
- `src/Qodrion.Api/Data/QodrionDbContext.cs` (değişti)
- `src/Qodrion.Api/Data/Migrations/20260913203559_AddSuppressions*.cs` (yeni)
- `src/Qodrion.Api/Data/Migrations/QodrionDbContextModelSnapshot.cs` (değişti)
- `src/Qodrion.Api/Auth/Policies.cs` (değişti)
- `src/Qodrion.Api/Findings/Dtos.cs` (değişti)
- `src/Qodrion.Api/Findings/FindingEndpoints.cs` (değişti)
- `src/Qodrion.Api/Findings/SuppressionExpiryJob.cs` (yeni)
- `src/Qodrion.Api/Messaging/ScanResultConsumer.cs` (değişti)
- `src/Qodrion.Api/Program.cs` (değişti)
- `tests/Qodrion.Api.Tests/FindingLifecycleTests.cs` (yeni)

Sonraki görev: Sprint 3 kapanışı (QODR-0023'ün sonuç bölümü) — Sprint 3'ün
5 alt görevinin tamamı (QODR-0024..0029) tamamlandı.
