# QODR-0170 — AI: AST slicer, yapısal hallucination guard, TR forbidden-remediation, redaction

Durum: backlog · Kaynak: `architecture/qodr-0166-v61-izlenebilirlik-matrisi.md`, `architecture/qodr-0155-v6-1-uyum-denetimi.md`

## Sorun
AI yalnızca metadata görüyor; hallucination guard RuleId/Category/Severity kelimesine bakıyor; forbidden guard İngilizce; redaction 4 regex.

## Önerilen çözüm
AST Context Slicer; yanıtta dosya/satır/kural doğrulaması; Türkçe yasaklı öneri listesi; redaction: JWT/bearer, bağlantı dizesi, TC kimlik no, IBAN.

## Kabul ölçütleri
Redaction birim testleri (pozitif/negatif korpus); hallucination guard sahte dosya/satırı reddeder; UI Stub sağlayıcıyı açıkça belirtir.

## Süreç
Görev başlarken: PR şablonundaki kontrol listesi; API değişirse OpenAPI snapshot + `npm run gen:api`; yeni mesaj varsa outbox/idempotency/dead-letter; bittiğinde matriste satır güncellenir, DEVIR-NOTU güncellenir, commit+push.
