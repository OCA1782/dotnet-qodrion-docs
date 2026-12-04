# QODR-0168 — Analyzer child-process izolasyonu

Durum: **uygulandı ve doğrulandı** (2026-12-05; backend 965/965; **GitHub CI, E2E ve süre ek yükü ölçümü yapılmadı**). Kaynak: `architecture/qodr-0166-v61-izlenebilirlik-matrisi.md`, `architecture/qodr-0155-v6-1-uyum-denetimi.md`.

## Sorun
v6.1: "Crash ana worker'ı düşürmez". 10 analyzer tek `foreach` içinde in-process çalışıyordu; yalnız yönetilen istisna yakalanıyordu — StackOverflow/OOM/sonsuz döngü Worker'ı (ve diğer taramaları) düşürürdü.

## Uygulama
| Parça | Ne yapıldı |
|---|---|
| **Çocuk süreç** | `ChildProcessAnalyzerExecutor`: her analyzer ayrı `dotnet Qodrion.Worker.dll --run-analyzer` sürecinde; istek stdin'den (JSON: analyzer türü, kök, tech stack, ignore, değişen dosyalar), sonuç stdout'a (JSON). `Program.cs` bu bayrakla Host kurmadan `AnalyzerChildHost`'u çalıştırır (RabbitMQ/DB'ye dokunmaz). Çıkış kodu: 0 başarı, 3 yönetilen istisna, 4 geçersiz istek. |
| **Arıza türleri** | `Crashed` (StackOverflow/segfault/kill — çıkış kodu), `TimedOut`, `OutOfMemory`, `InvalidOutput` (bozuk/aşırı çıktı), `Exception` (yalnızca istisna TÜRÜ taşınır; mesaj/yığın izi/yol sızmaz). Arıza → o analyzer `FailedAnalyzers`'a + `Failures` (ad+tür+kısa neden), tarama **PartialCompleted**; `ScanCompleted.Reason` = "Başarısız analyzer: X (Crashed)." |
| **Zaman aşımı** | `AnalyzerIsolation:AnalyzerTimeoutSeconds` (300) analyzer başına; aşılınca süreç **ağacı** öldürülür. Tarama zaman aşımı/kapanış (üst iptal) eskisi gibi tarama düzeyinde "Timeout" olarak yükselir (analyzer arızası sayılmaz). |
| **Bellek sınırı** | `MaxMemoryMb` (1024): çocuğa `DOTNET_GCHeapHardLimit` (yönetilen OOM çocuğu düşürür) + çalışma kümesi izleme (`+WorkingSetSlackMb` 512; yerel bellek şişmesi öldürülür). |
| **Çıktı sınırı** | `MaxOutputMb` (64) aşılırsa çocuk öldürülür (`InvalidOutput`). |
| **Sır yalıtımı** | Çocuğun ortamı temizlenir (izin listesi: PATH, DOTNET_ROOT, SSL/proxy…); Worker'ın RabbitMQ/DB parolaları çocuğa geçmez (testle kanıtlı). Kompromize bir analyzer'ın sır okuması zorlaşır. |
| **Kapsam** | Parametresiz kurucusu olan her `IAnalyzer` (tüm yerleşikler + test analyzer'ları); `NuGetDependencyAnalyzer` canlı OSV bayrağıyla çocukta yeniden kurulur (`LiveLookupEnabled`). Parametreli kurucusu olan (izole edilemeyen) analyzer **in-process** çalışır ve loglanır. |
| **Yapılandırma** | `AnalyzerIsolation:Enabled` **varsayılan true**; false → eski in-process davranış (`InProcessAnalyzerExecutor`). DI: `IAnalyzerExecutor` tekil. `ScanOrchestrator.RunAsync`/`ScanWorker.RunScanAsync` opsiyonel `executor` parametresi (varsayılan in-process → eski çağıranlar değişmez). |

## Testler (GERÇEK çocuk süreçlerle) — `AnalyzerIsolationTests` (20)
Başarılı yol; yönetilen istisna (mesaj/yol sızmaz); **StackOverflow Worker'ı düşürmez**; **sonsuz döngü zaman aşımıyla durur**; yönetilen bellek tükenmesi (heap limiti); yerel bellek büyümesi (çalışma kümesi izleyici); çıktı seli; tarama iptali çocuğu öldürür; **ortamda sır yok**; orkestratör: çöken analyzer diğerlerini durdurmaz + `PartialCompleted` + neden metni; zaman aşımı analyzer arızası (tarama zaman aşımı değil); izole edilemeyen analyzer in-process'e düşer; **varsayılan analyzer'lar in-process ↔ izole BİREBİR aynı bulgular** ("mevcut sonuçlar değişmez"); child host (bozuk girdi, bilinmeyen tür, istisna kodu 3, NuGet yeniden kurulumu); varsayılanlar + DI kaydı; in-process eski davranış; arıza özeti.

## Doğrulama (2026-12-05, Docker)
Backend **965 test, 0 hata** (Api 714, Worker 243, WindowsAgent 8; PostgreSQL+RabbitMQ). Satır kapsamı Api %94,19 · Worker %92,10 · WindowsAgent %85,99. Yolda yakalananlar: boş `catch` kuralı (`NoSilentCatchBlocks`) yeni kodda yorumsuz catch'i reddetti; child JSON'u ASCII-dışı karakterleri kaçırır (test JSON ayrıştırır).
**Koşulmadı:** E2E, CI, mutasyon, **süre ek yükü ölçümü**.

## Kalanlar / sınırlar
- **Performans:** her analyzer için yeni bir `dotnet` süreci (10 analyzer/tarama) başlatma + JIT maliyeti eklenir; ölçülmedi (beklenti: tarama başına saniyeler). Büyük depolarda sorun olursa analyzer'ları gruplayan tek çocuk ya da `AnalyzerIsolation:Enabled=false`.
- İzolasyon **süreç düzeyidir** (ayrı konteyner/sandbox değil): çocuk Worker'la aynı kullanıcı/dosya sistemi/ağdadır; kötü niyetli analyzer kodu için değil, **arıza yalıtımı** içindir (analyzer'lar bizim kodumuz). Bellek çalışma kümesi izleme 250 ms aralıklıdır (çok hızlı şişme sınırı kısa süre aşabilir; GC heap limiti ek koruma).
- `Process` bellek izleme Linux/Windows'ta çalışır; Windows'ta `DOTNET_GCHeapHardLimit` aynı.
- `ProjectFingerprintScanner` (analyzer öncesi) hâlâ in-process.
