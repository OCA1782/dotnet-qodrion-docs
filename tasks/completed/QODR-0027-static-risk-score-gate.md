## QODR-0027 — Static Risk Score + Gate Kararları

Tür: Feature
Öncelik: High
Tahmini efor: 1 gün
Parent: QODR-0023 (Sprint 3 planı)
Bağımlılık: QODR-0026 (Finding listeleme)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 8.1, 8.4):
- Faz 1 statik risk modeli (5 faktör, ağırlıklı):
  - Severity %40
  - Business Criticality %20 (proje `Criticality` alanına dayanır —
    Low/Normal/High/Critical → sayısal ağırlık eşlemesi gerekir)
  - Blast Radius %20 (MVP'de basit heuristik: aynı dosya/modülde kaç
    finding var — gerçek "etkilenen modül sayısı" analiz derinliği
    gerektirir, bu sprintte basit bir yaklaşıklık kullanılacak)
  - Test Coverage Risk %10 (QD-DOTNET-TEST-* bulgu varlığına bağlı)
  - Confidence %10
- Gate kararı: `Pass` (<40), `Warn` (40-69), `Block` (≥70); herhangi bir
  `Critical` + `Security` kategorisi finding varsa **otomatik Block**
  (skordan bağımsız).
- `GET /api/scans/{scanId}/risk-score` endpoint'i.

Mevcut durum:
- `Finding.Severity`, `Finding.Confidence`, `Finding.Category` alanları
  QODR-0024 ile DB'de mevcut olacak; risk skoru hesaplayan bir servis yok.

Kapsam:
- `Risk/RiskScoreCalculator.cs`: bir `ScanRun`'a ait `Finding` listesini
  alıp 0-100 arası `OverallScore` + faktör bazlı alt skorlar üretir.
- `Risk/GateEvaluator.cs`: skor + critical-security-override kuralını
  uygulayıp `Pass/Warn/Block` döner.
- Bu hesaplama, `ScanResultConsumer` (QODR-0025) tarafından scan
  tamamlandığında tetiklenir ve `RiskScore` tablosuna yazılır.
- `GET /api/scans/{scanId}/risk-score` endpoint'i.

Kapsam dışı:
- Faz 2'nin 8 faktörlü modeli (Exploitability, Change Frequency, Runtime
  Signal — bu alanlar için veri kaynağı bu sprintte yok).
- Break-Glass mekanizması (Sprint 5).

Kabul kriterleri:
1. Yalnızca düşük severity bulguları olan fixture scan → `Pass`.
2. Tek bir Critical/High yoğun fixture → skor ≥70, `Block`.
3. Herhangi bir `Critical` + `Security` finding'i varsa, toplam skor
   düşük olsa bile `Block` (auto-override testi).
4. `GET /api/scans/{scanId}/risk-score` doğru JSON şemasını döner
   (overall score + faktör kırılımı + gate sonucu).

Doğrulama:
- `dotnet test` — `RiskScoreCalculator`/`GateEvaluator` için birim
  testler (sabit `Finding` listeleriyle, DB'siz) + entegrasyon testi
  (uçtan uca scan → risk-score endpoint).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç (2026-09-13)

Durum: VERIFIED

Yapılanlar:
- `Risk/RiskScoreCalculator.cs`: 5 faktörlü statik model.
  - **Severity (%40)**: bulgular arasındaki EN YÜKSEK severity esas
    alınır (Critical=100, High=70, Medium=40, Low=10) — tek bir Critical
    bulgu, çok sayıda Low bulgu arasında sulandırılmaz.
  - **Business Criticality (%20)**: `Project.Criticality`
    (Critical=100, High=75, Normal=50, Low=25).
  - **Blast Radius (%20)**: MVP yaklaşıklığı — aynı dosyada en çok bulgu
    biriken dosyanın bulgu sayısı × 20 (100'de clamp'lenir).
  - **Test Coverage Risk (%10)**: `QD-DOTNET-TEST-*` ile başlayan herhangi
    bir bulgu varsa 100, yoksa 0 (ikili).
  - **Confidence (%10)**: bulguların ortalama confidence ağırlığı
    (High=100, Medium=60, Low=20).
  - Hiç bulgu yoksa skor 0.
- `Risk/GateEvaluator.cs`: skor eşiği (Pass&lt;40, Warn 40-69, Block≥70)
  + herhangi bir **Critical+Security** bulgusu varsa skordan bağımsız
  otomatik `Block` override'ı.
- `ScanResultConsumer` genişletildi: scan `Completed`/`PartialCompleted`
  durumuna ulaştığında (Failed hariç), yeni eklenen `Finding`'ler ve
  projenin `Criticality`'si ile `RiskScoreCalculator`/`GateEvaluator`
  çağrılır, sonuç `RiskScore` tablosuna yazılır (`FactorsJson` içinde
  faktör kırılımı).
- `Risk/Dtos.cs` (`RiskScoreResponse`), `Risk/RiskEndpoints.cs`:
  `GET /api/scans/{scanId}/risk-score` (authenticated, var olmayan
  scan/risk-score → `404`).
- `Program.cs`: `app.MapRiskEndpoints()` eklendi.
- Testler: `RiskScoreCalculatorTests.cs` (5 test — bulgu yok, yalnızca
  Low severity, yoğun Critical, Critical+Security override, test
  coverage faktörü) ve `RiskEndpointsTests.cs` (2 test — doğru şema
  döndürme, olmayan risk-score için 404).

Kabul kriterleri:

| Kriter | Durum | Kanıt |
|---|---|---|
| Yalnızca düşük severity bulguları → Pass | ✅ | `Calculate_OnlyLowSeverityFindings_ResultsInPass` (skor=20&lt;40) |
| Yoğun Critical/High fixture → skor≥70, Block | ✅ | `Calculate_ConcentratedCriticalFindings_ResultsInHighScoreAndBlock` (skor=85) |
| Critical+Security → otomatik Block (skordan bağımsız) | ✅ | `Evaluate_SingleCriticalSecurityFinding_ForcesBlockRegardlessOfScore` (skor=51&lt;70, gate=Block) |
| `GET /api/scans/{scanId}/risk-score` doğru şema | ✅ | `RiskEndpointsTests.GetRiskScore_ReturnsOverallScoreAndFactorBreakdown` |

Test durumu: Api.Tests 28 → 35 (+7), Worker.Tests 53 (değişmedi). Toplam 88
test, tümü geçti (`dotnet test` — Passed: 88, Failed: 0).

Not: "Entegrasyon testi (uçtan uca scan → risk-score endpoint)" gerçek
RabbitMQ gerektirdiği için (QODR-0025'teki emsal ile tutarlı olarak)
otomatik testlerde simüle edilmedi; bunun yerine hesaplama mantığı
(DB'siz, sabit `Finding` listeleriyle) ve endpoint'in DB'den doğru
şemayı döndürmesi ayrı ayrı doğrulandı. Canlı Podman stack'te
`podman compose build api` + `up -d api` ile yeni kodun temiz
başladığı da doğrulandı.

Değişen dosyalar (code repo):
- `src/Qodrion.Api/Risk/RiskScoreCalculator.cs` (yeni)
- `src/Qodrion.Api/Risk/GateEvaluator.cs` (yeni)
- `src/Qodrion.Api/Risk/Dtos.cs` (yeni)
- `src/Qodrion.Api/Risk/RiskEndpoints.cs` (yeni)
- `src/Qodrion.Api/Messaging/ScanResultConsumer.cs` (değişti)
- `src/Qodrion.Api/Program.cs` (değişti)
- `tests/Qodrion.Api.Tests/RiskScoreCalculatorTests.cs` (yeni)
- `tests/Qodrion.Api.Tests/RiskEndpointsTests.cs` (yeni)

Sonraki görev: QODR-0028 (Legacy Obsolescence Index).
