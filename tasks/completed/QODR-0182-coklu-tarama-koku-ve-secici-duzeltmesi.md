# QODR-0182 — Birden çok tarama kökü + klasör seçici taşma düzeltmesi

Durum: **uygulandı ve doğrulandı** (2026-12-07). Kaynak: kullanıcı geri bildirimi — (1) Gözat penceresinde uzun yol arayüzü kaydırıyor, (2) `QODRION_SCAN_ROOT` dışındaki dizinler de seçilebilmeli. Karar (kullanıcı): **birden çok kök** (tüm sürücüleri açmak yerine; güvenlik sınırı korunur).

## Değişiklikler
| Parça | İçerik |
|---|---|
| UI taşma | `DialogContent` ızgarası `minmax(0,1fr)`, yol kutusu `min-w-0` + `truncate` (+ `title`) |
| `ScanPathOptions` | `HostRoot` + `HostRoot2..4` (`QODRION_SCAN_ROOT`, `_2.._4`); `Roots()` boşları atlar; mount noktaları `/host-projects`, `/host-projects-2..4` |
| `docker-compose.yml` | api + worker: `QODRION_SCAN_ROOT_2..4` salt-okunur mount; `Scan__HostRoot2..4` ortam değişkenleri (boşsa uygulama kökü kullanmaz) |
| `HostPathResolver` | `ResolveInRoots` / `Match`: ilk eşleşen kök; container-native yol herhangi bir mount altındaysa kabul; `..`/kardeş önek reddi korunur; eski `Resolve(hostRoot, path)` geriye dönük uyumlu |
| `FolderBrowser` | Birden çok kök: en üst düzey köklerin listesi (`isRootList`), kökün üst klasörü kök listesidir (`parent=""`); tek kökte davranış aynı |
| Proje/Tarama uçları | Tüm köklerle çözümleme (`ResolveInRoots`) |
| Web `FolderPicker` | Kök listesi gösterimi, kök listesinde "Bu klasörü seç" kapalı, üst ok kök listesine döner |
| `.env.example` | Ek kök örnekleri ve yeniden başlatma notu |

## Doğrulama
- Backend: `FolderBrowserTests` (çok kök listesi, kökler arası üst klasör, 4 kök dışı ret, `Roots()` numaralama, resolver eşlemesi) + `HostPathResolverTests` + Scan/Project uç testleri: **58/58** (Docker).
- Web: `tsc` + `eslint` temiz.
- Canlı yığın (2 kök): kök listesi, ikinci kök içinde gezinme (`parent=""`), `C:\Windows` açık hata mesajıyla reddedildi.
- **Koşulmadı:** pencerenin tarayıcıda görsel doğrulaması (taşma düzeltmesi dahil), web vitest/backend tam takımı, Playwright, GitHub CI (faturalama).

## Ek (aynı gün): tüm sürücülerde gezinme
Kullanıcı "bilgisayarımdaki herhangi bir diski/klasörü gezemiyorum" dedi → yerel `.env`: `QODRION_SCAN_ROOT=D:/`, `QODRION_SCAN_ROOT_2=C:/` (kod değişmeden çok kök mekanizmasıyla). Canlı API: `D:\`, `C:\`, `C:\Users` listelendi. Kod düzeltmesi: sürücü kökü `D:` yerine `D:\` gösterilir (üst klasör dahil); `FolderBrowserTests` +1 (23/23). Uyarı: kimliği doğrulanmış her kullanıcı bu sürücülerde salt-okunur gezip tarayabilir — yalnızca yerel/tek kullanıcılı kullanım.

## Ek 2 (aynı gün): dosya gezgini davranışı
Kullanıcı "file explorer gibi bir alan, oradan seçim yapabilelim" dedi (tek tık klasöre giriyordu, seçim belirsizdi). `FolderPicker` yeniden düzenlendi: tek tık = vurgula/seç, çift tık veya Enter = gir, adres çubuğu (yol yaz + Enter), kök listesinde disk simgeleri, alt çubukta "Seçilecek: …", **Seç** düğmesi (vurgulanan, yoksa bulunulan klasör; kök listesinde kapalı). Yeni `web/tests/components/folder-picker.test.tsx` (4 test); tsc/eslint temiz. İşletim sisteminin yerel klasör penceresi açılamaz (tarayıcı gerçek yolu vermez, API Docker içinde).

## Notlar
- En çok 3 ek kök; yeni kök için `docker compose up -d api worker`.
- Yerel `.env` (git dışı) deneme için ikinci kök olarak docs reposunu içerir; kullanıcı kendi klasörüyle değiştirir.
- Sürücü kökü (`E:/`) verilirse o sürücünün tamamı erişilebilir olur — bilinçli kullanıcı kararı.
