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
