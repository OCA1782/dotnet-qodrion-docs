## QODR-0126 — JWT Secret Placeholder Doğrulama Guard'ı

Tür: Güvenlik sertleştirme (küçük)
Öncelik: Medium
Tahmini efor: <0.2 gün
Kaynak: QODR-0123 planının 3. alt görevi — kod tabanı sağlığı
araştırmasında tespit edildi (2026-09-25).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Program.cs`)

### Bağlam

`appsettings.json`'daki `Jwt:Secret`,
`"REPLACE_WITH_A_STRONG_SECRET_VIA_ENV_VAR_OR_USER_SECRETS"` literal
placeholder'ı. `Program.cs` yalnızca bu değerin `null` olmadığını
kontrol ediyor — placeholder'ın KENDİSİYLE karşılaştırma yapmıyor.
Development ortamında `appsettings.Development.json` bunu gerçek (dev)
bir değerle override ediyor, ama Development DIŞINDA bir ortamda
(ör. yanlışlıkla env var/user-secrets set edilmeden deploy edilirse)
uygulama, herkesin GitHub'da göreceği bilinen bir JWT imzalama key'iyle
sorunsuzca ayağa kalkar.

Kapsam:
- `Program.cs`: `Development` DIŞINDaki ortamlarda, `Jwt:Secret`
  literal placeholder değerine eşitse VEYA 32 karakterden kısaysa
  `InvalidOperationException` fırlatılır (mevcut "null ise fırlat"
  deseniyle aynı — fail-fast, açık hata mesajı).

Kabul kriterleri:
1. Development ortamında placeholder ile çalışma DEVAM EDER (mevcut
   dev deneyimi bozulmaz — zaten `appsettings.Development.json`
   override ediyor, ama guard yine de Development'ı istisna tutar).
2. Development-dışı bir ortamda placeholder veya <32 karakterlik bir
   secret ile başlatma denemesi net bir hata ile başarısız olur.
3. Development-dışı, güçlü bir secret ile normal başlatma etkilenmez.

Doğrulama:
- `dotnet test` — regresyonsuz (mevcut testler `CustomWebApplicationFactory`
  üzerinden çalışıyor, ortamı kontrol edip gerekirse ayarlanır).
- Gerçek Podman stack (Development ortamı) hâlâ normal başlıyor.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Sonuç

`Program.cs`e guard eklendi: Development DIŞINDA `Jwt:Secret`
placeholder'a eşitse veya <32 karakterse `InvalidOperationException`
fırlatılır.

Canlı doğrulama (`dotnet run --no-launch-profile` ile, `launchSettings.json`'ın
Development'ı zorlamasını bypass ederek):
1. `ASPNETCORE_ENVIRONMENT=Production` + placeholder secret →
   `Unhandled exception. System.InvalidOperationException: Jwt:Secret
   must be overridden...` — beklendiği gibi fail-fast.
2. `ASPNETCORE_ENVIRONMENT=Production` + güçlü bir secret (env var ile)
   → normal başladı, retention job'ları çalıştı.

Otomatik test eklenmedi — mevcut `?? throw` (null-secret) guard'ı da
hiçbir zaman test edilmemiş (WebApplicationFactory üzerinden Program.cs
başlangıç-zamanı throw'unu test etmek bu kod tabanında hiç kurulan bir
desen değil); bu görev o kararı bozmuyor, yalnızca canlı doğrulama
yapıldı. `dotnet test` → 345/345 geçti (regresyon yok).

Durum: Tamamlandı (2026-09-25).
