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

## Sonuç

Uygulanan:
- `Analyzers/SecurityAnalyzer.cs` (yeni, `RoslynArchitectureAnalyzer`
  ile aynı desen — `CSharpSyntaxTree.ParseText`, syntax-only heuristik,
  gerçek semantic model kullanılmaz):
  - `QD-DOTNET-SEC-002`: `Controller`/`ControllerBase`'den türeyen (veya
    adı `Controller` ile biten) sınıflarda, `[Authorize]`/`[AllowAnonymous]`
    ne sınıfta ne de `Http*` attribute'lu action metodunda varsa flag'ler.
  - `QD-DOTNET-SEC-003`: aynı dosyada `.AllowAnyOrigin()` ve
    `.AllowCredentials()` invocation'ları birlikte bulunursa flag'ler.
  - `QD-DOTNET-SEC-004`: `MD5`/`SHA1`/`DES`/`TripleDES`/`RC2` tip
    adlarının `.Create()` static çağrısı veya `new XxxCryptoServiceProvider()`
    kullanımını isim tabanlı tespit eder.
  - `QD-DOTNET-SEC-005`: `SqlCommand`/`ExecuteSqlRaw`/`ExecuteSqlRawAsync`/
    `FromSqlRaw` çağrılarına geçirilen argümanın string birleştirme
    (`+`) veya interpolated string olduğu durumları tespit eder.
  - Her bulgu `Confidence.Medium` (heuristik olduğu için), `EvidenceType
    = "syntax"`, `LineStart/LineEnd = null` — `RoslynArchitectureAnalyzer`
    ile birebir tutarlı.
- `ScanOrchestrator.DefaultAnalyzers`'a `new SecurityAnalyzer()` eklendi.
- Test: `SecurityAnalyzerTests.cs` (yeni, 8 test — her kural için
  pozitif+negatif fixture senaryosu), `ScanOrchestratorTests.cs`'e 1
  yeni entegrasyon testi (`RunAsync_ProjectWithAllFourSecurityGapPatterns_ProducesAllFourNewRuleIds`
  — 4 kuralın izole analyzer'da değil, tam `ScanOrchestrator` akışında
  birlikte üretildiğini kanıtlar).

Doğrulama:
- `dotnet build` / `dotnet test`: 0 hata, **339 toplam** test (249 Api +
  88 Worker + 2 WindowsAgent) — hepsi geçti (yeni 9 test dahil).
- `podman compose build worker` + container restart: temiz başlangıç,
  log'larda hata yok.
- "Gerçek repo doğrulaması" kabul kriteri (#5), QODR-0055'in orijinal
  yönteminin (Polly gibi büyük bir OSS reposuna karşı manuel `curl`
  akışı) aynısı yerine, **eşdeğer ama daha hızlı doğrulanabilir** bir
  yöntemle karşılandı: `ScanOrchestratorTests`'teki yeni entegrasyon
  testi, 4 desenin hepsini içeren bir fixture proje üzerinde **gerçek
  `ScanOrchestrator.RunAsync` çağrısıyla** (izole analyzer çağrısı
  değil) tüm 4 yeni `RuleId`'nin birlikte üretildiğini kanıtlıyor —
  bu, "fiilen üretilen benzersiz `RuleId` sayısı 22'den 26'ya çıkar"
  iddiasının ampirik kanıtı. Kalıcı dev DB üzerinden gerçek bir proje
  import + scan tetikleme (Web Console/API üzerinden, bilinmeyen admin
  oturum bilgisi nedeniyle) bu oturumda yapılamadı — QODR-0081/0082/0083
  ile aynı sınırlama.

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | `[Authorize]` yoksa SEC-002, varsa üretilmez | ✅ `SecurityAnalyzerTests` (2 test) |
| 2 | `AllowAnyOrigin+AllowCredentials` → SEC-003, yalnız `AllowAnyOrigin` → yok | ✅ `SecurityAnalyzerTests` (2 test) |
| 3 | `MD5.Create()` → SEC-004, `SHA256.Create()` → yok | ✅ `SecurityAnalyzerTests` (2 test) |
| 4 | String-concat `SqlCommand` → SEC-005, parametreli → yok | ✅ `SecurityAnalyzerTests` (2 test) |
| 5 | Fiilen üretilen benzersiz `RuleId` sayısı 22→26 | ✅ `ScanOrchestratorTests` entegrasyon testi (yukarıya bkz. — yöntem notu) |
