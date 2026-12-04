# QODR-0175 — Remediation dry-run: temp sandbox + build, local branch

Durum: backlog · Kaynak: `architecture/qodr-0166-v61-izlenebilirlik-matrisi.md`, `architecture/qodr-0155-v6-1-uyum-denetimi.md`

## Sorun
Dry-run yerinde syntax parse ediyor; build yok; local branch üretilmiyor, yalnız diff.

## Önerilen çözüm
Geçici kopyada patch uygula + build/test; başarılıysa local branch önerisi (kaynak klasöre yazmadan); sonuç raporu.

## Kabul ölçütleri
Kaynak klasör değişmez (E2E doğrulaması korunur); build hatası dry-run'ı DryRunFailed yapar.

## Süreç
Görev başlarken: PR şablonundaki kontrol listesi; API değişirse OpenAPI snapshot + `npm run gen:api`; yeni mesaj varsa outbox/idempotency/dead-letter; bittiğinde matriste satır güncellenir, DEVIR-NOTU güncellenir, commit+push.
