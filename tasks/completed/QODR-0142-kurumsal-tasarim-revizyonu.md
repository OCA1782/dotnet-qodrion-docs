## QODR-0142 — Kurumsal/Profesyonel/Dinamik Tasarım Revizyonu

Tür: Feature
Öncelik: Medium
Kaynak: Kullanıcının açık isteği — "ekran tasarımları kesinlikle
kullanıcı dostu olmalı. ekranlar kurumsal-profesyonel-dinamik ve canlı
bir görünüme sahip olmalı. tasarım-frontend-ui kesinlikle gözden
geçirilip revize edilmeli."

Repository: `C:/PROJECTS/dotnet-qodrion` (yalnızca `web/`)

### Talep

Mevcut tasarım, shadcn/ui'ın varsayılan sıfır-renk (saf gri) temasıydı
— marka rengi yok, sidebar'da ikon/aktif-durum vurgusu yok, login
ekranı düz bir kutu, kartlarda belirgin bir derinlik/hiyerarşi yoktu.
Bu, "kurumsal-profesyonel-dinamik-canlı" hedefiyle açıkça çelişiyordu.

### Bulgu ve karar

`globals.css`'teki tüm renk token'ları (`--primary`, `--accent`,
`--ring` vb.) `oklch(x 0 0)` yani **sıfır doygunlukta saf gri**
tanımlanmıştı — hiçbir marka kimliği yoktu. Bu, sistemik bir
düzeltmeydi: token'ları güncellemek, bunları tüketen TÜM shadcn
bileşenlerine (Button, Badge, Card, Input vb.) otomatik olarak
yansıdığı için 13 sayfanın tamamını tek bir merkezi değişiklikle
güncelledi.

### Kapsam

1. **Renk sistemi** (`app/globals.css`): Nötr gri yerine hafif soğuk
   (mavi-mor) bir temel ton + canlı bir indigo marka rengi (`--primary`)
   + yeni bir `--success` semantik rengi (Pass/Gate için) + özel bir
   `--sidebar*` renk ailesi (koyu, kontrast bir sidebar için). Hem
   light hem dark mode tanımlandı. `shadow-elevated` adlı yumuşak,
   çok katmanlı bir gölge utility'si eklendi.
2. **Tipografi**: Önce `next/font/google` (Inter) denendi; bu ortamın
   Docker build'inin `fonts.googleapis.com`'a bağlanamadığı (ağ
   kısıtlaması, sertifika sorunu değil) görülüp build hata verdi —
   geri alınıp cilalı bir sistem-fontu yığınına (`-apple-system,
   Segoe UI, Roboto` vb.) dönüldü; güvenilirlik build-time bir dış
   bağımlılığa tercih edildi.
3. **Uygulama kabuğu** (`app/(app)/layout.tsx`): Düz, beyaz, ikonsuz
   sidebar yerine koyu, marka renginde logo rozetli (`ShieldCheck`),
   her nav öğesinde ikonlu (`lucide-react`), aktif route'u vurgulayan
   (route eşleşmesine göre) bir sidebar; kullanıcı adı/rol + çıkış
   ikonu sidebar alt kısmına taşındı (eski düz üst header kaldırıldı);
   ana içerik alanı açık gri bir tuval üzerinde beyaz kartlar
   şeklinde (modern dashboard deseni).
4. **Login ekranı**: Düz ortalanmış kutu yerine marka rozeti + başlık +
   tagline + hafif gradient arkaplan + giriş animasyonu.
5. **Yeni paylaşılan bileşen**: `components/ui/stat-tile.tsx` —
   dashboard tarzı istatistik kartı (ikon rozeti + büyük sayı + etiket).
6. **Projeler sayfası**: Sayfa başlığına ikon rozeti + alt başlık
   eklendi; üç `StatTile` (Toplam Proje/Hazır/İşleniyor) ile dashboard
   hissi güçlendirildi.
7. **Card bileşeni**: `shadow-sm` yerine özel `shadow-elevated`
   (yumuşak, çok katmanlı gölge) — tüm kartlara (13 sayfanın tamamında)
   otomatik yansıdı.

### Kapsam dışı

- 11 sayfanın (Projeler ve Login hariç) kendine özgü, elle
  tasarlanmış bir yeniden düzenlemesi — bunlar paylaşılan bileşen
  (Card/Button/Badge/sidebar/renk sistemi) değişikliklerinden otomatik
  olarak faydalandı, ayrıca sayfa-özel bir tasarım çalışması
  yapılmadı. Kullanıcı ek, sayfa-özel bir revizyon isterse ayrı bir
  görev olarak ele alınabilir.
- Koyu mod anahtarı (toggle) — dark mode CSS değişkenleri tanımlı
  ama uygulamada bir tema değiştirme UI'ı yok (önceden de yoktu).

### Kabul kriterleri

1. `npx tsc --noEmit` ve `next build` hatasız geçer.
2. `podman compose build web` başarıyla derlenir.
3. Canlı Podman stack'inde en az 4 ekranda (Login, Projeler, Settings,
   Scan Sonucu, Bulgular) yeni tasarımın doğru render olduğu
   doğrulanır.

### Doğrulama

- İlk deneme (`next/font/google` Inter) `podman compose build web`'de
  "Failed to fetch Inter from Google Fonts" hatasıyla başarısız oldu
  — kök neden teşhis edilip (ağ erişimi, sertifika değil) sistem
  fontuna geri dönüldü, yeniden derlenip başarılı oldu.
- `npx tsc --noEmit` → 0 hata.
- `podman compose build web` → başarılı, 13 route de derlendi.
- Canlı tarayıcı testi (Claude in Chrome): Login, Projeler (stat
  tile'lar + sidebar aktif durum), Settings, Scan Sonucu (risk
  faktörleri + indigo butonlar), Bulgular (severity badge'leri) —
  hepsi doğru render oldu, marka rengi ve sidebar tutarlı şekilde her
  ekranda göründü.

### Sonuç

Tamamlandı. Uygulama artık sıfır-renk şablon görünümü yerine, kendine
ait bir marka kimliği (indigo + koyu sidebar + ikonlar) olan, modern
bir SaaS dashboard hissi veriyor.

Git izinleri: Değişiklik yapıldı; commit/push kullanıcı onayı bekliyor.
