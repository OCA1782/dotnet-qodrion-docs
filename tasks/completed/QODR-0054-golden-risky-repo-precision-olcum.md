## QODR-0054 — Golden Risky Repo Fixture + Precision Ölçüm Harness

Tür: Task
Öncelik: High
Tahmini efor: 1 gün
Parent: QODR-0053 (Sprint 8 planı)
Bağımlılık: Sprint 1-6 (mevcut analyzer'lar)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Worker`, yeni fixture repo)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 17, satır 3 — "Golden Risky Repo"):
"30 bilinçli ihlal: 6 kategori x 5 → Critical/High precision %85+."

Mevcut durum:
- `BuiltInRuleCatalog`'da (`src/Qodrion.Api/PolicyLite/BuiltInRuleCatalog.cs`)
  26 kural, 6 aktif kategori: `Architecture` (5), `Security` (5),
  `ConfigDependency` (5), `Legacy` (5), `DockerCi` (3), `Test` (3).
- Analyzer fixture testleri (Sprint 1-6) her kural için izole
  positive/negative örnekler içeriyor — ama bunlar tek dosyalık birim
  testler; gerçekçi, çok dosyalı bir "repo" simülasyonu yok.

Kapsam:
- Yeni bir fixture .NET solution (ör.
  `tests/fixtures/golden-risky-repo/` veya `tests/Qodrion.Worker.Tests`
  altında bir alt klasör — kesin konum bu görevde belirlenir): birkaç
  proje (bir Web API projesi, bir Domain/Infrastructure projesi, 1-2
  Dockerfile, kısmi bir test projesi) — toplam **30 bilinçli ihlal**,
  kategori başına 5 (`DockerCi`/`Test`'te kural tekrarıyla — bkz.
  QODR-0053 mimari kararı).
- Her ihlalin hangi `RuleId`'yi, hangi dosya/satırda tetiklemesi
  gerektiği bir manifest dosyasında (`expected-findings.json` benzeri)
  belgelenir.
- Precision ölçüm harness'i: mevcut analyzer pipeline'ını bu fixture
  repo üzerinde çalıştırıp üretilen bulguları manifest'le karşılaştıran,
  Critical/High precision hesaplayan bir entegrasyon testi/araç.
  Precision = (manifest'teki beklenen bulguyla eşleşen gerçek pozitif
  sayısı) / (üretilen tüm Critical/High bulgu sayısı).

Kapsam dışı:
- Recall ölçümü (bu fixture "temiz" bir repo değil, kasıtlı ihlal
  içerdiği için recall değil yalnızca precision anlamlıdır — recall
  gerçek repolarla ölçülür, bkz. QODR-0055).

Kabul kriterleri:
1. Fixture repo, manifestte belirtilen 30 ihlali içerir (6 kategori x 5,
   `DockerCi`/`Test` hariç diğer 4 kategoride her kural tam olarak 1 kez).
2. Precision harness, fixture üzerinde çalıştırıldığında Critical/High
   precision ≥ %85 raporlar.
3. Harness, gerçek pozitif ve yanlış pozitif sayılarını ayrı ayrı
   raporlar (precision hesabının şeffaf/denetlenebilir olması için).
4. Manifestte olmayan (beklenmeyen) bir bulgu üretilirse harness bunu
   açıkça "unexpected finding" olarak işaretler (sessizce yutulmaz).

Doğrulama:
- `dotnet test` — yeni bir entegrasyon testi, gerçek analyzer'ları
  fixture repo üzerinde çalıştırıp precision hesaplar ve ≥ %85
  assertion'ı yapar.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

Kapsam düzeltmesi — Security kategorisi gerçeği (uygulamaya başlamadan
önce keşfedildi): `BuiltInRuleCatalog`'da tanımlı 5 Security kuralından
(`SEC-001..005`) yalnızca **`QD-DOTNET-SEC-001`** (`GitleaksSecretScanner`)
fiilen bir Worker analyzer'ı tarafından üretiliyor; `SEC-002..005`
(`GitleaksSecretScanner` dışındaki hayali "auth attribute eksik/CORS/
weak crypto/SQL injection" kuralları) katalogda tanımlı ama henüz
hiçbir analyzer tarafından üretilmiyor (bkz. `BuiltInRuleCatalog`'un
kendi XML doc yorumu: "... veya RuleCatalog.All içinde tanımlı ama
henüz bir analyzer tarafından üretilmeyen ..."). Bu nedenle görev
dosyasındaki "6 kategori x 5, DockerCi/Test hariç her kural tam 1 kez"
varsayımı Security için geçersizdi — Security'nin 5 örneği, tek kuralın
(`SEC-001`) 5 ayrı örneği olarak kurgulandı (3'ü izole dosyada, 2'si
ConfigDependency ihlallerinin — `CONFIG-001` connection-string password,
`CONFIG-003` JSON secret-key — doğal, kasıtlı olarak kabul edilmiş yan
etkisi: aynı satırdaki "password=.../"apikey":"..." metni hem
`ConfigSecurityAnalyzer` hem `GitleaksSecretScanner` tarafından bağımsızca
eşleşiyor; bu iki analyzer'ın meşru bir üst üste binmesi, gerçek
sistemde de aynen olur — kaçınılması hedeflenmedi).

Uygulanan:
- `tests/Qodrion.Worker.Tests/GoldenRepo/GoldenRepoFixture.cs`: golden
  repo'yu geçici bir dizinde oluşturan statik `BuildAsync()` +
  `ExpectedFindingCounts` manifesti (`Dictionary<RuleId, ExpectedCount>`,
  toplam 30) — her dosya, ilgili analyzer'ın kendi birim testinde zaten
  doğrulanmış tetikleyici içerik desenini kullanır (analyzer kaynak
  kodu tek tek okunarak, ör. `RoslynArchitectureAnalyzer`'ın `Application`/
  `Domain` klasör-adı sezgisi, `TestDiscoveryAnalyzer`'ın `TEST-001`/
  `TEST-005`'in **repo-geneli ve birbirini dışlayan** doğası — bkz.
  aşağıdaki "ampirik doğrulama" notu).
- `tests/Qodrion.Worker.Tests/GoldenRepoPrecisionTests.cs`: 2 test —
  (1) tam manifest eşleşmesi (`unexpected rule id` de dahil, her
  `RuleId` için beklenen sayı) + toplam 30 bulgu; (2) Critical/High
  precision ≥ %85 (gerçek pozitif/toplam Critical-High oranı).

Ampirik doğrulama notu: Analyzer kaynak kodları (regex'ler, JSON/XML
yürüyüş mantığı) statik olarak izlenerek fixture tasarlandı, ardından
**gerçekten çalıştırılıp** doğrulandı — ilk çalıştırmada `ARCH-005`
(circular project reference) beklenmedik şekilde 0 kez üretildi; kök
neden, `ProjA/ProjB` klasör adlarıyla `ProjectReference Include="..\B\
B.csproj"` (orijinal analyzer testinden kopyalanan, ama "A"/"B" klasör
adlarına göre yazılmış) relative path'i arasındaki uyumsuzluktu — path
`..\ProjB\B.csproj` olarak düzeltilince sorun çözüldü. Bu, "harness'i
gerçekten çalıştırıp doğrula" yaklaşımının (yalnızca statik okumaya
güvenmemenin) değerini doğruladı.

Doğrulama:
- `dotnet build`: 0 hata.
- `dotnet test` (Worker): golden repo testleri dahil **2/2 geçti** —
  30/30 beklenen bulgu (fazlasız/eksiksiz), Critical/High precision
  %100 (15/15 — hiç yanlış pozitif yok).
- `dotnet test` (tüm çözüm): **236 toplam** (169 Api + 67 Worker) —
  hepsi geçti.

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Fixture, manifestte belirtilen 30 ihlali içerir (6 kategori x 5) | ✅ (Security kapsamı yukarıdaki düzeltmeyle) |
| 2 | Precision harness Critical/High precision ≥ %85 raporlar | ✅ %100 (15/15) |
| 3 | Harness gerçek pozitif/yanlış pozitif sayılarını ayrı raporlar | ✅ assertion mesajında TP/FP/toplam |
| 4 | Manifestte olmayan bulgu "unexpected finding" olarak işaretlenir | ✅ `unexpectedRuleIds` kontrolü |

Kapsam dışı bırakılanlar (plana uygun): Recall ölçümü — QODR-0055.

### Sonradan güncelleme (QODR-0055 sırasında)

QODR-0055'in gerçek repo doğrulaması, `GitleaksSecretScanner`'da ciddi
bir false-positive kaynağı ortaya çıkardı ve `GenericSecretAssignmentPattern`
düzeltildi (değer artık zorunlu tırnak içinde eşleşiyor — bkz. QODR-0055
sonuç notu). Bu düzeltmenin yan etkisiyle, bu görevdeki `web.config`
(`CONFIG-001`) dosyasının ürettiği `SEC-001` yan etkisi kayboldu (değer
tırnaksızdı). `GoldenRepoFixture.cs`'e 4. bir izole Security dosyası
(`ApiToken.txt`) eklenerek Security kategorisi 5'te sabit tutuldu;
`GoldenRepoPrecisionTests` değişiklik olmadan 30/30 ve %100 precision
üretmeye devam ediyor. Detay: `docs/qodrion/architecture/
qodr-0055-real-repo-validation-raporu.md`.
