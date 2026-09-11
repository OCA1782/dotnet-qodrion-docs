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

---

## Sonuç (2026-09-11)

Durum: **VERIFIED**

### Oluşturulanlar
- `Microsoft.CodeAnalysis.CSharp` (Roslyn) 5.9.0 eklendi (yalnızca
  `CSharpSyntaxTree.ParseText` kullanılıyor — `MSBuildWorkspace` yok,
  planlandığı gibi).
- `Analyzers/RoslynArchitectureAnalyzer.cs`:
  - **ARCH-001**: `*Controller` sınıfında bir method'da 3+ `if` veya
    herhangi bir döngü (`for`/`foreach`/`while`) → "business logic" heuristiği.
  - **ARCH-002**: `*Controller` sınıfında alan/değişken tipi veya `new`
    ifadesi "Repository" içeriyorsa.
  - **ARCH-003**: Namespace/path'i "Application" içeren dosyada
    `Repository`/`Context`/`Client` ile biten tiplerin `new` ile
    örneklenmesi.
  - **ARCH-004**: Namespace/path'i "Domain" içeren dosyada
    `Microsoft.EntityFrameworkCore` veya "Infrastructure" içeren
    `using` direktifi.
  - **ARCH-005**: `.csproj` `ProjectReference` graph'ında DFS tabanlı
    circular reference tespiti (Roslyn değil, proje dosyası analizi —
    planda öngörüldüğü gibi aynı analyzer içinde).

### Doğrulama sonuçları
| Kriter | Durum | Kanıt |
|---|---|---|
| 1. Controller→Repository fixture'da ARCH-002 | ✅ VERIFIED | `ControllerWithRepositoryField_ProducesArch002` |
| 2. Domain+EFCore fixture'da ARCH-004 | ✅ VERIFIED | `DomainLayer_WithEfCoreUsing_ProducesArch004` |
| 3. İki `.csproj`'un birbirine referans verdiği fixture'da ARCH-005 | ✅ VERIFIED | `CircularProjectReference_ProducesArch005` |
| 4. Temiz (servis'e delege eden) controller'da hiçbir ARCH-* finding'i yok | ✅ VERIFIED | `CleanController_DelegatingToService_ProducesNoArchFindings` |
| Ek: ARCH-001 (business logic) ve ARCH-003 (Application→Infra) | ✅ VERIFIED | 2 ek test |

Tüm 6 test ilk çalıştırmada geçti — bu analyzer'ın planlanan karmaşıklığına
rağmen hiç hata bulunmadı.

### Bilinen sınır (kasıtlı, plan dosyasında zaten belirtilmişti)
Heuristik, syntax-tree seviyesindedir; tip çözümlemesi (semantic model)
yapılmaz. Bu nedenle örneğin bir `Repository` arayüzü (interface) enjekte
edilip somut implementasyonu başka bir projede olan durumlarda false
negative oluşabilir. Derin semantic analiz Faz 2/Windows Agent kapsamına
bırakılmıştır (bilinçli MVP kararı).

### Test özeti (kümülatif)
`dotnet test` (tüm solution) → **57 Passed**, 0 Failed (15 Api + 42 Worker).

### Sonraki görev
QODR-0018 (DockerfileAnalyzer, P1) veya QODR-0019 (TestDiscoveryAnalyzer,
P1) — P0 analyzer'ların tamamı (5/5) artık tamamlandı.
