## QODR-0137 — CI Workflow: npm ci + dotnet test Adımı

Tür: Bug
Öncelik: Medium
Kaynak: QODR-0136 dokümantasyon denetiminin devamında kullanıcının
"dokümanlar kodla hizalı mı?" sorusunu tekrar sorması üzerine yapılan
ek bir tarama — `.github/workflows/ci.yml` incelendi.

Repository: `C:/PROJECTS/dotnet-qodrion`

### Talep

CI pipeline'ı, bu oturumda alınan iki karara göre güncel değildi:

1. `web-build` job'ı `npm install` kullanıyordu. QODR-0130'dan beri
   `web/package-lock.json` commit edilmiş durumda ve Dockerfile zaten
   `npm ci`'ye geçmişti (tam olarak reproducible/locked install için)
   — CI bu değişikliği hiç almamıştı.
2. `dotnet-build` job'ı yalnızca `dotnet build` çalıştırıyordu, hiçbir
   zaman `dotnet test` çalıştırmıyordu — proje boyunca (462 teste kadar
   büyüyen) ağır bir test disiplini uygulanmasına rağmen CI bir
   regresyonu asla yakalayamazdı.

### Kapsam

- `.github/workflows/ci.yml` — `web-build`: `npm install` → `npm ci`.
  `dotnet-build`: `Build` adımından sonra `dotnet test --no-build
  --configuration Release` adımı eklendi.

### Kapsam dışı

- Workflow'a yeni job/matrix eklenmesi, coverage raporlama,
  cache stratejisi — yalnızca tespit edilen iki somut boşluk kapatıldı.

### Kabul kriterleri

1. `dotnet build --configuration Release` temiz geçer.
2. `dotnet test --no-build --configuration Release` tüm test
   projelerini (Api/Worker/WindowsAgent) çalıştırır ve geçer.
3. `npm ci`, committed lockfile ile tutarlı (bu ortamda host'ta Node.js
   olmadığından doğrudan çalıştırılamadı; Dockerfile'ın aynı komutu
   QODR-0130'da container içinde başarıyla çalıştırdığı zaten
   doğrulanmıştı).

### Doğrulama

- `dotnet build --configuration Release` → 0 Error (8 pre-existing
  warning, bu görevle ilgisiz).
- `dotnet test --no-build --configuration Release` → **462/462 geçti**
  (113 Worker + 2 WindowsAgent + 347 Api).
- `npm ci` bu ortamda host'ta çalıştırılamadı (Node.js yok) — CI'nin
  GitHub-hosted runner'ında (Node.js mevcut) ilk push'ta doğrulanacak.

### Sonuç

Tamamlandı. CI artık hem web hem .NET tarafında bu oturumun aldığı
kararlarla (lockfile disiplini, test-first) tutarlı.

Git izinleri: Değişiklik yapıldı; commit/push kullanıcı onayı
bekliyor.
