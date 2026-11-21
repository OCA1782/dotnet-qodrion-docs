## QODR-0156 — Web: Windows'ta `npm ci` build'i kırık (lockfile native binary eksikliği) + `next lint` artık çalışmıyor

Tür: Bug
Öncelik: Medium (geliştirici deneyimi/CI sağlığı — çalışma zamanı/kullanıcı
etkisi yok, ama Windows'ta local build'i ve `npm run lint`'i tamamen
engelliyor)
Tahmini efor: yarım gün

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`web/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
- QODR-0155 sırasında Windows'ta `node`/`npm` kurulup `web/` build'i
  doğrulanırken bulunan, QODR-0155'in kod değişikliklerinden tamamen
  BAĞIMSIZ iki gerçek sorunun kayıt altına alınması ve düzeltilmesi.

Mevcut durum:
1. **`package-lock.json`, Windows dışı bir makinede üretilmiş** (muhtemelen
   Linux tabanlı bir CI/geliştirme ortamı). Lockfile'da yalnızca o platforma
   ait optional native paketlerin (`lightningcss-*`, `@tailwindcss/oxide-*`
   gibi) çözümlenmiş girdileri var — Windows'a özgü
   `lightningcss-win32-x64-msvc` ve `@tailwindcss/oxide-win32-x64-msvc`
   paketleri lockfile'da hiç yer almıyor.
   - Sonuç: Windows'ta `npm ci` (CI'nin kullandığı komut, bkz.
     `.github/workflows/ci.yml`'nin `web-build` job'u — ki o `ubuntu-latest`
     üzerinde çalıştığı için bu hatayı HİÇ görmüyor) veya `npm install`
     (lockfile mevcutken) bu iki paketi indirmiyor.
   - `npm run build` (`next build`, Turbopack) bu durumda şu hatayla
     patlıyor: `Cannot find module '@tailwindcss/oxide-win32-x64-msvc'`
     (ve benzer şekilde `lightningcss` için).
   - Geçici doğrulama: `node_modules` ve `package-lock.json` tamamen
     silinip sıfırdan `npm install` yapıldığında npm doğru platform
     paketlerini buluyor — ama bu, lockfile'ın pinlediği TAM sürümleri
     bozuyor (ör. Next.js 16.3.6 yerine 16.4.6'ya sürükleniyor, 3 bilinen
     vulnerability 0'a düşüyor — paket sürümleri de kaymış oluyor). Doğru
     çözüm lockfile'ı YENİDEN ÜRETMEK, atlamak değil (bkz. "Önerilen
     çözüm").
   - Dar kapsamlı geçici atlatma (test amaçlı, kalıcı değil): `npm ci`
     sonrası `npm install lightningcss-win32-x64-msvc@1.32.0
     "@tailwindcss/oxide-win32-x64-msvc@4.3.3" --no-save` ile yalnız bu iki
     paketi elle eklemek, pinlenmiş diğer sürümleri bozmadan build'i
     çalıştırabiliyor (QODR-0155 doğrulamasında bu yöntemle `npm run
     build` başarıyla tamamlandı — bkz. o görevin session kaydı).
2. **`npm run lint` (`next lint`) artık çalışmıyor.** Next.js 16.3.6'da
   `next lint` komutu kaldırılmış/kullanımdan kaldırılmış; çalıştırıldığında
   "Invalid project directory provided, no such directory: .../web/lint"
   hatası veriyor (argümanı proje dizini sanıyor — yani alt komut artık
   tanınmıyor).

Kapsam:
- `web/package-lock.json`'ın Windows uyumlu (cross-platform) yeniden
  üretilmesi.
- `web/package.json`'daki `lint` script'inin, Next.js 16'nın gerçek lint
  mekanizmasına (ESLint'i doğrudan çağırmak — `eslint .` veya benzeri,
  Next.js'in güncel dokümantasyonuna göre) güncellenmesi.
- `.github/workflows/ci.yml`'nin `web-build` job'una, bu sınıf bir
  regresyonu (lockfile'ın platform-bağımlı hale gelmesi) erken yakalayacak
  bir kontrol eklenmesi değerlendirilmeli (ör. Windows runner'ında da bir
  smoke build, ya da en azından lockfile'ın `npm ci --omit=optional`
  olmadan, tüm hedef platformlar için `cpu`/`os` kısıtlı girdiler
  içerdiğinin bir şekilde doğrulanması — bu kısım araştırma gerektirir,
  kesin bir çözüm henüz netleşmedi).

Kapsam dışı:
- Next.js 16.4.6'ya (veya başka bir sürüme) yükseltme — bu ayrı bir karar
  (bağımlılık güncelleme görevleri QODR-0129 ailesinde ele alınmıştı, bu
  görev yalnızca MEVCUT pinlenmiş sürümün Windows'ta çalışmasını hedefliyor).
- CI'ye yeni bir Windows runner eklemek (maliyet/fayda kullanıcıyla
  görüşülmeli, bu görevde yalnızca "değerlendirilmeli" olarak not edildi).

Kabul kriterleri:
1. `web/package-lock.json`, hem Linux (CI) hem Windows'ta `npm ci` sonrası
   `npm run build`'in hatasız tamamlandığı şekilde yeniden üretildi.
2. `npm run lint`, Next.js 16.3.6'da gerçekten çalışan bir komuta
   güncellendi ve hatasız/makul sayıda uyarıyla tamamlanıyor.
3. `.github/workflows/ci.yml`'nin `web-build` job'u (mevcut haliyle veya
   güncellenmiş haliyle) hâlâ yeşil.
4. Pinlenmiş diğer bağımlılık sürümleri (Next.js dahil) bu görev
   kapsamında KASITSIZ değiştirilmedi (lockfile yeniden üretimi yalnızca
   platform kapsamını genişletmeli, sürüm yükseltmesi yapmamalı — bir
   yükseltme isteniyorsa ayrı bir görev).

Doğrulama:
- Windows'ta: `node_modules` silinip `npm ci` + `npm run build` + `npm run
  lint` hatasız.
- Linux'ta (veya CI'de): aynı adımlar hatasız (regresyon olmadığının
  kanıtı).
- `git diff web/package-lock.json` incelenip yalnızca platform-kapsamı
  genişlemesi olduğu, sürüm numaralarının (SemVer "version" alanları)
  değişmediği teyit edilmeli.

Git izinleri:
- Değişiklik: Evet
- Commit: Hayır
- Push: Hayır
- Branch/PR/Merge/Rebase: Hayır

Dokümantasyon etkisi:
- `docs/qodrion/sessions/2026/11/QODR-0156-2026-11-21.md`
- Tamamlandığında bu dosya `tasks/completed/`'e taşınmalı.

Sonuçta raporla:
- analiz sonucu
- uygulanan değişiklikler (lockfile diff özeti, lint script değişikliği)
- değiştirilen dosyalar
- doğrulama statüsü (Windows + Linux/CI)
- açık riskler
- önerilen commit mesajları
