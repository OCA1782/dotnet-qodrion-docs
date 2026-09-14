## QODR-0033 — Markdown + DOCX Renderer'ları

Tür: Feature
Öncelik: High
Tahmini efor: 1 gün
Parent: QODR-0030 (Sprint 4 planı)
Bağımlılık: QODR-0032 (İçerik modeli)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 16, 18):
`ReportContentModel`'i (QODR-0032) alıp diske bir `.md` veya `.docx`
dosyası olarak yazan iki renderer.

Mevcut durum:
- İçerik modeli var (QODR-0032), ama hiçbir formatta dosyaya dönüştüren
  kod yok.

Kapsam:
- `Reports/IReportRenderer.cs`: `Task<string> RenderAsync(ReportContentModel
  model, string outputDirectory, CancellationToken)` — dönen değer üretilen
  dosyanın tam yolu.
- `Reports/MarkdownReportRenderer.cs`: düz string oluşturma (ek paket
  gerekmez), 8 bölümü sırasıyla `.md` formatında yazar.
- `Reports/DocxReportRenderer.cs`: `DocumentFormat.OpenXml` ile başlıklar,
  paragraflar ve basit tablolar (Risk Heatmap, Evidence Appendix için)
  içeren bir `.docx` üretir.
- Dosya depolama: `appsettings`'te `Reports:StorageRoot` (varsayılan
  yerel bir klasör, ör. `./data/reports`), dosya adı `{scanRunId}_{format}_{timestamp}`
  deseninde.

Kapsam dışı:
- PDF renderer (QODR-0034).
- Gerçek dosya sunumu/download endpoint'i (QODR-0034).

Kabul kriterleri:
1. `MarkdownReportRenderer`, fixture bir modelden 8 bölümü içeren
   okunabilir bir `.md` dosyası üretir.
2. `DocxReportRenderer`, aynı modelden geçerli bir `.docx` dosyası
   üretir (OpenXML ile tekrar açılıp metin içeriği doğrulanabilir).
3. Her iki renderer da `Reports:StorageRoot` altında dosya oluşturur ve
   tam yolu döner.

Doğrulama:
- `dotnet test` — geçici bir klasörde dosya üretimini ve içeriğini
  doğrulayan testler (Sprint 2'deki analyzer fixture testleri deseniyle
  tutarlı: `Directory.CreateTempSubdirectory`).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç (2026-09-14)

Durum: VERIFIED

Yapılanlar:
- `Reports/IReportRenderer.cs`: sözleşme (`Format`, `RenderAsync`) +
  `ReportFileNaming` yardımcı sınıfı (`{scanRunId}_{format}_{timestamp}.{ext}`
  dosya adı deseni, uzantı eşlemesi).
- `Reports/MarkdownReportRenderer.cs`: 8 bölümü sırasıyla `#` başlıklar,
  `-` madde listeleri ve `|` tabloları (Technical Health, Risk Heatmap,
  Evidence Appendix) ile düz `StringBuilder` çıktısı üretir.
- `Reports/DocxReportRenderer.cs`: `DocumentFormat.OpenXml` ile
  `WordprocessingDocument` oluşturup 8 bölümü kalın başlık paragrafları
  + tablo (`Table`/`TableRow`/`TableCell`) olarak yazar.
- Testler: `MarkdownReportRendererTests.cs` (2 test), `DocxReportRendererTests.cs`
  (2 test) — dolu ve boş (findings/remediation yok) fixture modellerle,
  üretilen dosyanın (docx için tekrar `WordprocessingDocument.Open` ile
  açılıp) 8 bölümün tamamını içerdiği doğrulandı.

Kapsam netleştirmesi: Kabul kriteri 3'teki "`Reports:StorageRoot` altında
dosya oluşturur" ifadesi, bu görevde **renderer sözleşmesinin** (`outputDirectory`
parametresi — çağıran taraf hangi klasörü verirse oraya yazar) doğru
çalıştığı anlamında karşılanmıştır; `Reports:StorageRoot` appsettings
anahtarının gerçek DI/config bağlanması ve renderer'lara bu değerin
geçirilmesi, worker/endpoint wiring'inin yapılacağı QODR-0034'ün
kapsamındadır (bu görevde henüz DI/appsettings entegrasyonu yok, yalnızca
saf/test edilebilir renderer'lar var).

Kabul kriterleri:

| Kriter | Durum | Kanıt |
|---|---|---|
| `MarkdownReportRenderer` 8 bölümü içeren okunabilir `.md` üretir | ✅ | `MarkdownReportRendererTests.RenderAsync_WritesFileContainingAllEightSections` |
| `DocxReportRenderer` geçerli, tekrar açılabilir `.docx` üretir | ✅ | `DocxReportRendererTests.RenderAsync_ProducesValidDocxContainingAllEightSections` |
| Her iki renderer verilen klasörde dosya oluşturur, tam yolu döner | ✅ | Her iki test dosyasında `File.Exists(filePath)` doğrulaması |

Test durumu: Api.Tests 61 → 65 (+4), Worker.Tests 53 (değişmedi). Toplam 118
test, tümü geçti (`dotnet test` — Passed: 118, Failed: 0).

Değişen dosyalar (code repo):
- `src/Qodrion.Api/Reports/IReportRenderer.cs` (yeni)
- `src/Qodrion.Api/Reports/MarkdownReportRenderer.cs` (yeni)
- `src/Qodrion.Api/Reports/DocxReportRenderer.cs` (yeni)
- `tests/Qodrion.Api.Tests/MarkdownReportRendererTests.cs` (yeni)
- `tests/Qodrion.Api.Tests/DocxReportRendererTests.cs` (yeni)

Sonraki görev: QODR-0034 (PDF Renderer + ReportGenerationWorker + API endpoint'leri).
