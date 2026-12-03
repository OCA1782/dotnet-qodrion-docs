# QODR-0162 — Faz 2: Yapılandırma ve operasyon

Durum: **tamamlandı** (2026-12-04). Plan: `architecture/qodr-0160-onleme-onerileri-ve-uygulama-plani.md` (Faz 2).

## Yapılanlar
| Madde | Çözüm | Konum |
|---|---|---|
| Açılış config doğrulaması (fail-fast) | `StartupConfigValidator`: Postgres bağlantı dizesi, CORS origin biçimi (yol/sorgu yok), RabbitMq host/port, Development dışında zorunlu `DataProtection:KeysPath`, Outbox/Reconciler sayısal ayarlar. Tüm hatalar **tek istisnada** toplanır; servis ayağa kalkmaz. | `Config/StartupConfigValidator.cs`, `Program.cs` |
| `/health/live`, `/health/ready` | Live: bağımlılıksız. Ready: `database` (Unhealthy→503), `rabbitmq` ve `outbox` (**Degraded**→200: broker kapalıyken API outbox sayesinde istek kabul etmeye devam eder; vazgeçilmiş/5 dk'dan eski outbox satırı Degraded). Anonim, JSON çıktı. | `Health/QodrionHealthChecks.cs` |
| Compose healthcheck | API konteyneri `/health/ready`'yi `bash /dev/tcp` ile sorgular (aspnet imajında curl yok). | `docker-compose.yml` |
| Web çalışma zamanı config'i | `/config.js` route'u (`QODRION_API_BASE_URL`, yoksa `NEXT_PUBLIC_…`, yoksa varsayılan); layout `beforeInteractive` yükler; `getApiBaseUrl()`. Port/host değişince **imaj yeniden derlenmez**. Compose artık build arg değil runtime env verir. | `web/app/config.js/route.ts`, `web/lib/api.ts`, `web/app/layout.tsx` |
| Compose lint + özel port | CI'a `compose-lint` işi: varsayılan ve `API_PORT=18080 WEB_PORT=13000` ile `docker compose config`; CORS origin ve `QODRION_API_BASE_URL` türetimi grep ile doğrulanır. Ayrıca yerelde özel portlarla yığın + Playwright koşuldu. | `.github/workflows/ci.yml` |
| Migrate yarışı | **Bulgu:** EF'in yerleşik kilidi 3 eşzamanlı Migrate'te yetmedi (`relation "AuditLogs" already exists`). `MigrationRunner.MigrateWithLockAsync`: Npgsql'de oturum düzeyinde `pg_advisory_lock` (aynı bağlantıda), non-relational'da no-op. Program.cs bunu kullanır. | `Data/MigrationRunner.cs` |
| Bekleyen model değişikliği | Test: `HasPendingModelChanges()` false olmalı; entity değişip migration eklenmezse CI kırılır. | `Phase2ConfigAndOpsTests` |

## Doğrulama
Backend: Api 462 test (1 bilinen flake, bkz. aşağıda), Worker 144, Agent 8. Gerçek PostgreSQL'de 3 eşzamanlı migrate başarılı. Web: runtime-config testleri + lint temiz. Canlı (özel portlarla): `/health/ready` Degraded→(broker gelince) Healthy, konteyner `(healthy)`, `/config.js` doğru adres, Playwright 5/5.

## Gözlem — ikinci "açıklanamayan" flake
Tam koşuda `PromptRunRetentionJobTests.RunOnceAsync_DoesNotTouchPromptRunsWithinRetention` bir kez düştü (izole ve sonraki koşularda geçti; test deterministik, kendi InMemory DB'si var). Önceki `ProjectEndpointsTests.Viewer_CannotArchiveProject` flake'iyle birlikte kök neden bilinmiyor → Faz 4'te (benzersiz kuyruk öneki, `TimeProvider`, tekrar-koş analizi) ele alınacak.

## Yapılandırma notu
Yeni zorunlu kural: Development dışında `DataProtection__KeysPath` verilmezse API başlamaz (compose zaten veriyor).
