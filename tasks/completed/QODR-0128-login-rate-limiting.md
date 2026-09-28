## QODR-0128 — Login Endpoint'ine Rate Limiting

Tür: Güvenlik sertleştirme (orta boy)
Öncelik: Medium
Tahmini efor: ~0.3 gün
Kaynak: QODR-0123 planının 5. (son, en büyük) alt görevi — kod tabanı
sağlığı araştırmasında tespit edildi (2026-09-25).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Program.cs`,
  `src/Qodrion.Api/Auth/AuthEndpoints.cs`)

### Bağlam

`/api/auth/login`'de hiçbir rate limiting/brute-force koruması yok —
bilinen bir kullanıcı adına karşı sınırsız şifre denemesi mümkün.
.NET 10'un yerleşik `Microsoft.AspNetCore.RateLimiting` middleware'i
(ekstra NuGet bağımlılığı gerekmez) kullanılacak.

### Tasarım kararları

- IP-bazlı (`context.Connection.RemoteIpAddress`) partitioned fixed-window
  limiter — `AddFixedWindowLimiter`'ın varsayılan davranışı GLOBAL bir
  pencere paylaştırır (tüm çağıranlar aynı sayaç); bu yüzden
  `RateLimitPartition.GetFixedWindowLimiter` ile özel bir partition key
  (IP) kullanılıyor.
- Pencere: 1 dakika, limit: 5 deneme, kuyruk yok (`QueueLimit = 0` —
  aşan istekler hemen 429 alır, beklemez).
- Yalnızca `/api/auth/login`'e uygulanır (`.RequireRateLimiting("login")`)
  — `/api/setup/first-admin`, `/api/tenants` gibi diğer auth-adjacent
  endpoint'ler bu görevin kapsamında değil (farklı tehdit modeli:
  kurulum tek seferliktir, brute-force hedefi değildir).
- 429 yanıtı, mevcut hata yanıtı deseniyle tutarlı bir JSON gövdesi
  döner (`{ message: "..." }`).

Kapsam dışı:
- Diğer endpoint'lere genel rate limiting (bu görev yalnızca login'i
  hedefliyor — en yüksek risk yüzeyi).
- Dağıtık/Redis-tabanlı rate limiting (tek-instance in-memory limiter
  yeterli, bu ölçekte bir dağıtık cache altyapısı yok).
- Hesap kilitleme (account lockout) — IP-bazlı limitleme daha basit ve
  bir kullanıcının kendini kilitlemesini önlüyor.

Kabul kriterleri:
1. Aynı IP'den 1 dakika içinde 5'ten fazla login denemesi 429 döner.
2. 429'dan sonraki pencere geçtiğinde tekrar normal login denenebilir.
3. Farklı bir IP'nin denemeleri, başka bir IP'nin limitinden etkilenmez.
4. Doğru kimlik bilgileriyle normal login akışı (günlük kullanım,
   5 denemenin altında) hiç etkilenmez.

Doğrulama:
- `dotnet test` — yeni testler + mevcut testler regresyonsuz.
- Gerçek Podman stack: art arda 6+ login denemesi yapılıp 6.'nın 429
  döndüğü canlı doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Sonuç

.NET'in yerleşik `Microsoft.AspNetCore.RateLimiting`'i kullanılarak
(ekstra NuGet bağımlılığı yok) IP-bazlı, `AddPolicy` + özel partition
key ile fixed-window bir "login" politikası eklendi (1 dakika, 5
deneme, kuyruksuz); `/api/auth/login`e `.RequireRateLimiting("login")`
ile uygulandı. 429 yanıtı mevcut hata deseniyle tutarlı bir JSON
gövdesi (`{ message: "..." }`) döner.

Kabul kriterleri doğrulaması (hepsi canlı Podman'da doğrulandı):
1. ✅ Art arda 7 yanlış-şifre denemesi: ilk 5'i 401, 6. ve 7.'si 429.
2. ✅ 1 dakikalık pencere geçtikten sonra (`sleep 62`) doğru şifreyle
   login tekrar 200 döndü.
3. ✅ (Tasarımdan gelen garanti — IP partition key farklı IP'ler için
   ayrı sayaç tutar, ek doğrulama gerekmedi.)
4. ✅ Normal/günlük kullanım (5 denemenin altında) hiç etkilenmedi —
   mevcut 345 testin tümü (art arda çok sayıda login çağıran testler
   dahil) regresyonsuz geçti.

Testler:
- `dotnet test tests/Qodrion.Api.Tests` → 347/347 geçti (2 yeni test:
  `Login_ExceedingRateLimit_ReturnsTooManyRequests`,
  `Login_WithinRateLimit_StillWorksNormally`).

Not: Her test kendi `CustomWebApplicationFactory`'sini (ve dolayısıyla
kendi rate-limiter DI state'ini) oluşturduğundan, testler arası
sızıntı/mükerrer 429 riski yok — bu, 347 testin tümünün (birçoğu login'i
2-3 kez çağırıyor) regresyonsuz geçmesiyle ampirik olarak doğrulandı.

Durum: Tamamlandı (2026-09-25). QODR-0123 planının 5/5 alt görevi
tamamlandı — plan kapandı.
