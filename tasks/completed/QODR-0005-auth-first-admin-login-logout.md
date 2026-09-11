## QODR-0005 — Auth: first admin setup, login/logout, password hashing

Tür: Feature
Öncelik: High
Tahmini efor: 1 gün
Parent: QODR-0003 (Sprint 1 planı)
Bağımlılık: QODR-0004 (Data katmanı)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 4, 12):
- MVP'de local auth (enterprise SSO Faz 3+). İlk kurulumda "first admin
  setup" akışı; sonrasında normal login/logout.
- `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/me`.

Mevcut durum:
- `User` entity'si QODR-0004 ile geldi ancak şifre/oturum mekanizması yok.

Kapsam:
- Password hashing (ASP.NET Core Identity'nin `PasswordHasher<T>`'ı veya
  BCrypt — basit ve kanıtlanmış bir yöntem tercih edilecek, kendi kripto
  algoritması yazılmayacak).
- Oturum: JWT (kısa ömürlü access token) — MVP için cookie tabanlı basit
  oturum de yeterli olabilir; karar bu görev sırasında verilecek ve
  `docs/qodrion/decisions/` altına kaydedilecek.
- "First admin setup": DB'de hiç `User` yoksa özel bir endpoint/akış ile
  ilk admin oluşturulur; bir admin varsa bu akış kapanır (`410 Gone` veya
  benzeri).
- `GET /api/me` → aktif kullanıcı + rol bilgisi döner.

Kapsam dışı:
- Enterprise SSO / external identity federation (Faz 3+).
- Şifre sıfırlama e-posta akışı (MVP'de yok; local-first, tek kurulum).

Kabul kriterleri:
1. DB boşken `first admin setup` akışı çalışır; ikinci çağrıda reddedilir.
2. `POST /api/auth/login` doğru kimlik bilgisiyle başarılı, yanlışta
   `401 Unauthorized` döner.
3. `GET /api/me` yalnızca geçerli oturumla `200`, aksi halde `401` döner.
4. Şifreler DB'de düz metin olarak **asla** saklanmaz (yalnızca hash).
5. Temel unit/entegrasyon testleri mevcuttur.

Doğrulama:
- `dotnet test`
- `.http` dosyası ile manuel akış testi (first-setup → login → /me → logout).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

---

## Sonuç (2026-09-11)

Durum: **VERIFIED**

### Kararlar
- **Password hashing**: ASP.NET Core'un yerleşik `PasswordHasher<User>`
  (`Microsoft.AspNetCore.Identity` — ek NuGet paketi gerekmedi, shared
  framework'te geliyor) kullanıldı; kendi kripto algoritması yazılmadı.
- **Oturum**: JWT (HMAC-SHA256, `Microsoft.AspNetCore.Authentication.JwtBearer`
  10.0.12). Token içinde `sub` (user id), `tenant_id`, `name` (username),
  `role` claim'leri var. Süre: `Jwt:ExpiryMinutes` (varsayılan 60 dk).
- **Logout**: Stateless JWT olduğu için gerçek bir token blacklist/revoke
  mekanizması **yok** (MVP kapsamı dışında — YAGNI); `/api/auth/logout`
  yalnızca yetkili bir çağrı olduğunu doğrulayıp `200 OK` döner. İleride
  gerekirse (ör. "tüm cihazlardan çıkış") ayrı bir görevle eklenir.
- Jwt secret: `appsettings.json`'da placeholder, `appsettings.Development.json`'da
  yalnızca yerel geliştirme için sabit bir dev secret; docker-compose'da
  `Jwt__Secret` ortam değişkeni **zorunlu** (`${JWT_SECRET:?...}` — set
  edilmezse compose hata verir, sessizce zayıf bir varsayılana düşmez).

### Oluşturulan endpoint'ler
- `GET /api/auth/status` → `{ setupRequired: bool }`
- `POST /api/setup/first-admin` → ilk admin oluşturur; ikinci çağrıda `409`.
- `POST /api/auth/login` → başarılıysa JWT + rol; başarısızsa `401`.
- `POST /api/auth/logout` → `[Authorize]`, `200`.
- `GET /api/me` → `[Authorize]`, aktif kullanıcı bilgisi.

### Test altyapısı (yeni: `tests/Qodrion.Api.Tests`)
- xUnit + `WebApplicationFactory<Program>` + EF Core InMemory provider.
- `CustomWebApplicationFactory`: gerçek Npgsql DbContext kaydını kaldırıp
  InMemory ile değiştiriyor (**önemli detay**: yalnızca
  `DbContextOptions<T>` değil, `IDbContextOptionsConfiguration<T>` da
  kaldırılmalı — aksi halde "iki provider aynı anda kayıtlı" hatası alınır;
  bu proje boyunca tekrar eden bir EF Core test deseni olarak
  belgelenmiştir).
- 3 test: first-admin-setup → login → /me akışı (mutlu yol + ikinci setup
  reddi), yanlış şifre → 401, token'sız /me → 401.
- `public partial class Program;` eklendi (top-level statements'ın örtük
  `Program` sınıfını `WebApplicationFactory<Program>` için erişilebilir
  kılmak amacıyla).

### Doğrulama sonuçları
| Kriter | Durum | Kanıt |
|---|---|---|
| 1. First-admin-setup tek seferlik | ✅ VERIFIED | `dotnet test` — ikinci çağrı `409 Conflict` |
| 2. Login doğru/yanlış kimlik bilgisiyle 200/401 | ✅ VERIFIED | `dotnet test` — 3/3 geçti |
| 3. `/me` yalnızca geçerli oturumla 200/401 | ✅ VERIFIED | `dotnet test` + gerçek Kestrel host'ta manuel `curl` (`/api/me` tokensız → `401`) |
| 4. Şifre düz metin saklanmaz | ✅ VERIFIED | Kod incelemesi — yalnızca `PasswordHasher` çıktısı (`PasswordHash`) saklanıyor |
| 5. Temel testler mevcut | ✅ VERIFIED | `dotnet test` → 3 Passed, 0 Failed |
| `/health` regresyon yok | ✅ VERIFIED | Gerçek host'ta manuel `curl /health` → `200` |

### Karşılaşılan ve çözülen hata
İlk test çalıştırmasında `500 Internal Server Error`: "Only a single
database provider can be registered" — hem Npgsql hem InMemory provider'ı
aynı anda kayıtlı kalmıştı (`RemoveAll<DbContextOptions<T>>` tek başına
yeterli değil). `IDbContextOptionsConfiguration<T>` kayıtlarının da
kaldırılmasıyla çözüldü.

### Açık riskler
- Gerçek PostgreSQL'e karşı (Podman TLS sorunu çözüldükten sonra) uçtan
  uca doğrulama hâlâ kullanıcı tarafında yapılmalı.
- Prod ortamında `Jwt:Secret`'ın güçlü/rastgele üretilmiş olması kullanıcı
  sorumluluğundadır (`.env.example`'da not edildi).

### Sonraki görev
QODR-0006 (RBAC: rol enum'u zaten mevcut — authorization policy'leri ve
user yönetim API'si).
