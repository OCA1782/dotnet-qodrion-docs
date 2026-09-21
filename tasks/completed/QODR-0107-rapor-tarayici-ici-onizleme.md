## QODR-0107 — Rapor Tarayıcı İçi Önizleme

Tür: Feature (orta boy, UI-only)
Öncelik: Low
Tahmini efor: <0.5 gün
Kaynak: QODR-0066'da not edilen kalem; QODR-0104 planının 3. alt görevi.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`web/app/(app)/scans/[scanId]/reports/page.tsx`,
  `web/lib/api.ts`)
- Docs: `C:/PROJECTS/docs/qodrion`

### Araştırmadan netleşen kapsam sınırı

3 rapor formatından ikisi tarayıcıda gerçekten önizlenebilir:
- **Pdf**: tarayıcının yerleşik PDF görüntüleyicisiyle `<iframe>`
  içinde doğrudan render edilebilir.
- **Markdown**: harici bir markdown-to-HTML kütüphanesi eklemeden
  (bu görevin kapsamı bunu gerektirmiyor — `policy-rule-diff-table.tsx`/
  `unified-diff-viewer.tsx`'teki "harici kütüphane gerekmez" ilkesiyle
  tutarlı), ham metin olarak `<pre>` içinde gösterilir.
- **Docx**: tarayıcılar `.docx`'i yerleşik render edemez; gerçek bir
  önizleme ancak ağır bir kütüphaneyle (ör. `docx-preview`) mümkün
  olur — bu görevin kapsamı dışında. Docx için "İndir" davranışı
  değişmez.

Kapsam:
- `api.ts`: `downloadReport`'un auth-header'lı fetch deseniyle aynı
  şekilde, blob/metin döndüren bir `fetchReportPreview` fonksiyonu.
- Yeni bir "Önizle" butonu — yalnızca `Completed` + format `Pdf`/
  `Markdown` olan raporlar için gösterilir; tıklanınca bir `Dialog`
  içinde içeriği gösterir (Pdf: `<iframe>`, Markdown: `<pre>`).

Kapsam dışı:
- Docx önizleme.
- Markdown'ın gerçek HTML'e render edilmesi (başlıklar, listeler vb.).

Kabul kriterleri:
1. Tamamlanmış bir Pdf raporu için "Önizle" tarayıcıda PDF'i gösterir.
2. Tamamlanmış bir Markdown raporu için "Önizle" ham metni gösterir.
3. Docx raporlarında "Önizle" butonu görünmez, "İndir" değişmeden çalışır.

Doğrulama:
- `podman compose build web` — type-check temiz.
- Gerçek tarayıcı ile görsel doğrulama yapılamadı (tekrarlanan
  sınırlama).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

`api.ts`'e `fetchReportPreview` eklendi (`downloadReport`'un auth-header'lı
fetch deseniyle aynı) — Markdown için ham metin, Pdf için blob URL
döner. `scans/[scanId]/reports/page.tsx`'e `Completed` + `Pdf`/`Markdown`
raporları için "Önizle" butonu ve bir `Dialog` (Pdf: `<iframe>`,
Markdown: `<pre>`) eklendi. Docx için buton hiç gösterilmiyor, "İndir"
davranışı değişmedi.

**Uygulama sırasında bulunan gerçek bir hata (kendi kendine
düzeltildi)**: ilk taslakta önizleme fetch'i `ReportPreviewDialog`'un
render gövdesinde doğrudan çağrılmıştı (`if (report && !preview) {
void fetchReportPreview(...).then(setPreview) }`) — bu, her render'da
tekrar tetiklenebilecek bir React anti-pattern'i (side-effect-in-render)
olurdu. `useEffect` + `cancelled` flag'iyle düzeltildi (rapor
değiştiğinde önceki isteğin sonucu yok sayılır, blob URL'ler dialog
kapanınca `revokeObjectURL` ile temizlenir).

Doğrulama:
- `podman compose build web`: `Compiled successfully`,
  `/scans/[scanId]/reports` route'u temiz derlendi.
- Gerçek tarayıcı ile görsel doğrulama yapılamadı (tekrarlanan
  sınırlama — gerçek bir rapor üretimi + tarayıcı gerektirir).

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Pdf raporu için "Önizle" tarayıcıda gösterir | ✅ kod incelemesi + type-check |
| 2 | Markdown raporu için "Önizle" ham metni gösterir | ✅ kod incelemesi + type-check |
| 3 | Docx'te "Önizle" görünmez, "İndir" değişmez | ✅ kod incelemesi + type-check |
