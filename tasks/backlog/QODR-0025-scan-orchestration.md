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
