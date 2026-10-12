## QODR-0153 — Login Ekranına "Beni Hatırla" Özelliği

Tür: Feature
Öncelik: Low
Kaynak: Kullanıcının isteği — "login ekranında beni hatırla yapısı olsun"

Repository: `C:/PROJECTS/dotnet-qodrion` (backend + frontend)

### Mevcut durum ve tasarım kararı

Oturum tamamen stateless bir JWT'ye dayanıyor (refresh token/server-side
session yok). Varsayılan token ömrü 60 dakika
(`JwtOptions.ExpiryMinutes`), ve token her zaman `localStorage`'a
yazılıyordu — yani tarayıcı kapatılıp açılsa bile (token süresi
dolmadıysa) oturum korunuyordu, ama bu kullanıcıya görünür/kontrol
edilebilir bir "beni hatırla" davranışı değildi.

"Beni hatırla" iki boyutlu uygulandı:
1. **Depolama**: işaretliyse `localStorage` (tarayıcı kapanıp
   açılsa da kalıcı), işaretli değilse `sessionStorage` (sekme/tarayıcı
   kapanınca oturum hemen biter).
2. **Token ömrü**: yalnızca depolama yerini değiştirmek tek başına
   anlamlı olmazdı (60dk'lık varsayılan ömürde "hatırlama" hissi az
   olurdu) — bu yüzden backend, `RememberMe: true` ile gelen
   login isteklerinde çok daha uzun ömürlü (30 gün) bir JWT üretiyor.

### Backend

- `Auth/JwtOptions.cs` — `RememberMeExpiryDays` (varsayılan 30).
- `appsettings.json` — `Jwt:RememberMeExpiryDays: 30`.
- `Auth/Dtos.cs` — `LoginRequest(Username, Password, RememberMe =
  false)`.
- `Auth/JwtTokenService.cs` — `CreateToken(User user, bool
  rememberMe = false)`: `rememberMe` ise `AddDays(RememberMeExpiryDays)`,
  değilse mevcut `AddMinutes(ExpiryMinutes)`.
- `Auth/AuthEndpoints.cs` — login endpoint `request.RememberMe`'i
  `CreateToken`'a geçiriyor.
- `tests/Qodrion.Api.Tests/AuthEndpointsTests.cs` — yeni test:
  `Login_WithRememberMe_IssuesLongerLivedTokenThanDefault` (aynı
  kullanıcı için `RememberMe: false` ve `true` ile iki ayrı login,
  JWT'nin `ValidTo` claim'i decode edilip 1 günden fazla fark
  olduğu doğrulanıyor).

### Frontend

- `lib/auth.ts` — `getToken()` artık hem `localStorage` hem
  `sessionStorage`'a bakıyor (yalnızca biri dolu olacak şekilde
  `setToken` garanti ediyor); `setToken(token, rememberMe)` ikisinden
  birine yazıp diğerini temizliyor; `clearToken()` ikisini de
  temizliyor.
- `lib/api.ts` — `login(username, password, rememberMe = false)`
  artık `rememberMe`'i request body'sine ekliyor.
- `app/(auth)/login/page.tsx` — Giriş Yap formuna `Checkbox` ("Beni
  hatırla", varsayılan işaretsiz — güvenlik-öncelikli varsayılan).
  Kurulum (first-admin-setup) ve yeni organizasyon formları bu
  checkbox'ı göstermiyor; otomatik girişleri varsayılan
  (session-only) davranışta kalıyor.

### Doğrulama

- `dotnet test` → 486/486 (yeni test dahil).
- `npx tsc --noEmit` → 0 hata.
- Canlı tarayıcı testi: test kullanıcısıyla işaretsiz girişte token
  yalnızca `sessionStorage`'da; işaretli girişte yalnızca
  `localStorage`'da ve JWT'nin `exp` claim'i decode edildiğinde tam
  30 gün sonrasını gösteriyor (varsayılan girişte ~60dk).

### Sonuç

Tamamlandı. Login ekranı artık gerçek bir "Beni Hatırla" davranışına
sahip — hem depolama kalıcılığı hem de token ömrü bu seçime göre
değişiyor.

Git izinleri: Commit `dotnet-qodrion@78b6b96` içinde; push kullanıcı
onayı bekliyor.
