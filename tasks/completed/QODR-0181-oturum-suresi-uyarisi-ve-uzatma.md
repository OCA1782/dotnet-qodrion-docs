# QODR-0181 — Oturum süresi uyarısı ve oturum uzatma

Durum: **uygulandı ve doğrulandı** (2026-12-07). Kaynak: kullanıcı isteği — "session süresi bittiğinde kullanıcıya uzatma için modal ile sorulmalı; cevap gelmezse session sıfırlanıp login'e yönlendirilmeli". Tetikleyici: QODR-0180 Gözat penceresi, süresi dolmuş token (401) yüzünden mesajsız "Klasörler listelenemedi" hatası verdi.

## Tasarım
Süresi dolmuş bir JWT sunucuda yenilenemez; bu yüzden pencere süre **dolmadan 2 dk önce** açılır (`SESSION_WARNING_MS`).

| Parça | İçerik |
|---|---|
| `POST /api/auth/refresh` (`AuthEndpoints.cs`, `RefreshRequest`) | Geçerli token şart; kullanıcı hâlâ var ve `Active` olmalı; `rememberMe` ile aynı tür token (uzun/kısa) |
| `web/components/session-expiry-guard.tsx` | `(app)` layout'unda; JWT `exp` okunur (1 sn aralıkla + sekme görünür olunca kontrol); son 2 dk'da kapatılamayan modal + geri sayım; **Oturumu uzat** → yeni token aynı depoya (sessionStorage/localStorage) yazılır; **Çıkış yap**; süre dolunca `clearToken` + `/login` |
| `web/lib/auth.ts`, `web/lib/api.ts` | `getTokenExpiryMs`, `isTokenRemembered`, `refreshSession` |
| `FolderPicker` hata mesajı | 401 → "Oturumunuzun süresi dolmuş…", diğerleri → `HTTP <kod>` (önceden mesajsızdı) |

## Doğrulama
- Backend: `AuthEndpointsTests` +2 (refresh çalışan token + rememberMe daha uzun; token'sız 401); Auth + FolderBrowser **19/19** (Docker).
- Web: yeni `session-expiry-guard.test.tsx` 5 test (faz hesabı, süre çoksa açılmaz, uzatma yeni token'ı kaydeder, cevapsız kalınca login'e yönlendirme, uzatmada 401 → çıkış); `tsc` + `eslint` temiz.
- Canlı yığın: `/api/auth/refresh` kimliksiz 401.
- **Koşulmadı:** modalın tarayıcıda görsel denemesi (ör. `JWT_EXPIRY_MINUTES=3` ile), web/backend tam takımları, Playwright, GitHub CI (faturalama nedeniyle başlamıyor).

## Sınırlar
- Uyarı süresi sabit 2 dk (yapılandırılabilir değil); token ömrü < 2 dk ise pencere hemen açılır.
- Aynı kullanıcının birden çok sekmesi: biri uzatınca diğerleri (aynı depolama) yeni token'ı bir sonraki saniyede görür; sessionStorage kullanılıyorsa sekmeler bağımsızdır.
