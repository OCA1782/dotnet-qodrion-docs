# QODR-0168 — Analyzer child-process izolasyonu

Durum: backlog · Kaynak: `architecture/qodr-0166-v61-izlenebilirlik-matrisi.md`, `architecture/qodr-0155-v6-1-uyum-denetimi.md`

## Sorun
v6.1: 'Crash ana worker'ı düşürmez'. 10 analyzer tek `foreach` içinde in-process çalışıyor; yalnız managed exception yakalanıyor (StackOverflow/OOM Worker'ı düşürür).

## Önerilen çözüm
Her analyzer ayrı child process'te (timeout + bellek sınırı), JSON ile sonuç; çökme → o analyzer `Failed`, scan `PartialCompleted`.

## Kabul ölçütleri
Kasıtlı çöken/sonsuz döngülü test analyzer'ı Worker'ı düşürmez; zaman aşımı uygulanır; mevcut analyzer sonuçları değişmez.

## Süreç
Görev başlarken: PR şablonundaki kontrol listesi; API değişirse OpenAPI snapshot + `npm run gen:api`; yeni mesaj varsa outbox/idempotency/dead-letter; bittiğinde matriste satır güncellenir, DEVIR-NOTU güncellenir, commit+push.
