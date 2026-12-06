# QODR-0180 — "Local Klasör" için klasör seçici (Gözat)

Durum: **uygulandı ve doğrulandı** (2026-12-07). Kaynak: kullanıcı geri bildirimi — "Local Klasör başlığına tıkladığımda klasör seçebilmeliyim".

## Sorun
Proje/Tarama formlarında klasör yolu elle yazılıyordu. Tarayıcılar güvenlik gereği gerçek klasör yolunu web sayfasına vermez (`<input webkitdirectory>` yalnız dosya adı/göreli yol döner), bu yüzden işletim sistemi seçicisi kullanılamaz.

## Çözüm
Api, salt-okunur mount edilen tarama kökü (`QODRION_SCAN_ROOT` → `/host-projects`) altındaki alt klasörleri listeler; web'de "Gözat" penceresi bu listeyi gösterir ve seçilen **host yolunu** (ör. `D:\...\P22_...`) forma yazar. Mevcut `HostPathResolver` akışı değişmedi.

| Parça | İçerik |
|---|---|
| `GET /api/fs/browse?path=` (`FolderBrowseEndpoints.cs`) | Kimlik doğrulama zorunlu; `QODRION_SCAN_ROOT` yoksa açık hata |
| `FolderBrowser.cs` | Kök dışı yolu `HostPathResolver` ile reddeder (`..`, kardeş önek, başka sürücü); yalnız klasör adları; `.git/node_modules/bin/obj/.vs/.idea` ve reparse point'ler gizli; en çok 500 kayıt (`truncated`); `.sln/.slnx/.csproj/package.json/Dockerfile*/.git` içeren klasör `looksLikeProject` |
| `web/components/folder-picker.tsx` | Dialog: tıkla = gir, çift tıkla = seç, üst klasör oku, "Bu klasörü seç"; yazılı yol geçerliyse oradan açılır, değilse kökten |
| Formlar | `projects/new` ve `projects/[id]/scan/new`: yol kutusu + **Gözat** düğmesi (elle yazım korunur) |

## Doğrulama
- `FolderBrowserTests` (5 test; kök listeleme + Windows host yolu, alt klasör/üst klasör, kök dışı 3 durum, olmayan klasör, kök tanımsız) + katalog testleri: **18/18** (Docker).
- Web: `tsc` ve `eslint` temiz.
- Canlı yığın (compose; portlar API 8090, web 3000): endpoint kimliksiz 401, web 200.
- **Koşulmadı:** Gözat penceresinin girişli oturumda görsel denemesi (parola bilinmiyor), web vitest/Playwright tam koşusu, backend tam takımı.

## Notlar / sınırlar
- Gezgin yalnız tarama kökü altını gösterir; başka sürücü/klasör için `QODRION_SCAN_ROOT` değiştirilip api/worker yeniden başlatılmalı.
- Yerel çalıştırma: `.env` (git'e girmez) — Postgres 5544, RabbitMQ 5773/15773, API 8090, web 3000 (makinede 5432/5672/15672/8080 başka servislerde).
- GitHub CI hâlâ faturalama nedeniyle başlamıyor (QODR-0179 sonrası tespit; kodla ilgisiz).
