## QODR-0015 — NuGetDependencyAnalyzer

Tür: Feature
Öncelik: P0
Tahmini efor: 0.5-1 gün
Parent: QODR-0011 (Sprint 2 planı)
Bağımlılık: QODR-0012 (Analyzer contract)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Worker`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (kurallar `QD-DOTNET-DEP-001..002`, `QD-LEGACY-DEP-001`):
- `QD-DOTNET-DEP-001`: Outdated NuGet package (MVP'de "outdated" tanımı:
  proje dosyasında sabitlenmiş eski majör sürüm heuristiği — gerçek NuGet
  feed sorgusu roadmap'e bırakılır, bkz. QODR-0011 teknik not).
- `QD-DOTNET-DEP-002`: Vulnerable NuGet package (MVP'de yalnızca statik,
  küçük bir "bilinen kritik CVE'li paket/sürüm" listesiyle eşleştirme;
  kapsamlı değildir, ileride NVD/GitHub Advisory entegrasyonuna
  genişletilecek).
- `QD-LEGACY-DEP-001`: `packages.config` kullanımı devam ediyor;
  `PackageReference` formatına geçilmemiş.

Kapsam:
- `Analyzers/NuGetDependencyAnalyzer.cs`: `packages.config` (XML) ve
  `.csproj` içindeki `<PackageReference Include="..." Version="..." />`
  öğelerini parse eder.
- Paket envanteri (isim + sürüm) çıkarır.
- `packages.config` varsa `QD-LEGACY-DEP-001` finding'i üretir.
- Statik "bilinen riskli paket/sürüm" listesiyle eşleşen paketler için
  `QD-DOTNET-DEP-002` (Critical) üretir; liste kod içinde küçük ve
  genişletilebilir tutulur (örn. 5-10 iyi bilinen örnek CVE'li sürüm).

Kapsam dışı:
- Canlı NuGet/NVD API sorgusu (ağ bağımlılığı, MVP'de yok).
- Transitive dependency analizi (yalnızca doğrudan referanslar).

Kabul kriterleri:
1. `packages.config` içeren fixture'da envanter + `QD-LEGACY-DEP-001`
   doğru üretilir.
2. `PackageReference` içeren modern `.csproj` fixture'ında
   `QD-LEGACY-DEP-001` üretilmez.
3. Statik riskli-paket listesindeki bir örnek sürümle eşleşen fixture'da
   `QD-DOTNET-DEP-002` üretilir.

Doğrulama:
- `dotnet test` — fixture proje dosyalarıyla.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
