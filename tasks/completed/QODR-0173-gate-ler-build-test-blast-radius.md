# QODR-0173 — Build/Test→Block, beş gate, gerçek Blast Radius / Test Coverage sinyali, kategori skoru

Durum: **uygulandı ve doğrulandı** (2026-12-05; sonuçlar "Doğrulama"da; **GitHub CI ve E2E push sonrası doğrulanmalı**). Kaynak: `architecture/qodr-0166-v61-izlenebilirlik-matrisi.md`, `architecture/qodr-0155-v6-1-uyum-denetimi.md`.

## Sorun
Blast Radius ve Test Coverage Risk sahte sinyaldi (tek dosyadaki bulgu sayısı / TEST-* bulgusu varlığı); Build/Test sonucu Block üretmiyordu (`buildTestEnabled=true` 400 ile reddediliyordu); kategori skoru yoktu; tek gate vardı.

## Kapsam (kullanıcı kararı: hesaplama + build/test motoru)
| Parça | Uygulama |
|---|---|
| **Blast Radius** | Worker `ProjectDependencyGraph`: `.csproj` `ProjectReference` grafı → her (test olmayan) proje için **doğrudan+dolaylı bağımlı proje sayısı** (döngü/bozuk/eksik referansa dayanıklı). API faktörü: bulgunun sahibi proje = dosya yolunu kapsayan **en derin** proje klasörü; faktör = `Dependents / (Toplam−1) × 100`, en etkili bulgu esas. Test projeleri düğüm değil. Hiçbir projede olmayan dosya (Dockerfile, CI) 0 katkı. Tek projeli depo 0 (şişirilmiş 100 değil). Graf yoksa eski yaklaşıklık. |
| **Test Coverage Risk** | Ölçülen satır kapsamının tümleyeni: `100 − kapsam%`. Kapsam, Build/Test koşusunda coverlet Cobertura raporlarından **satır sayıları toplanarak** (oranların ortalaması değil) hesaplanır. Ölçülmediyse eski ikili yaklaşıklık. |
| **Faktör kaynağı** | `RiskFactorBreakdown.BlastRadiusSource` (`DependencyGraph`\|`FileProxy`) ve `TestCoverageSource` (`Coverage`\|`RuleProxy`); API `RiskScoreResponse.blastRadiusSource/testCoverageRiskSource`; UI yaklaşık değerlere "yaklaşık" rozeti koyar (sahte kesinlik yok). |
| **Kategori skoru** | Aynı 5 faktörlü model, her `FindingCategory` için yalnızca o kategorinin bulgularına uygulanır (bulgusuz kategori 0). `RiskScore.CategoryScoresJson`; API `categoryScores`; UI "Kategori skorları". |
| **Beş gate** | `GateMatrix` (saf, DB'siz): **BuildTest, Security, Policy, ReleaseRisk, PostRemediation** (adlar v5.2.6.2'den; v6.1 yalnız tek gate tanımlar). `RiskScore.GatesJson`; **`GateResult` = değerlendirilen gate'lerin en kötüsü** (bilgi amaçlı Policy hariç; `GateMatrix.AdvisoryGates`). |
| **Build/Test→Block** | Build ya da test başarısız → **Block** (skor 0 olsa bile). Zaman aşımı veya "istendi ama çalıştırılamadı" → **Warn** (doğrulama yapılamadı: "geçti" denemez, bloklamak da haksızlık). İstenmediyse `NotEvaluated` (genel kararı etkilemez). |
| **Build/Test motoru** | Worker `BuildTestRunner` + `ProcessExecutor`: `dotnet build` → `dotnet test --no-build --logger trx --collect:"XPlat Code Coverage"`. Hedef: kökteki `.sln/.slnx` (tek hedef), yoksa `.csproj`'lar (≤20; testte yalnız test projeleri). TRX → test sayıları; Cobertura → kapsam. `ScanRun.BuildTestResultJson`; `ScanRunResponse.buildTest`. |
| **API/UI** | `buildTestEnabled=true` artık kabul edilir ve Worker'a iletilir. Tarama formunda onay kutusu (varsayılan kapalı, uyarılı ipucu). Risk panelinde Gate kararları, Kategori skorları, Build/Test özeti. OpenAPI anlık görüntüsü + TS tipleri + sözleşme testi güncellendi. |

### Gate kuralları (kesin)
| Gate | Kural |
|---|---|
| BuildTest | istenmedi→NotEvaluated · Passed→Pass · BuildFailed/TestsFailed→**Block** · TimedOut/NotRun/sonuçsuz→Warn |
| Security | Critical+Security bulgusu→**Block** (eşikten bağımsız, mevcut kural); aksi Pass |
| ReleaseRisk | skor ≥ Block eşiği→Block, ≥ Warn eşiği→Warn (tenant `GateThresholdConfig`, varsayılan 40/70) |
| Policy | aktif pack'te kapatılmış kural(lar) **High/Critical** bulguyu gizlediyse Warn ("riskli rule disable", v6.1 §10); aksi Pass. **YALNIZCA BİLGİ (advisory): genel kararı etkilemez** — kural kapatma zaten Admin+gerekçe+audit ister, bilinçli karar her taramada sürekli Warn üretmemeli (ve mevcut davranış: gizlenen bulgular skora/gate'e girmez). Gerçek kodda yakalandı: mevcut `ScanResultConsumerPolicyFilteringTests` ilk sürümde kırıldı. |
| PostRemediation | Fixed bulgu bu taramada yeniden çıktıysa (Reopened): High/Critical→Block, diğer→Warn; aksi Pass |

**Geriye dönük etki:** Security+ReleaseRisk birlikte eski `GateEvaluator.Evaluate` ile aynı sonucu verir (`GateEvaluator` korundu). Yeni davranış yalnızca Build/Test istenen taramalarda ve yeniden-açılma (PostRemediation) durumunda genel kararı değiştirir.

## Güvenlik (ÖNEMLİ — build/test taranan kodu ÇALIŞTIRIR)
MSBuild hedefleri, analyzer/source-generator'lar ve testler keyfi kod yürütür. Alınan **süreç düzeyi** önlemler:
- **Operatör opt-in'i:** `BuildTest:Enabled` (compose: `QODRION_BUILDTEST_ENABLED`) **varsayılan false**; scan isteğindeki `buildTestEnabled` tek başına yetmez. Kapalıyken istek `NotRun` + gerekçe döner (sessiz atlama yok).
- **Çalışma zamanı imajında SDK yok** → varsayılan imajda Build/Test zaten `NotRun` ("dotnet SDK bulunamadı"). SDK'lı imaj: `RUNTIME_IMAGE` build-arg (`QODRION_WORKER_RUNTIME_IMAGE`).
- **Sır sızdırmama:** çocuk sürecin ortamı **temizlenir**; yalnızca izin listesi (PATH, DOTNET_ROOT, SystemRoot…) + geçici HOME/NuGet/TEMP geçer. Worker'ın RabbitMQ/DB parolaları çocuğa geçmez (testle kanıtlı).
- **Kaynak bütünlüğü:** kullanıcının kendi klasörü (yerel yol) geçici bir **kopyaya** alınıp orada build edilir → orijinale `bin/obj` yazılmaz; git clone zaten tek kullanımlık.
- **Sınırlar:** build 300 sn, test 600 sn (yapılandırılabilir); zaman aşımında **süreç ağacı öldürülür**; yakalanan çıktı 200k karakterle, DB/mesaja taşınan kuyruk 4000 karakterle sınırlı; çıktıdaki çalışma klasörü yolları `<workdir>` ile maskelenir.
- **XML:** TRX/Cobertura güvenilmeyen koddan üretilir → `DtdProcessing.Ignore`, `XmlResolver=null` (XXE yok; coverlet çıktısı DOCTYPE içerir, varsayılan ayrıştırıcı reddederdi — gerçek koşuda yakalandı).
- **Kapsam dışı / UYARI:** bu, kapsayıcı/VM izolasyonunun **yerini tutmaz**. Ağ erişimi (NuGet restore için) açıktır; kötü niyetli kod Worker kapsayıcısının dosya sistemine/ağına erişebilir. **Güvenilmeyen kod için Build/Test'i yalnızca ayrı, sırsız, kısıtlı bir Worker örneğinde etkinleştirin.** Sertleştirme (ayrı sandbox konteyneri, egress filtresi, kaynak limiti/cgroup, non-root) ayrı görev adayıdır.

## Mesaj sözleşmesi
`ScanCompleted.Signals` (opsiyonel → geriye dönük uyumlu): `ProjectImpacts[]` (klasör mutlak yolu, ad, bağımlı sayısı, toplam) ve `BuildTest` (outcome, hata/uyarı, test sayıları, kapsam, neden, çıktı kuyruğu). Outbox/idempotency/dead-letter: mevcut `ScanResultConsumer` tek işlemde yazar; yeni mesaj/kuyruk yok.

## Migration
`20261204212628_AddBuildTestGatesAndCategoryScores`: `ScanRuns.BuildTestResultJson`, `RiskScores.GatesJson`, `RiskScores.CategoryScoresJson` (hepsi nullable `text`; geri doldurma yok — eski skorlarda `gates/categoryScores` null, kaynaklar `FileProxy/RuleProxy` görünür).

## Testler
- **Api `BuildTestGatesAndSignalsTests`** (kesin değer): Blast Radius (iç içe proje→en derin, yaprak=0, tek proje=0, proje dışı=0, ters eğik çizgi, önek tuzağı `Core`≠`CoreExtras`, en etkili bulgu, graf yoksa proxy), Coverage Risk (100/80/33.3/0, ölçüm proxy'yi geçer), tam ağırlıklı skor (63.4→63; sinyalsiz 52), kategori skorları (52 / 24 / diğerleri 0), gate matrisi (5 gate, BuildTest tüm sonuçlar, Security, ReleaseRisk sınırları 39/40/69/70 + tenant eşikleri, Policy, PostRemediation, genel=en kötü), tüketici entegrasyonu (build hatası→Block, graf+kapsam kaynakları, sinyalsiz eski davranış, politika gizleme, yeniden açılma).
- **Worker `BuildTestEngineTests`**: ayrıştırıcılar (MSBuild özeti, TRX, Cobertura+DOCTYPE+XXE, satır-sayısı birleştirme, maskeli kuyruk), bağımlılık grafı (dolaylı, test projesi hariç, döngü/bozuk/eksik), runner sahte yürütücüyle (kapalı, SDK yok, hedef yok, Passed, BuildFailed, TestsFailed, crash, timeout, kopya/sandbox, **ortamda sır yok**, proje sınırı, çift sayım yok), gerçek süreç yürütücü (temiz ortam, süreç ağacı timeout'u, başlatılamadı, iptal), ScanWorker sinyalleri.
- **Worker `BuildTestRealDotnetTests`:** GERÇEK `dotnet build/test`: geçerli proje Passed (orijinale yazılmaz), derleme hatası BuildFailed (maskeli), xunit+coverlet ile başarısız test + kapsam (**opt-in:** `QODRION_TEST_REAL_DOTNET_TESTS=1`, NuGet gerekir; koşuldu). Kütüphane ve test projesi AYRI olmalı (coverlet test derlemesinin kendisini ölçmez; tek projeli fixture'da kapsam 0 satır çıkar → `null`).
- **Web:** gate matrisi/kategori skorları/yaklaşık rozeti/Build-Test özeti, tarama formu `buildTestEnabled`, `contract.test.ts` (`BuildTestResultResponse` + `ScanRunResponse.buildTest`), `api.test.ts`.
- `ScanModeTests`: eski "buildTestEnabled reddedilir" testi "kabul edilir ve saklanır"a çevrildi.
- **Mutasyon (kabul ölçütü ≥%80):** `GateMatrix.cs` Stryker kapsamına eklendi; sonuç aşağıda.

## Doğrulama (2026-12-05, Docker)
- **Backend (PostgreSQL + RabbitMQ, gerçek-dotnet testleri açık): 830 test, 0 hata, 0 atlama** — Api 614, Worker 208, WindowsAgent 8; satır kapsamı Api %94,03 · Worker %93,14 · WindowsAgent %82,49.
- **Web:** 434/434, satır %94,5 / dal %83,29; `tsc --noEmit` ve ESLint temiz; OpenAPI anlık görüntüsü + `openapi.d.ts` yenilendi.
- **Mutasyon:** `RiskScoreCalculator` + `GateMatrix` → **%83,81** (105 mutant: 88 öldü, 17 yaşadı — hepsi gate açıklama metinleri). Kabul ölçütü ≥%80 sağlandı.
- Yolda yakalanan hatalar: DOCTYPE'lı Cobertura (kapsam hep null), coverlet'in test derlemesini ölçmemesi, Policy gate'in mevcut testi kırması (→ advisory), test hijyeni kuralı, web `api.test.ts` gövde beklentisi.
- **Koşulmadı:** E2E (Playwright/canlı API), GitHub CI, SDK'lı Worker imajıyla canlı yığın. Ayrıntılı test listesi: `operations/qodr-0173-test-listesi.md`.

## Kalanlar / bilinçli sınırlar
- **Sandbox sertleştirme** (yukarıdaki uyarı): ayrı kapsayıcı, egress filtresi, cgroup limiti, non-root — ayrı görev.
- Build/Test yalnız **.NET** (`dotnet`); `packages.config`/.NET Framework projeleri Windows Agent akışında (QODR-0057) kalır.
- Çoklu `.csproj` (çözümsüz) hedeflerinde her proje ayrı `dotnet build` edilir; tek çözüm dosyası varsa tek hedef.
- Blast Radius yalnız `ProjectReference` grafına bakar (NuGet paketi olarak paylaşılan iç kütüphaneler görünmez); bulgusu modül dışı dosyada (CI, Dockerfile) olan riskin yayılımı 0 sayılır.
- Politika gate'i "kapatılmış kural gizledi" ile sınırlı; politika motoru (kural bazlı Block/Warn eylemleri) yok.
- Gate sonuçları için ayrı geçmiş/trend yok; `GateOverride` (Break-Glass) yalnız genel Block'u aşar, tek tek gate'leri değil.
