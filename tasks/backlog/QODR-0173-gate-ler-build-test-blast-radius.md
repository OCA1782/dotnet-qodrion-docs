# QODR-0173 — Build/Test→Block, beş gate, gerçek Blast Radius/Test Coverage sinyali

Durum: backlog · Kaynak: `architecture/qodr-0166-v61-izlenebilirlik-matrisi.md`, `architecture/qodr-0155-v6-1-uyum-denetimi.md`

## Sorun
Blast Radius ve Test Coverage Risk sahte sinyal; Build/Test sonucu Block üretmiyor; kategori skoru yok.

## Önerilen çözüm
Build/Test sonucu gate'e girer; Blast Radius gerçek bağımlılık grafından; Test Coverage Risk gerçek kapsam girdisinden; kategori bazlı skor.

## Kabul ölçütleri
RiskScoreCalculator kesin değer testleri + mutasyon skoru ≥%80; gate matrisi testi.

## Süreç
Görev başlarken: PR şablonundaki kontrol listesi; API değişirse OpenAPI snapshot + `npm run gen:api`; yeni mesaj varsa outbox/idempotency/dead-letter; bittiğinde matriste satır güncellenir, DEVIR-NOTU güncellenir, commit+push.
