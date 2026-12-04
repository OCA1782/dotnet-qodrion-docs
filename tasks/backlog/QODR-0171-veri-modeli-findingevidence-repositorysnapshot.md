# QODR-0171 — FindingEvidence, RepositorySnapshot, RiskScore thresholds_json

Durum: backlog · Kaynak: `architecture/qodr-0166-v61-izlenebilirlik-matrisi.md`, `architecture/qodr-0155-v6-1-uyum-denetimi.md`

## Sorun
v6.1 §7 entity'leri yok; RiskScore kapsam/eşik bilgisini taşımıyor.

## Önerilen çözüm
Entity + migration + API; Finding kanıtı ayrı tabloda (hash+konum+kırpılmış bağlam); scan başına RepositorySnapshot (commit/dal/hash); RiskScore `thresholds_json`.

## Kabul ölçütleri
Migration + PG testi; OpenAPI snapshot güncel; raporlar kanıtı yeni modelden okur.

## Süreç
Görev başlarken: PR şablonundaki kontrol listesi; API değişirse OpenAPI snapshot + `npm run gen:api`; yeni mesaj varsa outbox/idempotency/dead-letter; bittiğinde matriste satır güncellenir, DEVIR-NOTU güncellenir, commit+push.
