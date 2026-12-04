# QODR-0172 — RollbackGuidanceShown audit + Suppression temizliği/ön bildirimi

Durum: backlog · Kaynak: `architecture/qodr-0166-v61-izlenebilirlik-matrisi.md`, `architecture/qodr-0155-v6-1-uyum-denetimi.md`

## Sorun
`RollbackGuidanceShown` hiç yazılmıyor; Suppression kayıtları için 365 gün temizleme job'ı ve `SuppressionExpiring` ön bildirimi yok.

## Önerilen çözüm
Rollback rehberi gösterildiğinde audit; 365 gün sonrası Suppression temizliği (Retention:SuppressionDays); süresi dolmak üzere olanlar için bildirim/audit.

## Kabul ölçütleri
Testler (zaman: TimeProvider); retention yapılandırılabilir; audit olayı UI'da görünür.

## Süreç
Görev başlarken: PR şablonundaki kontrol listesi; API değişirse OpenAPI snapshot + `npm run gen:api`; yeni mesaj varsa outbox/idempotency/dead-letter; bittiğinde matriste satır güncellenir, DEVIR-NOTU güncellenir, commit+push.
