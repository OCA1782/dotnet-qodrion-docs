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

## Sonuç (2026-09-14)

Durum: VERIFIED

Yapılanlar:
- `Data/Entities/ReportFormat.cs` (Markdown, Docx, Pdf),
  `Data/Entities/ReportStatus.cs` (Queued, Generating, Completed, Failed).
- `Data/Entities/Report.cs`: talep edilen alanlara ek olarak
  `FailureReason` (string?) eklendi — retry akışının (QODR-0034)
  kullanıcıya "neden başarısız oldu" bilgisini gösterebilmesi için
  gerekli, spesifikasyondaki listeye küçük bir ek.
- `ScanRun.cs`: `ICollection<Report> Reports` navigasyonu eklendi.
- `QodrionDbContext`: `Reports` DbSet + `OnModelCreating` konfigürasyonu
  (enum→string, FK cascade delete, `(ScanRunId, Status)` indeksi).
- Migration: `20260914062829_AddReports` — canlı Postgres'e uygulandı.
- `Qodrion.Api.csproj`'a `QuestPDF` (2026.8.0) ve `DocumentFormat.OpenXml`
  (3.5.1) paketleri eklendi; `dotnet restore`/`build` sorunsuz.
- Mimari karar dokümanı: `docs/qodrion/architecture/report-uretimi-mimarisi.md`
  — in-process kuyruk (`System.Threading.Channels` + `BackgroundService`)
  kararının gerekçesi (dosya sistemi erişimi gerekmiyor → Worker/RabbitMQ
  gereksiz) ve kütüphane seçimleri kayıt altına alındı.
- Yeni test dosyası: `tests/Qodrion.Api.Tests/ReportTests.cs` — 3 test:
  (1) `Report` ↔ `ScanRun` ilişkisinin doğru yazılıp okunduğu, (2)
  `ScanRun` silindiğinde `Report`'ların cascade ile silindiği, (3) aynı
  `ScanRun` için birden fazla formatta rapor (Markdown+Docx+Pdf)
  oluşturulabildiği.
- Canlı Podman stack: `podman compose build api` + `up -d api` — yeni
  paketlerle (QuestPDF/OpenXml) temiz derlendi ve başladı.

Kabul kriterleri:

| Kriter | Durum | Kanıt |
|---|---|---|
| `dotnet build` başarılı, migration hatasız üretilir | ✅ | `dotnet build` → Build succeeded; `dotnet ef migrations add AddReports` → hatasız |
| `QuestPDF`/`DocumentFormat.OpenXml` eklenmiş ve derleniyor | ✅ | `Qodrion.Api.csproj`, `dotnet restore` + `build` başarılı, Podman imajı da yeni paketlerle derlendi |
| Mimari karar dokümanı gerekçeyi kaydediyor | ✅ | `architecture/report-uretimi-mimarisi.md` |

Test durumu: Api.Tests 55 → 58 (+3), Worker.Tests 53 (değişmedi). Toplam 111
test, tümü geçti (`dotnet test` — Passed: 111, Failed: 0).

Değişen dosyalar (code repo):
- `src/Qodrion.Api/Data/Entities/ReportFormat.cs` (yeni)
- `src/Qodrion.Api/Data/Entities/ReportStatus.cs` (yeni)
- `src/Qodrion.Api/Data/Entities/Report.cs` (yeni)
- `src/Qodrion.Api/Data/Entities/ScanRun.cs` (değişti)
- `src/Qodrion.Api/Data/QodrionDbContext.cs` (değişti)
- `src/Qodrion.Api/Data/Migrations/20260914062829_AddReports*.cs` (yeni)
- `src/Qodrion.Api/Data/Migrations/QodrionDbContextModelSnapshot.cs` (değişti)
- `src/Qodrion.Api/Qodrion.Api.csproj` (değişti)
- `tests/Qodrion.Api.Tests/ReportTests.cs` (yeni)

Değişen dosyalar (docs repo):
- `docs/qodrion/architecture/report-uretimi-mimarisi.md` (yeni)

Sonraki görev: QODR-0032 (Report İçerik Modeli).
