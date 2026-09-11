## QODR-0011 — Sprint 2: Analyzer Engine v1 (Sprint Planı / İndeks)

Tür: Feature (çok parçalı / dalga bazlı — tek session'da bitmez)
Öncelik: High
Tahmini efor: 1 sprint (v6.1 Sprint 2)
Kaynak: v6.1 doküman — bölüm 6 (Analyzer Adapter Contract), bölüm 7
(Analyzer/Scanner tasarımı), bölüm 8 (Rule Catalog — 30 kural), bölüm 18
(Sprint 2 DoD), ayrıca v5.2.6.2 bölüm 6-7 (ilk analyzer seti ve kural
kataloğu — referans, aynı kapsamı netleştirir).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

### Amaç
Analyzer adapter sözleşmesini, canonical finding şemasını ve ilk analyzer
setini (P0 öncelikli 5 analyzer + genişletilmiş rule catalog) kurmak.

### v6.1 Sprint 2 Definition of Done
"En az 15 kural fixture test geçer."

### Kapsam netliği: bu sprint DB/scan orchestration'ı KAPSAMAZ
v6.1'e göre "Finding & Risk Engine" (canonical finding **store**, risk
skoru, gate, lifecycle) ayrı bir sprint'tir (Sprint 3, bkz. gelecekteki
`QODR-002X`). Bu sprint'te analyzer'lar **fixture tabanlı, bağımsız
testlerle** doğrulanır; henüz bir `ScanRun`/DB'ye yazılan `Finding`
tablosuna bağlanmaz. Bu, v6.1'in kendi sprint ayrımıyla tutarlıdır ve
kapsamı MVP-disiplinli tutar (YAGNI).

### Alt görevler (öncelik/bağımlılık sırasına göre)

| # | Task ID | Başlık | Öncelik | Bağımlılık | Durum |
|---|---|---|---|---|---|
| 1 | QODR-0012 | Analyzer Adapter Contract + Canonical Finding şeması + Rule Catalog verisi | P0 | Sprint 1 | completed |
| 2 | QODR-0013 | GitleaksSecretScanner (secret/token/password tespiti) | P0 | QODR-0012 | completed |
| 3 | QODR-0014 | ConfigSecurityAnalyzer (connection string, debug flag, CORS) | P0 | QODR-0012 | completed |
| 4 | QODR-0015 | NuGetDependencyAnalyzer (packages.config/PackageReference envanteri) | P0 | QODR-0012 | completed |
| 5 | QODR-0016 | LegacyDotNetAnalyzer (EOL, WCF, WebForms, QD-LEGACY-*) | P0 | QODR-0012 | completed |
| 6 | QODR-0017 | RoslynArchitectureAnalyzer (katman ihlali, circular reference) | P0 | QODR-0012 | completed |
| 7 | QODR-0018 | DockerfileAnalyzer (root user, healthcheck, :latest) | P1 | QODR-0012 | completed |
| 8 | QODR-0019 | TestDiscoveryAnalyzer (test projesi/framework tespiti) | P1 | QODR-0012 | completed |

Önerilen çalışma sırası: **0012 → (0013, 0014, 0015, 0016 paralel
düşünülebilir ama tek session bir görev ilkesi gereği sırayla) → 0017 →
0018 → 0019**. P0 analyzer'ların 4'ü (0013-0016) görece bağımsızdır;
0017 (Roslyn) en karmaşık olanıdır ve en son yapılması risk azaltır.

### Kararlaştırılması gereken teknik notlar (QODR-0012'de netleşecek)
- **RoslynArchitectureAnalyzer kapsamı**: Tam `MSBuildWorkspace` ile
  solution/proje yükleyip semantic model kurmak yerine, MVP'de yalnızca
  `CSharpSyntaxTree.ParseText` ile syntax-tree seviyesinde (isim/tip
  deseni tabanlı) ihlal tespiti yapılması öneriliyor — `MSBuildWorkspace`
  bağımlılığı (Microsoft.Build.Locator, SDK keşfi vb.) bu ortamda
  kırılgan olabilir ve v6.1 zaten "tip çözümlemesi gerektirmeyen kurallar
  Syntax Tree ile çalışır" ayrımını tanımlıyor (bkz. v6.1 bölüm 5.1).
  Semantic model gerektiren derin analiz Faz 2'ye/Windows Agent'a
  bırakılabilir.
- **GitleaksSecretScanner**: Gerçek `gitleaks` CLI binary'sine bağımlı
  olunmayacak (dış process bağımlılığı, MVP için gereksiz karmaşıklık);
  bilinen secret pattern'leri (AWS key, generic API key, private key
  header, connection string password vb.) regex tabanlı dahili bir
  scanner ile tespit edilecek. İsim analyzer sözleşmesinde korunur.
- **NuGetDependencyAnalyzer "vulnerable package" tespiti**: MVP'de NuGet
  Advisory API'ye canlı bağımlılık kurulmayacak (ağ bağımlılığı, test
  edilebilirliği zorlaştırır); yalnızca envanter çıkarımı (paket adı/
  sürüm, packages.config vs PackageReference ayrımı) yapılacak. Gerçek
  CVE eşleştirmesi Faz 2/roadmap notu olarak işaretlenecek.

### Kapsam dışı (bu sprint'te yapılmayacak)
- Scan orchestration, `ScanRun`/`Finding` DB tabloları (Sprint 3).
- Risk scoring, gate mantığı (Sprint 3).
- Gerçek CVE/NVD entegrasyonu (roadmap).
- Windows Agent üzerinden build/semantic analiz (Faz 2).
- Policy Lite (Sprint 5).

### Ortak kabul kriterleri (sprint genelinde)
1. Her analyzer, `IAnalyzer` sözleşmesini (`Name`, `Version`,
   `CanAnalyze`, `AnalyzeAsync`) uygular.
2. Her analyzer çıktısı canonical `Finding` şemasına uyar (rule_id,
   category, severity, confidence, file_path, line, evidence, vb.).
3. En az 15 kural, fixture proje/dosya yapılarıyla test edilir (pozitif +
   negatif senaryo).
4. Zero-false-positive prensibine uygun: temiz fixture'larda ilgili
   kurallar tetiklenmez.

### Doğrulama stratejisi
- `dotnet test` (yeni `tests/Qodrion.Worker.Tests` altında her analyzer
  için fixture bazlı testler — Sprint 1'deki `ProjectFingerprintScanner`
  testleriyle aynı desen).
- Gerçek proje/repo üzerinde deneme bu ortamda kısıtlı olabilir; asıl
  doğrulama unit/fixture seviyesindedir (Golden Repo doğrulaması Sprint
  8'e aittir).

### Git izinleri
- Değişiklik: Evet
- Commit: Evet (her alt görev tamamlandığında, kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Not
Bu plan dosyası bir indekstir; her alt görev kendi `QODR-00XX` dosyasında
detaylandırılmıştır (`tasks/backlog/`).

---

## Sonuç (2026-09-11)

Durum: **completed** — Sprint 2'nin 8 alt görevinin (5 P0 + 2 P1 + 1 temel)
tamamı tamamlandı.

### Kümülatif sonuç
- **5 analyzer** implemente edildi: GitleaksSecretScanner,
  ConfigSecurityAnalyzer, NuGetDependencyAnalyzer, LegacyDotNetAnalyzer,
  RoslynArchitectureAnalyzer (P0) + DockerfileAnalyzer, TestDiscoveryAnalyzer (P1).
- **45 kural** rule catalog'da tanımlı (Architecture 5, Security 5,
  Config/Dependency 5, Legacy 5, Docker/CI 5 — ConfigDependency kategorisi
  altında DEP-001/002 dahil — ve Test 3).
- `dotnet test` (tüm solution) → **65 Passed**, 0 Failed (15 Api + 50 Worker).
- v6.1 Sprint 2 DoD'si ("en az 15 kural fixture testi geçer") **4 kattan
  fazla aşıldı**.
- Üç teknik ön-karar (syntax-tree tabanlı Roslyn analiz, dahili secret
  regex'leri, statik outdated/vulnerable paket listesi) planlandığı gibi
  uygulandı ve hiçbiri implementasyon sırasında sorun çıkarmadı.

### Bilinen sınırlar (bilinçli MVP kararları, ileride derinleştirilebilir)
- Semantic model / tip çözümlemesi yok (yalnızca syntax-tree + isim/yol
  heuristiği).
- Vulnerable/outdated paket listeleri küçük ve örnek niteliğinde (gerçek
  NVD/NuGet Advisory entegrasyonu roadmap'te).
- Analyzer'lar henüz bir `ScanRun`/DB'ye bağlı değil (Sprint 3'ün konusu).

### Sonraki adım
Kullanıcının Sprint 1'in açık risklerini (Podman/Node.js) doğrulaması,
ardından Sprint 3 (Finding & Risk Engine) planlaması.
