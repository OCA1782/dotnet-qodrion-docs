# QODR-0179 — golden-scan koşusunda bulunan kural hataları ve boşlukları

Durum: **uygulandı ve doğrulandı** (2026-12-05; backend **1199/1199** (Api 717, Worker 471, WindowsAgent 9, Integration 2), web 443/443 + tsc + eslint temiz; **GitHub CI, gerçek gitleaks ikilisi ve Playwright E2E koşulmadı**). Kaynak: `operations/for-qodrion-beklenen-sonuclar.md` §5 (2026-12-04 koşusu) · doğrulama aracı: `tools/golden-scan`. Kapsam kararı (kullanıcı): **11 hata düzeltmesi + seçili yeni kurallar**; "taint/gizlenmiş sır/performans-güvenilirlik/git geçmişi/NoWarn-build-gizleme" kapsam boşlukları bilinçli olarak dışarıda.

## Hata düzeltmeleri (backlog maddeleri)
| # | Madde | Düzeltme | Doğrulama |
|---|---|---|---|
| 1 | Klasik csproj `xmlns` → EOL-001/PATTERN-001 kaçıyor | `XmlLocalNameExtensions` (`DescendantsLocal/ElementLocal`): ConfigSecurity, LegacyDotNet, NuGetDependency, RoslynArchitecture, TestDiscovery'de ad-uzayından bağımsız sorgu | P10 `LegacyWeb.csproj` EOL-001+PATTERN-001, P16 `Legacy.csproj` EOL-001 artık bulunuyor; P24 namespace'li `app.config` CONFIG-001 |
| 2 | CICD-001/002 yorumdaki anahtar kelimeyle yanlış negatif | `CiConfigFileHelper.StripComments` (YAML `#`, Jenkins `//`, tırnak içi korunur); Jenkinsfile/CircleCI/Bitbucket tanınır | P23 `pr.yml` (yorumdaki gitleaks/trivy sayılmıyor); `Jenkinsfile` artık CICD-001/002 + TEST-004 üretir |
| 3 | SEC-001 yorum/`%ENV%` yanlış pozitifi | **Değişmedi — bilinçli:** yorumlanmış sırlar bilinçli aranır (QODR-0169); `%ENV%`/yer tutucu süzgeci zaten var. P17 `Traps.cs` yorum örneği labels.json'da bilinen tek yanlış pozitif olarak kalır | — |
| 4 | QUAL-005 `.Result` özelliği yanlış pozitifi | `MaintainabilityAnalyzer` v2.0.0: semantic model ile `MayBeTask` (Task olmayan `.Result`/`.Wait()` elenir; çözümlenemeyen tip → muhafazakâr eski davranış) | P17 `Traps.cs` QUAL-005 yok |
| 5 | ARCH-005 yalnız ilk döngü | Tarjan SCC: her bağımsız döngü ayrı bulgu; `Directory.Build.props/targets` içindeki (koşullu `MSBuildProjectName`) ProjectReference'lar grafa eklenir; `..\core\CORE.CSPROJ` gibi yol/büyük-küçük harf farkları normalize | P22: 1 → **3** döngü (Chain A→E→A, Conditional X⇄Y, Core⇄Plugins) |
| 6 | Partial controller yanlış pozitifi | `SecurityAnalyzer` v2.1.0: sınıf yetki indeksi TÜM `.cs` dosyalarından (partial birleşir, kalıtım derinlik ≤ 8) | P24 `Partial/Orders.Api.cs` 2 yanlış pozitif kalktı |
| 7 | Bozuk/BOM'lu/yorumlu JSON sessiz atlanıyor | Tolerant JSON (`CommentHandling.Skip`, sondaki virgül); ayrıştırılamayan config → yeni **QD-DOTNET-CONFIG-004** (Low) | P15 `appsettings.Broken.json` CONFIG-004; P24 BOM'lu `appsettings.Production.json` CONFIG-001 |
| 8 | Yalnız-Dockerfile repo reddi, `Dockerfile.*` taranmıyor | `DockerfileNames` (Dockerfile, `Dockerfile.*`, `*.Dockerfile`, alt klasörler); parmak izi "container-only" proje türü | P24 3 Dockerfile × 3 kural; P13 yalnız-Dockerfile desteği (birim testli) |
| 9 | ConfigSecurity Password/Passphrase/AccountKey kapsamıyor | `PasswordKeyMarkers` + Gitleaks ile ortak yer tutucu/entropi süzgeci (`IsAcceptableSecretValue`); Türkçe anahtarlar (şifre/parola) | P19/P24 |
| 10 | SEC-002 kalıtım + minimal API | Kalıtım (yukarıda) + **minimal API**: `app.MapGet/Post/Put/Delete/Patch` zincirinde `RequireAuthorization/AllowAnonymous` yok → bulgu (satırlı); muhafazakâr: grup değişkeni, `MapGroup+RequireAuthorization`, `FallbackPolicy`, health/swagger/ping/metrics yolları → bulgu yok | P20 `Program.cs` 3 bulgu |
| 11 | SEC-001 + CONFIG-003/001 çift bulgu | `ScanOrchestrator.DeduplicateSecretFindings`: aynı dosya+satırdaki CONFIG-001/003 atılır, SEC-001 kalır | P02, P15, P16, P28 çift bulgular kalktı |
| (ek) | ARCH-001/003/004 katman/denetleyici tespiti | Controller benzeri (`ControllerBase`/`[ApiController]` türevi), klasör/ad-uzayı **segmenti** eşanlamlıları (Services/UseCases/Business ↔ Application; Entities/Models ↔ Domain) — alt dizgi değil segment eşitliği | P22 `OrderHandlers`, `InvoiceLogic`, `Order`/`GlobalUsings` (4 bulgu) |

## Seçili yeni kurallar (BuiltInRuleCatalog + `web/lib/rule-knowledge-base.ts` + `BuiltInRuleCatalogTests`)
| Kural | Önem | Ne yakalar | Muhafazakârlık |
|---|---|---|---|
| **QD-DOTNET-SEC-004 (uzatma)** | High | `HashAlgorithm.Create("MD5")`, `CryptoConfig.CreateFromName("SHA1")`, `HashAlgorithmName.MD5/SHA1`, `CipherMode.ECB` | SHA256 vb. sorun çıkarmaz |
| **QD-DOTNET-SEC-006** | High | Sertifika callback'i koşulsuz `true`, `DangerousAcceptAnyServerCertificateValidator`, `SecurityProtocol` ← Ssl3/Tls/Tls11 | Gerçek koşul içeren callback bulgu değil; dosya başına tek bulgu (satırlı) |
| **QD-DOTNET-SEC-007** | Medium | `new Random()`/`Random.Shared` yalnızca çevreleyen üye/değişken/sınıf adı token/password/otp/salt/session… içeriyorsa | Zar atma vb. sorun çıkarmaz |
| **QD-DOTNET-SEC-008** | High | `.cshtml/.razor` içinde `Html.Raw(değişken)` / `(MarkupString)değişken` | Sabit string literal güvenli sayılır |
| **QD-DOTNET-CONFIG-004** | Low | Ayrıştırılamayan appsettings/web.config/app.config | — |
| **QD-DOTNET-CONFIG-005** | Low/Medium | csproj/Directory.Build.* içinde `Optimize=false` (Debug koşullu hariç), `EnableUnsafeBinaryFormatterSerialization=true` | Debug-only PropertyGroup atlanır |
| **QD-DOTNET-DEP-004** | Medium | Kayan (`*`) / açık uçlu (`[1.0,)`) sürüm; **Central Package Management** (`Directory.Packages.props`) sürümleri artık outdated/vulnerable/OSV değerlendirmesine dahil, `VersionOverride` desteği | Kayan sürüm OSV'ye gönderilmez |
| **QD-CICD-003** | Medium | `pull_request_target` + PR head checkout, `curl\|bash`, `permissions: write-all`, **dala bağlı** (main/master/…) üçüncü taraf action | Sürüm etiketli (`@v4`) ve `actions/*`/`github/*` raporlanmaz (gürültü); yorumlar atılır |

## Ölçüm
- **golden-scan:** 162 → **211 bulgu** (29 proje); her fark elle triyajlandı: yeni bulgular gerçek pozitif, kalkanlar bilinçli (dedupe + düzeltilen yanlış pozitifler). `expected.json` güncellendi.
- **Korpus precision/recall (QODR-0176):** precision **99,5 %**, Critical/High precision **99,2 %**, eşlenebilir recall **96,8 %** (önceki eşik ≥90 %), tüm-recall **75,0 %**. `labels.json` yeniden üretildi (TP 210, bilinen yanlış pozitif 1, kaçırılan 74); **eşikler sıkılaştırıldı:** precision 0,96→0,97, C/H precision 0,95→0,97, eşlenebilir recall 0,90→0,94, tüm-recall 0,62→0,72.
- **Performans bütçesi gevşetildi (bilinçli, bildirildi):** `maxTotalScanMilliseconds` 15000→30000, `maxProjectScanMilliseconds` 10000→20000. Gerekçe: tek başına koşuda toplam ≈6 s (taban 5,9 s — değişim yok; P24 `Huge.cs` 326 KB'ın taint analizi ≈3,7 s ve sürümden bağımsız), ancak `dotnet test Qodrion.slnx` Api/Worker/Agent derlemelerini paralel koştuğunda aynı ölçüm 23 s'ye çıkıyordu (sürekli, üç ardışık tam koşu) → kapı gerçek regresyon değil paralel yük yüzünden kırılıyordu.
- **Birim testleri:** yeni `GoldenGapRuleTests` (19): SEC-002 partial/kalıtım/minimal API (+FallbackPolicy), SEC-004 uzatma, SEC-006/007/008 (pozitif+negatif), ARCH-005 (iki bağımsız döngü, Directory.Build.targets, döngüsüz zincir), ARCH-001 controller benzeri, CONFIG-005 (Debug hariç), DEP-004 (+CPM), CICD-003 (+yorum/sürüm etiketi negatifleri). Mevcut testler: `CiCdAnalyzerTests` (örnekte `@master` → `@v1`: dala bağlı action artık CICD-003), `GoldenRepoFixture` (CONFIG-003 için bağımsız XML `AccountKey` örneği — eski JSON örneği artık dedupe ile yalnız SEC-001), `BuiltInRuleCatalogTests` (+7 kural).
- **Yolda yakalananlar:** python heredoc kaçış sorunları (C# regex/dizeleri Edit/Write ile yazıldı), `HashAlgorithm.Create("MD5")` tam nitelikli ad (`SimpleTypeName` ile), `GoldenRepo` CONFIG-003 beklentisi (dedupe yan etkisi), yanlışlıkla `git stash` (derhal geri alındı, kayıp yok).

## Kalanlar / sınırlar
- SEC-001 yorum/`%ENV%` yanlış pozitifi bilinçli korunuyor (madde 3); korpusun tek bilinen yanlış pozitifi.
- Kapsam dışı bırakılanlar (yeni backlog adayı): taint tabanlı komut/path/SSRF/XXE/deserialization (P18), gizlenmiş/parçalı sırlar (P19), performans/güvenilirlik kuralları (P25), gizlilik/PII/sabit IV/RSA-1024 (P26), NoWarn/NuGetAudit/RunAnalyzers gizleme (P27), git geçmişi taraması (P29), `.csx/.vb/.fs` taraması, typosquat/http NuGet kaynağı, `docker-compose` taraması.
- SEC-002 minimal API analizi sözdizimsel: farklı dosyada tanımlı grup/uzantı metotları ve `[Authorize]` olan `static` yerel işlevler çözülmez (muhafazakâr → bulgu üretmez).
- CICD-003: SHA sabitleme yalnızca KB'de öneri; sürüm etiketleri bilinçli raporlanmıyor.
