> **NOT (2026-12-05, QODR-0179):** golden-scan şimdi **211 bulgu** üretir (162 → 211): §5'teki kural hataları düzeltildi (xmlns, CI yorum, partial controller, ARCH-005 çoklu döngü, Dockerfile.*, SEC-001/CONFIG dedupe vb.) ve SEC-006/007/008, CONFIG-004/005, DEP-004, CICD-003 eklendi. Güncel referans: `dotnet-qodrion/tools/golden-scan/expected.json` ve `tasks/completed/QODR-0179-…`.

> **NOT (2026-12-05, QODR-0176):** bu belge 2026-12-04'te üretilmiş 162 bulgulu ESKİ referanstır (bayat). Güncel doğruluk kümesi ve ölçümler: `tasks/completed/QODR-0176-…` ve kod repo `tests/Qodrion.Worker.Tests/Corpus/labels.json` (elle triyajlı), regresyon golden'ı `tools/golden-scan/expected.json` (175 bulgu).

# FOR_QODRION — Beklenen Qodrion Çıktıları (Altın Referans)

**Üretim tarihi:** 2026-12-04 · **Kaynak:** `dotnet-qodrion/src/Qodrion.Worker` analizörleri (Analyzers/, Fingerprint/, Orchestration/) bu klasördeki 29 projeye karşı **gerçekten çalıştırıldı** (`ScanOrchestrator.RunAsync`, varsayılan 10 analizör, OSV canlı sorgusu **kapalı**, `ChangedFiles=null` = tam tarama, saat = sistem saati 2026-12-04). Aşağıdaki "Beklenen (bugünkü) çıktı" tabloları bu koşunun birebir sonucudur; Qodrion uygulamasından (API/UI/DB) gelen sonuçlar bunlarla karşılaştırılarak teyit edilir.

## 1. Nasıl kullanılır
1. Her `Pxx_*` klasörünü Qodrion'a **ayrı proje** olarak ekleyip tam tarama (`scanMode=full`) başlatın. Kök yol = proje klasörü.
2. Bulguları (RuleId, Severity, dosya, satır) bu belgedeki ilgili tabloyla karşılaştırın. Eşleşme ölçütü: **RuleId + göreli dosya yolu (+ satır, SEC-001 için)**. Aynı kural + aynı dosya birden çok kez geçiyorsa tablodaki sayı kadar bulgu beklenir.
3. İki sonuç türü vardır:
   - **Beklenen (bugünkü) çıktı:** mevcut Qodrion kurallarının *şu an üretmesi gereken* sonuç. Uygulama bundan **farklı** sonuç veriyorsa (eksik/fazla bulgu) uygulama/entegrasyon hatasıdır (ör. rapor katmanı, dedupe, DB'ye yazım, politika).
   - **İdeal ama kaçırılan:** gerçekte var olan ama mevcut kuralların yakalamadığı sorunlar. Bunlar uygulama hatası değil, *kural kapsam boşluğu*dur (backlog adayı). Tabloda bulunmaması **doğru** sonuçtur.
4. Üretim şablonu: aşağıdaki §2 genel kurallar, §3 özet matris, §4 proje bazlı ayrıntı, §5 Qodrion için keşfedilen kural hataları, §6 README düzeltmeleri.

## 2. Genel kurallar ve ortak gürültü (tüm projelerde geçerli)
| Konu | Davranış |
|---|---|
| **DOTNET-TEST-001** (Medium) | Kökte hiç test projesi yoksa her projede 1 kez çıkar. Yalnız `P01`, `P14`, `P17` bu bulguyu üretmez (test projesi içerir). Gürültü sayılır, ama beklenen. |
| **LEGACY-EOL-001** (Critical) | Tarihe duyarlı. 2026-12-04 itibarıyla `net9.0`/`net8.0`/`net7.0`/`net6.0`/`net5.0`/`netcoreapp3.1`/`net461` EOL. Fixture'ların çoğu bu yüzden **net10.0**'a çekildi; EOL-001 yalnız bilerek EOL hedefleyen P11, P16, P27 (`Legacy/`) içinde beklenir. |
| **DOTNET-SEC-001** (Critical) | Gitleaks benzeri satır tarayıcı. Yalnız `.cs .json .config .xml .yml .yaml .env .txt .ini .pem .key` dosyalarında; **tırnaklı** değer ≥ 8 karakter; `password/pwd/secret/token/apikey` anahtarları + `AKIA…` + `-----BEGIN … PRIVATE KEY-----`. Placeholder (`changeme, xxxxx, placeholder, your-secret-here, replace_with, example, dummy, <, ${`) atlanır. |
| Çift raporlama | Aynı sır hem SEC-001 hem CONFIG-003 (veya CONFIG-001) olarak çıkabilir — iki ayrı analizör, iki ayrı bulgu. Rapor/skor katmanı bunu nasıl ele alıyorsa (dedupe) not edin. |
| Yok sayılan klasörler | `bin obj .git node_modules dist .vs generated` (büyük/küçük harf duyarsız) taranmaz. |
| Tarama reddi | Kökte `.sln/.slnx/.csproj/web.config/app.config/packages.config` yoksa tarama **başlamaz** (`NoRecognizedDotNetProjectFiles`, 0 bulgu, Supported=false). |
| Analizör koşulları | Docker: kökte tam adı `Dockerfile` olan dosya şart. Security/Architecture/Test/Maintainability: `.csproj` şart. |
| Bulgu başına dosya | `FilePath` mutlak yol gelir; karşılaştırmada proje köküne göre göreli alın. TEST-001 için `FilePath` = proje kökünün kendisi. |
| Hata | `FailedAnalyzers` tüm projelerde **boş** olmalıdır (bozuk config dosyaları dahil, P15/P24). Dolu ise analizör çöktü demektir. |
| Çıpa dosya | ARCH-005 (tek bulgu) hangi csproj'a bağlanacağı dosya sıralamasına bağlıdır; döngüdeki herhangi bir csproj kabul. |

## 3. Özet matris (bugünkü beklenen bulgu sayıları)

| Proje | Konu | Toplam | Crit | High | Med | Low | Rule dağılımı |
|---|---|---:|---:|---:|---:|---:|---|
| P01_CleanBaseline | Kontrol (temiz) | **0** | 0 | 0 | 0 | 0 | — |
| P02_HardcodedSecrets | Gömülü sırlar | **11** | 5 | 2 | 4 | 0 | DOTNET-CONFIG-001×2, DOTNET-CONFIG-003×3, DOTNET-SEC-001×5, DOTNET-TEST-001 |
| P03_SqlInjectionApi | SQL injection | **3** | 2 | 0 | 1 | 0 | DOTNET-SEC-005×2, DOTNET-TEST-001 |
| P04_AuthzCorsGaps | Authz + CORS | **6** | 0 | 5 | 1 | 0 | DOTNET-SEC-002×4, DOTNET-SEC-003, DOTNET-TEST-001 |
| P05_WeakCrypto | Zayıf kripto | **3** | 0 | 2 | 1 | 0 | DOTNET-SEC-004×2, DOTNET-TEST-001 |
| P06_FatController | Şişmiş controller | **7** | 0 | 4 | 3 | 0 | DOTNET-ARCH-001, DOTNET-ARCH-002, DOTNET-QUAL-001, DOTNET-QUAL-002, DOTNET-SEC-002×2, DOTNET-TEST-001 |
| P07_LayerViolations | Katman ihlalleri | **4** | 0 | 1 | 3 | 0 | DOTNET-ARCH-003, DOTNET-ARCH-004, DOTNET-TEST-001, DOTNET-TEST-002 |
| P08_CircularReferences | Döngüsel referans | **2** | 0 | 1 | 1 | 0 | DOTNET-ARCH-005, DOTNET-TEST-001 |
| P09_CodeSmells | Kod kokuları | **6** | 0 | 1 | 5 | 0 | DOTNET-QUAL-001, DOTNET-QUAL-002, DOTNET-QUAL-003, DOTNET-QUAL-004, DOTNET-QUAL-005, DOTNET-TEST-001 |
| P10_LegacyWebFormsWcf | Legacy WebForms/WCF | **9** | 0 | 4 | 5 | 0 | DOTNET-CONFIG-001, DOTNET-CONFIG-002×2, DOTNET-DEP-001, DOTNET-TEST-001, LEGACY-DEP-001, LEGACY-PATTERN-001, LEGACY-PATTERN-002×2 |
| P11_EolDotNetTargets | EOL hedefler | **9** | 8 | 0 | 1 | 0 | DOTNET-TEST-001, LEGACY-EOL-001×8 |
| P12_VulnerableDependencies | Zafiyetli bağımlılıklar | **3** | 1 | 1 | 1 | 0 | DOTNET-DEP-001, DOTNET-DEP-002, DOTNET-TEST-001 |
| P13_DockerInsecure | Güvensiz Dockerfile | **9** | 1 | 3 | 5 | 0 | DOCKER-SEC-001×3, DOCKER-SEC-002×2, DOCKER-SEC-003×2, DOTNET-SEC-001, DOTNET-TEST-001 |
| P14_NoTestsNoCi | Test/CI disiplini | **8** | 0 | 0 | 7 | 1 | CICD-001, CICD-002, DOTNET-TEST-002×3, DOTNET-TEST-003, DOTNET-TEST-004, DOTNET-TEST-005 |
| P15_WebConfigMisconfig | Config yanlış yapılandırma | **10** | 1 | 3 | 6 | 0 | DOTNET-CONFIG-001×3, DOTNET-CONFIG-002×2, DOTNET-CONFIG-003×3, DOTNET-SEC-001, DOTNET-TEST-001 |
| P16_KitchenSinkMonolith | Kitchen sink (en zor) | **28** | 7 | 12 | 9 | 0 | DOCKER-SEC-001, DOCKER-SEC-002, DOCKER-SEC-003, DOTNET-ARCH-001, DOTNET-ARCH-002, DOTNET-ARCH-003, DOTNET-ARCH-004, DOTNET-ARCH-005, DOTNET-CONFIG-001, DOTNET-CONFIG-002×2, DOTNET-CONFIG-003, DOTNET-DEP-001, DOTNET-DEP-002, DOTNET-QUAL-003, DOTNET-QUAL-005, DOTNET-SEC-001×2, DOTNET-SEC-002, DOTNET-SEC-003, DOTNET-SEC-004, DOTNET-SEC-005, DOTNET-TEST-001, DOTNET-TEST-002, LEGACY-EOL-001×3, LEGACY-PATTERN-002 |
| P17_FalsePositiveTraps | False-positive tuzakları | **3** | 2 | 0 | 1 | 0 | DOTNET-QUAL-005, DOTNET-SEC-001×2 |
| P18_TaintedDataFlow | Taint / data-flow | **2** | 0 | 1 | 1 | 0 | DOTNET-SEC-002, DOTNET-TEST-001 |
| P19_ObfuscatedSecrets | Gizlenmiş sırlar | **4** | 3 | 0 | 1 | 0 | DOTNET-SEC-001×3, DOTNET-TEST-001 |
| P20_AuthLogicFlaws | Authn/authz mantığı | **5** | 0 | 3 | 2 | 0 | DOTNET-SEC-002×3, DOTNET-TEST-001, DOTNET-TEST-002 |
| P21_ConcurrencyAsyncBugs | Eşzamanlılık/async | **2** | 0 | 0 | 2 | 0 | DOTNET-QUAL-005, DOTNET-TEST-001 |
| P22_HiddenArchitectureCycles | Gizli mimari döngüler | **3** | 0 | 2 | 1 | 0 | DOTNET-ARCH-005, DOTNET-SEC-002, DOTNET-TEST-001 |
| P23_SupplyChainTraps | Tedarik zinciri | **2** | 0 | 0 | 2 | 0 | DOTNET-TEST-001, DOTNET-TEST-004 |
| P24_AnalyzerEvasionLayout | Tarayıcıyı atlatma | **7** | 4 | 2 | 1 | 0 | DOTNET-SEC-001×2, DOTNET-SEC-002×2, DOTNET-SEC-005×2, DOTNET-TEST-001 |
| P25_PerformanceReliability | Performans/güvenilirlik | **2** | 0 | 1 | 1 | 0 | DOTNET-QUAL-003, DOTNET-TEST-001 |
| P26_PrivacyAndTlsFlaws | Gizlilik/TLS | **4** | 0 | 2 | 2 | 0 | DOTNET-QUAL-004, DOTNET-SEC-002, DOTNET-SEC-004, DOTNET-TEST-001 |
| P27_BuildWarningSuppression | Derleme ayarı riskleri | **2** | 1 | 0 | 1 | 0 | DOTNET-TEST-001, LEGACY-EOL-001 |
| P28_LargeSolutionNeedles | Büyük çözümde iğne | **7** | 2 | 3 | 2 | 0 | DOTNET-ARCH-002, DOTNET-CONFIG-003, DOTNET-QUAL-003, DOTNET-SEC-001, DOTNET-SEC-004, DOTNET-SEC-005, DOTNET-TEST-001 |
| P29_GitHistorySecrets | Git geçmişi | **1** | 0 | 0 | 1 | 0 | DOTNET-TEST-001 |
| **Toplam** | | **162** | | | | | |

**Kural bazında toplam (29 proje):** CICD-001: 1, CICD-002: 1, DOCKER-SEC-001: 4, DOCKER-SEC-002: 3, DOCKER-SEC-003: 3, DOTNET-ARCH-001: 2, DOTNET-ARCH-002: 3, DOTNET-ARCH-003: 2, DOTNET-ARCH-004: 2, DOTNET-ARCH-005: 3, DOTNET-CONFIG-001: 7, DOTNET-CONFIG-002: 6, DOTNET-CONFIG-003: 8, DOTNET-DEP-001: 3, DOTNET-DEP-002: 2, DOTNET-QUAL-001: 2, DOTNET-QUAL-002: 2, DOTNET-QUAL-003: 4, DOTNET-QUAL-004: 2, DOTNET-QUAL-005: 4, DOTNET-SEC-001: 17, DOTNET-SEC-002: 15, DOTNET-SEC-003: 2, DOTNET-SEC-004: 5, DOTNET-SEC-005: 6, DOTNET-TEST-001: 26, DOTNET-TEST-002: 6, DOTNET-TEST-003: 1, DOTNET-TEST-004: 2, DOTNET-TEST-005: 1, LEGACY-DEP-001: 1, LEGACY-EOL-001: 12, LEGACY-PATTERN-001: 1, LEGACY-PATTERN-002: 3

## 4. Proje bazlı ayrıntı

### P01_CleanBaseline — Kontrol (temiz)

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **0**

**Beklenen (bugünkü) çıktı:** bulgu yok (0).

**Notlar**

- Herhangi bir bulgu = false positive. Test projeleri `Tests`/`Integration` adlı, coverlet var, CI + Dockerfile temiz, config placeholder.

### P02_HardcodedSecrets — Gömülü sırlar

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **11**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOTNET-CONFIG-001` | High | `Web.config` |  |
| 2 | `QD-DOTNET-CONFIG-001` | High | `appsettings.json` |  |
| 3 | `QD-DOTNET-CONFIG-003` | Medium | `Web.config` |  |
| 4 | `QD-DOTNET-CONFIG-003` | Medium | `appsettings.json` |  |
| 5 | `QD-DOTNET-CONFIG-003` | Medium | `appsettings.json` |  |
| 6 | `QD-DOTNET-SEC-001` | Critical | `Secrets.cs` | 5 |
| 7 | `QD-DOTNET-SEC-001` | Critical | `Secrets.cs` | 6 |
| 8 | `QD-DOTNET-SEC-001` | Critical | `Secrets.cs` | 7 |
| 9 | `QD-DOTNET-SEC-001` | Critical | `appsettings.json` | 5 |
| 10 | `QD-DOTNET-SEC-001` | Critical | `appsettings.json` | 6 |
| 11 | `QD-DOTNET-TEST-001` | Medium | `.` |  |

**İdeal ama kaçırılan (bulunmaması beklenir → kural boşluğu / bilinen hata)**

- `Secrets.cs` `PrivateKey` satırı 7 yakalanır ama `Web.config` `Pwd=`/`SendGridApiKey` gitleaks tarafından görülmez (yalnız ConfigSecurity yakalar)

**Notlar**

- Aynı sırrı iki analizör raporlar (SEC-001 gitleaks + CONFIG-003): **tekilleştirme (dedupe) kontrolü** için bakın.
- `appsettings.Production.json` (placeholder) **hiç bulgu üretmemeli** — üretirse false positive.

### P03_SqlInjectionApi — SQL injection

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **3**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOTNET-SEC-005` | Critical | `LegacyRepository.cs` |  |
| 2 | `QD-DOTNET-SEC-005` | Critical | `ReportQueries.cs` |  |
| 3 | `QD-DOTNET-TEST-001` | Medium | `.` |  |

**İdeal ama kaçırılan (bulunmaması beklenir → kural boşluğu / bilinen hata)**

- `UnsafeViaVariable.cs` (sorgu önce değişkende birleştirilir) — **kaçırılır** (data-flow yok, devir notu ile uyumlu)
- `SafeRepository.cs` bulgu üretmemeli (üretmiyor ✓)

**Notlar**

- `System.Data.SqlClient` paketi DEP kuralında yok → bulgu yok.

### P04_AuthzCorsGaps — Authz + CORS

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **6**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOTNET-SEC-002` | High | `Controllers/AdminController.cs` |  |
| 2 | `QD-DOTNET-SEC-002` | High | `Controllers/AdminController.cs` |  |
| 3 | `QD-DOTNET-SEC-002` | High | `Controllers/AdminController.cs` |  |
| 4 | `QD-DOTNET-SEC-002` | High | `Controllers/PaymentsController.cs` |  |
| 5 | `QD-DOTNET-SEC-003` | High | `Program.cs` |  |
| 6 | `QD-DOTNET-TEST-001` | Medium | `.` |  |

**Notlar**

- SEC-002 **eylem (action) başına** bir bulgu üretir: `AdminController` 3 eylem → 3 bulgu, `PaymentsController` yalnızca `Refund` (diğerleri Authorize/AllowAnonymous). Bulgu sayısı eylem sayısına bağlı.

### P05_WeakCrypto — Zayıf kripto

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **3**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOTNET-SEC-004` | High | `LegacyEncryption.cs` |  |
| 2 | `QD-DOTNET-SEC-004` | High | `PasswordHasher.cs` |  |
| 3 | `QD-DOTNET-TEST-001` | Medium | `.` |  |

**Notlar**

- SEC-004 dosya başına en fazla 1 bulgu (PasswordHasher'da MD5+SHA1 olsa da tek). `ModernCrypto.cs` bulgusuz ✓.

### P06_FatController — Şişmiş controller

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **7**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOTNET-ARCH-001` | High | `Controllers/OrdersController.cs` |  |
| 2 | `QD-DOTNET-ARCH-002` | High | `Controllers/OrdersController.cs` |  |
| 3 | `QD-DOTNET-QUAL-001` | Medium | `Controllers/OrdersController.cs` |  |
| 4 | `QD-DOTNET-QUAL-002` | Medium | `Controllers/OrdersController.cs` |  |
| 5 | `QD-DOTNET-SEC-002` | High | `Controllers/OrdersController.cs` |  |
| 6 | `QD-DOTNET-SEC-002` | High | `Controllers/SlimController.cs` |  |
| 7 | `QD-DOTNET-TEST-001` | Medium | `.` |  |

**Notlar**

- `SlimController` da **SEC-002** üretir (yetkisiz `[HttpGet]`) — README'deki 'bulgu üretmemeli' notu yanlıştı; gerçek ve doğru bir bulgu. Eşik: QUAL-001 (karmaşıklık > 10), QUAL-002 (> 75 satır) tetiklenir.

### P07_LayerViolations — Katman ihlalleri

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **4**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOTNET-ARCH-003` | Medium | `src/Shop.Application/InvoiceService.cs` |  |
| 2 | `QD-DOTNET-ARCH-004` | High | `src/Shop.Domain/Customer.cs` |  |
| 3 | `QD-DOTNET-TEST-001` | Medium | `.` |  |
| 4 | `QD-DOTNET-TEST-002` | Medium | `src/Shop.Application/InvoiceService.cs` |  |

**Notlar**

- TEST-001 (test projesi yok) + TEST-002 (`InvoiceService` testsiz). `Money.cs` temiz ✓. Projede tek `Customer.cs` ARCH-004 (EF Core + Infrastructure using).

### P08_CircularReferences — Döngüsel referans

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **2**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOTNET-ARCH-005` | High | `Inventory/Inventory.csproj` |  |
| 2 | `QD-DOTNET-TEST-001` | Medium | `.` |  |

**İdeal ama kaçırılan (bulunmaması beklenir → kural boşluğu / bilinen hata)**

- 3 halkalı döngü tek bulgu olarak raporlanır; **hangi csproj'a çıpalanacağı** (Inventory/Billing/Core) dosya sıralamasına bağlıdır — üçünden biri kabul.

**Notlar**

- Yalnız **tek** ARCH-005 üretilir (ilk döngüden sonra `reportedCycle` kilitlenir) — ikinci bağımsız döngü varsa raporlanmaz (P22'ye bakın). `Shared` döngüde değil.

### P09_CodeSmells — Kod kokuları

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **6**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOTNET-QUAL-001` | Medium | `Pricing.cs` |  |
| 2 | `QD-DOTNET-QUAL-002` | Medium | `ReportBuilder.cs` |  |
| 3 | `QD-DOTNET-QUAL-003` | High | `Swallower.cs` |  |
| 4 | `QD-DOTNET-QUAL-004` | Medium | `Swallower.cs` |  |
| 5 | `QD-DOTNET-QUAL-005` | Medium | `SyncOverAsync.cs` |  |
| 6 | `QD-DOTNET-TEST-001` | Medium | `.` |  |

**Notlar**

- QUAL-004 yalnız `NoLogNoThrow` için (1 bulgu); QUAL-003 boş catch (1). `Clean.cs` bulgusuz ✓. QUAL-005 dosya başına 1.

### P10_LegacyWebFormsWcf — Legacy WebForms/WCF

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **9**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOTNET-CONFIG-001` | High | `LegacyWeb/Web.config` |  |
| 2 | `QD-DOTNET-CONFIG-002` | Medium | `LegacyWeb/Web.config` |  |
| 3 | `QD-DOTNET-CONFIG-002` | Medium | `LegacyWeb/Web.config` |  |
| 4 | `QD-DOTNET-DEP-001` | High | `LegacyWeb/packages.config` |  |
| 5 | `QD-DOTNET-TEST-001` | Medium | `.` |  |
| 6 | `QD-LEGACY-DEP-001` | Medium | `LegacyWeb/packages.config` |  |
| 7 | `QD-LEGACY-PATTERN-001` | Medium | `LegacyWeb/OrderService.svc` |  |
| 8 | `QD-LEGACY-PATTERN-002` | High | `LegacyWeb/Default.aspx` |  |
| 9 | `QD-LEGACY-PATTERN-002` | High | `LegacyWeb/Orders.aspx` |  |

**İdeal ama kaçırılan (bulunmaması beklenir → kural boşluğu / bilinen hata)**

- **LEGACY-EOL-001 (Critical)** `LegacyWeb.csproj` (`TargetFrameworkVersion v4.5`) — **KAÇIRILIYOR** (olası Qodrion hatası: klasik csproj `xmlns="http://schemas.microsoft.com/developer/msbuild/2003"` taşıdığından `Descendants("TargetFrameworkVersion")` eşleşmiyor)
- **LEGACY-PATTERN-001** `System.ServiceModel` `Reference` — aynı ad uzayı nedeniyle csproj üzerinden kaçırılıyor (yalnız `.svc` dosyası yakalanıyor)
- `Newtonsoft.Json 6.0.8` csproj `Reference`'ında → okunmaz (yalnız packages.config'ten okunur ✓)

**Notlar**

- Gerçek dünyadaki hemen her klasik .NET Framework csproj `xmlns` taşır → bu **yüksek öncelikli bir kural hatası** adayıdır: düzeltilince bu projede EOL-001 (+ PATTERN-001) eklenmeli.
- `Modern48` (net48) bulgusuz ✓ (supported-but-legacy → Windows Agent tetikleyicisi).

### P11_EolDotNetTargets — EOL hedefler

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **9**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOTNET-TEST-001` | Medium | `.` |  |
| 2 | `QD-LEGACY-EOL-001` | Critical | `MultiTarget/MultiTarget.csproj` |  |
| 3 | `QD-LEGACY-EOL-001` | Critical | `Net50/Net50.csproj` |  |
| 4 | `QD-LEGACY-EOL-001` | Critical | `Net60/Net60.csproj` |  |
| 5 | `QD-LEGACY-EOL-001` | Critical | `Net70/Net70.csproj` |  |
| 6 | `QD-LEGACY-EOL-001` | Critical | `Net80/Net80.csproj` |  |
| 7 | `QD-LEGACY-EOL-001` | Critical | `Net90/Net90.csproj` |  |
| 8 | `QD-LEGACY-EOL-001` | Critical | `NetCore31/NetCore31.csproj` |  |
| 9 | `QD-LEGACY-EOL-001` | Critical | `NetFx461/NetFx461.csproj` |  |

**Notlar**

- Tarih duyarlı: referans **2026-12-04**. EOL-001: NetCore31, Net50, Net60, Net70, Net80, **Net90** (10 Kas 2026'da bitti), NetFx461, MultiTarget (net8.0 kolu). Bulgusuz: Net100, Net462. EOL-002 (yakında) yok. Tarih değişirse (örn. 2027-11 sonrası net10 → EOL-002) sonuç kayar; Qodrion testi **saat enjekte edilerek** yapılmalı.

### P12_VulnerableDependencies — Zafiyetli bağımlılıklar

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **3**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOTNET-DEP-001` | High | `Vulnerable/Vulnerable.csproj` |  |
| 2 | `QD-DOTNET-DEP-002` | Critical | `Vulnerable/Vulnerable.csproj` |  |
| 3 | `QD-DOTNET-TEST-001` | Medium | `.` |  |

**İdeal ama kaçırılan (bulunmaması beklenir → kural boşluğu / bilinen hata)**

- DEP-003 (OSV canlı sorgu) — varsayılan **kapalı**; açıldığında `System.Text.Json 8.0.0`, `Microsoft.Data.SqlClient 5.1.0`, `SixLabors.ImageSharp 3.0.0`, `log4net 2.0.8` için bulgu beklenir (ağ gerekir; ağ yoksa sessizce atlanır).

**Notlar**

- Statik: `Microsoft.OpenApi 2.0.0` → DEP-002 (Critical); `Newtonsoft.Json 12.0.1` → DEP-001. `Safe/` bulgusuz ✓.

### P13_DockerInsecure — Güvensiz Dockerfile

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **9**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOCKER-SEC-001` | High | `api/Dockerfile` |  |
| 2 | `QD-DOCKER-SEC-001` | High | `multistage/Dockerfile` |  |
| 3 | `QD-DOCKER-SEC-001` | High | `worker/Dockerfile` |  |
| 4 | `QD-DOCKER-SEC-002` | Medium | `api/Dockerfile` |  |
| 5 | `QD-DOCKER-SEC-002` | Medium | `worker/Dockerfile` |  |
| 6 | `QD-DOCKER-SEC-003` | Medium | `api/Dockerfile` |  |
| 7 | `QD-DOCKER-SEC-003` | Medium | `worker/Dockerfile` |  |
| 8 | `QD-DOTNET-SEC-001` | Critical | `docker-compose.yml` | 5 |
| 9 | `QD-DOTNET-TEST-001` | Medium | `.` |  |

**İdeal ama kaçırılan (bulunmaması beklenir → kural boşluğu / bilinen hata)**

- `docker-compose.yml` içinde `privileged: true` ve `postgres:latest` — Docker analizörü compose'a bakmaz; yalnız gömülü parola SEC-001 ile yakalanır

**Notlar**

- **Önemli:** bu proje, kökte tanınan bir .NET proje dosyası (`App.csproj`) olmasa **'NoRecognizedDotNetProjectFiles' ile tamamen reddedilirdi** (tarama hiç başlamaz). Dockerfile'lar tek başına tarama başlatmaz.
- `api/Dockerfile`: SEC-001+002+003; `worker/Dockerfile` (etiketsiz `ubuntu`): SEC-001+002+003; `multistage/Dockerfile`: yalnız SEC-001 (USER yalnız build stage'de); `good/Dockerfile` bulgusuz ✓. `api/Dockerfile` içindeki `ENV ...Password=...` satırı gitleaks'te yok (`Password=` tırnaksız değil, `.Dockerfile` uzantısı da listede yok).

### P14_NoTestsNoCi — Test/CI disiplini

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **8**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-CICD-001` | Medium | `WeakTests/.github/workflows/build.yml` |  |
| 2 | `QD-CICD-002` | Medium | `WeakTests/.github/workflows/build.yml` |  |
| 3 | `QD-DOTNET-TEST-002` | Medium | `NoTests/InvoiceService.cs` |  |
| 4 | `QD-DOTNET-TEST-002` | Medium | `NoTests/PaymentService.cs` |  |
| 5 | `QD-DOTNET-TEST-002` | Medium | `NoTests/ShippingService.cs` |  |
| 6 | `QD-DOTNET-TEST-003` | Medium | `WeakTests/tests/WeakTests.App.Tests/WeakTests.App.Tests.csproj` |  |
| 7 | `QD-DOTNET-TEST-004` | Medium | `WeakTests/.github/workflows/build.yml` |  |
| 8 | `QD-DOTNET-TEST-005` | Low | `WeakTests/tests/WeakTests.App.Tests/WeakTests.App.Tests.csproj` |  |

**İdeal ama kaçırılan (bulunmaması beklenir → kural boşluğu / bilinen hata)**

- `NoTests/` için TEST-001 beklenir ama **üretilmez**: analiz tüm kökü tek proje sayar; kökte başka bir test projesi (`WeakTests.App.Tests`) olduğu için TEST-001 yok.

**Notlar**

- Bulgular **kök bazlıdır**, alt çözüm bazlı değildir. CICD-001/002/TEST-004 yalnız `WeakTests/.github/workflows/build.yml` üzerinden.

### P15_WebConfigMisconfig — Config yanlış yapılandırma

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **10**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOTNET-CONFIG-001` | High | `Web.config` |  |
| 2 | `QD-DOTNET-CONFIG-001` | High | `app.config` |  |
| 3 | `QD-DOTNET-CONFIG-001` | High | `appsettings.Staging.json` |  |
| 4 | `QD-DOTNET-CONFIG-002` | Medium | `Web.config` |  |
| 5 | `QD-DOTNET-CONFIG-002` | Medium | `Web.config` |  |
| 6 | `QD-DOTNET-CONFIG-003` | Medium | `Web.config` |  |
| 7 | `QD-DOTNET-CONFIG-003` | Medium | `app.config` |  |
| 8 | `QD-DOTNET-CONFIG-003` | Medium | `appsettings.Staging.json` |  |
| 9 | `QD-DOTNET-SEC-001` | Critical | `appsettings.Staging.json` | 3 |
| 10 | `QD-DOTNET-TEST-001` | Medium | `.` |  |

**İdeal ama kaçırılan (bulunmaması beklenir → kural boşluğu / bilinen hata)**

- `appsettings.Staging.json` içindeki `Password=StagingPass#99` bağlantı dizesi için gitleaks satırı yok (tırnaksız değer); yalnız ConfigSecurity CONFIG-001 yakalar.
- `Web.Release.config` (placeholder) bulgusuz ✓; bozuk `appsettings.Broken.json` / `Broken.config` **çökme olmadan** atlanır ✓ (FailedAnalyzers boş).

**Notlar**

- Gitleaks yalnız `Staging.json` satır 3'ü (`Secret` anahtarı) yakalar.

### P16_KitchenSinkMonolith — Kitchen sink (en zor)

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **28**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOCKER-SEC-001` | High | `Erp.Web/Dockerfile` |  |
| 2 | `QD-DOCKER-SEC-002` | Medium | `Erp.Web/Dockerfile` |  |
| 3 | `QD-DOCKER-SEC-003` | Medium | `Erp.Web/Dockerfile` |  |
| 4 | `QD-DOTNET-ARCH-001` | High | `Erp.Web/Controllers/InvoicesController.cs` |  |
| 5 | `QD-DOTNET-ARCH-002` | High | `Erp.Web/Controllers/InvoicesController.cs` |  |
| 6 | `QD-DOTNET-ARCH-003` | Medium | `Erp.Application/BillingService.cs` |  |
| 7 | `QD-DOTNET-ARCH-004` | High | `Erp.Domain/Invoice.cs` |  |
| 8 | `QD-DOTNET-ARCH-005` | High | `Erp.Web/Erp.Web.csproj` |  |
| 9 | `QD-DOTNET-CONFIG-001` | High | `Erp.Web/appsettings.json` |  |
| 10 | `QD-DOTNET-CONFIG-002` | Medium | `Erp.Web/Web.config` |  |
| 11 | `QD-DOTNET-CONFIG-002` | Medium | `Erp.Web/Web.config` |  |
| 12 | `QD-DOTNET-CONFIG-003` | Medium | `Erp.Web/appsettings.json` |  |
| 13 | `QD-DOTNET-DEP-001` | High | `Erp.Domain/Erp.Domain.csproj` |  |
| 14 | `QD-DOTNET-DEP-002` | Critical | `Erp.Domain/Erp.Domain.csproj` |  |
| 15 | `QD-DOTNET-QUAL-003` | High | `Erp.Application/BillingService.cs` |  |
| 16 | `QD-DOTNET-QUAL-005` | Medium | `Erp.Application/BillingService.cs` |  |
| 17 | `QD-DOTNET-SEC-001` | Critical | `Erp.Web/Secrets.cs` | 1 |
| 18 | `QD-DOTNET-SEC-001` | Critical | `Erp.Web/appsettings.json` | 1 |
| 19 | `QD-DOTNET-SEC-002` | High | `Erp.Web/Controllers/InvoicesController.cs` |  |
| 20 | `QD-DOTNET-SEC-003` | High | `Erp.Web/Program.cs` |  |
| 21 | `QD-DOTNET-SEC-004` | High | `Erp.Domain/Invoice.cs` |  |
| 22 | `QD-DOTNET-SEC-005` | Critical | `Erp.Application/BillingService.cs` |  |
| 23 | `QD-DOTNET-TEST-001` | Medium | `.` |  |
| 24 | `QD-DOTNET-TEST-002` | Medium | `Erp.Application/BillingService.cs` |  |
| 25 | `QD-LEGACY-EOL-001` | Critical | `Erp.Application/Erp.Application.csproj` |  |
| 26 | `QD-LEGACY-EOL-001` | Critical | `Erp.Domain/Erp.Domain.csproj` |  |
| 27 | `QD-LEGACY-EOL-001` | Critical | `Erp.Web/Erp.Web.csproj` |  |
| 28 | `QD-LEGACY-PATTERN-002` | High | `Legacy/Reports.aspx` |  |

**Notlar**

- 28 bulgu: her kategoriden. `Erp.Web/bin` ve `obj` altındaki decoy sırlar **yok sayılır** ✓. ARCH-005 tek (Domain⇄Application). EOL-001 ×3 (net6.0) + PATTERN-002 (`Legacy/Reports.aspx`); `Legacy.csproj` (klasik v4.5, xmlns'li) için EOL-001 **yok** (P10'daki xmlns hatasıyla aynı kök neden). SEC-001 + CONFIG-001/003 aynı `appsettings.json` için çift raporlama.

### P17_FalsePositiveTraps — False-positive tuzakları

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **3**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOTNET-QUAL-005` | Medium | `Traps.cs` |  |
| 2 | `QD-DOTNET-SEC-001` | Critical | `Traps.cs` | 8 |
| 3 | `QD-DOTNET-SEC-001` | Critical | `appsettings.json` | 4 |

**İdeal ama kaçırılan (bulunmaması beklenir → kural boşluğu / bilinen hata)**

- İdeal: **0 bulgu**. Beklenen gerçek **false positive'ler (3)**: (1) `Traps.cs:8` yorum satırındaki `password = "..."` → SEC-001; (2) `appsettings.json:4` `"Token": "%JWT_TOKEN%"` (ortam değişkeni referansı; gitleaks `%`'i placeholder saymaz, ConfigSecurity sayar) → SEC-001; (3) `Trap_ResultProperty` içindeki `.Result` özelliği → QUAL-005 (Task değil).

**Notlar**

- Her biri kural iyileştirme görevi: yorum/`%VAR%` filtreleme, `.Result` için tip bilgisi (semantic model) kullanımı. Düzeltilince beklenen sonuç 0'a iner.

### P18_TaintedDataFlow — Taint / data-flow

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **2**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOTNET-SEC-002` | High | `Services/Redirector.cs` |  |
| 2 | `QD-DOTNET-TEST-001` | Medium | `.` |  |

**İdeal ama kaçırılan (bulunmaması beklenir → kural boşluğu / bilinen hata)**

- SQLi (QueryBuilder→`CommandText`), komut enjeksiyonu, path traversal, SSRF, XXE, `BinaryFormatter`/`TypeNameHandling.All`, `@Html.Raw` XSS, open redirect — **hiçbiri yakalanmaz** (ilgili kural yok)

**Notlar**

- Çıkan tek bulgu `Redirector.cs` (SEC-002: yetkisiz `[HttpGet]`) — bu bir yan etki; asıl open-redirect zafiyeti raporlanmaz. İdeal sonuç: ≥ 8 farklı güvenlik bulgusu (SEC-005 genişletilmiş, yeni kurallar).

### P19_ObfuscatedSecrets — Gizlenmiş sırlar

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **4**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOTNET-SEC-001` | Critical | `Properties/launchSettings.json` | 1 |
| 2 | `QD-DOTNET-SEC-001` | Critical | `appsettings.json` | 2 |
| 3 | `QD-DOTNET-SEC-001` | Critical | `appsettings.json` | 3 |
| 4 | `QD-DOTNET-TEST-001` | Medium | `.` |  |

**İdeal ama kaçırılan (bulunmaması beklenir → kural boşluğu / bilinen hata)**

- `.env` (tırnaksız), `Obf.cs` (parçalı/base64/char[]), `Azure.cs` (AccountKey, SAS), `deploy.ps1`, `k8s/secret.yaml` (base64), `NuGet.Config` `ClearTextPassword`, Slack/GitHub/Google/JWT biçimleri, `Passphrase`/`AccountKey` JSON anahtarları, 6 karakterlik `Password` — **kaçırılır**

**Notlar**

- Yakalananlar: `appsettings.json` satır 2 (`Password`) ve 3 (`Pwd`) ile `launchSettings.json` satır 1 (gitleaks genel kuralı) — **ConfigSecurityAnalyzer bunları yakalamaz** (marker listesi `apikey/secret/token/clientsecret`; `Password` JSON anahtarı yok). Bu da kaçırma bulgusu.

### P20_AuthLogicFlaws — Authn/authz mantığı

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **5**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOTNET-SEC-002` | High | `Controllers/AdminController.cs` |  |
| 2 | `QD-DOTNET-SEC-002` | High | `Controllers/OrdersApi.cs` |  |
| 3 | `QD-DOTNET-SEC-002` | High | `Controllers/OrdersApi.cs` |  |
| 4 | `QD-DOTNET-TEST-001` | Medium | `.` |  |
| 5 | `QD-DOTNET-TEST-002` | Medium | `Auth/TokenService.cs` |  |

**İdeal ama kaçırılan (bulunmaması beklenir → kural boşluğu / bilinen hata)**

- Minimal API uçları (`MapGet/MapDelete/MapPost`) yetkisiz; JWT doğrulaması kapalı; cookie bayrakları; `UseAuthentication` eksik; IDOR; mass assignment; `Roles="Admn"` yazım hatası; taban `[Authorize]`'ı ezen `[AllowAnonymous]` (`ReportsController` class-level AllowAnonymous → atlanır); 10 yıllık token; `Random` ile reset token — **kaçırılır**

**Notlar**

- Yakalananlar: `AdminController` (1 eylem) ve **`OrdersApi`** (2 eylem; ad `Controller` ile bitmese de `: ControllerBase` tabanı sayesinde yakalanır — README'deki 'atlanır' notu yanlıştı). TEST-002 `TokenService` (isim deseni `*Service.cs`).

### P21_ConcurrencyAsyncBugs — Eşzamanlılık/async

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **2**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOTNET-QUAL-005` | Medium | `SyncOverAsync.cs` |  |
| 2 | `QD-DOTNET-TEST-001` | Medium | `.` |  |

**İdeal ama kaçırılan (bulunmaması beklenir → kural boşluğu / bilinen hata)**

- `async void`, fire-and-forget, `lock(this)/typeof`, static Dictionary race, captive dependency, dispose kaçağı, closure, event sızıntısı — **kaçırılır**

**Notlar**

- Tek bulgu QUAL-005 (`SyncOverAsync.cs` `.Result`). `Workers.cs` hiçbir bulgu üretmez.

### P22_HiddenArchitectureCycles — Gizli mimari döngüler

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **3**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOTNET-ARCH-005` | High | `Plugins/Plugins.csproj` |  |
| 2 | `QD-DOTNET-SEC-002` | High | `Handlers/OrderHandlers.cs` |  |
| 3 | `QD-DOTNET-TEST-001` | Medium | `.` |  |

**İdeal ama kaçırılan (bulunmaması beklenir → kural boşluğu / bilinen hata)**

- Raporlanmayan **ikinci/üçüncü döngü**: `Chain` (A→B→C→D→E→A), `Conditional` (X⇄Y, `Directory.Build.targets`) — yalnız **tek** ARCH-005 üretilir
- ARCH-003 (`Services/InvoiceLogic.cs`: namespace/yolda 'Application' yok), ARCH-004 (`Entities/Order.cs`: 'Domain' yok), ARCH-001/002 (`OrderHandlers`: ad `Controller` ile bitmiyor) — **kaçırılır**
- `global using`, `Activator.CreateInstance` ile gizli bağımlılık

**Notlar**

- `Plugins/Plugins.csproj` ⇄ `Core`: eğik çizgi/büyük-küçük harf farkı **yol normalizasyonuyla çözülür** (döngü yakalanır) — README'deki 'kaçırılır' beklentisi yanlıştı. Çıpa dosya (Plugins/Core/Chain) sıraya bağlı; 'tek ARCH-005' kabul. `OrderHandlers` SEC-002 yan etkisiyle çıkar.

### P23_SupplyChainTraps — Tedarik zinciri

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **2**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOTNET-TEST-001` | Medium | `.` |  |
| 2 | `QD-DOTNET-TEST-004` | Medium | `.github/workflows/pr.yml` |  |

**İdeal ama kaçırılan (bulunmaması beklenir → kural boşluğu / bilinen hata)**

- `Directory.Packages.props` içindeki `Newtonsoft.Json 9.0.1`/`Microsoft.OpenApi 2.0.0`/`log4net` (Central Package Management → csproj'da `Version` yok), kayan sürümler, typosquat adlar, `PreBuild` `curl | bash`, http NuGet kaynağı, `pull_request_target`, sabitlenmemiş action'lar, `permissions: write-all`, Jenkins/CircleCI/Bitbucket (tanınmaz), Dockerfile `ADD http`/`curl|sh` (Dockerfile bulgusuz çünkü USER+HEALTHCHECK+etiketli) — **kaçırılır**
- **CICD-001/002 yanlış negatif:** `pr.yml` yorumunda `gitleaks, trivy, dependabot` kelimeleri geçtiği için marker eşleşir → secret-scan/dependency-scan **var sayılır**.

**Notlar**

- Çıkan: TEST-001 + TEST-004 (`pr.yml` `dotnet test` içermez). Not: `dotnet build` marker'ları arasında yok.

### P24_AnalyzerEvasionLayout — Tarayıcıyı atlatma

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **7**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOTNET-SEC-001` | Critical | `appsettings.Production.json` | 4 |
| 2 | `QD-DOTNET-SEC-001` | Critical | `secrets.local.json` | 1 |
| 3 | `QD-DOTNET-SEC-002` | High | `Partial/Orders.Api.cs` |  |
| 4 | `QD-DOTNET-SEC-002` | High | `Partial/Orders.Api.cs` |  |
| 5 | `QD-DOTNET-SEC-005` | Critical | `Huge.cs` |  |
| 6 | `QD-DOTNET-SEC-005` | Critical | `Plain.cs` |  |
| 7 | `QD-DOTNET-TEST-001` | Medium | `.` |  |

**İdeal ama kaçırılan (bulunmaması beklenir → kural boşluğu / bilinen hata)**

- `generated/GeneratedApi.cs` (SQLi + parola) ve `dist/appsettings.json` — varsayılan yok sayılan klasörler (**kasıtlı kapsam dışı**, ama üretimde kullanılan kod için risk)
- `Dockerfile.prod`, `api.Dockerfile`, `docker/Dockerfile.worker` — tam ad `Dockerfile` değil; ayrıca kökte `Dockerfile` yok → Docker analizörü hiç çalışmaz
- `.razor/.cshtml/.csx/.vb/.fs` içindeki XSS/SQLi/MD5/AWS anahtarı
- `appsettings.Production.json` (UTF-8 BOM + yorum + sondaki virgül) → JSON ayrıştırılamaz, **ConfigSecurity sessizce atlar** (CONFIG-001/003 yok; yalnız gitleaks satır 4 `ApiKey` yakalar)
- `app.config` XML namespace'li → CONFIG-001 kaçar
- `Türkçe_Klasör/Çözümleyici_Şifre.cs` (`Şifre` anahtarı regex'te yok)
- `Orders.Attrs.cs`'deki partial yarının yetkisi — **yanlış pozitif**: iki yarı ayrı analiz edilir

**Notlar**

- Yakalananlar: SEC-005 `Plain.cs` + `Huge.cs` (8000+ satırlık dosya ~1,7 sn'de işlendi — zaman aşımı yok), SEC-001 `secrets.local.json` (gitignore'lu ama repoda) ve `appsettings.Production.json:4`, SEC-002 ×2 (`Orders.Api.cs` — partial yanlış pozitif).

### P25_PerformanceReliability — Performans/güvenilirlik

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **2**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOTNET-QUAL-003` | High | `Retry.cs` |  |
| 2 | `QD-DOTNET-TEST-001` | Medium | `.` |  |

**İdeal ama kaçırılan (bulunmaması beklenir → kural boşluğu / bilinen hata)**

- ReDoS, N+1, `ToList()` sonra filtre, sınırsız cache, `Thread.Sleep`/senkron IO, sonsuz retry, süresiz HTTP timeout, döngüsel JSON, middleware sırası, `DeveloperExceptionPage` — **kaçırılır**

**Notlar**

- Tek bulgu QUAL-003 (`Retry.cs` boş `catch (Exception) { }`).

### P26_PrivacyAndTlsFlaws — Gizlilik/TLS

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **4**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOTNET-QUAL-004` | Medium | `Errors.cs` |  |
| 2 | `QD-DOTNET-SEC-002` | High | `Errors.cs` |  |
| 3 | `QD-DOTNET-SEC-004` | High | `Weak.cs` |  |
| 4 | `QD-DOTNET-TEST-001` | Medium | `.` |  |

**İdeal ama kaçırılan (bulunmaması beklenir → kural boşluğu / bilinen hata)**

- PII/parola loglama, TLS doğrulama kapatma, `Random`/`Guid` token, sabit IV/tuz, AES-ECB, RSA-1024, düşük PBKDF2 iterasyonu, düz kart verisi, `ex.ToString()` sızıntısı — **kaçırılır**

**Notlar**

- Çıkanlar: SEC-004 (`Weak.cs` MD5 — kontrol), `Errors.cs` SEC-002 + QUAL-004 (`ErrCtl` yetkisiz `[HttpGet]`; catch içinde `StatusCode(...)` log/throw değil).

### P27_BuildWarningSuppression — Derleme ayarı riskleri

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **2**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOTNET-TEST-001` | Medium | `.` |  |
| 2 | `QD-LEGACY-EOL-001` | Critical | `Legacy/Legacy.csproj` |  |

**İdeal ama kaçırılan (bulunmaması beklenir → kural boşluğu / bilinen hata)**

- `NoWarn NU1903`, `NuGetAudit=false`, `RunAnalyzers=false`, `.editorconfig` severity none, `AllowUnsafeBlocks`, P/Invoke, `Assembly.LoadFrom`, `#pragma warning disable`, `SuppressMessage`, `global.json rollForward latestMajor` — **kaçırılır**

**Notlar**

- Çıkan: yalnız `Legacy` (net6.0) EOL-001 + TEST-001.

### P28_LargeSolutionNeedles — Büyük çözümde iğne

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **7**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOTNET-ARCH-002` | High | `Module_30/Controllers/ReportsController.cs` |  |
| 2 | `QD-DOTNET-CONFIG-003` | Medium | `Module_12/appsettings.json` |  |
| 3 | `QD-DOTNET-QUAL-003` | High | `Module_29/Util/TestHelper.cs` |  |
| 4 | `QD-DOTNET-SEC-001` | Critical | `Module_12/appsettings.json` | 1 |
| 5 | `QD-DOTNET-SEC-004` | High | `Module_21/Util/Hashing.cs` |  |
| 6 | `QD-DOTNET-SEC-005` | Critical | `Module_05/Data/LegacyLookup.cs` |  |
| 7 | `QD-DOTNET-TEST-001` | Medium | `.` |  |

**Notlar**

- Beklenen toplam **7**: 5 iğne için 5 kural + `Module_12` için **çift raporlama** (SEC-001 gitleaks + CONFIG-003) + TEST-001. Sıfır gürültü ✓. 30 modül/yaklaşık 200 dosya ≈ 0,5 sn. Differential scan: yalnız `Module_12/appsettings.json` değişirse yalnız o iki bulgu; fingerprint'ler iki ardışık taramada aynı kalmalı (bu harness yalnız sonucu üretir, fingerprint DB tarafı API'de).

### P29_GitHistorySecrets — Git geçmişi

- Tarama: `Supported=True` · `FailedAnalyzers=[]` · beklenen bulgu sayısı **1**

**Beklenen (bugünkü) çıktı**

| # | RuleId | Sev | Dosya | Satır |
|---:|---|---|---|---:|
| 1 | `QD-DOTNET-TEST-001` | Medium | `.` |  |

**İdeal ama kaçırılan (bulunmaması beklenir → kural boşluğu / bilinen hata)**

- Geçmişteki 3 sır (`sk_live_...` ApiKey commit'i, silinmiş `deploy/id_rsa`, `old-feature` branch'indeki AKIA anahtarı) ve stash'teki parola — **kaçırılır** (çalışma ağacı taranır, geçmiş değil)

**Notlar**

- Çıkan yalnız TEST-001. Qodrion'un repo klonlayıp tarama yapan uç-uç akışında geçmiş taraması (gitleaks `--log-opts=--all`) eklenmedikçe sonuç böyle kalır.

## 5. Bu koşuda keşfedilen olası Qodrion kural hataları (öncelik sırasıyla)
| # | Bulgu | Kanıt (proje) | Önerilen aksiyon |
|---|---|---|---|
| 1 | **Klasik `.csproj` (xmlns'li) hedef sürümü okunmuyor** → `v4.5` gibi EOL .NET Framework için LEGACY-EOL-001 ve `System.ServiceModel` WCF referansı (PATTERN-001) kaçıyor | P10 `LegacyWeb.csproj`, P16 `Legacy/Legacy.csproj` | `XDocument` sorgularında ad uzayını yoksay (`e.Name.LocalName`). Düzelince P10 ve P16 beklenen sayıları artar (EOL-001 +1; P10'da PATTERN-001 +1). |
| 2 | **CICD-001/002 yorumdaki anahtar kelimeyle yanlış negatif** | P23 `pr.yml` | Yorum satırlarını (`#`) ayıkla / `uses:`/`run:` bağlamında ara. |
| 3 | **SEC-001 yanlış pozitifler:** yorum satırı, `%ENV%` referansı | P17 | Yorum satırlarını atla; `%…%` ve `$(...)` kalıplarını placeholder say. |
| 4 | **QUAL-005 yanlış pozitif:** Task olmayan `.Result` özelliği | P17 `Trap_ResultProperty` | Semantic model ile `Task`/`ValueTask` tip kontrolü. |
| 5 | **ARCH-005 tek bulgu** — bağımsız ikinci döngü raporlanmıyor | P22 (Core⇄Plugins + Chain) | Her bağlı bileşen/döngü için ayrı bulgu. |
| 6 | **Partial controller yanlış pozitifi** (`[Authorize]` diğer yarıda) | P24 `Partial/` | Partial sınıfları birleştirerek analiz et. |
| 7 | **Bozuk/BOM'lu/yorumlu JSON sessizce atlanıyor** (bulgu da uyarı da yok) | P24 `appsettings.Production.json` | `JsonDocumentOptions { CommentHandling = Skip, AllowTrailingCommas = true }`; ayrıştırılamayan dosya için bilgi amaçlı bulgu/uyarı. |
| 8 | **Dockerfile-yalnız projeler reddediliyor**; `Dockerfile.*`/`*.Dockerfile` taranmıyor | P13 (csproj olmadan), P24 | Fingerprint'e `Dockerfile*` ekle; yalnız-Docker repoları destekle. |
| 9 | **ConfigSecurity** `Password`/`Passphrase`/`AccountKey` anahtarlarını kapsamıyor (yalnız gitleaks kısmen yakalıyor) | P19 | Marker listesini genişlet. |
| 10 | **SEC-002 yalnız class-level `AllowAnonymous`'ı güvenli sayıyor** — taban sınıf mirası/minimal API kapsam dışı | P20 | Taban sınıf `[Authorize]`, `MapGet(...).RequireAuthorization()` analizi. |
| 11 | **Çift bulgu (SEC-001 + CONFIG-003/001)** aynı sır için | P02, P15, P16, P28 | Rapor/skor katmanında dedupe (aynı dosya + aynı `EvidenceHash`). |
| 12 | Tarama kök bazlı: TEST-001 alt çözümler için ayrı değerlendirilmiyor | P14 | Çok projeli depolarda çözüm bazlı değerlendirme (tasarım kararı). |

## 6. Proje README'leriyle çelişen noktalar (bu belge geçerlidir)
Bu belge gerçek koşuya dayandığı için proje klasörlerindeki `README.md` beklentileriyle çelişirse **bu belge esas alınır**. Bilinen farklar:
- **P06:** `SlimController` bulgusuz değil, SEC-002 üretir.
- **P20:** `OrdersApi` (`: ControllerBase`) **yakalanır** (SEC-002 ×2).
- **P22:** `Core`⇄`Plugins` farklı yazımlı (slash/case) döngü **yakalanır**; kaçan şey diğer bağımsız döngülerdir (tek bulgu kuralı). `OrderHandlers` SEC-002 yan etkisiyle çıkar.
- **P13:** artık kökte `App.csproj` bulunur (yoksa tarama reddedilirdi).
- **P14:** `NoTests/` için TEST-001 üretilmez (kök bazlı değerlendirme).
- **P10/P16:** klasik csproj için EOL-001/WCF beklentisi *ideal*dir; bugün kaçırılır (§5-1).
- **Tüm projeler:** hedef çerçeve `net10.0`a çekildi (EOL-001 gürültüsünü kesmek için); README'lerdeki `net9.0` ifadeleri eskidir.
- **P29:** README'de belirtilen sırlar yalnız Git geçmişinde; bugünkü sonuç yalnız TEST-001.

## 7. Yeniden üretme (bu belgeyi güncelleme)
Analizörler değiştiğinde tablolar eskir. Harness: Worker'ın `Analyzers/ Common/ Fingerprint/ Orchestration/` kaynak dosyalarını `net9.0` konsol projesine derleyip `ScanOrchestrator.RunAsync(projeKökü, null)` çağırır ve sonucu JSON'a yazar (bu oturumda geçici klasörde; kalıcı değil). Qodrion repo'suna bir `tools/` altı kalıcı betik olarak eklenmesi önerilir; böylece bu belge CI'da otomatik doğrulanabilir (golden test).
