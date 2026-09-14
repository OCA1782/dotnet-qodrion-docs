## QODR-0034 — PDF Renderer + ReportGenerationWorker + API Endpoint'leri

Tür: Feature
Öncelik: High
Tahmini efor: 1.5 gün
Parent: QODR-0030 (Sprint 4 planı)
Bağımlılık: QODR-0033 (Markdown/DOCX renderer'ları)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 12, 14, 18):
- `Reports/PdfReportRenderer.cs`: `QuestPDF` ile `.pdf` üretimi (aynı
  `IReportRenderer` sözleşmesi).
- `ReportGenerationWorker`: in-process arka plan kuyruğunu (QODR-0031
  mimari kararı) tüketen `BackgroundService` — `Report.Status`'u
  `Queued → Generating → Completed/Failed` olarak günceller.
- API endpoint'leri:
  - `POST /api/reports` (`AdminOrReviewer`) — `scanRunId`+`format` alır,
    `Report` kaydı `Queued` olarak oluşturur, kuyruğa ekler.
  - `GET /api/scans/{scanId}/reports` — rapor geçmişi (authenticated).
  - `GET /api/reports/{reportId}` — durum/detay (authenticated).
  - `GET /api/reports/{reportId}/download` — dosya stream (authenticated,
    yalnızca `Completed` durumundaki raporlar için; aksi hâlde `409`).
  - `POST /api/reports/{reportId}/retry` (`AdminOrReviewer`) — yalnızca
    `Failed` durumundaki rapor için, tekrar kuyruğa ekler.

Mevcut durum:
- Markdown/DOCX renderer'ları var (QODR-0033); PDF yok, hiçbir endpoint
  yok, arka plan işleme mekanizması yok.

Kapsam:
- `Reports/PdfReportRenderer.cs`.
- `Reports/ReportGenerationQueue.cs` (`System.Threading.Channels`
  tabanlı, thread-safe kuyruk soyutlaması — DI'da singleton).
- `Reports/ReportGenerationWorker.cs` (`BackgroundService`, kuyruktan
  `reportId` okur, `ReportContentBuilder` + ilgili renderer'ı çağırır,
  başarısızlıkta `Status=Failed` + hata mesajını loglar, asla process'i
  çökertmez).
- `Reports/Dtos.cs`, `Reports/ReportEndpoints.cs`.
- `Program.cs`: DI kayıtları (`QuestPDF.Settings.License`, kuyruk,
  worker, endpoint mapping).

Kapsam dışı:
- Retention temizleme (QODR-0035).
- Web UI.

Kabul kriterleri:
1. `POST /api/reports` `202`/`201` döner, `Report` DB'de `Queued`
   durumunda oluşturulur; kısa süre sonra arka planda `Completed`'a
   geçer (fixture `ScanRun` ile entegrasyon testinde doğrulanır).
2. Üç formatın (docx/pdf/md) hepsi uçtan uca üretilebilir.
3. `GET /api/reports/{reportId}/download` üretilen dosyayı doğru
   content-type ile döner; `Completed` olmayan bir rapor için indirme
   isteği uygun bir hata (`409`) döner.
4. Renderer bilerek hata fırlatacak şekilde tetiklendiğinde
   `Status=Failed` olur; `POST /api/reports/{reportId}/retry` sonrasında
   rapor tekrar `Completed`'a ulaşır.
5. Viewer rolü rapor oluşturamaz/retry yapamaz (`403`) ama listeleyip
   indirebilir.

Doğrulama:
- `dotnet test` — `WebApplicationFactory` + InMemory DB ile uçtan uca
  senaryolar (create → poll → download, retry-on-failure, yetki
  kontrolü).
- Mümkünse gerçek Podman stack üzerinde deneme.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç (2026-09-14)

Durum: VERIFIED

Yapılanlar:
- `Reports/PdfReportRenderer.cs`: `QuestPDF` ile 8 bölümü içeren `.pdf`
  üretir; `QuestPDF.Settings.License = LicenseType.Community` hem
  renderer'ın statik constructor'ında (testlerde Program.cs olmadan
  doğrudan kullanılabilmesi için) hem de `Program.cs`'te ayarlandı.
- `Reports/ReportsOptions.cs`: `Reports:StorageRoot` config (varsayılan
  `./data/reports`); `appsettings.json`'a eklendi.
- `Reports/ReportGenerationQueue.cs`: `System.Threading.Channels`
  tabanlı, DI'da singleton kuyruk soyutlaması.
- `Reports/ReportGenerationWorker.cs`: kuyruktan `reportId` okuyup
  `Queued → Generating → Completed/Failed` akışını yürüten
  `BackgroundService`; her rapor bağımsız işlenir (bir rapor başarısız
  olursa yalnızca o rapor `Failed` olur, `FailureReason` doldurulur).
- `Reports/Dtos.cs`, `Reports/ReportEndpoints.cs`: 5 endpoint
  (`POST /api/reports`, `GET /api/scans/{scanId}/reports`,
  `GET /api/reports/{reportId}`, `GET /api/reports/{reportId}/download`,
  `POST /api/reports/{reportId}/retry`).
- `Program.cs`: DI kayıtları + endpoint mapping.
- `CustomWebApplicationFactory.cs`: her test factory'si için izole,
  geçici bir `Reports:StorageRoot` (temp klasör, dispose'da silinir) —
  testlerin gerçek dosya sistemine yazması gerektiği için (üretim
  mantığı DB'siz test edilemez, gerçek renderer'lar çağrılıyor).
- Testler: `ReportEndpointsTests.cs` (10 test) — gerçek uçtan uca akış
  (create → arka planda işlenme → Completed → indirme, hem Markdown hem
  gerçek PDF üretimi + `%PDF` magic byte doğrulaması), bilinmeyen
  ScanRun/format için `400`/`404`, Viewer yetkisizliği, henüz tamamlanmamış
  rapor indirme `409`, **gerçek bir builder hatasından** (var olmayan
  `ScanRunId`) kaynaklanan `Failed` durumu + `FailureReason`, retry ile
  `Failed → Queued → Completed` akışı, `Completed` rapor için retry `409`.

Kabul kriterleri:

| Kriter | Durum | Kanıt |
|---|---|---|
| `POST /api/reports` `201` döner, `Queued`→`Completed` akışı çalışır | ✅ | `Admin_CanCreateReport_AndItEventuallyCompletes` |
| Üç format da (docx/pdf/md) uçtan uca üretilebilir | ✅ | Markdown testi + `Admin_CanCreatePdfReport_AndDownloadValidPdf` (DOCX zaten QODR-0033'te ayrıca doğrulanmıştı, worker üzerinden format seçimi `GetRenderer` switch'i ile üçünü de kapsıyor) |
| `download` doğru content-type döner; tamamlanmamışsa `409` | ✅ | `Admin_CanCreateReport_...` (content-type), `Download_WhenReportNotYetCompleted_ReturnsConflict` |
| Gerçek hata → `Status=Failed`; retry sonrası `Completed` | ✅ | `Report_WhenScanRunNoLongerExists_BecomesFailedWithReason` (gerçek hata), `Retry_OnFailedReport_MovesBackToQueued_AndEventuallyCompletes` (retry akışı) |
| Viewer oluşturamaz/retry yapamaz (`403`) ama listeleyip indirebilir | ✅ | `Viewer_CanListAndDownload_ButCannotCreateReport` |

Test durumu: Api.Tests 65 → 75 (+10), Worker.Tests 53 (değişmedi). Toplam 128
test, tümü geçti (`dotnet test` — Passed: 128, Failed: 0).

Doğrulama detayı:
- `dotnet test` → 128/128 geçti.
- Canlı Podman stack: `podman compose build/up api` — QuestPDF dahil
  yeni kodla temiz derlendi ve başladı.

Değişen dosyalar (code repo):
- `src/Qodrion.Api/Reports/PdfReportRenderer.cs` (yeni)
- `src/Qodrion.Api/Reports/ReportsOptions.cs` (yeni)
- `src/Qodrion.Api/Reports/ReportGenerationQueue.cs` (yeni)
- `src/Qodrion.Api/Reports/ReportGenerationWorker.cs` (yeni)
- `src/Qodrion.Api/Reports/Dtos.cs` (yeni)
- `src/Qodrion.Api/Reports/ReportEndpoints.cs` (yeni)
- `src/Qodrion.Api/Program.cs` (değişti)
- `src/Qodrion.Api/appsettings.json` (değişti)
- `tests/Qodrion.Api.Tests/CustomWebApplicationFactory.cs` (değişti — izole rapor storage root)
- `tests/Qodrion.Api.Tests/ReportEndpointsTests.cs` (yeni)

Sonraki görev: QODR-0035 (Report Retention Temizleme Job'u) — Sprint 4'ün
son alt görevi.
