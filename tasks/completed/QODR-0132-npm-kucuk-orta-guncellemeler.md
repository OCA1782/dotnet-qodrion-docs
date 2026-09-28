## QODR-0132 — npm Küçük/Orta Güncellemeleri

Tür: Bakım (küçük-orta)
Öncelik: Low
Tahmini efor: <0.2 gün
Kaynak: QODR-0129 planının 3. alt görevi — bağımlılık tazeliği
denetiminde tespit edildi (2026-09-28).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`web/package.json`)

### Bağlam

`tailwind-merge` major bir sürüm atlıyor (2.6.1→3.7.0) ama kod
tabanındaki tek kullanım yeri (`web/lib/utils.ts`'in `cn()` helper'ı)
yalnızca varsayılan `twMerge(clsx(inputs))` çağrısı — özel bir config
yok. Bu, düşük riskli bir major güncelleme olarak değerlendirildi.

Kapsam:
- `@tanstack/react-query` `^5.60.0` → `^5.104.0` (patch/minor aralığı
  içinde zaten, yalnızca çözülen sürüm günceller).
- `tailwind-merge` `^2.5.0` → `^3.7.0` (major).
- `npm install` (lockfile güncellenir) + `podman compose build web`
  (type-check).

Kabul kriterleri:
1. `podman compose build web` — tip hatası yok.
2. Web Console'un mevcut sayfaları (Tailwind class birleştirmesi
   kullanan herhangi bir bileşen) görsel olarak bozulmadan çalışır.

Doğrulama:
- `podman compose build web`.
- Gerçek Podman stack: birkaç sayfa (dashboard, scan detay) canlı
  yüklenip class'ların doğru uygulandığı (sayfa render ediliyor, 200
  dönüyor) doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Sonuç

`package.json`'daki 2 sürüm güncellendi; container içinde `npm install`
ile lockfile yeniden çözülüp host'a kopyalandı (3 paket değişti).
`podman compose build web --no-cache` (bu sefer `npm ci` ile) tip
hatası olmadan tamamlandı.

Canlı doğrulama: web container yeniden başlatıldı, `/login`, `/`,
`/audit-logs`, `/settings` (Tailwind class birleştirmesi yoğun
kullanan sayfalar dahil) hepsi 200 döndü.

`npm audit`, beklendiği gibi hâlâ aynı 2 bilinen next/postcss
zafiyetini gösteriyor (QODR-0134'ün konusu, bu görevle ilgisiz).

Durum: Tamamlandı (2026-09-28).
