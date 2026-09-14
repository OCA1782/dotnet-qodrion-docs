## QODR-0032 — Report İçerik Modeli

Tür: Feature
Öncelik: High
Tahmini efor: 1 gün
Parent: QODR-0030 (Sprint 4 planı)
Bağımlılık: QODR-0031 (DB şeması)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 16):
Bir `ScanRun`'a ait veriyi (Project, Findings, RiskScore), format-bağımsız,
8 bölümlü bir ara modele dönüştüren saf bir servis:
- Executive Summary (proje adı, scan tarihi, genel risk skoru, gate
  sonucu — CTO/Yönetici için özet).
- Technical Health Score (risk skoru + faktör kırılımı + Legacy
  Obsolescence Index).
- Top Critical Findings (Critical/High severity, en fazla N adet).
- Quick Wins (düşük efor/yüksek etki — MVP yaklaşıklığı: Low/Medium
  severity + yüksek confidence bulgular).
- Risk Heatmap (kategori × severity kırılım tablosu — sayısal, görsel
  grafik değil).
- Technical Debt Register (Legacy kategorisindeki tüm bulgular).
- Remediation Plan (her Critical/High bulgu için `RemediationHint`
  listesi).
- Appendix Evidence (tüm bulguların tam listesi — rule id, dosya,
  satır, evidence type).

Mevcut durum:
- `Finding`/`RiskScore`/`ScanRun` DB'de mevcut (Sprint 3); bunları
  raporlanabilir bir modele dönüştüren kod yok.

Kapsam:
- `Reports/ReportContentModel.cs`: 8 bölümü temsil eden POCO/record'lar
  (`ExecutiveSummarySection, TechnicalHealthSection,
  CriticalFindingsSection, QuickWinsSection, RiskHeatmapSection,
  TechnicalDebtSection, RemediationPlanSection, EvidenceAppendixSection`).
- `Reports/ReportContentBuilder.cs`: `ScanRunId` alıp DB'den
  `ScanRun`+`Project`+`Findings`+`RiskScore` okuyup `ReportContentModel`
  üreten servis. Renderer'lardan (QODR-0033/0034) bağımsız, saf/test
  edilebilir.

Kapsam dışı:
- Gerçek dosya render'ı (Markdown/DOCX/PDF) — QODR-0033/0034.
- AI-üretilmiş anlatı metni (Sprint 6).

Kabul kriterleri:
1. Bir fixture `ScanRun` (bilinen Finding/RiskScore karışımıyla) verildiğinde,
   `ReportContentBuilder` 8 bölümün tamamını doğru içerikle doldurur.
2. Hiç `Finding`/`RiskScore` olmayan bir `ScanRun` için boş/güvenli
   (null-safe) bir model üretilir (exception fırlatmaz).
3. Top Critical Findings ve Quick Wins doğru filtreleme mantığını
   uygular (severity/confidence bazlı).

Doğrulama:
- `dotnet test` — sabit fixture veriyle (InMemory DB) birim testler.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç (2026-09-14)

Durum: VERIFIED

Yapılanlar:
- `Reports/ReportContentModel.cs`: 8 bölümün tamamı için record'lar
  (`ExecutiveSummarySection`, `TechnicalHealthSection`,
  `CriticalFindingsSection`, `QuickWinsSection`, `RiskHeatmapSection`,
  `TechnicalDebtSection`, `RemediationPlanSection`,
  `EvidenceAppendixSection`) + yardımcı tipler (`FindingSummary`,
  `RiskHeatmapCell`, `RemediationItem`, `EvidenceRow`).
- `Reports/ReportContentBuilder.cs`: `BuildAsync(db, scanRunId)` —
  `ScanRun`+`Project`+`Findings`+`RiskScore`'u tek sorguda (`Include`)
  okuyup 8 bölümü doldurur:
  - Top Critical Findings: Critical/High severity, en fazla 10, severity→
    confidence'a göre sıralı.
  - Quick Wins: (Low veya Medium severity) VE High confidence.
  - Risk Heatmap: `(Category, Severity)` gruplanmış sayım.
  - Technical Debt: yalnızca `Category=Legacy`.
  - Remediation Plan: Critical/High + `RemediationHint` dolu olanlar.
  - `RiskScore` yoksa (henüz hesaplanmamışsa) `GateResult="Pending"`
    döner (mevcut `Pass/Warn/Block` değerlerinden kasıtlı olarak ayrı
    tutuldu — "henüz skorlanmadı" ile "Pass" kararı arasındaki farkı
    korumak için).
- Testler: `ReportContentBuilderTests.cs` (3 test — tam veriyle 8
  bölümün de doğru doldurulduğu, veri yokken güvenli/boş model üretildiği,
  bilinmeyen `ScanRunId` için exception fırlatıldığı).

Kabul kriterleri:

| Kriter | Durum | Kanıt |
|---|---|---|
| Fixture `ScanRun` ile 8 bölüm doğru doldurulur | ✅ | `BuildAsync_WithFullData_PopulatesAllEightSections` |
| Veri yokken güvenli/boş model üretilir | ✅ | `BuildAsync_WithNoFindingsOrRiskScore_ReturnsSafeEmptyModel` |
| Top Critical Findings / Quick Wins doğru filtrelenir | ✅ | Aynı iki test içinde doğrulandı (severity/confidence bazlı) |

Test durumu: Api.Tests 58 → 61 (+3), Worker.Tests 53 (değişmedi). Toplam 114
test, tümü geçti (`dotnet test` — Passed: 114, Failed: 0).

Değişen dosyalar (code repo):
- `src/Qodrion.Api/Reports/ReportContentModel.cs` (yeni)
- `src/Qodrion.Api/Reports/ReportContentBuilder.cs` (yeni)
- `tests/Qodrion.Api.Tests/ReportContentBuilderTests.cs` (yeni)

Sonraki görev: QODR-0033 (Markdown + DOCX Renderer'ları).
