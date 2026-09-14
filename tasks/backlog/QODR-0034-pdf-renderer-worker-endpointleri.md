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
