## QODR-0121 — Eksik 9 Kural: Maintainability + CI/CD + Test Analyzer Genişletmesi

Tür: Feature (net-new, orta boy)
Öncelik: Medium
Tahmini efor: ~1 gün
Kaynak: QODR-0118 planının 3. alt görevi — v6.1 PRD kapsam boşluğu
araştırmasında tespit edildi (2026-09-23).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Worker/Analyzers/`,
  `src/Qodrion.Worker/Common/`, `src/Qodrion.Worker/Orchestration/`,
  `src/Qodrion.Api/PolicyLite/BuiltInRuleCatalog.cs`,
  `src/Qodrion.Api/Scans/Dtos.cs`, `src/Qodrion.Api/Messaging/ScanResultConsumer.cs`)
- Docs: `C:/PROJECTS/docs/qodrion`

### Bağlam

`BuiltInRuleCatalog.All`'da (ve dolayısıyla hiçbir analyzer'da) hiç
tanımlı olmayan 9 kural: `QD-DOTNET-QUAL-001..005` (Maintainability —
5 kural), `QD-CICD-001/002` (2 kural), `QD-DOTNET-TEST-003/004` (2
kural). SEC-002-005'in aksine bu 9'u daha önce hiçbir görevde takip
edilen bir boşluk olarak işaretlenmemişti.

### Tasarım kararları

- **Yeni `MaintainabilityAnalyzer`** (file-local, `.cs` dosyaları,
  syntax-tree tabanlı — mevcut `RoslynArchitectureAnalyzer`/
  `SecurityAnalyzer` ile aynı teknik karar: semantic model değil,
  yalnızca `CSharpSyntaxTree.ParseText`):
  - `QD-DOTNET-QUAL-001` — Yüksek cyclomatic complexity (bir method
    içindeki karar noktası sayısı — if/else if/for/foreach/while/case/
    &&/||/catch — eşik: >10).
  - `QD-DOTNET-QUAL-002` — Uzun method (gövde >75 satır).
  - `QD-DOTNET-QUAL-003` — Tamamen boş catch bloğu (yalnızca yorum/
    boşluk).
  - `QD-DOTNET-QUAL-004` — Catch bloğu ne loglama (bir `Log*` çağrısı
    içeren invocation) ne rethrow (`throw;`) yapıyor (QUAL-003'ün
    tersine, gövde BOŞ DEĞİL ama sessizce yutuyor — iki kural birbirini
    dışlar, aynı satır iki kez işaretlenmez).
  - `QD-DOTNET-QUAL-005` — Blocking async (`.Result`, `.Wait()`,
    `.GetAwaiter().GetResult()` çağrısı).
  - ChangedFiles (QODR-0117 incremental scan) ile filtrelenebilir —
    tamamen file-local.
- **Yeni `Common/CiConfigFileHelper.cs`** — CI config dosyalarını
  (`.github/workflows/*.yml|*.yaml`, `.gitlab-ci.yml`,
  `azure-pipelines.yml`) bulan ve içeriklerinde bir anahtar kelime
  kümesi arayan paylaşılan yardımcı (regex/basit metin arama —
  gerçek bir YAML parser değil, mevcut hafif-taramalı desenle tutarlı).
- **Yeni `CiCdAnalyzer`** (whole-project — CI dosyaları proje genelinde
  tek bir "var mı/yok mu" sorusu, dosya bazında anlamlı değil):
  - `QD-CICD-001` — Hiçbir CI dosyası secret-scan anahtar kelimesi
    (gitleaks/trufflehog/secret-scan/detect-secrets) içermiyor.
  - `QD-CICD-002` — Hiçbir CI dosyası dependency-scan anahtar kelimesi
    (dependabot/dependency-check/snyk/trivy/"list package --vulnerable")
    içermiyor.
  - Hiç CI dosyası yoksa hiçbir şey işaretlenmez (bu, "CI yok" ayrı bir
    kural değil — PRD'nin kendi çerçevesi "CI var ama adım eksik").
- **`TestDiscoveryAnalyzer`e eklenen 2 kural** (mevcut whole-project
  yapısına, ayrı bir analyzer açmak yerine doğal uzantı):
  - `QD-DOTNET-TEST-003` — En az bir test projesi var ama hiçbiri
    integration-test gibi görünmüyor (ad/yol "Integration" içermiyor).
    Hiç test projesi yoksa zaten TEST-001 kapsıyor, çakışma önlenir.
  - `QD-DOTNET-TEST-004` — CI dosyaları var ama hiçbiri test çalıştırma
    anahtar kelimesi ("dotnet test", "vstest") içermiyor
    (`CiConfigFileHelper` paylaşılır).
- **`ScanOrchestrator.DefaultAnalyzers`**: 8 → 10 analyzer.
- **`Api/Scans/Dtos.cs`'in `KnownAnalyzerNames.All`**: Worker'ın yeni
  analyzer isimleriyle senkronize edilir (QODR-0115 deseni).
- **`ScanResultConsumer.cs`'in `IncrementalCapableAnalyzerNames`**
  (QODR-0117): `MaintainabilityAnalyzer` eklenir (file-local); `CiCdAnalyzer`
  eklenmez (whole-project, `TestDiscoveryAnalyzer`/`NuGetDependencyAnalyzer`
  gibi her zaman taze).
- **`BuiltInRuleCatalog.All`**: 26 → 35 kural (9 yeni satır).

Kapsam dışı:
- Gerçek bir YAML parser (basit metin/regex taraması yeterli, mevcut
  desenle tutarlı).
- Semantic-model tabanlı gerçek cyclomatic complexity hesaplaması
  (Roslyn `SemanticModel`/`ControlFlowGraph` API'si) — syntax-tree
  tabanlı basit karar-noktası sayımı yeterli (mevcut analyzer'ların
  teknik kararıyla tutarlı, QODR-0011/0017).

Kabul kriterleri:
1. `BuiltInRuleCatalog.All` 35 kural içeriyor, hiçbiri tekrar etmiyor.
2. Her 9 yeni kural, en az bir sentetik test projesinde gerçekten bir
   analyzer tarafından üretiliyor (unit test).
3. `EnabledAnalyzers`/`available-analyzers` (QODR-0115) yeni 2 analyzer'ı
   (`MaintainabilityAnalyzer`, `CiCdAnalyzer`) doğru şekilde listeliyor.
4. Incremental scan (QODR-0117): `MaintainabilityAnalyzer` file-local
   filtrelemeye tabi, `CiCdAnalyzer` değil.

Doğrulama:
- `dotnet test` — yeni testler + mevcut testler (özellikle
  `BuiltInRuleCatalogTests`, `RuleCatalogTests`) regresyonsuz.
- `podman compose build web` — type-check temiz (yeni analyzer isimleri
  frontend'de statik bir liste değil, API'den geliyor — değişiklik
  gerekmeyebilir).
- Gerçek Podman stack: sentetik bir proje (kötü kod + CI dosyası
  eksik/yetersiz) taranıp 9 yeni kuralın hepsinin gerçekten üretildiği
  canlı doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Sonuç

Kapsamdaki tüm maddeler uygulandı:

- `Common/CiConfigFileHelper.cs` (yeni) — CI config dosyası bulma +
  anahtar kelime taraması, `CiCdAnalyzer` ve `TestDiscoveryAnalyzer`
  tarafından paylaşılıyor.
- `Analyzers/MaintainabilityAnalyzer.cs` (yeni) — QUAL-001..005, file-local,
  ChangedFiles (QODR-0117) ile filtrelenebilir.
- `Analyzers/CiCdAnalyzer.cs` (yeni) — CICD-001/002, whole-project.
- `TestDiscoveryAnalyzer.cs`'e TEST-003/004 eklendi.
- `ScanOrchestrator.DefaultAnalyzers`: 8 → 10 analyzer.
- `Api/Scans/Dtos.cs`'in `KnownAnalyzerNames.All`'ı senkronize edildi.
- `ScanResultConsumer.cs`'in `IncrementalCapableAnalyzerNames`'ına
  `MaintainabilityAnalyzer` eklendi (`CiCdAnalyzer` bilerek hariç).
- `BuiltInRuleCatalog.All`: 26 → 35 kural.

Kabul kriterleri doğrulaması:
1. ✅ `BuiltInRuleCatalog.All` 35 kural içeriyor, tekrar yok —
   `BuiltInRuleCatalogTests` güncellendi ve geçti.
2. ✅ 9 kuraldan 8'i hem unit testle hem CANLI Podman'da (tek bir
   sentetik "kötü kod" projesi taranarak) gerçekten üretildiği
   doğrulandı: `QD-CICD-001/002`, `QD-DOTNET-QUAL-001/003/004/005`,
   `QD-DOTNET-TEST-003/004`. `QD-DOTNET-QUAL-002` (long method) canlı
   test dosyasında tetiklenmedi (80+ satırlık method yoktu) ama unit
   testle deterministik olarak doğrulandı.
3. ✅ `available-analyzers` artık `MaintainabilityAnalyzer`/`CiCdAnalyzer`'ı
   listeliyor (`KnownAnalyzerNames.All` güncellendi).
4. ✅ `MaintainabilityAnalyzer` `ChangedFiles`'a göre filtreleniyor
   (unit testle doğrulandı); `CiCdAnalyzer` filtrelenmez (kasıtlı).

Not: Mevcut (bu görevden önce provision edilmiş) tenant'ların zaten
seed edilmiş "Qodrion Built-in" policy pack'i (26 kural) otomatik
olarak 9 yeni kuralı içermeyecek — `PolicyPackSeeder` yalnızca
first-admin-setup anında çalışıyor, geriye dönük backfill yok (SEC-002-005
gap'inin QODR-0085'te kapatılmasıyla aynı, önceden var olan davranış).
Bu, YENİ bulguların üretilmesini ETKİLEMEZ (Policy Lite yalnızca
"disabled" kuralları filtreler, "tabloda hiç yok" kuralları filtrelemez)
— yalnızca Policy Lite ekranındaki "Aktif Pack Kuralları" listesinde bu
9 kural, eski tenant'lar için görünmez. Yeni tenant'lar (first-admin-setup
sonrası) tüm 35 kuralı görür.

Testler:
- `dotnet test tests/Qodrion.Worker.Tests` → 121/121 geçti (16 yeni test:
  `MaintainabilityAnalyzerTests` (8), `CiCdAnalyzerTests` (4),
  `TestDiscoveryAnalyzerTests`e 4 yeni).
- `dotnet test tests/Qodrion.Api.Tests` → 335/335 geçti (`BuiltInRuleCatalogTests`
  güncellendi, regresyon yok).
- Canlı Podman: sentetik bir "kötü kod" projesi (yüksek complexity +
  boş/sessiz catch + blocking async + tek unit-test projesi + test/tarama
  adımı olmayan CI workflow dosyası) taranıp 8/9 yeni kuralın gerçekten
  üretildiği doğrulandı.

Durum: Tamamlandı (2026-09-24).
