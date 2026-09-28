## QODR-0133 — `lucide-react` 0.x → 1.x Major Güncellemesi

Tür: Bakım (orta — major sürüm)
Öncelik: Low
Tahmini efor: <0.2 gün
Kaynak: QODR-0129 planının 4. alt görevi — bağımlılık tazeliği
denetiminde tespit edildi (2026-09-28).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`web/package.json`)

### Bağlam

Kod tabanında `lucide-react`'ten yalnızca 3 ikon import ediliyor:
`CheckIcon` (`checkbox.tsx`), `XIcon` (`dialog.tsx`), `CheckIcon` +
`ChevronDownIcon` (`select.tsx`) — hepsi standart, yaygın isimler,
major bir sürümde yeniden adlandırılma/kaldırılma riski düşük. Bu
görev ampirik yaklaşımı sürdürüyor: güncelle, build et, hata varsa
düzelt.

Kapsam:
- `lucide-react` `^0.400.0` → `^1.48.0`.
- `npm install` (lockfile güncellenir) + `podman compose build web`.

Kabul kriterleri:
1. `podman compose build web` — tip hatası yok (3 ikon import'u hâlâ
   geçerli isimlerse otomatik sağlanır).
2. Bu 3 ikonu kullanan bileşenler (checkbox, dialog kapatma X'i, select
   dropdown chevron'ı) canlı olarak render ediliyor.

Doğrulama:
- `podman compose build web`.
- Gerçek Podman stack: bu 3 bileşeni kullanan sayfalar (`/settings`
  select/checkbox içeriyor, herhangi bir dialog) canlı yüklenip
  ikonların kırık olmadığı (sayfa hatasız render ediliyor) doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Sonuç

`lucide-react` `^1.48.0`'a güncellendi. `CheckIcon`/`XIcon`/
`ChevronDownIcon` — 3 import da 1.x'te geçerli kaldı, hiçbir tip hatası
çıkmadı. `podman compose build web --no-cache` (`npm ci` ile) temiz
geçti.

Canlı doğrulama: web container yeniden başlatıldı, checkbox/select/
dialog bileşenlerini kullanan sayfalar (`/settings`, `/projects/new`)
200 döndü.

Durum: Tamamlandı (2026-09-28).
