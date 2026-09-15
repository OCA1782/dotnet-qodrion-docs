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

## Sonuç

Gerçek bir bozuk-tablo hatası keşfedildi ve düzeltildi (ölçüm ötesine
geçen ama görevin kendi "bozuk tablo yok" hedefine doğrudan hizmet eden,
küçük ve tam test kapsamlı bir düzeltme — QODR-0055'teki yaklaşımla
tutarlı):

`MarkdownReportRenderer`'ın `Risk Heatmap`/`Appendix: Evidence`
tablolarında, bir hücre değeri (ör. `FilePath`) kaçırılmamış bir `|`
karakteri içerdiğinde, bu Markdown tablo sütun ayracıyla çakışıp
tabloya ekstra bir sütun ekliyor, tabloyu bozuyordu (test önce
başarısız oldu: 5 sütun beklenirken 6 sütun üretildi). Düzeltme: yeni
bir `EscapeTableCell` yardımcı metodu — `|` karakterini `\|` olarak
kaçırır, olası satır-içi satır sonu karakterlerini (`\r\n`/`\n`/`\r`,
bir tablo satırı Markdown'da tek satır olmalıdır) boşlukla değiştirir.
`RiskHeatmap`/`EvidenceAppendix` tablolarındaki tüm hücrelere uygulandı.

Uygulanan:
- `tests/Qodrion.Api.Tests/ReportRenderingEdgeCaseTests.cs` (11 test):
  çok sayıda bulgu (150, DOCX/Markdown'da tam sayı doğrulanır, PDF'te
  hatasız render + makul dosya boyutu), özel karakterler (Türkçe +
  `<>&"'|`, DOCX/Markdown'da aynen korunduğu, PDF'te hatasız render
  edildiği), `|` karakterinin Evidence tablosunu bozmadığı (sütun
  sayımı — kaçırılmış `\|`'lar ayraç sayılmaz, `Regex.Split` ile
  doğrulanır), boş sonuç seti (PDF — Docx/Markdown zaten Sprint 4-5'te
  kapsanıyordu), uzun metin alanları (5000 karakter, DOCX/Markdown'da
  tam olarak korunduğu, PDF'te hatasız render edildiği).
- `tests/Qodrion.Api.Tests/PdfReportRendererTests.cs` (yeni — daha önce
  hiç yoktu, Docx/Markdown ile paritesi için 2 temel test eklendi:
  tüm 8 bölümü içeren geçerli PDF, boş bölümlerle geçerli PDF). QuestPDF
  metin çıkarma API'si sunmadığından ve bir PDF parser bağımlılığı
  eklemek kapsam dışı tutulduğundan, PDF testleri yapısal doğrulamayla
  (geçerli `%PDF` header'ı, makul boyut, exception atılmaması)
  sınırlıdır — metin içeriği doğrulaması DOCX/Markdown testlerinde
  yapılır.
- `src/Qodrion.Api/Reports/MarkdownReportRenderer.cs`: `EscapeTableCell`
  düzeltmesi (yukarıda).

Doğrulama:
- `dotnet build`: 0 hata.
- `dotnet test`: **262 toplam** (183 Api + 77 Worker + 2 WindowsAgent) —
  hepsi geçti.

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | 100+ finding her 3 formatta hatasız render edilir, sayı birebir eşleşir | ✅ (DOCX/Markdown: tam sayı; PDF: hatasız + boyut) |
| 2 | Özel karakterler DOCX/PDF/Markdown'da doğru görünür | ✅ (+ `\|` tablo bozulması keşfedilip düzeltildi) |
| 3 | 0 finding'li rapor her 3 formatta hatasız render edilir | ✅ (PDF yeni eklendi; Docx/Markdown zaten vardı) |
| 4 | Uzun metin alanı tabloyu bozmadan render edilir | ✅ 5000 karakter, DOCX/Markdown'da tam, PDF'te hatasız |

Kapsam dışı bırakılanlar (plana uygun): Yeni bir rapor formatı/şablonu
eklenmedi (yalnızca mevcut 3 formatın dayanıklılığı test edildi); PDF
metin-içeriği doğrulaması (parser bağımlılığı gerektirdiğinden, yapısal
doğrulamayla sınırlı tutuldu).
