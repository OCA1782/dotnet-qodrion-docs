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
