# QODR-0174 — AcceptedRisk azami süre

Durum: backlog · Kaynak: `architecture/qodr-0166-v61-izlenebilirlik-matrisi.md`, `architecture/qodr-0155-v6-1-uyum-denetimi.md`

## Sorun
AcceptedRisk için süre isteniyor ama üst sınır uygulanmıyor.

## Önerilen çözüm
Tenant ayarı `AcceptedRiskMaxDays` (varsayılan v6.1 değeri); aşan istek 400; süre dolunca otomatik Reopened (SuppressionExpiryJob zaten var).

## Kabul ölçütleri
Sınır testleri (TimeProvider); UI mesajı; audit.

## Süreç
Görev başlarken: PR şablonundaki kontrol listesi; API değişirse OpenAPI snapshot + `npm run gen:api`; yeni mesaj varsa outbox/idempotency/dead-letter; bittiğinde matriste satır güncellenir, DEVIR-NOTU güncellenir, commit+push.
