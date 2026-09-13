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
