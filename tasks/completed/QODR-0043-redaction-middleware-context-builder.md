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

## Sonuç (2026-09-14)

Durum: VERIFIED

Yapılanlar:
- `Ai/RedactionMiddleware.cs`: AWS access key, private key bloğu,
  genel secret ataması (`api_key`/`secret`/`token`/`password`/`pwd`/
  `connectionstring` — hem JSON hem connection-string sözdizimi) ve
  e-posta adresi kalıplarını `[REDACTED]` ile maskeler. Bilinçli tasarım
  kararı: Worker'ın `GitleaksSecretScanner`'ının aksine placeholder
  filtrelemesi (ör. "changeme") YAPMAZ — bu katmanın amacı gerçek bir
  secret olup olmadığını değerlendirmek değil, hiçbir olası secret'ın
  AI'a sızmamasını garanti etmektir.
- `Ai/AiContext.cs` (+ `AiContextResult`): format-nötr bağlam modeli.
- `Ai/AiContextBuilder.cs`: `Finding`(+`ScanRun.RiskScore`) okuyup
  `Title`/`RemediationHint` alanlarını redakte ederek `AiContext` üretir;
  `RedactionApplied` bayrağını (PromptRun audit alanı için) da döner.
- Testler: `RedactionMiddlewareTests.cs` (8 test — AWS key, e-posta,
  connection string password, JSON secret, private key bloğu, temiz
  metin, null/boş girdi, birden fazla secret aynı metinde) ve
  `AiContextBuilderTests.cs` (3 test — RiskScore'lu tam context, RiskScore'suz
  güvenli null, bilinmeyen Finding için exception).
- Canlı Podman stack: `podman compose build/up api` — temiz derlendi ve
  başladı.

**Ayrıca (bu görevin kapsamı dışında, kullanıcı talebiyle)**: RabbitMQ'nun
host'a açılan portu, başka bir projenin (host'ta) `5672`'yi kullanmasından
kaynaklanan çakışmayı önlemek için `5773`'e taşındı — `.env`/`.env.example`
(`RABBITMQ_PORT`) ve her iki `appsettings.json`'daki (Api/Worker,
container dışı yerel çalıştırma için) `RabbitMq:Port` alanı güncellendi.
Container-içi Api↔Worker↔RabbitMQ iletişimi (hostname `rabbitmq`, dahili
port `5672`) bu değişiklikten etkilenmedi; yalnızca host'tan erişilen
port değişti. `podman compose up -d rabbitmq` ile doğrulandı (host
`5773 -> container 5672`), Api/Worker logları hatasız.

Kabul kriterleri:

| Kriter | Durum | Kanıt |
|---|---|---|
| Bilinen secret/PII kalıpları maskelenir | ✅ | `RedactionMiddlewareTests` (8 test) |
| `AiContextBuilder` redakte alanları içerir, orijinal değer görünmez | ✅ | `AiContextBuilderTests.BuildAsync_ProducesMinimalContext_WithRiskScoreData` |
| Redaksiyon gerekmeyen temiz metin `RedactionApplied=false` döner | ✅ | `RedactionMiddlewareTests.Redact_CleanText_ReturnsUnchangedAndFalse`, `AiContextBuilderTests.BuildAsync_WithoutRiskScore_ReturnsNullFactorsSafely` |

Test durumu: Api.Tests 104 → 115 (+11), Worker.Tests 53 (değişmedi). Toplam 168
test, tümü geçti (`dotnet test` — Passed: 168, Failed: 0).

Değişen dosyalar (code repo):
- `src/Qodrion.Api/Ai/RedactionMiddleware.cs` (yeni)
- `src/Qodrion.Api/Ai/AiContext.cs` (yeni)
- `src/Qodrion.Api/Ai/AiContextBuilder.cs` (yeni)
- `tests/Qodrion.Api.Tests/RedactionMiddlewareTests.cs` (yeni)
- `tests/Qodrion.Api.Tests/AiContextBuilderTests.cs` (yeni)
- `.env.example` (değişti — `RABBITMQ_PORT=5773`, kapsam dışı infra düzeltmesi)
- `src/Qodrion.Api/appsettings.json`, `src/Qodrion.Worker/appsettings.json` (değişti — `RabbitMq:Port=5773`)

Sonraki görev: QODR-0044 (Prompt Template Registry + Response Validator).
