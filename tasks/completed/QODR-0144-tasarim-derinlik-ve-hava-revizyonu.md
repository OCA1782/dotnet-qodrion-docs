## QODR-0144 — Tasarım Derinlik ve "Hava" Revizyonu

Tür: Feature
Öncelik: Medium
Kaynak: Kullanıcının geri bildirimi — QODR-0142'nin yetersiz
bulunması: "bu tasarım hiç profesyonel değil. kurumsal-profesyonel-
canlı ve dinamik bir hava istiyorum ... bilgi alanları - bilgi
kutuları dümdüz. biraz hava katmalısın ekranlara."

Repository: `C:/PROJECTS/dotnet-qodrion` (yalnızca `web/`)

### Talep

QODR-0142'de eklenen marka rengi/sidebar yeterince "canlı/dinamik"
bulunmadı; özellikle `GuideBanner` ("bilgi kutuları") düz, tek renkli
ve derinliksiz kaldığı için eleştirildi. Küresel premium SaaS
ürünlerinin (Linear, Stripe, Vercel, Notion tarzı) kullandığı
tasarım dili — yumuşak gradyanlar, katmanlı gölgeler, renkli ikon
rozetleri, bol boşluk/"hava", ince mikro-etkileşimler — referans
alınarak ikinci bir derinleştirme turu yapıldı.

### Kapsam

1. **`components/ui/guide-banner.tsx`**: Düz `bg-muted/40` kutu yerine
   — ince bir gradyan arkaplan (`from-primary/[0.06]`), sağ üstte
   bulanık (blur) bir dekoratif ışık topu, ikon artık renkli bir
   daire rozette (`Lightbulb`, `bg-primary/15`), daha fazla iç boşluk.
   `items` listesi artık düz metin satırları yerine madde işaretli
   (bullet dot) bir ızgara (2 sütun, geniş ekranda).
2. **`app/(app)/layout.tsx`** (sidebar): Düz koyu renk yerine üstten
   alta hafif gradyan + köşede bulanık bir "glow" efekti; logo rozeti
   gradyanlı + gölgeli; aktif nav öğesi artık gradyanlı + parlak
   gölgeli (`shadow-sidebar-accent/25`); hover'da ikon büyüyor ve
   satır hafifçe kayıyor (`hover:translate-x-0.5`). Ana içerik
   padding'i `p-6 md:p-8` → `p-6 md:p-10 lg:p-12` (daha fazla "hava").
3. **`components/ui/stat-tile.tsx`**: İkon rozetleri artık düz renk
   yerine gradyan + gölge; kart artık hover'da hafifçe yukarı kalkıp
   gölgeleniyor (`hover:-translate-y-0.5 hover:shadow-md`).
4. **`components/scans/gate-badge.tsx`**: Elle yazılmış yeşil/amber
   Tailwind sınıfları yerine merkezi `--success` token'ı kullanılıyor;
   her gate rengine kendi tonunda ince bir gölge (`shadow-success/10`
   vb.) eklendi.
5. **Projeler ve Scan Sonucu sayfaları**: Başlık ikon rozetleri
   gradyanlı hâle getirildi; bölümler arası boşluk `mb-6`/`mt-4` →
   `mb-8`/`mt-6`; "+ Yeni Proje" butonu `size="lg"` + marka renginde
   gölge.

### Kapsam dışı

- `next/font/google` (Inter) — QODR-0142'de bu ortamın Docker
  build'inin `fonts.googleapis.com`'a erişemediği tespit edilip geri
  alınmıştı; bu görevde tekrar denenmedi.
- Kalan 9 sayfanın (Projeler/Scan Sonucu/Settings/Policy dışında)
  kendine özgü mikro-ayarları — paylaşılan bileşen (GuideBanner/
  StatTile/sidebar/GateBadge) değişiklikleri otomatik yansıdı.

### Doğrulama

- `npx tsc --noEmit` → 0 hata.
- `podman compose build web` → başarılı.
- Canlı tarayıcı testi (Claude in Chrome): Projeler ve Scan Sonucu
  ekranlarında yeni GuideBanner (gradyan + ikon rozet + glow), sidebar
  (gradyan + glow + aktif durum), stat tile'lar (gradyan ikon +
  hover lift) ve GateBadge (gölgeli, token tabanlı renkler) doğrulandı.

### Sonuç

Tamamlandı. Bilgi kutuları artık düz değil; derinlik, renk ve "hava"
eklenerek daha kurumsal/dinamik bir görünüm kazandırıldı.

Git izinleri: Değişiklik yapıldı; commit/push kullanıcı onayı bekliyor.
