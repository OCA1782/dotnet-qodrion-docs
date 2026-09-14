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
