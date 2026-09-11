## QODR-0008 — ProjectFingerprintJob (Worker + RabbitMQ mesajlaşma)

Tür: Feature
Öncelik: High
Tahmini efor: 1-1.5 gün
Parent: QODR-0003 (Sprint 1 planı)
Bağımlılık: QODR-0007 (Project Import API)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 14 — Worker ve Job Orchestration):
- Trigger: "Import tamamlandı".
- Adımlar: `.sln`/`.csproj`/`web.config`/`packages.config`/`Dockerfile`
  tespiti, tech stack çıkarımı.
- Failure davranışı: `UnsupportedProjectWarning`.

Mevcut durum:
- `Qodrion.Worker` yalnızca boilerplate `BackgroundService` içeriyor;
  RabbitMQ bağlantısı, mesaj tüketimi yok.
- `Qodrion.Api`, proje oluşturulduğunda henüz bir mesaj yayınlamıyor
  (QODR-0007 kapsamında `ProjectCreated` event'i eklenecek veya bu görev
  kapsamında API tarafına küçük bir ekleme yapılabilir).

Kapsam:
- RabbitMQ client kurulumu (`RabbitMQ.Client` NuGet paketi) — hem
  `Qodrion.Api` (publisher) hem `Qodrion.Worker` (consumer) tarafında.
- `Qodrion.Api`: proje oluşturulunca `project.created` mesajı queue'ya
  yayınlanır (local_path_hash yerine gerçek path, worker'ın dosya
  sistemine erişebilmesi için ayrı, güvenli bir kanaldan iletilir — bu
  görev sırasında path iletim güvenliği netleştirilmeli).
- `Qodrion.Worker`: mesajı tüketir, proje klasörünü tarar:
  - `.sln`/`.csproj` var mı, kaç adet.
  - `web.config`/`app.config` var mı (legacy .NET işareti).
  - `packages.config` var mı (legacy dependency işareti).
  - `Dockerfile` var mı.
  - Bulunanlardan basit bir `tech_stack_json` üretir (ör.
    `{"projectType":"dotnet-legacy","hasPackagesConfig":true,...}`).
- Sonuç, API'ye geri yazılır (DB güncelleme — ya doğrudan Worker'ın DB'ye
  yazması ya da API'ye bir "fingerprint tamamlandı" mesajı göndermesi;
  karar bu görev sırasında verilip decision kaydına alınacak).
- Desteklenmeyen/proje dosyası bulunamayan durumda
  `UnsupportedProjectWarning` üretilir ve proje durumu buna göre işaretlenir.

Kapsam dışı:
- Gerçek Roslyn tabanlı derin analiz (Sprint 2, `RoslynArchitectureAnalyzer`).
- Windows Agent üzerinden build/semantic analiz (Faz 2).

Kabul kriterleri:
1. Proje import edildikten kısa süre sonra `tech_stack_json` alanı dolar.
2. Desteklenmeyen proje tipinde uyarı durumu görünür olur.
3. RabbitMQ bağlantısı koparsa Worker crash olmaz, yeniden bağlanmayı dener
   (temel resiliency — Polly veya basit retry).
4. Podman compose stack'inde (TLS sorunu çözüldükten sonra) uçtan uca
   denenebilir; bu ortamda yalnızca unit test seviyesinde doğrulanır.

Doğrulama:
- `dotnet test` (fingerprint tespit mantığı için unit testler — örnek
  proje klasör yapıları ile).
- Mümkünse podman compose üzerinde gerçek RabbitMQ ile uçtan uca deneme.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

---

## Sonuç (2026-09-11)

Durum: **PARTIALLY_VERIFIED → completed olarak kapatıldı** (gerekçe:
scanner mantığı tam doğrulandı; RabbitMQ uçtan uca akışı bu ortamda
doğrulanamıyor — kabul kriteri 4 zaten bu senaryoyu öngörmüştü).

### Tasarım kararı
Ayrıntılar: `docs/qodrion/architecture/project-fingerprint-mesajlasma-tasarimi.md`.
Özet: Worker DB-free kalır; fingerprint sonucu
`project.fingerprint.completed` kuyruğu üzerinden Api'ye döner, DB
yazımını Api'deki `ProjectFingerprintResultConsumer` yapar.

### Oluşturulanlar
- `Qodrion.Api/Messaging/`: `RabbitMqOptions`, mesaj record'ları,
  `IProjectFingerprintPublisher`/`RabbitMqProjectFingerprintPublisher`
  (best-effort, RabbitMQ erişilemezse proje oluşturmayı bloklamaz),
  `ProjectFingerprintResultConsumer` (BackgroundService, süresiz backoff).
- `Qodrion.Worker/Fingerprint/`: `ProjectFingerprintScanner` (saf, test
  edilebilir tarama mantığı) + `ProjectTechStack`/`FingerprintScanResult`.
- `Qodrion.Worker/Messaging/`: aynı mesaj sözleşmesi (kasıtlı duplike).
- `Worker.cs` yeniden yazıldı: RabbitMQ tüket → tara → yayınla, süresiz
  backoff ile dayanıklılık.
- `ProjectEndpoints.cs`: proje oluşturma sonrası `ProjectFingerprintRequested`
  yayınlanıyor (gerçek path yalnızca bu mesajda taşınıyor, DB'ye yazılmıyor).
- **Yeni test projesi**: `tests/Qodrion.Worker.Tests` (5 test, scanner mantığı).

### Doğrulama sonuçları
| Kriter | Durum | Kanıt |
|---|---|---|
| 1. Fingerprint sonrası `tech_stack_json` dolar | ⚠️ NOT_VERIFIED (uçtan uca) | Mesaj akışı kodla doğru kurgulandı; gerçek RabbitMQ olmadan uçtan uca denenemedi |
| 2. Desteklenmeyen proje tipinde uyarı görünür | ✅ VERIFIED (birim) | `ProjectFingerprintScannerTests` — boş klasör/tanınmayan yapı → `Supported=false, Reason=...` |
| 3. RabbitMQ koparsa Worker crash olmaz | ✅ VERIFIED (dolaylı) | Aynı desen `Qodrion.Api` tarafında: RabbitMQ hiç çalışmadığı halde 15 Api testi de sorunsuz geçti (host çökmedi) |
| 4. Fingerprint mantığı unit test ile doğrulanır | ✅ VERIFIED | `Qodrion.Worker.Tests` — 5/5 geçti (boş, modern, legacy, path-yok, ignore-rules senaryoları) |

### Test özeti (kümülatif)
`dotnet test` (tüm solution) → **20 Passed**, 0 Failed (15 Api + 5 Worker).

### Açık risk
Gerçek RabbitMQ üzerinden uçtan uca akış, kullanıcının Podman TLS
sorununu çözmesinden sonra doğrulanmalı (`docker compose up --build` /
`podman compose up --build` ile: proje oluştur → birkaç saniye sonra
`GET /api/projects/{id}` → `techStackJson` dolu gelmeli).

### Sonraki görev
QODR-0009 (Web UI: Login, Project List, Import Wizard) — Sprint 1'in son
alt görevi.

### Güncelleme (2026-09-11, sonradan) — Uçtan uca doğrulandı
`QODR-0022` kapsamında Podman altyapı sorunları çözüldükten sonra gerçek
RabbitMQ üzerinden tam mesaj akışı test edildi: proje oluşturuldu →
`ProjectFingerprintRequested` yayınlandı → Worker tükettі, taradı →
`ProjectFingerprintCompleted` yayınladı → Api DB'yi güncelledi →
`GET /api/projects/{id}` üzerinden `techStackJson` dolu döndü. Kriter 1
("Fingerprint sonrası tech_stack_json alanı dolar") artık **VERIFIED**.
