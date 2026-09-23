## QODR-0117 — Diferansiyel/Incremental Scan Modu

Tür: Feature (net-new, büyük boy, mimari)
Öncelik: Medium
Tahmini efor: ~2 gün
Kaynak: QODR-0111'de araştırılıp ertelenmişti ("full scan zaten ~5s,
performans sorunu yok" tespit edilmişti); kullanıcı kararı gözden
geçirip tamamlanmasını istedi (2026-09-23). QODR-0114 planının 3.
(son, en büyük) alt görevi.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Worker/Analyzers/`,
  `src/Qodrion.Worker/Orchestration/`, `src/Qodrion.Worker/ScanWorker.cs`,
  `src/Qodrion.Api/Scans/`, `src/Qodrion.Api/Messaging/`,
  `src/Qodrion.Api/Data/`, `web/app/(app)/projects/[id]/scan/new/`)
- Docs: `C:/PROJECTS/docs/qodrion`

### Araştırmadan netleşen tasarım kararları (bu görevin en riskli kısmı)

Önceki araştırma (QODR-0111) "6 analyzer file-local, 2 whole-project"
diye özetlemişti. Bu görev başında her 8 analyzer'ın kaynağı tek tek
okundu; gerçek durum daha nüanslı çıktı:

- **Gerçekten saf file-local (6):** `GitleaksSecretScanner`,
  `ConfigSecurityAnalyzer`, `DockerfileAnalyzer`, `LegacyDotNetAnalyzer`,
  `SecurityAnalyzer` — her biri dosyaları BAĞIMSIZ olarak işliyor,
  bulgu tamamen o dosyanın içeriğine bağlı. `RoslynArchitectureAnalyzer`
  de KISMEN buraya giriyor (ARCH-001..004 için file-local bir döngü var).
- **Hibrit (1): `RoslynArchitectureAnalyzer`** — ARCH-001..004 file-local
  bir döngüden geliyor (filtrelenebilir), ama ARCH-005 (circular project
  reference) `DetectCircularProjectReferences` ile HER ZAMAN TÜM
  `.csproj` dosyalarını tarıyor (dosya bazında filtrelenemez — bir
  döngünün var olup olmadığı, değişmemiş bir dosyanın bile GRAFİKTEKİ
  konumuna bağlı olabilir).
- **Whole-project (2): `NuGetDependencyAnalyzer`, `TestDiscoveryAnalyzer`**
  — `TestDiscoveryAnalyzer` zaten biliniyordu (bir servisin karşılık
  gelen test dosyasının var olup olmadığını TÜM dosya listesine bakarak
  karar veriyor). `NuGetDependencyAnalyzer` ise YENİ bir bulgu: QODR-0112
  ile eklenen canlı OSV.dev sorgusu (`enableLiveLookup`), TARANAN TÜM
  paketleri tek bir batch sorguda gönderiyor — dosya bazında filtrelenirse,
  değişmemiş bir dosyadaki bir paket için YENİ açıklanmış bir CVE hiç
  sorgulanmamış olurdu (zafiyet zamanla değişir, dosya içeriği değişmese
  bile). Bu yüzden bu analyzer TAMAMEN whole-project bırakıldı.

Sonuç: dosya-bazında filtreleme yalnızca yukarıdaki 6 (RoslynArchitecture
dahil, yalnızca file-local kısmı) analyzer'a uygulanır; carry-forward
(bir sonraki bölüme bkz.) yalnızca bu 6'nın ürettiği RuleId'ler için
geçerlidir — ARCH-005 hariç (o her zaman taze).

İki analyzer'ı ayrı sınıflara bölmek (ör. `CircularReferenceAnalyzer`)
yerine, `ScanResultConsumer`'da bir "her zaman taze" RuleId dışlama
listesi (`AlwaysFreshRuleIds = ["QD-DOTNET-ARCH-005"]`) kullanmak tercih
edildi — daha az invaziv, mevcut `RoslynArchitectureAnalyzerTests`'i
bozmuyor, aynı doğruluğu sağlıyor.

### Tasarım — uçtan uca akış

1. **Worker, HER scan sonunda** (incremental istenmiş olsun ya da
   olmasın) proje kökündeki tüm dosyaların SHA256 içerik hash'ini
   hesaplar (`FileHashCalculator`, yeni) ve `ScanCompleted.FileHashesJson`
   olarak API'ye bildirir — böylece bir SONRAKİ scan incremental
   isteyebilsin diye her zaman bir referans noktası birikir.
2. **`StartScanRequest`e yeni `bool IncrementalScan = false`.** `true`
   ise Api, projenin en son `FileHashesJson`'ı dolu ScanRun'ını bulur ve
   bu hash haritasını `ScanRequested.PreviousFileHashes` olarak Worker'a
   yollar. Böyle bir önceki tarama yoksa (ilk scan, veya incremental hiç
   kullanılmamış) `PreviousFileHashes` null kalır — Worker bunu SESSİZCE
   tam taramaya düşürür (fail-open, hata yok).
3. **Worker**, `PreviousFileHashes` verilmişse mevcut hash'lerle
   karşılaştırıp bir `ChangedFiles` kümesi çıkarır; bu küme
   `AnalyzerContext.ChangedFiles`'a konur. Yukarıdaki 6 analyzer, bu
   küme null değilse kendi dosya döngüsünü buna göre filtreler (küme
   null ise — normal tam tarama — davranış birebir eskisiyle aynı).
   `SkippedFiles` (değişmemiş dosyalar) `ScanCompleted` ile geri bildirilir.
4. **`ScanResultConsumer`**, `SkippedFiles` doluysa projenin BİR ÖNCEKİ
   scan'inin bulgularından, `FilePath ∈ SkippedFiles` VE
   `AnalyzerName` yukarıdaki 6 analyzer'dan biri VE `RuleId` ∉
   `AlwaysFreshRuleIds` VE `LifecycleStatus != Fixed` olanları YENİ bir
   `Finding` satırı olarak (LifecycleStatus/AssignedToUserId AYNEN
   korunarak) bu yeni ScanRun'a taşır. Bu satırlar risk skoruna/gate
   değerlendirmesine ve "Fixed→Reopened" mantığına normal bulgular gibi
   dahil edilir. Policy Lite'ın disabled-rule filtresi carry-forward
   adaylarına da uygulanır (tutarlılık için).

Kapsam:
- `FileHashCalculator` (yeni, Worker) — dosya içerik hash haritası + diff.
- `AnalyzerContext`e `IReadOnlySet<string>? ChangedFiles` (opsiyonel,
  null = tam tarama, geriye dönük uyumlu).
- `ScanOrchestrator.RunAsync`e opsiyonel `changedFiles` parametresi.
- 6 analyzer'ın dosya döngüsüne (yalnızca file-local kısımları)
  `ChangedFiles` filtresi.
- `ScanRequested`e `PreviousFileHashes` (Api + Worker, ayrı ayrı),
  `ScanCompleted`e `FileHashesJson` + `SkippedFiles` (Api + Worker,
  ayrı ayrı).
- `ScanWorker`: yeni `ScanExecutionResult` sarmalayıcı (orchestration
  sonucu + hash haritası + skipped dosya listesi); `RunScanAsync` bunu
  döner; `ConsumeAsync` bundan `ScanCompleted` mesajını kurar.
- `ScanRun` entity'sine `FileHashesJson` (string?) + migration.
- `StartScanRequest`e `IncrementalScan` (bool, varsayılan false);
  `ScanEndpoints.cs` önceki hash haritasını bulup mesaja ekler.
- `ScanResultConsumer`: carry-forward mantığı (yukarıda detaylandırıldı).
- Web: New Scan formuna opsiyonel "Incremental (değişmemiş dosyaları
  atla)" checkbox'ı.

Kapsam dışı:
- `NuGetDependencyAnalyzer`/`TestDiscoveryAnalyzer` için herhangi bir
  incremental optimizasyon (bilinçli olarak whole-project bırakıldı,
  yukarıda gerekçelendirildi).
- Silinen dosyaların eski bulgularının otomatik temizlenmesi/arşivlenmesi
  (bir dosya artık yoksa, o dosyaya ait carry-forward zaten hiç
  tetiklenmez — "skipped" listesi yalnızca HÂLÂ VAR OLAN ve hash'i aynı
  kalan dosyaları içerir; silinen dosyaların bulguları yalnızca ARTIK
  yeniden üretilmez, aktif olarak silinmez de — mevcut sistemin genel
  "bulgular hiç silinmez, yalnızca yeni ScanRun'da yer almaz" modeliyle
  tutarlı).
- Skipped-dosya sayısının/oranının Web Console'da gösterilmesi (yalnızca
  arka planda doğruluk garantisi; kullanıcıya görünen tek yeni yüzey
  "Incremental" checkbox'ının kendisi).

Kabul kriterleri:
1. `IncrementalScan` verilmezse (veya önceki hash haritası yoksa)
   davranış birebir eskisiyle aynı kalır (mevcut testler regresyonsuz).
2. `IncrementalScan=true` + önceki bir scan varken, değişmeyen bir
   dosyanın file-local bulgusu bu scan'de "taze" üretilmez ama SONUÇTA
   (carry-forward ile) yine de bu yeni ScanRun'ın bulgu listesinde yer
   alır, LifecycleStatus'u korunmuş olarak.
3. Değişen/yeni bir dosyanın bulgusu normal şekilde taze üretilir.
4. `QD-DOTNET-ARCH-005` (circular reference) HER ZAMAN taze üretilir,
   hiçbir zaman carry-forward ile kopyalanmaz (mükerrer önlenir).
5. `NuGetDependencyAnalyzer`/`TestDiscoveryAnalyzer` her zaman TÜM
   dosyalar üzerinde tam çalışır (ChangedFiles'tan etkilenmez).

Doğrulama:
- `dotnet test` — yeni testler + mevcut testler regresyonsuz.
- `podman compose build web` — type-check temiz.
- EF Core migration gerçek dev Postgres'e uygulanır.
- Gerçek Podman stack: aynı proje için iki ardışık scan (biri normal,
  biri `IncrementalScan=true`) tetiklenip, bir dosya değiştirilip
  diğerinin bulgusunun carry-forward ile korunduğu canlı doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Sonuç

Kapsamdaki tüm maddeler uygulandı:

- `Analyzers/FileHashCalculator.cs` (yeni) — dosya içerik hash haritası
  (`Compute`) + iki harita arasındaki değişen dosyaları çıkaran
  `DiffChanged`.
- `AnalyzerContext`e `IReadOnlySet<string>? ChangedFiles` (null = tam
  tarama, geriye dönük uyumlu).
- `ScanOrchestrator.RunAsync`e opsiyonel `changedFiles` parametresi.
- 6 analyzer'ın dosya döngüsüne `ChangedFiles` filtresi eklendi:
  `GitleaksSecretScanner`, `ConfigSecurityAnalyzer`, `DockerfileAnalyzer`,
  `LegacyDotNetAnalyzer`, `SecurityAnalyzer`, ve `RoslynArchitectureAnalyzer`'ın
  YALNIZCA file-local kısmı (ARCH-001..004) — `DetectCircularProjectReferences`
  (ARCH-005) kasıtlı olarak filtrelenmedi, her zaman tam çalışır.
  `NuGetDependencyAnalyzer`/`TestDiscoveryAnalyzer` hiç dokunulmadı
  (bilinçli olarak whole-project bırakıldı, gerekçe yukarıda).
- `Messaging/ScanMessages.cs` (Api+Worker) — `ScanRequested.PreviousFileHashes`,
  `ScanCompleted.FileHashesJson`/`SkippedFiles`.
- `ScanWorker.cs` — yeni `ScanExecutionResult` sarmalayıcı; `RunScanAsync`
  artık HER zaman dosya hash'lerini hesaplar (bir sonraki scan'in
  referans noktası) ve `PreviousFileHashes` verilmişse `ChangedFiles`'ı
  çıkarıp `ScanOrchestrator`'a geçirir.
- `ScanRun` entity'sine `FileHashesJson`; migration `AddScanRunFileHashes`
  gerçek dev Postgres'e uygulandı.
- `StartScanRequest.IncrementalScan`; `ScanEndpoints.cs` projenin en
  son `FileHashesJson`'ı dolu scan'ini bulup mesaja ekliyor (referans
  yoksa sessizce tam taramaya düşüyor).
- `ScanResultConsumer.cs` — carry-forward mantığı: `SkippedFiles`teki
  dosyaların önceki scan'deki bulguları (`IncrementalCapableAnalyzerNames`
  içindeki analyzer'lardan, `AlwaysFreshRuleIds`'te olmayan, `Fixed`
  olmayan) LifecycleStatus/AssignedToUserId AYNEN korunarak yeni
  ScanRun'a taşınıyor; Policy Lite'ın disabled-rule filtresi bunlara da
  uygulanıyor.
- Web: New Scan formuna "Incremental (değişmemiş dosyaları atla)"
  checkbox'ı.

Kabul kriterleri doğrulaması:
1. ✅ `IncrementalScan` verilmezse davranış birebir eskisiyle aynı —
   mevcut tüm testler (Api 328, Worker 105) regresyonsuz geçti.
2. ✅ Değişmeyen bir dosyanın file-local bulgusu carry-forward ile
   LifecycleStatus'u korunmuş olarak yeni ScanRun'da yer alıyor — hem
   unit testte hem CANLI Podman'da (bir Dockerfile bulgusu `AcceptedRisk`
   yapıldı, dosya değiştirilmeden ikinci bir incremental scan'de aynı
   statüyle yeniden göründü) doğrulandı.
3. ✅ Değişen bir dosyanın bulgusu taze üretiliyor — canlı olarak
   Dockerfile düzeltilip (`USER`+`HEALTHCHECK` eklenip) üçüncü bir
   incremental scan'de o iki bulgunun (carry-forward YAPILMADAN)
   gerçekten kaybolduğu doğrulandı.
4. ✅ `QD-DOTNET-ARCH-005` her zaman taze — `AlwaysFreshRuleIds` ile
   carry-forward'dan hariç tutuluyor; unit testle doğrulandı.
5. ✅ `NuGetDependencyAnalyzer`/`TestDiscoveryAnalyzer` `ChangedFiles`'tan
   etkilenmiyor — unit testle (`TestDiscoveryAnalyzer`'ın TEST-001'i her
   iki canlı scan'de de taze üretildi) ve kod incelemesiyle doğrulandı.

Testler:
- `dotnet test tests/Qodrion.Worker.Tests` → 105/105 geçti (9 yeni test:
  `FileHashCalculatorTests` (5) + `ScanWorkerRunScanTests`e 3 yeni +
  `RoslynArchitectureAnalyzerTests`e 1 yeni).
- `dotnet test tests/Qodrion.Api.Tests` → 328/328 geçti (8 yeni test:
  `ScanResultConsumerIncrementalTests` (7) + `ScanEndpointsTests`e 1).
- `podman compose build web` → tip kontrolü ve prod build temiz.
- Canlı Podman doğrulaması (3 ardışık scan, aynı proje):
  1. Normal tam tarama → 3 bulgu (TestDiscoveryAnalyzer + 2 Dockerfile),
     1 Dockerfile bulgusu elle `AcceptedRisk` yapıldı.
  2. `IncrementalScan=true`, dosyalar DEĞİŞMEDEN → aynı 3 bulgu; 2
     Dockerfile bulgusu carry-forward ile (biri `AcceptedRisk` statüsü
     korunarak) geri geldi, TestDiscoveryAnalyzer taze üretildi.
  3. Dockerfile düzeltilip (`USER`+`HEALTHCHECK`) `IncrementalScan=true` →
     yalnızca TestDiscoveryAnalyzer'ın bulgusu kaldı, 2 Dockerfile bulgusu
     gerçekten kayboldu (ne carry-forward ne stale).

Durum: Tamamlandı (2026-09-23).
