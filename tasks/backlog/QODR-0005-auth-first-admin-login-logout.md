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
