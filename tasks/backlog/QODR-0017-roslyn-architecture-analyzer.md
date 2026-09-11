## QODR-0017 — RoslynArchitectureAnalyzer

Tür: Feature
Öncelik: P0
Tahmini efor: 1-1.5 gün (en karmaşık analyzer — Roslyn'e bağımlı)
Parent: QODR-0011 (Sprint 2 planı)
Bağımlılık: QODR-0012 (Analyzer contract)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Worker`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (kurallar `QD-DOTNET-ARCH-001..005`):
- 001: Controller içinde business logic tespiti.
- 002: Controller'dan Repository doğrudan çağrısı.
- 003: Application → Infrastructure concrete class bağımlılığı.
- 004: Domain katmanında EF/Core veya Infrastructure bağımlılığı.
- 005: Circular project reference.

Kapsam:
- `Microsoft.CodeAnalysis.CSharp` (Roslyn) NuGet paketi eklenir.
- **Teknik karar (QODR-0011'de önceden alındı)**: `MSBuildWorkspace`
  kullanılmaz; yalnızca `CSharpSyntaxTree.ParseText` ile syntax-tree
  seviyesinde, isim/tip deseni tabanlı (heuristik) tespit yapılır — tam
  semantic model/derleme gerektirmez.
- Katman tespiti dosya/namespace adı konvansiyonuna dayanır (örn.
  `*Controller.cs`, `*Repository.cs`, `Domain/`, `Infrastructure/`
  klasör/namespace adları) — v6.1'in kendi ayrımıyla tutarlı ("tip
  çözümlemesi gerektirmeyen kurallar Syntax Tree ile çalışır").
- 005 (circular reference) için `.csproj`'lardaki
  `<ProjectReference>` graph'ı basit bir DFS ile döngü kontrolüne tabi
  tutulur (bu Roslyn değil, proje dosyası analizidir ama aynı analyzer
  içinde ele alınabilir).

Kapsam dışı:
- Tam semantic/type-aware analiz (değişken tipi çözümleme, gerçek DI
  graph analizi) — Faz 2/Windows Agent kapsamına bırakılır.
- Cross-solution analiz (yalnızca verilen proje kökü).

Kabul kriterleri:
1. Controller sınıfı içinde repository/DbContext çağrısı yapan fixture'da
   `QD-DOTNET-ARCH-002` üretilir.
2. Domain namespace'inde EF Core using'i olan fixture'da
   `QD-DOTNET-ARCH-004` üretilir.
3. Birbirine referans veren 2 fixture `.csproj`'da
   `QD-DOTNET-ARCH-005` (circular reference) üretilir.
4. Katman ihlali içermeyen "temiz" fixture'da hiçbir ARCH-* finding'i
   üretilmez (false-positive kontrolü).

Doğrulama:
- `dotnet test` — fixture C# dosyaları ve proje referans grafiği ile.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
