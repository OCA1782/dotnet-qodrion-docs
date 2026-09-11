## QODR-0012 — Analyzer Adapter Contract + Canonical Finding Şeması + Rule Catalog

Tür: Task
Öncelik: P0 (temel altyapı — diğer tüm analyzer görevleri buna bağımlı)
Tahmini efor: 0.5-1 gün
Parent: QODR-0011 (Sprint 2 planı)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Worker`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 6, 8):
- `IAnalyzer` sözleşmesi: `Name`, `Version`, `CanAnalyze(ProjectFingerprint)`,
  `AnalyzeAsync(AnalyzerContext, CancellationToken)`.
- Canonical `Finding` şeması (DB'ye yazılmayacak, ama data-shape olarak
  netleşecek — Sprint 3'te DB'ye taşınacak): `finding_id, rule_id, title,
  category, severity, confidence, file_path, line_start, line_end,
  evidence_type, evidence_hash, analyzer_name, analyzer_version,
  remediation_hint`.
- Rule Catalog verisi: en az 20 P0 kural (Architecture 5, Security 5,
  Config/Dependency 5, Legacy 5) + kategori/severity eşlemesi, statik bir
  veri kaynağı olarak (kod içi sabit liste veya JSON) tanımlanır.

Mevcut durum:
- `Qodrion.Worker` yalnızca `ProjectFingerprintScanner` (QODR-0008)
  içeriyor; analyzer sözleşmesi/kural kataloğu yok.

Kapsam:
- `Analyzers/IAnalyzer.cs`, `Analyzers/AnalyzerContext.cs` (proje kök
  dizini, fingerprint, ignore rules).
- `Analyzers/Finding.cs`, `Analyzers/Severity.cs`, `Analyzers/Confidence.cs`
  (veya benzeri basit enum/record'lar).
- `RuleCatalog/RuleCatalog.cs`: rule id → (category, severity, title)
  statik sözlük/liste (v6.1 bölüm 8 tablosundaki ID aralıklarına göre:
  `QD-DOTNET-ARCH-001..005`, `QD-DOTNET-SEC-001..005`,
  `QD-DOTNET-CONFIG-001..003` + `QD-DOTNET-DEP-001..002`,
  `QD-LEGACY-EOL-001..002`, `QD-LEGACY-DEP-001`,
  `QD-LEGACY-PATTERN-001..002`).

Kapsam dışı:
- Gerçek analyzer implementasyonları (ayrı görevler: 0013-0019).
- DB persistence (Sprint 3).

Kabul kriterleri:
1. `IAnalyzer` sözleşmesi derlenir ve en az bir sahte (fake/no-op)
   implementasyonla test edilir.
2. Rule Catalog'da en az 20 kural tanımlı, her biri kategori+severity
   içeriyor.
3. `Finding` record'u, v6.1 canonical şemasındaki alanları eksiksiz
   içeriyor.

Doğrulama:
- `dotnet build`
- `dotnet test` (sözleşme + rule catalog için temel testler)

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
