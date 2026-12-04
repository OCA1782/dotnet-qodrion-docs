# Test fixture seti — FOR_QODRION (29 proje) ve golden-scan aracı

**Tarih:** 2026-12-04 · Konum (git DIŞI, yerel): `D:\OCA-TAXTEN\GIT-PROJECTS\DOTNET\TEST_PROJECTS\FOR_QODRION`

## Amaç
Qodrion analizörlerini farklı seviye/kategoride sınamak için kasıtlı kusurlu (ve kontrol amaçlı temiz) 29 .NET projesi. Tüm sırlar/anahtarlar uydurmadır.

| Grup | Projeler | Amaç |
|---|---|---|
| P01–P17 | CleanBaseline, HardcodedSecrets, SqlInjectionApi, AuthzCorsGaps, WeakCrypto, FatController, LayerViolations, CircularReferences, CodeSmells, LegacyWebFormsWcf, EolDotNetTargets, VulnerableDependencies, DockerInsecure, NoTestsNoCi, WebConfigMisconfig, KitchenSinkMonolith, FalsePositiveTraps | Mevcut kuralların doğruluğu (precision) |
| P18–P29 | TaintedDataFlow, ObfuscatedSecrets, AuthLogicFlaws, ConcurrencyAsyncBugs, HiddenArchitectureCycles, SupplyChainTraps, AnalyzerEvasionLayout, PerformanceReliability, PrivacyAndTlsFlaws, BuildWarningSuppression, LargeSolutionNeedles, GitHistorySecrets | Kör nokta / recall (kaçırılması beklenenler) |

Her klasörde `README.md` (niyet), kökte `README.md` (indeks). P29 kendi başına küçük bir git reposudur (geçmişte sır; yerel `fixture` kimliği).

**Neden git'te değil:** fixture'lar gerçek biçimli sahte sırlar (AKIA…, sk_live_…, özel anahtar başlığı) içerir; GitHub push protection/secret scanning'i tetikler. Kalıcı saklama için repo dışı yedek veya şifreli arşiv önerilir; gerekirse sırlar üretim sırasında (betikle) oluşturulacak şekilde yeniden tasarlanabilir.

## Gerçek çıktı (altın referans)
`for-qodrion-beklenen-sonuclar.md` (bu klasör): analizörlerin 29 projeye karşı **gerçekten çalıştırılmasıyla** üretilen beklenen çıktılar (162 bulgu), kaçırılan ideal bulgular ve bu koşuda keşfedilen kural hataları. Qodrion API/UI sonuçları bununla karşılaştırılarak teyit edilir.

## golden-scan aracı
`dotnet-qodrion/tools/golden-scan/` — Worker analizörlerini kaynak olarak derleyip fixture kökünü tarar, normalize sonucu `expected.json` ile karşılaştırır (`--check`), yeniler (`--update`). Sabit saat (varsayılan 2026-12-04; EOL tarihe duyarlı). Ayrıntı: aracın README'si. Host'ta yalnız SDK 8/9 varsa `-p:GOLDEN_TFM=net9.0`.
Doğrulama: `--update` ardından `--check` → 29 proje/162 bulgu birebir; `--today 2027-12-01` ile fark üretir (tarih duyarlılığı kanıtı).

## Fixture seti ile ilgili kararlar
- Hedef çerçeve `net10.0` (net9.0 bugünkü tarihte EOL → her projeye Critical EOL-001 gürültüsü girerdi); yalnız P10/P11/P16/P27(Legacy) bilerek eski hedef kullanır.
- Beklenti dokümanı gerçek koşuya dayanır; proje README'leriyle çelişirse beklenti dokümanı geçerlidir (§6 orada).
