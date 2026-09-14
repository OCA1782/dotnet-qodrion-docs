## QODR-0043 — Redaction Middleware + AI Context Builder

Tür: Feature
Öncelik: High
Tahmini efor: 1 gün
Parent: QODR-0041 (Sprint 6 planı)
Bağımlılık: QODR-0042 (DB şeması + AI sağlayıcı mimarisi)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 1.1.1 — "Redaction Middleware", "Context Builder"):
- Redaction Middleware: "Secret, token, connection string, PII ve
  opsiyonel proprietary identifier maskelemesi yapar" — "AI çağrısından
  önce zorunlu güvenlik katmanıdır."
- Context Builder: "Finding, evidence, rule_id, risk factor ve redacted
  snippet üzerinden minimum bağlam oluşturur" — "Tam repository veya
  gereksiz dosya içeriği context'e alınmaz."

Mevcut durum:
- `Finding`/`RiskScore` DB'de mevcut (Sprint 3); AI'a gönderilecek
  bağlamı bunlardan üreten ya da serbest metin alanlarını (Title,
  RemediationHint) tarayıp maskeleyen bir kod yok.

Kapsam:
- `Ai/RedactionMiddleware.cs`: verilen bir metni tarayıp secret/token/
  connection string/PII kalıplarını (`GitleaksSecretScanner`'ın regex
  yaklaşımına benzer ama Api'de bağımsız bir kopya — proje ayrımı
  ilkesi) `[REDACTED]` ile değiştirir; kaç eşleşme maskelendiğini
  (`RedactionApplied` bayrağı için) döner.
- `Ai/AiContext.cs`: format-nötr bir bağlam modeli (`FindingId, RuleId,
  Category, Severity, Confidence, FilePath, RedactedTitle,
  RedactedRemediationHint, RiskFactors`).
- `Ai/AiContextBuilder.cs`: bir veya birden fazla `FindingId` alıp
  DB'den `Finding`(+`RiskScore`) okuyup `RedactionMiddleware`'i
  uygulayarak `AiContext` üretir. Tam dosya içeriği/repository asla
  okunmaz (zaten Api'nin böyle bir erişimi yok).

Kapsam dışı:
- Prompt template'leri, Response Validator (QODR-0044).
- AST Context Slicer (QODR-0041'de kapsam dışı bırakıldı).

Kabul kriterleri:
1. `RedactionMiddleware`, bilinen secret/token/connection-string/PII
   kalıplarını (ör. AWS access key, e-posta adresi, `Password=...`
   connection string parçası) maskeler; maskelenmemiş hiçbir kalıp
   kalmaz.
2. `AiContextBuilder`, bir `Finding`'den ürettiği `AiContext`'te
   redaksiyon uygulanmış alanları içerir; orijinal (redakte edilmemiş)
   değer hiçbir yerde görünmez.
3. Finding bulunamazsa/redaksiyon gerekmeyen temiz bir metin verilirse
   `RedactionApplied=false` (yanlış pozitif olmadan) döner.

Doğrulama:
- `dotnet test` — sabit fixture metinlerle (bilinen secret kalıpları
  içeren) redaction testleri; fixture `Finding` ile context builder
  testleri (Sprint 2'deki `GitleaksSecretScannerTests` deseniyle
  tutarlı).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
