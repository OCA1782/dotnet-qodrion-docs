## QODR-0102 — Remediation Diff Viewer Syntax Highlight

Tür: Feature (küçük, UI-only)
Öncelik: Low
Tahmini efor: <0.5 gün
Kaynak: QODR-0067'de not edilen kalem; QODR-0100 planının 2. alt görevi.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`web/app/(app)/remediation-plans/[id]/page.tsx`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
`PatchRunViewer`'da dry-run diff'i düz metin (`<pre>`) olarak
gösteriliyordu — hangi satırların eklendiğini/kaldırıldığını görsel
olarak ayırt etmek zordu.

Kapsam:
- Yeni `web/components/remediation/unified-diff-viewer.tsx`: unified
  diff formatındaki metni satır satır ayrıştırıp `+`/`-`/`@@`/dosya
  başlığı satırlarını renklendirir (harici bir diff kütüphanesi
  gerektirmez — mevcut Tailwind renk konvansiyonu, `policy-rule-diff-table.tsx`
  ile tutarlı: `emerald`=eklendi, `red`=kaldırıldı, `sky`=hunk header).
- `PatchRunViewer`, düz `<pre>` yerine bu bileşeni kullanır.

Kapsam dışı:
- Backend değişikliği yok (`diffText` zaten API'den geliyor).
- Gerçek bir syntax-highlighting kütüphanesi (ör. Prism/Shiki) — bu
  görevin kapsamı yalnızca diff satır renklendirmesi, dil-bazlı kod
  vurgulama değil (dry-run diff'leri çoğunlukla küçük, tek dosyalık
  template değişiklikleri; ekstra bağımlılık gerekmiyor).

Kabul kriterleri:
1. Eklenen satırlar (`+` ile başlayan) yeşil, kaldırılan satırlar (`-`)
   kırmızı, hunk header (`@@`) mavi/vurgulu görünür.
2. Dosya başlığı satırları (`+++`/`---`) ayırt edilir.
3. Mevcut "geri alma" ipucu metni ve davranış değişmez.

Doğrulama:
- `podman compose build web` — type-check temiz.
- Görsel doğrulama: gerçek tarayıcı yok (önceki sprintlerle aynı
  sınırlama); kod incelemesi + type-check ile sınırlı.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

Yeni `web/components/remediation/unified-diff-viewer.tsx`: `diffText`'i
satır satır ayırıp her satırı sınıflandırıyor — `+++`/`---` (dosya
başlığı) kalın/muted, `@@` (hunk header) `sky`, `+` ile başlayan
satırlar `emerald` arka plan/metin, `-` ile başlayan satırlar `red`
arka plan/metin, diğerleri değişmez. Renk paleti `policy-rule-diff-table.tsx`
ile tutarlı tutuldu. `RemediationPlanDetailPage`'teki düz `<pre>` bloğu
bu bileşenle değiştirildi; "geri alma" ipucu metni ve genel davranış
aynı kaldı.

Doğrulama:
- Kod incelemesi: import yolları, `cn` yardımcı fonksiyonu, prop
  tipleri doğru.
- **Web build/type-check (sonraki oturumda tamamlandı, 2026-09-21)**:
  önceki oturumdaki başarısızlığın gerçek nedeni podman machine'in
  (WSL VM) genel DNS bozulmasıydı (bkz. QODR-0101'in güncellenmiş
  Sonuç bölümü) — `dl-cdn.alpinelinux.org`'a özgü değil. `podman
  machine stop`+`start` sonrası `podman compose build web` başarılı
  oldu, `/remediation-plans/[id]` route'u temiz derlendi.
- Gerçek tarayıcı ile görsel doğrulama yapılamadı (önceki sprintlerle
  aynı, tekrarlanan sınırlama — type-check'in aksine bu ortam
  kesintisiyle ilgisiz).

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Eklenen/kaldırılan/hunk header satırları renklendirilir | ✅ kod incelemesi + type-check |
| 2 | Dosya başlığı satırları ayırt edilir | ✅ kod incelemesi + type-check |
| 3 | Geri alma ipucu ve davranış değişmez | ✅ kod incelemesi + type-check |
