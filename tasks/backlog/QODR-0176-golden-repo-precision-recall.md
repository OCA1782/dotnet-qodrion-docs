# QODR-0176 — Golden Repo: gerçek precision/recall testi

Durum: backlog · Kaynak: `architecture/qodr-0166-v61-izlenebilirlik-matrisi.md`, `architecture/qodr-0155-v6-1-uyum-denetimi.md`

## Sorun
Golden Repo testi totolojik (TP = 'manifest'te var'); gerçek repo/performans testi yok.

## Önerilen çözüm
Bağımsız etiketlenmiş repo seti; precision/recall eşikli CI testi; performans bütçesi.

## Kabul ölçütleri
CI'da eşik altı kırar; sonuçlar raporlanır.

## Süreç
Görev başlarken: PR şablonundaki kontrol listesi; API değişirse OpenAPI snapshot + `npm run gen:api`; yeni mesaj varsa outbox/idempotency/dead-letter; bittiğinde matriste satır güncellenir, DEVIR-NOTU güncellenir, commit+push.
