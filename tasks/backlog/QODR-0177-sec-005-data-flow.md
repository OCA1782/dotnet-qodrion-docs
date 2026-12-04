# QODR-0177 — SEC-005 (SQL injection) data-flow izleme

Durum: backlog · Kaynak: `architecture/qodr-0166-v61-izlenebilirlik-matrisi.md`, `architecture/qodr-0155-v6-1-uyum-denetimi.md`

## Sorun
Yalnız değişkene atanmadan doğrudan `new SqlCommand(...)`'e geçilen ifadeyi yakalıyor.

## Önerilen çözüm
Roslyn data-flow (QODR-0169 semantic model ile) ile kullanıcı girdisinden SQL komutuna akış.

## Kabul ölçütleri
Pozitif/negatif korpus; sahte pozitif oranı ölçülür.

## Süreç
Görev başlarken: PR şablonundaki kontrol listesi; API değişirse OpenAPI snapshot + `npm run gen:api`; yeni mesaj varsa outbox/idempotency/dead-letter; bittiğinde matriste satır güncellenir, DEVIR-NOTU güncellenir, commit+push.
