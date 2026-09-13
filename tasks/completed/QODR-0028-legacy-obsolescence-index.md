## QODR-0028 — Legacy Obsolescence Index

Tür: Feature
Öncelik: Medium-High
Tahmini efor: 0.5-1 gün
Parent: QODR-0023 (Sprint 3 planı)
Bağımlılık: QODR-0026 (Finding listeleme)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 8.3):
5 faktörlü ağırlıklı skor (0-100):
- Framework EOL Durumu %30 (`QD-LEGACY-EOL-001/002` bulgularına dayanır)
- Bağımlılık Kilitlenmesi %20 (`QD-LEGACY-DEP-001`)
- WCF/WebForms Yoğunluğu %20 (`QD-LEGACY-PATTERN-001/002` bulgu sayısı)
- Build Ortamı Bağımlılığı %15 (MVP'de bu ortamda Windows Agent yok —
  sabit/varsayılan bir değerle temsil edilecek, gerçek build-bağımlılık
  tespiti Faz 2)
- Migration Blocker Sayısı %15 (`QD-LEGACY-PATTERN-002` — "migration
  blocker" olarak işaretli bulgular)

Skor aralığı → kategori: 0-24 Düşük, 25-49 Orta, 50-74 Yüksek, 75-100
Kritik (v6.1 bölüm 8.3 tablosu).

Mevcut durum:
- `LegacyDotNetAnalyzer` (Sprint 2, QODR-0016) zaten
  `QD-LEGACY-*` bulgularını üretiyor; bu bulgulardan bir endeks
  hesaplayan servis yok.

Kapsam:
- `Risk/LegacyObsolescenceIndexCalculator.cs`: `Finding` listesindeki
  `QD-LEGACY-*` bulgularını sayıp/ağırlıklandırıp 0-100 skor üretir.
- Sonuç, `RiskScore` entity'sinin `FactorsJson` alanına (veya ayrı bir
  alana) yazılır; `GET /api/scans/{scanId}/risk-score` yanıtına
  `legacyObsolescenceIndex` ve kategori (`Düşük/Orta/Yüksek/Kritik`)
  eklenir.

Kapsam dışı:
- Gerçek Windows Agent build-bağımlılık tespiti (Faz 2).

Kabul kriterleri:
1. Yalnızca modern (net10.0 hedefli, legacy bulgu yok) fixture → skor
   düşük (0-24, "Düşük").
2. `QD-LEGACY-EOL-001` (Critical EOL) + `QD-LEGACY-PATTERN-002`
   (WebForms) içeren fixture → skor yüksek kategoriye düşer (≥50).
3. Skor kategorisi (Düşük/Orta/Yüksek/Kritik) doğru eşleşir.

Doğrulama:
- `dotnet test` — sabit `Finding` listeleriyle birim testler (4 kategori
  için en az 1'er fixture senaryosu).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç (2026-09-13)

Durum: VERIFIED

Yapılanlar:
- `Risk/LegacyObsolescenceIndexCalculator.cs`: 5 faktörlü ağırlıklı skor.
  - **Framework EOL (%30)**: `QD-LEGACY-EOL-001` varsa 100, yoksa
    `QD-LEGACY-EOL-002` varsa 50, yoksa 0.
  - **Bağımlılık Kilitlenmesi (%20)**: `QD-LEGACY-DEP-001` varlığı, ikili.
  - **WCF/WebForms Yoğunluğu (%20)**: `QD-LEGACY-PATTERN-001/002` bulgu
    sayısı × 25 (100'de clamp).
  - **Build Ortamı Bağımlılığı (%15)**: MVP'de sabit varsayılan (50) —
    bu ortamda gerçek Windows Agent build tespiti yok (Faz 2).
  - **Migration Blocker (%15)**: yalnızca `QD-LEGACY-PATTERN-002`
    (WebForms) bulgu sayısı × 50 (100'de clamp).
  - `Categorize(int)`: 0-24 Düşük, 25-49 Orta, 50-74 Yüksek, 75-100 Kritik.
- `RiskFactorBreakdown` (QODR-0027) genişletildi: `LegacyObsolescenceIndex`
  alanı eklendi (geriye dönük uyumlu, varsayılan 0).
- `ScanResultConsumer`: `RiskScore` hesaplanırken `LegacyObsolescenceIndexCalculator.Calculate`
  de çağrılıp `FactorsJson`'a eklenir.
- `RiskScoreResponse`/`RiskEndpoints`: `GET /api/scans/{scanId}/risk-score`
  yanıtına `legacyObsolescenceIndex` ve `legacyObsolescenceCategory`
  eklendi.
- Testler: `LegacyObsolescenceIndexCalculatorTests.cs` (11 test — legacy
  bulgu yok/Düşük, EOL+WebForms/Yüksek, 8 sınır değer kategorileştirme
  senaryosu, 5 faktörün tamamı maksimize/Kritik).
- Canlı Podman stack: `podman compose build api` + `up -d api` — temiz
  başladı, hata yok.

Kabul kriterleri:

| Kriter | Durum | Kanıt |
|---|---|---|
| Modern (legacy bulgu yok) fixture → 0-24, Düşük | ✅ | `Calculate_ModernProjectWithNoLegacyFindings_IsLow` |
| Critical EOL + WebForms fixture → ≥50 | ✅ | `Calculate_CriticalEolPlusWebForms_IsHighOrAbove` (skor=50, "Yüksek") |
| Skor kategorisi doğru eşleşir | ✅ | `Categorize_MapsScoreRangesCorrectly` (8 sınır değeri) |

Test durumu: Api.Tests 35 → 46 (+11), Worker.Tests 53 (değişmedi). Toplam 99
test, tümü geçti (`dotnet test` — Passed: 99, Failed: 0).

Değişen dosyalar (code repo):
- `src/Qodrion.Api/Risk/LegacyObsolescenceIndexCalculator.cs` (yeni)
- `src/Qodrion.Api/Risk/RiskScoreCalculator.cs` (değişti — `RiskFactorBreakdown`'a alan eklendi)
- `src/Qodrion.Api/Risk/Dtos.cs` (değişti)
- `src/Qodrion.Api/Risk/RiskEndpoints.cs` (değişti)
- `src/Qodrion.Api/Messaging/ScanResultConsumer.cs` (değişti)
- `tests/Qodrion.Api.Tests/LegacyObsolescenceIndexCalculatorTests.cs` (yeni)

Sonraki görev: QODR-0029 (Finding Lifecycle + Suppression) — Sprint 3'ün son alt görevi.
