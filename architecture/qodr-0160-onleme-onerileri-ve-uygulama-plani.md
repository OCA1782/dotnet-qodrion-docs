# QODR-0160 — Hata sınıflarını uygulama genelinde önleme: öneriler ve fazlı uygulama planı

Tarih: 2026-12-04 · Kaynak: QODR-0159/0160 test-sertleştirme turunda bulunan hatalar ve "hâlâ açık" maddeler.
Amaç: aynı hata **sınıfının** bir daha oluşmasını yalnızca test ile değil, uygulamanın yapısıyla (tasarım, yapılandırma, CI kapıları, süreç) engellemek.

## 1. Hata sınıfları ve genel önlemler

| # | Hata sınıfı | Bu turdan örnek | Uygulama genelinde önlem |
|---|---|---|---|
| A | Sessiz başarısızlık ve kayıp iş | Yayıncılar hatayı yutuyordu; ScanRun sonsuza dek `Queued` kalabilirdi | Outbox'ı tamamla (SKIP LOCKED), inbox/idempotency, DLQ, takılı iş bekçisi, outbox derinliği için metrik ve alarm |
| B | Yapılandırma sapması | `API_PORT`/`WEB_PORT` değişince UI/CORS bozuluyordu; DataProtection anahtarları kalıcı değildi | Açılışta fail-fast config doğrulama, `/health/ready`, tek kaynaktan türetilen port/origin, UI'ya çalışma zamanı config'i |
| C | Yetki ve tenant sızıntısı | Policy change-request çapraz-tenant onayı; Admin'in approve yetkisi | EF global tenant filtresi, "her endpoint yetkili ve politikalı" mimari testi, kaynak-tabanlı yetkilendirme |
| D | Doğrulanmamış sınır | Null gövdede 500; web'de dizi olmayan hata gövdesinde çökme | Global ProblemDetails handler, DTO `required`/doğrulama, OpenAPI'den üretilen TS tipleri, `apiFetch` sınırında çalışma zamanı şema doğrulaması |
| E | Test güvenilmezliği | Paylaşılan kuyruk adları, açıklanamayan flake, kapsam yüksek ama assert zayıf | Test başına benzersiz kuyruk öneki, `TimeProvider`, mutation testing, değişen satırlar için kapsam kapısı |

Çapraz konular: **gözlemlenebilirlik** (OpenTelemetry, korelasyon kimliği, API→RabbitMQ→Worker izi) ve **tedarik zinciri/güvenlik** (CodeQL, Trivy, Dependabot, `npm audit`).

## 2. Fazlı uygulama planı

### Faz 1 — Veri kaybı ve güvenlik (QODR-0161)
1. Outbox çoklu kopya güvenliği: `FOR UPDATE SKIP LOCKED` ile satır talebi. Kabul: iki dispatcher aynı satırı göndermez.
2. Takılı iş bekçisi (reconciler): `Queued`/`DiscoveryRunning`/`AnalyzerRunning` durumunda N dakikadan uzun kalan ScanRun, PatchRun ve fingerprint'i yeniden kuyruğa al veya `Failed` yap + audit. Kabul: Worker çökse bile iş sonsuza dek takılı kalmaz.
3. DLQ ve poison-message: tüketicilerde N başarısız işlemeden sonra `*.dead` kuyruğu; admin'e görünür sayaç.
4. Tenant izolasyonunu yapısal yap: tenant'a ait entity'lerde `HasQueryFilter`. Kabul: yeni bir endpoint tenant kontrolünü unutsa bile başka tenant'ın verisi görünmez.
5. Endpoint sözleşme testi: tüm route'lar yetkili ve politikalı olmalı, anonimde 401.

### Faz 2 — Yapılandırma ve operasyon (QODR-0162)
1. Açılış doğrulaması: JWT secret uzunluğu, production'da DataProtection yolu, CORS origin'leri, Postgres/RabbitMQ erişimi; hatalıysa net hata ile başlamaz.
2. `/health/live` ve `/health/ready` (DB, RabbitMQ, outbox derinliği); compose healthcheck'leri bunlara bağlanır.
3. Web'e çalışma zamanı config'i (`NEXT_PUBLIC_*` build-time gömmesinden çık).
4. Compose lint ve varsayılan dışı port kombinasyonuyla ikinci E2E koşusu.
5. Advisory lock ile migrate (çoklu kopya yarışı); CI'da "bekleyen model değişikliği" kontrolü.

### Faz 3 — Sınır doğrulama ve sözleşme (QODR-0163)
1. Global `ProblemDetails` handler + minimal API doğrulaması; DTO'larda `required`/aralık/uzunluk. Kötü girdi her zaman 400.
2. OpenAPI'den TypeScript tipi üretimi (`openapi-typescript`); web elle yazılmış tipler yerine bunu kullanır.
3. `apiFetch` sınırında zod ile çalışma zamanı doğrulama + React error boundary.
4. Analyzer kuralı: boş `catch`/yutulan istisna yasak (`CA1031` + özel kural).

### Faz 4 — Test kalitesi ve güvenilirlik (QODR-0164)
1. Benzersiz kuyruk öneki (`RabbitMq:QueuePrefix`); paylaşılan durum ve `-m:1` zorunluluğu kalkar.
2. `TimeProvider` ile saat soyutlaması.
3. Mutation testing (Stryker.NET, StrykerJS): önce Auth, Gate, Policy, Outbox; skor eşiği.
4. Değişen satır kapsam kapısı (PR'da ≥%90).
5. E2E genişletmesi: rol matrisi ve remediation onay akışı.

### Faz 5 — Gözlemlenebilirlik ve tedarik zinciri (QODR-0165)
1. OpenTelemetry izi + korelasyon kimliği (mesaj başlığında); metrikler: outbox derinliği, kuyruk gecikmesi, başarısız iş.
2. CI: CodeQL, Trivy, Dependabot, `dotnet list package --vulnerable`, `npm audit`.
3. DataProtection anahtarlarını diskte şifrele; anahtar rotasyonu prosedürü.

### Faz 6 — Spec uyumu (QODR-0166, sürekli)
v6.1 sapmalarını (Differential scan, scanMode, child-process izolasyonu, DLQ, AST slicer, redaction/hallucination guard, FindingEvidence/RepositorySnapshot, yapılandırılabilir retention, RollbackGuidanceShown, Build/Test→Block, AcceptedRisk azami süre) ayrı görevlere böl; gereksinim↔test↔ADR izlenebilirlik matrisi; PR şablonunda sapma onay kutusu.

## 3. Süreç önlemleri
- Branch protection: CI yeşil + en az bir inceleme olmadan main'e birleştirme yok.
- PR şablonu: yeni endpoint için yetki/tenant kontrol listesi; yeni mesaj için outbox ve idempotency sorusu.
- CODEOWNERS: Auth, Policy, Messaging klasörleri için zorunlu inceleme.

## 4. Öncelik önerisi
Faz 1 ve Faz 2 birlikte en çok riski kapatır (kayıp iş, tenant sızıntısı, yapılandırma sapması). Faz 4/1 (benzersiz kuyruk öneki) küçük ve hızlı kazanç. Faz 3/2 (OpenAPI→TS) en geniş etkili ama en çok dosyaya dokunan değişiklik; ayrı PR.

## 5. Uygulama durumu
Bu tablo her faz tamamlandığında güncellenir; ayrıntı için `DEVIR-NOTU.md`.

| Faz | Görev | Durum |
|---|---|---|
| 1 | QODR-0161 | tamamlandı (2026-12-04) |
| 2 | QODR-0162 | tamamlandı (2026-12-04) |
| 3 | QODR-0163 | tamamlandı (2026-12-04) |
| 4 | QODR-0164 | tamamlandı (2026-12-04) |
| 5 | QODR-0165 | tamamlandı (2026-12-04) |
| 6 | QODR-0166 | tamamlandı (2026-12-04); kalan sapmalar QODR-0167..0178 |
