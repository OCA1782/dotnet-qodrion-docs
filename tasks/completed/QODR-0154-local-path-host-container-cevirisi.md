## QODR-0154 — Local Klasör Taramasında Windows Yolunun Otomatik Container Yoluna Çevrilmesi

Tür: Bug fix
Öncelik: High
Kaynak: Kullanıcının bildirdiği hata — "projeler > CenterServiceDirectTest
> yeniden başlat > local klasör yolu = 'C:\PROJECTS\center-service' ile
full scan başlat dediğimde 'Path not found or inaccessible.' hatasını
alıyorum"

Repository: `C:/PROJECTS/dotnet-qodrion` (backend)

### Kök neden

QODR-0151'de eklenen `QODRION_SCAN_ROOT` mekanizması, host (Windows)
klasörünü `api`/`worker` container'larına `/host-projects:ro` olarak
mount ediyor — ama bu mount yalnızca container'ın KENDİ dosya
sistemine bir giriş noktası ekliyor, Windows path'ini otomatik
çevirmiyor. `ScanEndpoints.cs`/`ProjectEndpoints.cs`'teki
`Directory.Exists(request.Path)` kontrolü, kullanıcının yazdığı HAM
Windows yolunu (`C:\PROJECTS\center-service`) container'ın kendi
dosya sisteminde arıyordu — orada böyle bir yol asla yok, çünkü
container'da bu klasör yalnızca `/host-projects/center-service`
olarak görünür. Sorunu daha da kötüleştiren bir detay: formun
placeholder metni (`C:\Projeler\OrnekProje`) kullanıcıyı tam olarak
bu hataya düşecek şekilde yönlendiriyordu.

(.env/.env.example'daki eski yorum kullanıcıya "UI'da container-tarafı
yolu girin" diyordu, ama bu hem keşfedilmesi zor hem de kullanıcının
asıl isteğiyle — "herhangi bir dosya yolu verebiliyor olmalıyım" —
doğrudan çelişen bir UX'ti.)

### Çözüm

- `src/Qodrion.Api/Scans/HostPathResolver.cs` (yeni, saf statik
  fonksiyon) — `Resolve(hostRoot, rawPath)`:
  - Path zaten `/host-projects` ile başlıyorsa (ileri düzey kullanım)
    olduğu gibi bırakır.
  - `hostRoot` yapılandırılmamışsa (ör. testler — `WebApplicationFactory`
    gerçek bir container'da çalışmadığından, `Directory.Exists`
    doğrudan test makinesinin dosya sistemine bakar) path'i olduğu
    gibi bırakır — mevcut testlerin hiçbiri bozulmadı.
  - `rawPath`, `hostRoot`'un altındaysa (case-insensitive,
    `\`/`/` normalize edilerek), `/host-projects/<relative>`'e çevirir.
  - Değilse, hangi kökün altında olması gerektiğini açıkça söyleyen
    bir hata döner (önceki belirsiz "Path not found" yerine).
- `src/Qodrion.Api/Scans/ScanPathOptions.cs` (yeni) — `HostRoot`
  config alanı.
- `appsettings.json` — `Scan:HostRoot` (varsayılan boş).
- `docker-compose.yml` — `api` servisine `Scan__HostRoot:
  ${QODRION_SCAN_ROOT:-}` env değişkeni eklendi (Worker'a gerek yok —
  Api zaten çevrilmiş path'i mesajda taşıyor).
- `ScanEndpoints.cs`/`ProjectEndpoints.cs` — `IOptions<ScanPathOptions>`
  enjekte edilip `Directory.Exists` kontrolü VE kuyruk mesajına
  (`ScanRequested`/`ProjectFingerprintRequested`) giden path artık
  çevrilmiş değerden geliyor. **Not**: `Project.LocalPathHash` hâlâ
  HAM (çevrilmemiş) path'ten hesaplanıyor — proje kimliği,
  `QODRION_SCAN_ROOT` değeri ileride değişse bile kararlı kalmalı.
- `.env`/`.env.example` — artık yanıltıcı olan "UI'da container-tarafı
  yolu girin" talimatı kaldırıldı; normal Windows yolunun
  kullanılabileceği ve otomatik çevrildiği açıklandı.

### Doğrulama

- `tests/Qodrion.Api.Tests/HostPathResolverTests.cs` (yeni, 6 test):
  kök altındaki Windows yolu çevirisi, case-insensitivity, kökle
  birebir eşleşen yol, kök dışındaki yol için hata, zaten
  container-native bir yolun değişmeden geçmesi, kök
  yapılandırılmamışken eski davranışın korunması.
- `dotnet test` → 492/492 yeşil.
- Canlı doğrulama: `podman compose build api` + `up -d` sonrası,
  gerçek tarayıcı akışıyla `CenterServiceDirectTest > Yeniden Başlat >
  C:\PROJECTS\center-service` ile tam bir scan başlatıldı ve
  **gerçekten tamamlandı** (Risk Skoru 80, Block) — önceden bu
  işlem "Path not found" ile anında başarısız oluyordu. Ayrıca
  `D:\OutsideRoot\project` gibi kök dışı bir yolun artık net bir
  "QODRION_SCAN_ROOT ('C:/PROJECTS') altında olmalıdır" mesajıyla
  reddedildiği doğrulandı.

### Sonuç

Tamamlandı. Kullanıcı artık local klasör taraması için gerçek Windows
yolunu olduğu gibi yazabiliyor; Api bunu şeffaf şekilde container
tarafına çeviriyor.

Git izinleri: Commit `dotnet-qodrion@ceedd17` içinde; push kullanıcı
onayı bekliyor.
