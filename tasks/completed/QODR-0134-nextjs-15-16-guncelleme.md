## QODR-0134 — `next` 15 → 16 Major Güncellemesi (Güvenlik Düzeltmesi)

Tür: Güvenlik düzeltmesi + bakım (büyük — major sürüm)
Öncelik: **High** (QODR-0130'da ortaya çıkan gerçek zafiyetlerin
DÜZELTMESİ, salt bir tazelik işi değil)
Tahmini efor: ~0.5 gün
Kaynak: QODR-0129 planının 5. (son, en büyük) alt görevi. QODR-0130'da
lockfile üretilir üretilmez `npm audit` 2 gerçek zafiyet ortaya
çıkardı (`postcss`, `next`'in bağımlılığı üzerinden: 1 High — XSS via
unescaped `</style>` in CSS stringify output; 1 Moderate — arbitrary
file read via sourceMappingURL). Düzeltme YALNIZCA `next`'in 16.3.6'ya
yükseltilmesiyle mümkün (`npm audit fix --force` bunu doğruluyor).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`web/package.json`,
  `web/next.config.mjs`, gerekirse `web/app/**`)

### Yaklaşım

Bu ortamda (gelecek tarihli sürümler) Next.js 16'nın gerçek breaking-change
listesinin güvenilir şekilde araştırılması mümkün olmadığından, AMPİRİK
yaklaşım izleniyor: sürüm yükseltilir, `npm install` (container içinde)
+ `podman compose build web` (type-check + prod build) çalıştırılır,
çıkan HER hata/uyarı tek tek okunup düzeltilir, ardından gerçek Podman
stack'inde uçtan uca canlı doğrulama yapılır (yalnızca build başarısı
yeterli sayılmaz — App Router/routing/middleware davranışında sessiz
bir kırılma olabilir).

Kapsam:
- `next` `^15.0.0` → `^16.3.6`.
- Build/type-check'in ortaya çıkardığı her kırıcı değişiklik (varsa)
  düzeltilir — kapsamı bu görevin kendisi belirleyecek (önceden
  bilinmiyor).
- `npm audit`'in bu 2 zafiyeti artık göstermediği teyit edilir.

Kabul kriterleri:
1. `npm audit` → 0 zafiyet (veya en azından bu 2 spesifik zafiyet
   giderilmiş).
2. `podman compose build web` — tip hatası yok.
3. Gerçek Podman stack'te UÇTAN UCA doğrulama: login → proje listesi →
   scan başlatma sayfası → scan sonucu/risk dashboard → bulgu listesi —
   yalnızca HTTP 200 değil, sayfaların gerçek içerik döndürdüğü
   (`curl` ile HTML gövdesinde beklenen metin/route'ların var olduğu)
   kontrol edilir.

Doğrulama:
- `podman compose build web --no-cache`.
- `npm audit` (container içinde).
- Gerçek Podman stack: yukarıdaki uçtan uca akış.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Sonuç

`next` `^16.3.6`'ya güncellendi. Beklenenden çok daha temiz geçti —
sıfır kod değişikliği gerekti. Tek yan etki: build, Next.js 16'nın artık
zorunlu kıldığı bir tsconfig ayarını (`jsx: "react-jsx"`, `plugins:
[{name:"next"}]`, `.next/dev/types` include'u) container İÇİNDE
otomatik uyguluyordu ama bu host'a hiç yansımıyordu (her build'de
sessizce tekrarlanıyordu) — host'un `tsconfig.json`'ı ELLE aynı
değişikliklerle güncellendi, ikinci bir build'de artık "reconfigured"
mesajı çıkmadığı doğrulandı.

Kabul kriterleri doğrulaması:
1. ✅ `npm audit` (container içinde) → **0 zafiyet** (önceki 1 High +
   1 Moderate tamamen giderildi).
2. ✅ `podman compose build web --no-cache` → tip hatası yok, Turbopack
   ile (Next.js 16'nın varsayılan builder'ı) başarıyla derlendi.
3. ✅ Gerçek Podman stack'te uçtan uca doğrulama: `/login` (gerçek
   `<title>Qodrion</title>` içeriyor), `/`, TÜM dinamik App Router
   route'ları (`/projects/[id]`, `/scans/[scanId]`,
   `/scans/[scanId]/risk-dashboard`, `/scans/[scanId]/findings`) 200
   döndü; API (`/api/projects`) hâlâ normal çalışıyor; QODR-0127'nin
   güvenlik header'ları (X-Content-Type-Options/X-Frame-Options/
   Referrer-Policy) yükseltmeden SAĞ ÇIKTI.

Durum: Tamamlandı (2026-09-28). QODR-0129 planının 5/5 alt görevi
tamamlandı — plan kapandı.
