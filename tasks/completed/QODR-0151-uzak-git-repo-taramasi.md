## QODR-0151 — Uzak Git Repo Taraması (GitHub / Bitbucket / Azure DevOps, PAT ile)

Tür: Feature (büyük mimari genişleme)
Öncelik: High
Kaynak: Kullanıcı bilgisayarındaki yerel klasörleri tararken
"Path not found or inaccessible" hatasıyla karşılaştı; kök neden
araştırması (`docker-compose.yml`'de host-filesystem mount'unun hiç
olmaması) sonrası kullanıcı "herhangi bir dosya yolu verebiliyor
olmalıyım. sadece local dizin değil, git-bitbucket-tfs proje url
bilgisi de verebilmeliyim" dedi; kapsam netleştirme sorusuna
**"Private repolar da dahil (PAT/token ile)"** yanıtıyla tam kapsam
onaylandı.

Repository: `C:/PROJECTS/dotnet-qodrion` (backend + frontend + migration)

Plan dosyası: `C:\Users\o.altun\.claude\plans\fizzy-snacking-wave.md`
(3 paralel Explore agent'ının bulgularıyla hazırlanmış, kullanıcı
tarafından onaylanmış detaylı implementasyon planı).

### Önce: QODRION_SCAN_ROOT (gerçek local klasör taraması)

Asıl Git-URL özelliğinden önce, basit ama kritik bir altyapı eksikliği
giderildi: `docker-compose.yml`'de `api`/`worker` servislerine hiçbir
host-filesystem mount'u yoktu — bu yüzden gerçek bir local yol asla
"Path not found" hatasının ötesine geçemiyordu.
- `docker-compose.yml` — `${QODRION_SCAN_ROOT:-./}:/host-projects:ro`
  salt-okunur bind mount, hem `api` hem `worker`'a.
- `.env`/`.env.example` — `QODRION_SCAN_ROOT` değişkeni + açıklayıcı
  yorum (UI'da container-side `/host-projects/...` yolu kullanılmalı).
- Canlı doğrulama: mount çalışıyor, gerçekten salt-okunur
  (`touch` → "Read-only file system"), `dotnet-qodrion`'un kendi
  kendini taraması 136 bulgu üretti, `git status` taramadan sonra
  temiz kaldı (sıfır istenmeyen değişiklik).

### Mimari karar: kimlik bilgisi nerede çözülür?

Worker'ın DB erişimi yok (QODR-0008/0012, bilinçli tasarım). Bu yüzden
private repo kimlik bilgisini (PAT/token) decrypt eden taraf **Api**
olmak zorunda; Worker'a doğrudan kimlik doğrulanmış (token gömülü)
clone URL'si RabbitMQ mesajı üzerinden geçiriliyor. **Belgelenmiş
trade-off**: decrypt edilmiş bir PAT, mesajın kuyrukta beklediği süre
boyunca RabbitMQ'nun veri dizininde düz metin olarak duruyor —
alternatifi yok (Worker DB-free kalmalı), bu yüzden bilinçli olarak
kabul edildi.

### Kapsam (v1)

- **Dahil**: GitHub, Bitbucket, Azure DevOps (yalnızca bu üç SaaS
  hostname'i). HTTPS + PAT/token/app-password. Public repo
  (credential'sız) VE private repo (kayıtlı credential ile). Tenant
  başına çoklu, adlandırılmış Git kimlik bilgisi.
- **Hariç**: SSH key auth, self-hosted Git sunucuları, webhook/
  otomatik yeniden tarama, branch autocomplete, "Test Connection"
  butonu.

### Backend

- `Data/Entities/GitProviderKind.cs` — `enum {GitHub, Bitbucket,
  AzureDevOps, Generic}`.
- `Data/Entities/TenantGitCredential.cs` — tenant başına TEKİL
  DEĞİL (TenantAiConfig'in aksine): `Name`, `Provider`, `Username?`,
  `EncryptedToken`. `IDataProtector` ile kendi purpose string'i
  (`"Qodrion.TenantGitCredential.Token"`) — `AiProviderResolver`'ınkiyle
  asla paylaşılmıyor.
- `Git/GitCredentialEndpoints.cs` — `GET/POST
  /api/settings/git-credentials`, `DELETE
  /api/settings/git-credentials/{id}` (Admin-only, PUT yok — rotasyon
  = sil + yeniden oluştur, AI provider deseniyle tutarlı).
- `Git/GitCloneUrlBuilder.cs` — sağlayıcıya özgü authenticated URL
  formatı (GitHub `https://<token>@...`, Bitbucket
  `https://x-token-auth:<token>@...` + Username varsa legacy
  app-password fallback'i, Azure DevOps
  `https://<username??"pat">:<token>@dev.azure.com/...`) +
  `Redact()` (authenticated URL/token loglardan/exception'lardan asla
  sızmaz).
- `Git/GitCredentialResolver.cs` (Api) — `AiProviderResolver` ile aynı
  desen: tenant-scoped decrypt + authenticated URL oluşturma.
- Worker: `Git/GitCloneExecutor.cs` — `git` CLI'yi `Process.Start` ile
  çağırıyor (LibGit2Sharp değil — Dockerfile'da tek satır `apt-get
  install git`, ikinci bir native bağımlılık yüzeyi yok). Shallow
  clone (`--depth 1 --single-branch [--branch <ref>]`), timeout
  (`process.Kill(entireProcessTree: true)`), her koşulda (başarı/
  hata/timeout) temp klasör silme. `Git/GitUrlRedactor.cs` — Worker
  tarafı redaksiyon kopyası (Worker'ın Api'ye ProjectReference'ı yok).
- `ScanWorker.cs`/`Worker.cs` — `GitUrl` verilmişse taramadan/
  fingerprint'ten önce clone, `GitCloneException` → zarif "Failed"
  `ScanCompleted`/`FingerprintScanResult` (sessizce nack yerine).
  `RunScanAsync`'in kendisi (9 mevcut unit testle korunan) hiç
  değişmedi — tüm analizörler zaten yalnızca bir `RootPath` string'i
  görüyor. Windows Agent build-tetikleme, Git-kaynaklı taramalarda
  devre dışı (temp clone path, Agent asenkron olarak işleyemeden
  siliniyor olurdu).
- `ScanRequested`/`ProjectFingerprintRequested` mesajlarına (hem
  Api hem Worker'ın kasıtlı olarak kopya tutulan dosyalarında)
  trailing-nullable `GitUrl`/`GitRef` (JSON geriye uyumluluğu
  korunarak).
- `ScanEndpoints.cs`/`ProjectEndpoints.cs` — `Path`/`GitUrl` either-or
  doğrulaması (ikisi de yoksa/ikisi de varsa 400), HTTPS zorunluluğu,
  credential tenant-sahiplik kontrolü (404).
- `Project.cs` — `LocalPathHash` nullable oldu, `GitRepoUrlHash`
  (SHA256 — TOKEN YOK, yalnızca ham URL), `GitProvider`,
  `GitCredentialId` (nullable FK, `SetNull` on delete) eklendi.

### Frontend

- `Settings → Git Kimlik Bilgileri` sekmesi (`
  git-credentials-section.tsx`) — `ai-provider-section.tsx` deseni,
  ama liste halinde.
- `projects/new` ve `projects/[id]/scan/new` — path alanı artık
  "Local Klasör"/"Git Repo" `Tabs`'ı içinde; Git sekmesinde Repo URL,
  Branch/ref, Kimlik bilgisi `Select`i (public repo sentinel'i +
  kayıtlı credential'lar). Yeni proje formunda, Git modu için dürüst
  bir onay metni güncellemesi (repo'nun geçici klonlanıp hemen
  silineceği, içeriğin ağ üzerinden Worker'a aktarıldığı ama üçüncü
  bir tarafa gönderilmediği açıkça belirtiliyor).

### Karşılaşılan hatalar (özet)

- `QD-DOTNET-SEC-005` fixture'ı ilk testte tetiklenmedi —
  `SecurityAnalyzer`'ın `IsDynamicSqlExpression`'ının yalnızca
  interpolated-string'in DOĞRUDAN `new SqlCommand(...)` argümanı
  olarak yazıldığında eşleştiğini (data-flow izleme yok) okuyarak
  kök nedeni bulundu — gerçek, raporlanmış bir analyzer kısıtı.
- `IsGitSourced` başta yanlışlıkla `GitProvider is not null`'a
  dayanıyordu (public/credential'sız Git projelerde `GitProvider`
  null kalır) — `GitRepoUrlHash is not null`'a düzeltildi.
- `Worker.cs`'de yanlış tip adı (`ProjectFingerprintResult` yerine
  doğrusu `FingerprintScanResult`) — build hatasıyla fark edilip
  düzeltildi.

### Doğrulama

- `dotnet test` → 480/480 (bu özelliğe özel yeni testler dahil:
  `GitCloneUrlBuilderTests` — 11 test, provider URL formatları +
  redaksiyon; `ScanEndpointsTests`'e 5 yeni either-or/credential
  testi).
- `npx tsc --noEmit` → 0 hata.
- Canlı doğrulama: gerçek bir public GitHub reposu hem doğrudan API
  çağrılarıyla hem de tam tarayıcı UI akışıyla klonlanıp tarandı;
  klon sonrası sıfır leftover temp klasör; Worker loglarında
  redaksiyonsuz token/URL görünmedi (kasıtlı hatalı bir PAT ile test
  edildi).

### Sonuç

Tamamlandı. Qodrion artık yerel klasörlerin yanı sıra uzak Git
repo'ları (public veya PAT'li private) tarayabiliyor; mimari
trade-off (decrypt edilmiş token'ın mesaj kuyruğunda kısa süreliğine
düz metin taşınması) açıkça belgelenmiş durumda.

Git izinleri: Değişiklik yapıldı; commit
`dotnet-qodrion@c3d4c1c` içinde (QODR-0148/QODR-0152 ile birlikte,
paylaşılan EF migration snapshot dosyası nedeniyle aynı commit'te).
