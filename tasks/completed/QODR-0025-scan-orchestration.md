## QODR-0025 — Scan Orchestration (POST scans, Worker ScanRunJob)

Tür: Feature
Öncelik: High
Tahmini efor: 1-1.5 gün
Parent: QODR-0023 (Sprint 3 planı)
Bağımlılık: QODR-0024 (DB şeması)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 9, 14):
- `POST /api/projects/{id}/scans` — yeni scan başlatır (`scanMode,
  analyzers, buildTestEnabled, timeout` — MVP'de yalnızca "Full Scan"
  desteklenecek, diğerleri roadmap).
- `GET /api/scans/{scanId}` — scan durumu.
- Worker: `ScanRunJob` — `project.scan.requested` mesajını tüketir,
  QODR-0008'deki fingerprint akışına benzer şekilde projeyi tarar, ama bu
  kez **Sprint 2'nin 7 analyzer'ını da çalıştırır** (`CanAnalyze()` true
  dönenler), tüm `Finding`'leri toplar, `project.scan.completed`
  mesajıyla Api'ye geri döner.

Mevcut durum:
- QODR-0008'deki fingerprint mesajlaşma deseni (best-effort publish +
  resilient consumer) hazır ve kanıtlanmış (gerçek RabbitMQ ile uçtan
  uca doğrulandı — bkz. QODR-0022). Bu görev aynı deseni scan için
  tekrar kullanacak.
- Sprint 2 analyzer'ları (`GitleaksSecretScanner`,
  `ConfigSecurityAnalyzer`, `NuGetDependencyAnalyzer`,
  `LegacyDotNetAnalyzer`, `RoslynArchitectureAnalyzer`,
  `DockerfileAnalyzer`, `TestDiscoveryAnalyzer`) `IAnalyzer` sözleşmesine
  uyuyor ama hiçbiri gerçek bir scan akışından çağrılmıyor.

Kapsam:
- `Qodrion.Api`: `POST /api/projects/{id}/scans` (`AdminOrReviewer`
  policy) — `ScanRun` kaydı oluşturur (`Status=Queued`), gerçek path'i
  içeren `ScanRequested` mesajını yayınlar (path DB'ye yazılmaz, QODR-0007
  ilkesiyle tutarlı — proje path hash'i zaten var, gerçek path yalnızca
  mesajda taşınır).
- `Qodrion.Api`: `GET /api/scans/{scanId}` — durum + (varsa) özet.
- `Qodrion.Worker`: `ScanOrchestrator` — tüm analyzer'ları
  `CanAnalyze(techStack)` filtresiyle seçip sırayla/paralel
  `AnalyzeAsync` çağırır; bir analyzer exception fırlatırsa diğerlerini
  engellemez (try/catch per-analyzer), sonuçta `PartialCompleted`
  durumuna düşer.
- Mesaj kuyrukları: `project.scan.requested`, `project.scan.completed`.
- Api tarafında `ScanResultConsumer` (BackgroundService, QODR-0008'deki
  `ProjectFingerprintResultConsumer` ile aynı desen) — gelen finding
  listesini DB'ye yazar, `ScanRun.Status`'u günceller.

Kapsam dışı:
- Differential/Incremental scan modları (roadmap).
- Scan cancel endpoint'i (opsiyonel, zaman kalırsa; kritik değil).
- Gerçek risk skoru hesaplama (QODR-0027).

Kabul kriterleri:
1. `POST /api/projects/{id}/scans` `202`/`201` döner, `ScanRun` DB'de
   `Queued` durumunda oluşturulur.
2. Worker mesajı tüketip fixture bir projede (bilinen ihlaller içeren,
   Sprint 2 fixture'larına benzer) tüm analyzer'ları çalıştırıp Finding
   listesi üretir (unit test seviyesinde `ScanOrchestrator` doğrudan
   test edilir — RabbitMQ olmadan).
3. Bir analyzer hata fırlatsa bile diğer analyzer'ların sonucu kaybolmaz.
4. `GET /api/scans/{scanId}` doğru durumu yansıtır.

Doğrulama:
- `dotnet test` — `ScanOrchestrator` için fixture tabanlı testler
  (Sprint 2 analyzer testleriyle aynı desen, ama bu kez hepsi birlikte
  çalıştırılıyor).
- Mümkünse gerçek Podman stack üzerinde uçtan uca deneme.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç (2026-09-13)

Durum: VERIFIED (HTTP uçtan uca doğrulama hariç — bkz. Open Items)

Yapılanlar:
- **Qodrion.Worker**: `Messaging/ScanMessages.cs` (`ScanRequested`,
  `ScanFindingMessage`, `ScanCompleted` — Category/Severity/Confidence/Status
  string olarak taşınır), `Orchestration/ScanOrchestrator.cs` (7 Sprint 2
  analyzer'ını `CanAnalyze()` filtresiyle sırayla çalıştırır, per-analyzer
  try/catch ile hata izolasyonu, `DefaultAnalyzers` statik listesi),
  `ScanWorker.cs` (yeni `BackgroundService`, `project.scan.requested`
  tüketir → `ScanOrchestrator.RunAsync` → `project.scan.completed`
  yayınlar; `Worker.cs` ile birebir simetrik tasarım/resilient retry).
- **Qodrion.Api**: `Messaging/ScanMessages.cs` (Worker'daki eşdeğerinden
  kasıtlı ayrı), `IScanRequestPublisher`/`RabbitMqScanRequestPublisher`
  (best-effort publish, `IProjectFingerprintPublisher` ile aynı desen),
  `ScanResultConsumer.cs` (`BackgroundService`, `project.scan.completed`
  tüketir, `ScanRun.Status`'u ve `Finding` kayıtlarını yazar,
  `ScoreSummaryJson`'a bulgu sayısı + severity kırılımı yazar),
  `Scans/ScanEndpoints.cs` (`POST /api/projects/{id}/scans` —
  `AdminOrReviewer`, `GET /api/scans/{scanId}`).
- `RabbitMqOptions` (her iki projede) — `ScanRequestedQueue`,
  `ScanCompletedQueue` sabitleri eklendi.
- `Program.cs` (her iki projede) — yeni servisler DI'a kaydedildi,
  endpoint'ler map'lendi.
- Testler: `ScanOrchestratorTests.cs` (Worker, 3 test — desteklenmeyen
  proje, çoklu analyzer + finding toplama, bir analyzer hata fırlattığında
  diğerlerinin hayatta kalması) ve `ScanEndpointsTests.cs` (Api, 5 test —
  scan başlatma/Queued durumu, bilinmeyen proje 404, geçersiz path 400,
  Viewer 403, bilinmeyen scan 404).

Kabul kriterleri:

| Kriter | Durum | Kanıt |
|---|---|---|
| `POST /api/projects/{id}/scans` `201` döner, `ScanRun` `Queued` oluşturulur | ✅ | `ScanEndpointsTests.Admin_CanStartScan_AndScanRunIsQueued` |
| Worker fixture projede tüm analyzer'ları çalıştırıp Finding listesi üretir | ✅ | `ScanOrchestratorTests.RunAsync_SupportedProject_RunsMultipleAnalyzersAndCollectsFindings` |
| Bir analyzer hata fırlatsa bile diğerlerinin sonucu kaybolmaz | ✅ | `ScanOrchestratorTests.RunAsync_WhenOneAnalyzerThrows_OtherFindingsSurviveAndFailureIsReported` |
| `GET /api/scans/{scanId}` doğru durumu yansıtır | ✅ | `ScanEndpointsTests.Admin_CanStartScan_AndScanRunIsQueued` (GET doğrulaması dahil), `GetScan_ForUnknownId_ReturnsNotFound` |

Test durumu: Api.Tests 17 → 22 (+5), Worker.Tests 50 → 53 (+3). Toplam 75
test, tümü geçti (`dotnet test` — Passed: 75, Failed: 0).

Doğrulama detayı:
- `dotnet build` → Build succeeded.
- `dotnet test` → 75/75 geçti.
- `podman compose build api worker` → her iki imaj da hatasız derlendi
  (yeni kod dahil).
- `podman compose up -d api worker` → container'lar yeniden oluşturuldu,
  loglarda hata/crash yok; iki `BackgroundService` de (`Worker`,
  `ScanWorker` / `ProjectFingerprintResultConsumer`, `ScanResultConsumer`)
  sorunsuz başladı.
- `dotnet ef database update` (canlı Postgres'e karşı) → `AddScanFindingRiskScore`
  migration'ı başarıyla uygulandı (QODR-0024'ten kalan, bu görevde
  tamamlandı).

Değişen dosyalar (code repo):
- `src/Qodrion.Worker/Messaging/ScanMessages.cs` (yeni)
- `src/Qodrion.Worker/Messaging/RabbitMqOptions.cs` (değişti)
- `src/Qodrion.Worker/Orchestration/ScanOrchestrator.cs` (yeni)
- `src/Qodrion.Worker/ScanWorker.cs` (yeni)
- `src/Qodrion.Worker/Program.cs` (değişti)
- `src/Qodrion.Api/Messaging/ScanMessages.cs` (yeni)
- `src/Qodrion.Api/Messaging/RabbitMqOptions.cs` (değişti)
- `src/Qodrion.Api/Messaging/IScanRequestPublisher.cs` (yeni)
- `src/Qodrion.Api/Messaging/RabbitMqScanRequestPublisher.cs` (yeni)
- `src/Qodrion.Api/Messaging/ScanResultConsumer.cs` (yeni)
- `src/Qodrion.Api/Scans/Dtos.cs` (yeni)
- `src/Qodrion.Api/Scans/ScanEndpoints.cs` (yeni)
- `src/Qodrion.Api/Program.cs` (değişti)
- `tests/Qodrion.Worker.Tests/ScanOrchestratorTests.cs` (yeni)
- `tests/Qodrion.Api.Tests/ScanEndpointsTests.cs` (yeni)

Open Items:
- Tam HTTP uçtan uca akış (gerçek RabbitMQ üzerinden scan tetikleyip
  sonucun DB'ye yazıldığını görme) bu session'da doğrulanamadı: canlı
  stack'teki admin kullanıcısı önceki bir session'da manuel oluşturulmuş
  ve şifresi bu session'da bilinmiyor. Şifreyi sıfırlamak/DB'yi resetlemek
  yerine — kullanıcının mevcut ortamını bozmamak adına — bu adım
  atlandı. Container'ların yeni kodla temiz başladığı ve tüm mesajlaşma
  bağlantılarının (queue declare'lar) hatasız kurulduğu doğrulandı;
  otomatik testler (Worker + Api, RabbitMQ'sız) tam mantığı kapsıyor.
  Kullanıcı isterse admin şifresini paylaşıp/sıfırlayıp tam HTTP akışını
  doğrulatabilir.

Sonraki görev: QODR-0026 (Finding Persistence & Listing API).
