# QODR-0169 — Gerçek gitleaks, Roslyn semantic model, OSV varsayılan

Durum: backlog · Kaynak: `architecture/qodr-0166-v61-izlenebilirlik-matrisi.md`, `architecture/qodr-0155-v6-1-uyum-denetimi.md`

## Sorun
GitleaksSecretScanner 3 regex; Roslyn analizi syntax+isim heuristiği; OSV sorgusu opt-in/varsayılan kapalı.

## Önerilen çözüm
Gerçek gitleaks (ikili + kural seti) entegrasyonu; Roslyn semantic model (compilation) ile mimari/bağımlılık kuralları; OSV için güvenli varsayılan (çevrimdışı önbellek + opt-out).

## Kabul ölçütleri
Golden repo'da precision/recall artar (QODR-0176 ile ölçülür); sahte pozitif oranı belgelenir.

## Süreç
Görev başlarken: PR şablonundaki kontrol listesi; API değişirse OpenAPI snapshot + `npm run gen:api`; yeni mesaj varsa outbox/idempotency/dead-letter; bittiğinde matriste satır güncellenir, DEVIR-NOTU güncellenir, commit+push.
