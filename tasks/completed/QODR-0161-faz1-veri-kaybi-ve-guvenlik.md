# QODR-0161 — Faz 1: Veri kaybı ve güvenlik

Durum: **tamamlandı** (2026-12-04). Plan: `architecture/qodr-0160-onleme-onerileri-ve-uygulama-plani.md` (Faz 1).

## Yapılanlar
| Madde | Çözüm | Konum |
|---|---|---|
| Outbox çoklu kopya güvenliği | Atomik `UPDATE … WHERE Id IN (SELECT … FOR UPDATE SKIP LOCKED) RETURNING *` ile **kira (lease)** talebi; kira süresi `Outbox:LeaseSeconds` (120 sn). Çöken dispatcher'ın satırları kira bitince başkası alır. InMemory'de düz sorgu. | `Messaging/OutboxDispatcher.cs` (`ClaimDueAsync`) |
| Takılı iş bekçisi | `StuckJobReconciler`: 60 dk'dan (`Reconciler:StuckAfterMinutes`) uzun süredir `Queued/…Running` olan ScanRun ve PatchRun → `Failed` + bitiş zamanı + audit (`ScanRunTimedOut`/`PatchRunTimedOut`). Yeniden kuyruğa alma bilinçli yok (Git token DB'de tutulmadığı için mesaj yeniden üretilemez). | `Messaging/StuckJobReconciler.cs` |
| DLQ / poison-message | Eskiden 9 tüketici `Nack(requeue:false)` ile mesajı sessizce düşürüyordu. Ortak `DeadLetter.HandleFailureAsync`: bozuk JSON → doğrudan `<kuyruk>.dead`; geçici hata → `x-attempt` başlığıyla en çok 3 deneme, sonra `<kuyruk>.dead`. Orijinal ack'lenir; yayın başarısızsa ack gönderilmez (broker yeniden teslim eder). Mevcut kuyrukların argümanları değişmez. | `src/Shared/DeadLetter.cs` (3 projeye kaynak olarak bağlı) |
| Görünürlük | `GET /api/ops/messaging` (AdminOnly): outbox bekleyen/vazgeçilen/en eski yaş, broker erişilebilirliği, her `*.dead` kuyruğunun mesaj sayısı. | `Messaging/MessagingOpsEndpoints.cs` |
| Tenant izolasyonu yapısal | `ICurrentTenant` + 13 tenant'lı entity'de EF **global sorgu filtresi**. Tenant claim'i yoksa (arka plan, giriş/kurulum) filtre uygulanmaz. Kullanıcı adı benzersizlik kontrolü bilerek `IgnoreQueryFilters`. | `Data/ICurrentTenant.cs`, `Data/QodrionDbContext.cs` |
| Endpoint sözleşme testi | Tüm `/api/*` route'ları keşfedilir; allowlist dışındaki her biri `RequireAuthorization` taşımalı ve anonim istekte 401 dönmeli. Yeni endpoint bu kuralı unutursa CI kırılır. | `Phase1ReliabilityTests` |

## Kullanılan yapılandırma anahtarları
`Outbox:{Enabled,PollSeconds,BatchSize,MaxAttempts,MaxBackoffSeconds,LeaseSeconds}`, `Reconciler:{Enabled,StuckAfterMinutes,CheckEveryMinutes}`.

## Doğrulama
Backend 598 test geçti (Api 446 + Worker 144 + Agent 8), satır %92,8 / dal %82,7; gerçek PostgreSQL'de 4 eşzamanlı dispatcher 40 satırı ayrık biçimde talep etti; gerçek RabbitMQ'da retry→dead-letter akışı; canlı yığında API E2E 70/70.

## Not
Tenant filtresi savunma derinliğidir; endpoint'lerdeki açık tenant karşılaştırmaları kalır. `/api/ops/messaging` Faz 2'deki `/health/ready` ve Faz 5'teki metriklerin veri kaynağıdır.
