# QODR-0164 — Faz 4: Test kalitesi ve güvenilirlik

Durum: **tamamlandı** (2026-12-04). Plan: `architecture/qodr-0160-onleme-onerileri-ve-uygulama-plani.md` (Faz 4).

## Yapılanlar
| Madde | Çözüm | Konum |
|---|---|---|
| Paylaşılan kuyruk durumu | Kuyruk adlarına **süreç başına benzersiz önek**: `QODRION_QUEUE_PREFIX` (üretimde boş). `RabbitMqOptions` kuyruk alanları `const` → `static readonly` (önek + ad), 3 projede. Test assembly'leri modül başlatıcıyla (`tests/Shared/QueueIsolation.cs`) önek atar → testler/süreçler birbirinin mesajını tüketemez, eşzamanlı koşu güvenli. CI `-m:1` yine de korunur (CPU çekişmesi). | `*/Messaging/RabbitMqOptions.cs` |
| Saat soyutlaması | `TimeProvider` (DI'da `TimeProvider.System`); Outbox (publisher/dispatcher/health), StuckJobReconciler, ops endpoint enjekte edilebilir saat kullanır. `FakeTimeProvider` ile uykusuz, deterministik testler (geri çekilme, vazgeçme, bayat outbox, bekçi süpürmesi). Eski koddaki `DateTime.UtcNow` kullanımları (≈50) bilerek topluca değiştirilmedi (risk/fayda); yeni kod zorunlu olarak `TimeProvider` kullanır. | `Phase4TimeTests` |
| Mutasyon testi | **Stryker.NET** yapılandırması (`tests/Qodrion.Api.Tests/stryker-config.json`: GateEvaluator, RiskScoreCalculator, LegacyObsolescenceIndex, Jwt/Tenant/Claims, OutboxDispatcher, StuckJobReconciler) + haftalık/elle CI iş akışı (`.github/workflows/mutation.yml`, `break` eşiği %60). İlk ölçüm **%61,5** (112 öldü, 66 hayatta, 8 zaman aşımı): hayatta kalanlar kesin skor değerleri, sıralama, sınır koşulları (`<` vs `<=`), geri çekilme üst sınırı, claim yedeği (`sub`). | `stryker-config.json`, `mutation.yml` |
| Mutantları öldüren testler | Kesin değer/sınır testleri: risk skoru ayrıntısı ve ağırlıklı toplam, Legacy index her kural katkısı + clamp, Gate Critical-non-Security, Claims, Reconciler sınırı (`==cutoff` takılı değil), Outbox sıralama/vade sınırı/geri çekilme üst sınırı, kalıcı mesaj + `application/json` (gerçek RabbitMQ). | `Phase4MutationKillerTests` |
| Değişen satır kapsam kapısı | PR'larda `diff-cover` ile yalnızca değişen `src/**/*.cs` satırları için ≥%90 (`--exclude **/Migrations/**`). Yalnızca `pull_request` olayında çalışır. | `ci.yml` |
| E2E rol matrisi | `e2e/tests/02-roles.spec.ts`: Admin/Approver/Reviewer/Viewer için menü görünürlüğü (Audit Log, AI Geçmişi, Settings), yetkisiz rolün audit sayfasında veri görmemesi, Admin'in görmesi. Dosyalar `01-ui` → `02-roles` sırayla koşar. | `e2e/tests/` |
| Flake teşhisi | CI testleri `--logger trx` ile koşar, başarısızlıkta TRX artifact olarak yüklenir (kanıt). | `ci.yml` |

## Flake araştırması (sonuç)
3 tekil flake gözlendi; ilk iki koşu başka ağır işlemlerle eşzamanlıydı. Yük altında yeniden üretme denemesi (web CI eşdeğeri ile eşzamanlı tam backend) **başarısız oldu** (470/470 geçti). Kök neden kanıtlanamadı; azaltıcılar: kuyruk yalıtımı, TimeProvider, CI'da TRX kanıtı. Yeniden görülürse TRX ile ele alınacak.

## Doğrulama
Backend 646 test (Api 494 + Worker 144 + Agent 8), satır %92,9 / dal %83,4. E2E tarayıcı 12/12 (5 UI + 7 rol). Mutasyon skoru yeniden ölçümü: bkz. DEVIR-NOTU.
