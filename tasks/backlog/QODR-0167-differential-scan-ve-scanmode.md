# QODR-0167 — Differential Scan Lite, scanMode, buildTestEnabled

Durum: backlog · Kaynak: `architecture/qodr-0166-v61-izlenebilirlik-matrisi.md`, `architecture/qodr-0155-v6-1-uyum-denetimi.md`

## Sorun
v6.1 §6: 'MVP Lite' differential scan. Bugün `Profile` hep `Full`; yalnızca dosya-hash tabanlı incremental tarama var.

## Önerilen çözüm
`scanMode` (Full/Differential/…), git diff tabanlı değişen dosya kümesi, `buildTestEnabled` bayrağı; API + UI seçimi; Worker'da kapsam daraltma.

## Kabul ölçütleri
Differential modda yalnızca değişen dosyalar analiz edilir; sonuçlar Full ile tutarlı (golden test); OpenAPI/TS sözleşmesi güncel.

## Süreç
Görev başlarken: PR şablonundaki kontrol listesi; API değişirse OpenAPI snapshot + `npm run gen:api`; yeni mesaj varsa outbox/idempotency/dead-letter; bittiğinde matriste satır güncellenir, DEVIR-NOTU güncellenir, commit+push.
