# QODR-0178 — Worker/Agent OpenTelemetry + `*.completed` mesajlarında korelasyon

Durum: backlog · Kaynak: `architecture/qodr-0166-v61-izlenebilirlik-matrisi.md`, `architecture/qodr-0155-v6-1-uyum-denetimi.md`

## Sorun
Yalnız API OpenTelemetry'li; Worker→API sonuç mesajları korelasyon kimliği taşımıyor.

## Önerilen çözüm
Worker/Agent için OTel (metrik+iz), sonuç mesajlarında `x-correlation-id`, API tüketicilerinde scope.

## Kabul ölçütleri
Bir isteğin API→Worker→API yolculuğu tek korelasyon kimliğiyle loglarda izlenir (E2E testi).

## Süreç
Görev başlarken: PR şablonundaki kontrol listesi; API değişirse OpenAPI snapshot + `npm run gen:api`; yeni mesaj varsa outbox/idempotency/dead-letter; bittiğinde matriste satır güncellenir, DEVIR-NOTU güncellenir, commit+push.
