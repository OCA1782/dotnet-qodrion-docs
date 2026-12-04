# QODR-0173 — Yapılan testlerin listesi (ne, neden, işe yaradığı, beklenti, sonuç/bulgu, öneri)

Tarih: 2026-12-05 · Ortam: Docker `mcr.microsoft.com/dotnet/sdk:10.0` (+ `postgres:17`, `rabbitmq:4-alpine`), web host Node. Ana makinede yalnız .NET SDK 9 var → backend her zaman Docker'da.

## A. Özet tablo
| # | Test | Sonuç |
|---|---|---|
| 1 | Backend tam takım (Api + Worker + WindowsAgent, PostgreSQL + RabbitMQ, gerçek `dotnet` testleri açık) | **830/830 geçti** (Api 614, Worker 208, WindowsAgent 8); satır kapsamı Api %94,03 · Worker %93,14 · WindowsAgent %82,49 |
| 2 | Web tam takım + kapsam | **434/434**, satır %94,5 / dal %83,29, eşikler tamam |
| 3 | Mutasyon (Stryker) `RiskScoreCalculator` + `GateMatrix` | **%83,81** (hedef ≥%80): 105 mutant, 88 öldü, 17 yaşadı |
| 4 | Gerçek `dotnet build/test` uçtan uca | 3/3 (xunit+coverlet dahil) |
| 5 | Typecheck + ESLint | temiz |
| 6 | OpenAPI anlık görüntü + sözleşme kilidi | güncellendi, geçti |
| 7 | Gerçek PostgreSQL migration | geçti (QODR-0171 testi + yeni migration uygulandı) |
| — | **E2E (Playwright/canlı API) ve GitHub CI** | **KOŞULMADI** — push sonrası doğrulanmalı |

## B. Ayrıntılı liste

### B1. Api — `BuildTestGatesAndSignalsTests` (kesin değer, saf birim + tüketici)
| Konu | Neden | İşe yaradığı | Beklenti | Sonuç / bulgu | Öneri |
|---|---|---|---|---|---|
| Blast Radius: sahip projeye göre bağımlı oranı (67 / 0 / 100 / proje-dışı 0 / ters eğik çizgi / `Core`≠`CoreExtras` önek tuzağı / en etkili bulgu / tek proje 0) | Eski sinyal "tek dosyadaki bulgu sayısı"ydı: gerçek etkiyi ölçmüyordu. Önek eşleşmesi ve yol biçimi klasik hata kaynağı | Faktörün gerçekten graf kuralıyla hesaplandığını ve uç durumları kilitler | Her satır elle hesaplanmış kesin sayı | Geçti. Önek tuzağı testi `/Core/` sonuna `/` eklenerek korunuyor | Yol karşılaştırması büyük/küçük harf duyarsız; Linux'ta aynı klasörün farklı harfli iki hâli varsa yanlış eşleşir — nadir, izlemeye alın |
| Graf yokken eski yaklaşıklık (`FileProxy`, 60) | Geriye dönük uyum: .csproj'suz repo / eski Worker | Yeni mantık eski taramaları bozmuyor | 3 bulgu/dosya → 60, kaynak etiketi `FileProxy` | Geçti | — |
| Test Coverage Risk: %100/80/33,3/0 → 0/20/67/100; ölçüm proxy'yi geçer; ölçüm yoksa ikili proxy | Sahte ikili sinyalin yerine ölçülen kapsam | 100−kapsam formülünü ve öncelik sırasını kilitler | Kesin değerler | Geçti | — |
| Tam ağırlıklı skor (63,4→63) ve sinyalsiz eski skor (52) | Ağırlıklar (40/20/20/10/10) ve geriye dönük eşdeğerlik | Formül değişmeden sinyallerin yer değiştirdiğini kanıtlar | 28+10+13,4+2+10; 28+10+4+0+10 | Geçti | — |
| Kategori skorları (Security 52, Maintainability 24, diğerleri 0, tüm kategori anahtarları) | Spec "kategori skoru" istiyor, yoktu | Aynı model alt kümeye uygulanıyor | Elle hesap | Geçti | Kategori skorunun gate'e etkisi yok (bilinçli); istenirse ayrı eşik görevi |
| Gate matrisi: 5 gate, BuildTest tüm sonuçlar (Passed/BuildFailed/TestsFailed/TimedOut/NotRun/sonuçsuz/istenmedi), Security, ReleaseRisk 39/40/69/70 + tenant eşiği, PostRemediation, genel=en kötü | Build/Test→Block ana kabul ölçütü; sınır değerlerde off-by-one riski | Karar tablosunun tamamı sabitlenir (Build hatası skor 0'da bile Block) | Tablo bölüm "Gate kuralları" | Geçti | — |
| Policy gate **advisory** testi | İlk sürümde Policy genel kararı değiştiriyordu | Genel karar etkilenmez, gate görünür | Policy Warn + genel Pass | **Bulgu (kendi hatam):** mevcut `ScanResultConsumerPolicyFilteringTests` Pass beklerken Warn aldı → Policy gate bilgi amaçlı yapıldı (`AdvisoryGates`) | Policy'yi gerçekten kapı yapmak istenirse önce "kapatılmış kural" için ürün kararı (hangi kural, hangi eylem) gerekir |
| Tüketici entegrasyonu (build hatası→Block ama ReleaseRisk Pass; graf+kapsam kaynakları kaydı; sinyalsiz eski davranış; politika gizleme; Fixed bulgunun yeniden çıkışı→PostRemediation Block) | Birim doğru olsa da DB'ye yazım/bağlama hatası olabilir | `ScanCompleted` → RiskScore/ScanRun uçtan uca | JSON alanları + GateResult | Geçti | Gerçek PostgreSQL ile de koşmak için tüketici testleri PG fixture'ına taşınabilir (şimdilik InMemory) |

### B2. Api — `ScanModeTests` (değişen test)
Eski "buildTestEnabled=true reddedilir" → "kabul edilir ve saklanır, kuyruğa alınır". **Neden:** davranış bilerek değişti. **Sonuç:** geçti. **Öneri:** Worker'a `BuildTestEnabled` değerinin gerçekten gittiği (outbox yükü şifreli) bir E2E ile doğrulanmalı.

### B3. Worker — `BuildTestEngineTests` (süreç dışı, hızlı)
| Konu | Neden | İşe yaradığı | Sonuç / bulgu | Öneri |
|---|---|---|---|---|
| MSBuild özeti, TRX, Cobertura ayrıştırma | Karar bu sayılara dayanıyor | Hatalı/boş girdide çökmez, 0/null döner | Geçti | — |
| **Cobertura + DOCTYPE + XXE** | Güvenilmeyen koddan üretilen XML | Dış varlık çözülmez; coverlet'in DOCTYPE'ını okur | **Gerçek koşuda yakalandı:** `XDocument.Parse` coverlet çıktısını reddediyordu → kapsam hep `null`. `DtdProcessing.Ignore` + `XmlResolver=null` | XML okuyan her yeni yerde aynı güvenli yardımcıyı kullanın |
| Satır sayılarıyla birleştirme (54,5), çift sayım yok | Oranların ortalaması yanıltıcı; coverlet raporu iki yere yazıyor | Doğru kapsam | Geçti (çift kopya `In/` klasörü dışlanıyor) | — |
| Bağımlılık grafı: dolaylı bağımlı, test projesi hariç, döngü/bozuk/eksik referans/boş repo | Blast Radius girdisi | Grafın dayanıklılığı | Geçti | `Directory.Build.props`/`Include` joker karakterleri ve `.sln` dışı referanslar desteklenmiyor |
| Runner (sahte yürütücü): kapalı, SDK yok, hedef yok, Passed, BuildFailed (maskeli+sınırlı), TestsFailed, TRX'siz crash, zaman aşımı, kopya/sandbox, proje sınırı | Tüm sonuç dalları ve güvenlik özellikleri | Ağ/SDK olmadan her dal doğrulanır | Geçti | — |
| **Ortamda sır yok** | Build/Test kodu çalıştırır; Worker parolaları sızmamalı | RabbitMq__* ve rastgele değişken çocuğa geçmiyor | Geçti | Konteyner düzeyi izolasyon yine şart |
| Gerçek süreç yürütücü: temiz ortam, süreç ağacı zaman aşımı, başlatılamadı, iptal | Zombi/asılı süreç riski | Zaman aşımında süreç ağacı ölür | Geçti (Linux'ta `sh`, Windows'ta `cmd/powershell` dalları) | — |
| `ComputeSignalsAsync`: graf her taramada, build/test yalnız istenince; runner çökerse `NotRun` | Scan asla düşmemeli | İstisna yutulup `NotRun` | Geçti | — |

### B4. Worker — `BuildTestRealDotnetTests` (gerçek `dotnet`)
| Konu | Neden | Sonuç / bulgu | Öneri |
|---|---|---|---|
| Geçerli proje → Passed, orijinale `bin/obj` yazılmaz | Kullanıcının klasörünü kirletme riski | Geçti | — |
| Derleme hatası → BuildFailed, `CS…` kuyruğu, yol maskeli | Teşhis çıktısı sızıntısı | Geçti | — |
| xunit+coverlet: 3 test (1 başarısız) → TestsFailed + kapsam (opt-in `QODRION_TEST_REAL_DOTNET_TESTS=1`) | Sahte yürütücüyle yakalanamayan gerçek biçimler | **İki gerçek bulgu:** (1) DOCTYPE'lı Cobertura; (2) tek projede coverlet test derlemesini ölçmez → `lines-valid=0`; fixture kütüphane+test olarak ayrıldı. Ayrıca `dotnet test` yalnız test projelerine verilecek şekilde düzeltildi | CI'da bu testi NuGet erişimi olan bir işte düzenli koşturun |

### B5. Web
| Test | Neden | Sonuç |
|---|---|---|
| `risk-gates.test.tsx` (gate listesi/etiket, eski kayıt, kategori skor sırası, "yaklaşık" rozeti, Build/Test özeti) | Kullanıcı gate kararını ve değerin gerçek mi yaklaşık mı olduğunu görmeli | Geçti |
| `scan-mode.test.tsx` (onay kutusu varsayılan kapalı, işaretlenince `buildTestEnabled:true`, aksi `false`) | Güvenlik açısından açık rıza | Geçti |
| `contract.test.ts` + `api.test.ts` | OpenAPI ile elle tip sapmasını derleme zamanında yakalar | **Bulgu:** OpenAPI tamsayıları `number\|string` üretiyor → `NormInt` yardımcısı eklendi; `api.test.ts` gövde beklentisi güncellendi (ilk tam koşuda 1 başarısız) |

### B6. Hijyen / yan etki testleri
- `TestHygieneTests`: süreç-genel ortam değişkeni değiştiren test seri koleksiyonda olmalı. **Bulgu:** yeni dosyam kuralı ihlal etti (iki turda düzeltildi: kural dosyada `DisableParallelization = true` metnini arıyor → kendi `CollectionDefinition`'ı eklendi). **Öneri:** kuralı regex yerine `[Collection]` yansıması ile yapın (yanıltıcı kırmızı).
- `ScanResultConsumerPolicyFilteringTests`: mevcut davranış koruması (yukarıda Policy bulgusu).

### B7. Mutasyon (Stryker, `GateMatrix` + `RiskScoreCalculator`)
Neden: kabul ölçütü "mutasyon ≥%80" — testler değer assert ediyor mu, yoksa sadece çalışıyor mu. **Sonuç %83,81**; 17 yaşayan mutantın hepsi `GateMatrix` içindeki **açıklama metinleri** (reason string'leri: ör. "Build ve testler başarılı.") — karar mantığı mutantı yaşamadı. **Öneri:** reason metinleri UI'da gösteriliyor; istenirse tam metin assert'leri eklenip %95+ yapılabilir (düşük değer). `GateMatrix.cs` `stryker-config.json` kapsamına eklendi.

### B8. Migration + şema
`AddBuildTestGatesAndCategoryScores` Docker'da `dotnet-ef` ile üretildi; gerçek PostgreSQL'de önceki migration testi yeni zincirle geçti (3 nullable `text` kolon, geri doldurma gerekmez). **Öneri:** `Down` yolu ayrıca denenmedi (rutin).

## C. Yapılamayanlar / riskler
1. **E2E ve GitHub CI koşulmadı.** CI'da yeni testler (özellikle `BuildTestEngineTests` seri koleksiyonu ve opt-in gerçek-dotnet testi) davranışını push sonrası izleyin.
2. **Sandbox izolasyonu test edilmedi** (süreç düzeyi önlemler testli; konteyner/ağ izolasyonu yok). Güvenilmeyen kodda Build/Test'i **açmayın**; ayrı görev önerisi: sandbox konteyneri + egress filtresi + cgroup limiti.
3. Build/Test **Worker kapsayıcısında SDK olmadan çalışmaz** (varsayılan imaj runtime): canlı yığında uçtan uca henüz denenmedi.
4. Web testleri CPU yükü altında (Stryker ile eşzamanlı) vitest "worker timeout" verdi; yük kalkınca temiz. Ağır işleri eşzamanlı koşturmayın (DEVIR §3 notuyla tutarlı).
