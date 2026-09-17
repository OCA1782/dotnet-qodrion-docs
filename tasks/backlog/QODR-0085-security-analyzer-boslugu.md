## QODR-0085 — Security Analyzer Boşluğu (`QD-DOTNET-SEC-002..005`)

Tür: Feature
Öncelik: Medium
Tahmini efor: 1 gün
Parent: QODR-0084 (Sprint 15 planı)
Bağımlılık: Sprint 2 (Analyzer altyapısı, QODR-0011/0017)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Worker/Analyzers/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
`BuiltInRuleCatalog`'da (`src/Qodrion.Api/PolicyLite/BuiltInRuleCatalog.cs`)
tanımlı 5 Security kuralından yalnızca `QD-DOTNET-SEC-001`
(`GitleaksSecretScanner`) fiilen bir analyzer tarafından üretiliyor.
Kalan 4 kural katalogda var ama hiçbir zaman bir analyzer'a
bağlanmamış — Sprint 2 planlamasında (QODR-0011) bilinçli olarak
daraltılan 20 kural setine dahil edilmemiş, bu boşluk QODR-0055'in
gerçek repo doğrulamasında ampirik olarak ortaya çıkana kadar fark
edilmemişti (bkz. `architecture/qodr-0059-mvp-cikis-kriterleri-kontrol-listesi.md`
bölüm 2). Bu görev, eksik 4 kuralı üretecek yeni bir analyzer ekliyor.

Mevcut durum:
- `RoslynArchitectureAnalyzer.cs` (QODR-0011/0017), `CSharpSyntaxTree.
  ParseText` ile syntax-tree seviyesinde, isim/tip deseni tabanlı
  heuristik tespit için kurulmuş, doğrudan uygulanabilir bir emsal.
  Gerçek semantic analiz (MSBuildWorkspace) kullanılmıyor — false
  positive/negative payı bilinçli olarak kabul ediliyor.
- Güvenlik ile ilgili diğer analyzer'lar farklı katmanları hedefliyor:
  `GitleaksSecretScanner` (regex tabanlı, secret tespiti),
  `ConfigSecurityAnalyzer` (XML/JSON config dosyaları, `QD-DOTNET-CONFIG-00X`).
  Bu görevdeki 4 kural, C# kaynak kodunu (Roslyn syntax-tree) hedefliyor
  — `RoslynArchitectureAnalyzer`'a en yakın emsal.

Kapsam:
- **Yeni analyzer**: `Analyzers/SecurityAnalyzer.cs` (`IAnalyzer`),
  `RoslynArchitectureAnalyzer` ile aynı desen (`CSharpSyntaxTree.
  ParseText`, `.cs` dosyaları üzerinde syntax-tree walk, syntax-only
  heuristik — gerçek semantic model kullanılmaz).
- **`QD-DOTNET-SEC-002`** (High, "Public endpoint üzerinde auth
  attribute eksikliği"): `ControllerBase`/`Controller`'dan türeyen
  sınıfları bulur; `[Authorize]` attribute'u ne sınıfta ne de
  action metodunda varsa VE `[AllowAnonymous]` da yoksa flag'ler
  (isim tabanlı attribute eşleştirme — `using` çözümlemesi yapılmaz,
  `RoslynArchitectureAnalyzer`'daki isim tabanlı desenle tutarlı).
- **`QD-DOTNET-SEC-003`** (High, "Dangerous CORS policy"):
  `.AllowAnyOrigin()` ile `.AllowCredentials()` aynı method-chain
  invocation dizisinde birlikte kullanılıyorsa flag'ler (bilinen
  tehlikeli ASP.NET Core CORS yanlış yapılandırması).
- **`QD-DOTNET-SEC-004`** (High, "Weak crypto/hash kullanımı"):
  `MD5`/`SHA1`/`DES`/`TripleDES`/`RC2` tip adlarının `.Create()`
  static çağrısı veya `new XxxCryptoServiceProvider()` biçiminde
  kullanımını isim tabanlı tespit eder.
- **`QD-DOTNET-SEC-005`** (Critical, "SQL injection riski"):
  `SqlCommand`/`ExecuteSqlRaw`/`FromSqlRaw` gibi API'lere geçirilen
  argümanın bir string birleştirme (`+` operatörlü `BinaryExpressionSyntax`)
  veya interpolated string (`InterpolatedStringExpressionSyntax`)
  olduğu durumları tespit eder (parametreli sorgu yerine dinamik
  birleştirme heuristiği).
- Her bulgu, mevcut `Finding` kaydı deseniyle (`RuleId`, `Category
  = Security`, `Severity`, `Confidence = Medium` — heuristik olduğu
  için `High` değil, `RoslynArchitectureAnalyzer`'ın bazı kurallarıyla
  tutarlı, ilgili `FilePath`/`LineStart`) oluşturulur.
- `ScanOrchestrator`'a yeni analyzer kaydı eklenir (mevcut analyzer
  listesi deseniyle tutarlı).

Kapsam dışı:
- Gerçek semantic analiz (tip çözümlemesi, gerçek `[Authorize]`
  attribute'unun ait olduğu namespace'in doğrulanması vb.) — bilinçli
  syntax-only sınırlama, `RoslynArchitectureAnalyzer` ile tutarlı.
- `BuiltInRuleCatalog`'daki mevcut 5 kuralın kendisinin değiştirilmesi
  (yalnızca eksik analyzer bağlantısı ekleniyor).
- Başka herhangi bir yeni Security kuralı (yalnızca mevcut katalogdaki
  4 boşluk dolduruluyor).

Kabul kriterleri:
1. `[Authorize]`/`[AllowAnonymous]` içermeyen bir controller action'ı
   için `QD-DOTNET-SEC-002` üretilir; `[Authorize]` içeren bir controller
   için üretilmez (fixture testleri).
2. `.AllowAnyOrigin().AllowCredentials()` içeren bir CORS policy
   kaydı için `QD-DOTNET-SEC-003` üretilir; yalnızca `.AllowAnyOrigin()`
   (credentials olmadan) için üretilmez.
3. `MD5.Create()`/`new SHA1CryptoServiceProvider()` kullanımı için
   `QD-DOTNET-SEC-004` üretilir; `SHA256.Create()` için üretilmez.
4. String birleştirmeyle oluşturulmuş bir `SqlCommand` için
   `QD-DOTNET-SEC-005` üretilir; parametreli bir `SqlCommand`
   (`@param` + `Parameters.Add`) için üretilmez.
5. Gerçek repo doğrulaması (QODR-0055'in altyapısını kullanarak):
   fiilen üretilen benzersiz `RuleId` sayısı 22'den 26'ya çıkar (30
   hâlâ ulaşılmaz — `BuiltInRuleCatalog`'daki toplam 30 kuraldan
   Sprint 2'nin bilinçli olarak analyzer'a bağlamadığı diğerleri
   ayrı bir konu).

Doğrulama:
- `dotnet test` — `SecurityAnalyzerTests.cs` (yeni dosya, fixture
  tabanlı, `Directory.CreateTempSubdirectory` deseni — Sprint 2
  analyzer testleriyle tutarlı); mevcut testler regresyonsuz geçer.
- Gerçek Podman stack: fixture bir proje üzerinde gerçek bir scan
  tetiklenir, 4 yeni `RuleId`'nin bulgularda göründüğü doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
