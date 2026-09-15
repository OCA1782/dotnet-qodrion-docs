## QODR-0058 — Rapor Render Tamlık Testleri (DOCX/PDF/Markdown Edge-Case)

Tür: Task
Öncelik: Medium
Tahmini efor: 0.5 gün
Parent: QODR-0053 (Sprint 8 planı)
Bağımlılık: Sprint 4-5 (Report Center — mevcut render altyapısı)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`tests/Qodrion.Api.Tests`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 17, satır 8 — "Report tests"):
"DOCX/PDF/Markdown render → Tam, kırpılma, bozuk tablo yok."

Mevcut durum:
- Rapor render (Sprint 4-5) zaten mevcut; `DocxReportRendererTests`,
  `MarkdownReportRendererTests`, `ReportContentBuilderTests` temel
  senaryoları (küçük sayıda bulgu, standart karakterler) kapsıyor.

Kapsam — edge-case senaryoları:
1. **Çok sayıda bulgu**: 100+ finding içeren bir `ScanRun` için DOCX/
   PDF/Markdown render'ının hatasız tamamlandığı, tüm bulguların rapora
   yansıdığı (kırpılma yok) doğrulanır.
2. **Özel karakterler**: Türkçe karakterler (ı, ş, ğ, ç, ö, ü) ve
   XML/Markdown-özel karakterler (`<`, `>`, `&`, `"`, `'`, `|`) içeren
   finding title/description'ların her formatta doğru (kaçırılmamış/
   bozulmamış, tabloyu kırmayan) göründüğü doğrulanır.
3. **Boş sonuç seti**: 0 finding'li bir `ScanRun` için raporun hatasız
   (boş ama yapısal olarak geçerli) render edildiği doğrulanır.
4. **Uzun metin alanları**: Olağandışı uzun bir `Title`/
   `RemediationHint` değerinin tabloyu bozmadan (satır taşması/
   kırpılma olmadan) render edildiği doğrulanır.

Kapsam dışı:
- Yeni bir rapor formatı/şablonu eklenmesi (bu görev yalnızca mevcut 3
  formatın dayanıklılığını test eder).

Kabul kriterleri:
1. 100+ finding içeren bir scan raporu her 3 formatta da hatasız
   render edilir; üretilen dosyada finding sayısı kaynak veriyle
   birebir eşleşir.
2. Özel karakter içeren finding'ler DOCX/PDF/Markdown'da doğru görünür
   (test, üretilen içerikte beklenen karakter dizisinin aynen veya
   doğru şekilde kaçırılmış olarak bulunduğunu doğrular).
3. 0 finding'li bir scan raporu her 3 formatta da hatasız render edilir.
4. Uzun metin alanı içeren bir finding, tabloyu bozmadan render edilir.

Doğrulama:
- `dotnet test` — mevcut `DocxReportRendererTests`/
  `MarkdownReportRendererTests`/`PdfReportRenderer` test dosyalarına
  yeni edge-case testleri eklenir (yeni bir test dosyası da
  düşünülebilir, ör. `ReportRenderingEdgeCaseTests`).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
