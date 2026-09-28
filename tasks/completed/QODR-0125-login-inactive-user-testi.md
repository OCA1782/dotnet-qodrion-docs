## QODR-0125 — Login Inactive-User Reddi İçin Test Ekleme

Tür: Test (kod değişikliği yok, yalnızca test)
Öncelik: Low
Tahmini efor: <0.1 gün
Kaynak: QODR-0123 planının 2. alt görevi — kod tabanı sağlığı
araştırmasında tespit edildi (2026-09-25).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`tests/Qodrion.Api.Tests/AuthEndpointsTests.cs`)

### Bağlam

`AuthEndpoints.cs`'in `/auth/login` handler'ı `user.Status !=
UserStatus.Active` kontrolü yapıp 401 dönüyor (davranış zaten doğru),
ama `AuthEndpointsTests.cs` bunu hiç test etmiyordu — yalnızca yanlış
şifre senaryosu test edilmişti. `UserEndpointsTests.cs`'teki durum
değiştirme mekanizması (`PATCH /api/users/{id}/status`) kullanılarak
bir kullanıcı Inactive yapılıp login'in reddettiği doğrulanabilir.

Kapsam:
- `AuthEndpointsTests.cs`'e yeni bir test: bir kullanıcı oluşturulur,
  Admin tarafından Inactive'e çekilir, o kullanıcı login denediğinde
  401 döndüğü doğrulanır.

Kod değişikliği: Yok (davranış zaten doğru, yalnızca test eksikliği
kapatılıyor).

Git izinleri:
- Değişiklik: Evet (yalnızca test dosyası)
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Sonuç

`AuthEndpointsTests.cs`'e `Login_ForInactiveUser_ReturnsUnauthorized`
testi eklendi — bir kullanıcı oluşturulup Admin tarafından Inactive'e
çekiliyor, o kullanıcının login denemesi 401 ile doğrulanıyor. Kod
değişikliği yok (davranış zaten doğruydu). `dotnet test` → 7/7 geçti
(6 mevcut + 1 yeni).

Durum: Tamamlandı (2026-09-25).
