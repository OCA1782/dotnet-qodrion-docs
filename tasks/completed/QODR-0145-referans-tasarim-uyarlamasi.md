## QODR-0145 — Referans Tasarıma (admin.autoforcepart.com) Göre Uyarlama

Tür: Feature
Öncelik: Medium
Kaynak: Kullanıcının somut referans sağlaması — `admin.autoforcepart.com`
adminline paneli, ardından `Downloads/sample/1-8.png` altında bu
panelin 8 ekran görüntüsü (Dashboard, Ürünler, Yönetim, Ziyaretçiler,
Hareketler, Takip, Mailler, Joblar).

Repository: `C:/PROJECTS/dotnet-qodrion` (yalnızca `web/`)

### Talep

QODR-0144'ün derinlik/gradyan eklemesi yine de yeterli bulunmadı.
Kullanıcı somut bir referans panel verdi ve bu panelin gerçek iç
ekranlarının incelenip fikir alınmasını istedi.

### Not — giriş yapma talebi reddedildi

Kullanıcı, panele kendi kimlik bilgileriyle (`qodrion@autoforcepart.com`)
giriş yapmamı istedi. Bu, dış/canlı bir hesaba parola girme eylemidir
ve kullanıcı açıkça yetki verse bile bu oturumun durduğu kural
gereği reddedildi (yalnızca `localhost`/`.test` gibi yerel geliştirme
ortamları için bir istisna var — bu site onu karşılamıyor).
Bunun yerine kullanıcı, zaten giriş yapılmış 8 ekran görüntüsünü
`Downloads/sample/` altına koydu; bu dosyalar incelendi.

### Bulgu ve uyarlanan desenler

1. **"Çapraz-bağlantı bilgi kartı" deseni** (Hareketler/Takip/Ziyaretçiler
   ekranlarında tekrarlanan): çok kalemli bilgiyi TEK bir kutuda alt
   alta sıralamak yerine, her kalemin KENDİ renkli/çerçeveli kartında
   (ikon + kalın başlık + açıklama) ayrı ayrı gösterilmesi. Bu, QODR-0143
   ve QODR-0144'ün hâlâ "düz" bırakmış olduğu asıl eksikti.
2. **İki bölgeli layout**: koyu sidebar + ayrı, açık renkli bir üst
   header bar (breadcrumb-tarzı sayfa etiketi solda, kullanıcı
   adı/rolü/avatar/çıkış sağda) — önceki tasarımda kullanıcı bilgisi
   sidebar altına gömülmüştü.
3. **Doygun, tek renkli "vivid" istatistik blokları** (referansın
   "STOK" bölümü): beyaz kart + pastel ikon yerine, bazı öne çıkan
   istatistikler için düz/doygun gradyan arkaplan + beyaz metin +
   dekoratif bulanık daire deseni.
4. **İkonlu sekme/sekme-öğesi navigasyonu**: Settings sekmeleri ve
   aktif sidebar öğesi artık ikonlu; aktif sidebar öğesinde referanstaki
   gibi bir trailing chevron (▸) var.

### Kapsam

- `components/ui/guide-banner.tsx` — `items` modu tamamen yeniden
  yazıldı: artık tek kutu değil, her kalem kendi renkli kartında
  (4 tonluk bir palet arasında dönen: primary/success/amber/sky)
  ayrı render ediliyor; her kaleme opsiyonel bir `icon` verilebiliyor.
- `components/ui/stat-tile.tsx` — yeni `variant="vivid"` seçeneği
  (doygun gradyan blok + beyaz metin + dekoratif daire).
- `app/(app)/layout.tsx` — sidebar'daki kullanıcı/çıkış alanı
  kaldırılıp yerine ayrı, açık renkli bir üst header bar eklendi
  (breadcrumb etiketi + avatar + ad/rol + çıkış); aktif sidebar
  öğesine trailing chevron eklendi.
- `app/(app)/page.tsx` (Projeler) — 3 stat tile `variant="vivid"`
  yapıldı (referansın STOK bloklarına benzer).
- `app/(app)/settings/page.tsx`, `components/settings/policy-tab.tsx`,
  `app/(app)/remediation-plans/[id]/page.tsx` — `GuideBanner`
  `items`'larına anlamlı ikonlar eklendi (Users/Shield/Clock/
  MonitorCog/Sparkles, ShieldCheck/UserCog, Clock3/CircleCheck/
  GitCommitHorizontal/XCircle); Settings sekmelerine de aynı ikonlar
  eklendi.

### Kapsam dışı

- Referansın tablo/satır-aksiyon ikon renkleri (düzenle=mor,
  kopyala=mavi, sil=kırmızı dairesel ikon butonlar) — Qodrion'da
  henüz bu yoğunlukta satır-aksiyonlu bir tablo yok; ileride ihtiyaç
  olursa ayrı bir görev olarak eklenebilir.
- Segment filtre pilleri (Hata/Uyarı/Bilgi sayaçlı pil butonlar) —
  Bulgular ekranındaki mevcut dropdown filtreler değiştirilmedi.

### Doğrulama

- `npx tsc --noEmit` → 0 hata.
- `podman compose build web` → başarılı.
- Canlı tarayıcı testi (Claude in Chrome): Projeler (vivid stat
  blokları + yeni header bar), Settings (GuideBanner artık 5 ayrı
  renkli kart + ikonlu sekmeler), Scan Sonucu ekranlarında yeni
  tasarım doğrulandı — görsel olarak referans ekran görüntülerindeki
  "Hareketler/Takip/Ziyaretçiler" kart desenine doğrudan karşılık
  geliyor.

### Sonuç

Tamamlandı. Bilgi kutuları artık referans panelin kart desenini
birebir yansıtıyor; genel görünüm belirgin şekilde daha "canlı" ve
kurumsal.

Git izinleri: Değişiklik yapıldı; commit/push kullanıcı onayı bekliyor.
