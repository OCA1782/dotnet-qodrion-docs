## QODR-0031 — Report DB Şeması + Mimari Karar

Tür: Task
Öncelik: High (temel altyapı — diğer Sprint 4 görevleri buna bağımlı)
Tahmini efor: 0.5 gün
Parent: QODR-0030 (Sprint 4 planı)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 13):
- `Report` entity: `Id, ScanRunId, Format, Status, FilePath,
  GeneratedAtUtc, TemplateVersion, CreatedAtUtc`.
- İndeks: `(ScanRunId, Status)`.
- Retention: 180 gün (temizleme mantığı QODR-0035'in konusu; bu görevde
  yalnızca şema/alanlar hazırlanır).

Mevcut durum:
- Rapor üretimiyle ilgili hiçbir entity/tablo yok.

Kapsam:
- `Data/Entities/ReportFormat.cs` (Docx, Pdf, Markdown), `Data/Entities/ReportStatus.cs`
  (Queued, Generating, Completed, Failed).
- `Data/Entities/Report.cs` + `ScanRun` entity'sine `ICollection<Report> Reports`
  navigasyonu.
- `QodrionDbContext`: `Reports` DbSet + `OnModelCreating` konfigürasyonu
  (enum→string, FK `ScanRun 1-N Report` cascade delete, `(ScanRunId,
  Status)` indeksi).
- Migration: `AddReports`.
- **Mimari karar kaydı** (`docs/qodrion/architecture/report-uretimi-mimarisi.md`):
  rapor üretiminin neden Worker/RabbitMQ'ya değil, Api içinde in-process
  bir arka plan kuyruğuna (`System.Threading.Channels` + `BackgroundService`)
  bağlandığının gerekçesi (dosya sistemi taraması gerekmiyor, yalnızca DB
  verisi dönüştürülüyor — QODR-0008'deki mesajlaşma desenine bilinçli
  istisna).
- **Kütüphane seçim kararı**: `DocumentFormat.OpenXml` (DOCX),
  `QuestPDF` (PDF, Community lisansı — `QuestPDF.Settings.License =
  LicenseType.Community` ayarı NuGet paketleri eklenip `dotnet build`
  ile doğrulanır). Markdown için ek paket gerekmez.

Kapsam dışı:
- Rapor içeriğinin gerçek üretimi (QODR-0032/0033/0034).
- Retention temizleme job'u (QODR-0035).

Kabul kriterleri:
1. `dotnet build` başarılı, migration hatasız üretilir.
2. `QuestPDF` ve `DocumentFormat.OpenXml` paketleri projeye eklenmiş ve
   derleniyor (henüz kullanılmasa da).
3. Mimari karar dokümanı, in-process kuyruk seçiminin gerekçesini
   açıkça kaydediyor.

Doğrulama:
- `dotnet build`, `dotnet ef migrations add`.
- Temel bir unit test (entity ilişkilerinin InMemory DB ile çalıştığını
  doğrulayan — Sprint 3'teki `ScanFindingRiskScoreTests` deseniyle
  tutarlı).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
