## QODR-0115 — Scan Setup: Analyzer Seçimi + Timeout

Tür: Feature (net-new, orta boy)
Öncelik: Medium
Tahmini efor: ~0.5 gün
Kaynak: QODR-0113'te araştırılıp ertelenmişti; kullanıcı kararı gözden
geçirip tamamlanmasını istedi (2026-09-23). QODR-0114 planının 1. alt
görevi.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Scans/`,
  `src/Qodrion.Worker/ScanWorker.cs`, `src/Qodrion.Worker/Orchestration/ScanOrchestrator.cs`,
  `web/app/(app)/projects/[id]/scan/new/page.tsx`)
- Docs: `C:/PROJECTS/docs/qodrion`

### Araştırmadan netleşen tasarım kararları

- Mesaj sözleşmesi (`ScanRequested`) bilinçli olarak Api/Worker
  arasında AYRI tutulan bir dosya çifti (`Messaging/ScanMessages.cs`,
  ikisinde de aynı) — yeni alanlar HER İKİSİNE de eklenmeli.
- `ScanOrchestrator.RunAsync`'in her-analyzer `catch (Exception)` bloğu
  şu an `OperationCanceledException`'ı da yutup "failed analyzer"
  olarak işaretliyor — bu, bir timeout'un net bir "Timeout" sonucu
  yerine sessizce `PartialCompleted`'e dönüşmesine yol açardı. Bu
  görev bunu düzeltiyor: cancellation artık `RunAsync`'ten temiz bir
  şekilde dışarı fırlatılıyor.
- Yeni bir `ScanStatus` değeri (ör. "TimedOut") eklenmedi — timeout,
  mevcut `Failed` durumuna (`Reason: "Scan Xsn zaman aşımına uğradı."`)
  düşürülüyor; bu, mevcut UI'ın (Failed durumu için zaten olan
  gösterim) hiç değişmeden çalışmasını sağlıyor.

Kapsam:
- `StartScanRequest`e `IReadOnlyList<string>? EnabledAnalyzers`
  (null/boş = tümü, geriye dönük uyumlu) ve `int? TimeoutSeconds`
  (10-3600 aralığı, null = sınırsız) eklenir.
- Yeni `GET /api/scans/available-analyzers` — bilinen analyzer
  adlarının listesini döner (frontend'in checkbox listesi için tek
  doğruluk kaynağı).
- `ScanRequested` mesajına (Api VE Worker taraflarında ayrı ayrı) aynı
  iki alan eklenir.
- `ScanOrchestrator.RunAsync`: `OperationCanceledException` artık
  per-analyzer catch tarafından yutulmuyor, temiz şekilde dışarı
  fırlatılıyor.
- `ScanWorker`: mesajdaki `EnabledAnalyzers`'a göre analyzer listesini
  filtreler; `TimeoutSeconds` varsa `CancellationTokenSource.CancelAfter`
  ile bağlı bir token oluşturur; zaman aşımı olursa `Failed` +
  açıklayıcı `Reason` ile sonuçlanır.
- Web Console: "Yeni Scan" formuna analyzer seçici (checkbox listesi,
  `GET /api/scans/available-analyzers`'dan) + opsiyonel timeout (saniye)
  input'u eklenir.

Kapsam dışı:
- Yeni bir `ScanStatus` enum değeri.
- Analyzer bazında farklı timeout (tek bir global timeout yeterli).

Kabul kriterleri:
1. `EnabledAnalyzers` verilmezse davranış birebir aynı kalır (mevcut
   testler regresyonsuz).
2. `EnabledAnalyzers` verilirse yalnızca o analyzer'lar çalışır.
3. `TimeoutSeconds` aşılırsa scan `Failed` + açıklayıcı `Reason` ile
   sonuçlanır, Worker process çökmez.

Doğrulama:
- `dotnet test` — yeni testler + mevcut testler regresyonsuz.
- `podman compose build web` — type-check temiz.
- Gerçek Podman stack: kısa bir timeout (ör. 1sn) ile gerçek bir scan
  tetiklenip zaman aşımı davranışı canlı doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Sonuç

Kapsamdaki tüm maddeler uygulandı:

- `Messaging/ScanMessages.cs` (Api ve Worker, ayrı ayrı) — `ScanRequested`e
  `EnabledAnalyzers`/`TimeoutSeconds` opsiyonel alanları eklendi.
- `ScanOrchestrator.RunAsync` — per-analyzer döngüde
  `OperationCanceledException` artık yutulmuyor, temiz şekilde dışarı
  fırlatılıyor (`ThrowIfCancellationRequested` + rethrow-on-cancellation).
- `ScanWorker.RunScanAsync`/`FilterAnalyzers` (yeni, statik, test edilebilir) —
  isim eşleşmesine göre analyzer filtreleme + `CancelAfter` tabanlı timeout;
  timeout aşılırsa `Failed` + açıklayıcı `Reason` ile döner.
- `Scans/Dtos.cs` — `StartScanRequest`e aynı iki alan + `KnownAnalyzerNames.All`
  (Worker'ın `DefaultAnalyzers` isimleriyle birebir, bilinçli olarak
  bağımsız tutulan liste).
- `ScanEndpoints.cs` — yeni `GET /api/scans/available-analyzers`; POST
  scan uç noktası artık `EnabledAnalyzers` (bilinmeyen isim → 400) ve
  `TimeoutSeconds` (10-3600 dışı → 400) doğruluyor ve mesaja taşıyor.
- Web: `lib/api.ts` (`getAvailableAnalyzers`, genişletilmiş `startScan`),
  `lib/queries/use-scan.ts` (`useAvailableAnalyzers`, genişletilmiş
  `useStartScan`), New Scan sayfası — checkbox listesi + opsiyonel
  timeout input'u.

Kabul kriterleri doğrulaması:
1. ✅ `EnabledAnalyzers`/`TimeoutSeconds` verilmezse davranış birebir aynı
   (mevcut tüm testler regresyonsuz geçti).
2. ✅ `EnabledAnalyzers` verilirse yalnızca o analyzer'lar çalışır — hem
   `ScanWorkerRunScanTests` (unit) hem de canlı Podman testinde (yalnızca
   `DockerfileAnalyzer` seçilip Gitleaks'in tespit edeceği sırrın
   raporlanmadığı) doğrulandı.
3. ✅ `TimeoutSeconds` aşılırsa `Failed` + açıklayıcı `Reason` ile
   sonuçlanır — `ScanWorkerRunScanTests.RunScanAsync_TimeoutExceeded_ReturnsFailedWithReason`
   ile, yapay bir yavaş analyzer (`Task.Delay` + cancellation-uyumlu)
   kullanılarak deterministik biçimde doğrulandı.

Doğrulama notu: Gerçek analyzer'ların tamamı milisaniyeler içinde
tamamlandığından (mevcut 8 analyzer'ın hiçbiri yapay olarak
yavaşlatılmadı), canlı Podman stack'inde gerçek bir "timeout aşımı"
senaryosu üretilemedi — bunun yerine (a) geçerli bir timeout değeriyle
normal tamamlanmanın etkilenmediği ve (b) aralık-dışı/bilinmeyen-analyzer
girdilerinin canlı olarak 400 döndüğü doğrulandı; timeout-aşımı
davranışının kendisi yukarıdaki unit test ile (yavaş analyzer mock'u)
deterministik olarak kanıtlandı.

Testler:
- `dotnet test tests/Qodrion.Worker.Tests` → 96/96 geçti (5 yeni test:
  `ScanWorkerRunScanTests`).
- `dotnet test tests/Qodrion.Api.Tests` → 312/312 geçti (4 yeni test:
  bilinmeyen analyzer adı, aralık-dışı timeout x2, geçerli değerlerle
  başarı, `available-analyzers` uç noktası).
- `podman compose build web` → tip kontrolü ve prod build temiz.
- Canlı Podman doğrulaması: `GET /api/scans/available-analyzers`,
  `EnabledAnalyzers` filtrelemesi (yalnızca Dockerfile bulgusu üretildi),
  bilinmeyen analyzer adı → 400, aralık dışı timeout → 400 — tümü
  gözlemlendi.

Durum: Tamamlandı (2026-09-23).
