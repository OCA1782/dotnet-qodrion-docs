## QODR-0129 — Bağımlılık Tazeliği Güncellemeleri (Plan / İndeks)

Tür: Bakım (5 alt görev, karma boyut)
Öncelik: Medium
Tahmini efor: ~1 gün (5 alt görev, en riskli olan Next.js 15→16 en
büyük efor payını alıyor)
Kaynak: Kullanıcının "devam" isteği üzerine başlatılan bir bağımlılık/
paket tazeliği denetimi; kullanıcı hem küçük güncellemelerin hem de
major sürüm atlamalarının (Next.js 16, lucide-react 1.x) tamamının
yapılmasını istedi (2026-09-28).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

### Denetimin bulguları (kayıt için)

- **NuGet (Api)**: `Anthropic` 12.48.0→12.50.0, `QuestPDF` 2026.8.0→2026.9.1
  (ikisi de minor/patch). `dotnet list package --vulnerable` temiz.
- **NuGet (Worker)**: `Microsoft.Extensions.Hosting` 10.0.10→10.0.12
  (patch). Vulnerable paket yok.
- **npm (web)**: `next` 15.5.26→16.3.6 (**major**), `lucide-react`
  0.400.0→1.48.0 (**major**), `@tanstack/react-query` 5.103.2→5.104.0
  (patch), `tailwind-merge` 2.6.1→3.7.0 (**major**).
- **Ayrı, daha önemli bir bulgu**: `web/package-lock.json` repoda hiç
  yok; `web/Dockerfile` `npm install` kullanıyor (`npm ci` değil) —
  her build, `package.json`'daki semver aralıkları içinde paketleri
  YENİDEN çözüyor, pinlenmiş/tekrarlanabilir bir bağımlılık ağacı yok.
  `npm audit` bu yüzden hiç çalıştırılamadı (lockfile şart koşuyor).
- **QODR-0130'da ortaya çıkan kritik bulgu**: Lockfile üretilir
  üretilmez `npm audit` çalışabildi ve 2 gerçek zafiyet (`postcss`
  üzerinden, 1 High + 1 Moderate — XSS + arbitrary file read) ortaya
  çıktı. Düzeltme YALNIZCA `next`'in 16.3.6'ya yükseltilmesiyle mümkün
  — bu yüzden QODR-0134 artık salt bir "tazelik" işi değil, gerçek bir
  GÜVENLİK düzeltmesidir ve öncelik olarak yükseltildi.

### Tasarım kararı: sıralama

Major sürüm atlamaları (Next.js, lucide-react, tailwind-merge) gerçek
kırıcı-değişiklik riski taşıyor; bu paketlerin gerçek breaking change
listelerinin bu ortamda (gelecek tarihli sürümler) güvenilir şekilde
araştırılamayacağı değerlendirildi — bunun yerine AMPİRİK yaklaşım
seçildi: sürüm yükseltilir, `npm install` + `podman compose build web`
(type-check) çalıştırılır, çıkan her hata/uyarı tek tek düzeltilir,
ardından gerçek Podman stack'inde canlı doğrulanır. En küçük/en az
riskli değişiklik önce yapılır ki bir sorun çıkarsa hangi güncellemenin
sebep olduğu net olsun.

### Alt görevler (artan risk sırasına göre)

| # | Task ID | Başlık | Boyut | Durum |
|---|---|---|---|---|
| 1 | QODR-0130 | Lockfile oluşturma + Dockerfile'ı `npm ci`'ye geçirme | Küçük | tamamlandı |
| 2 | QODR-0131 | NuGet küçük güncellemeleri (Anthropic, QuestPDF, Microsoft.Extensions.Hosting) | Küçük | tamamlandı |
| 3 | QODR-0132 | npm küçük/orta güncellemeleri (`@tanstack/react-query`, `tailwind-merge`) | Küçük-Orta | tamamlandı |
| 4 | QODR-0133 | `lucide-react` 0.x → 1.x major güncellemesi | Orta | tamamlandı |
| 5 | QODR-0134 | `next` 15 → 16 major güncellemesi | Büyük | tamamlandı |

### Git izinleri

- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla, HER alt görev sonrası ayrı ayrı —
  bir güncelleme sorun çıkarırsa geri alınabilir olması için)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Not

Bu plan dosyası bir indekstir; her alt görev kendi `QODR-01XX`
dosyasında detaylandırılacaktır.
