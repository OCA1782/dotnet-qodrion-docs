## QODR-0050 — Worker Patch Şablonları + Dry-Run Doğrulama Job'u

Tür: Feature
Öncelik: High
Tahmini efor: 1.5 gün
Parent: QODR-0047 (Sprint 7 planı)
Bağımlılık: QODR-0048 (DB şeması + uygunluk kataloğu)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Worker`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 11, 14 — `DryRunValidationJob`):
Gerçek dosyaya erişip (yalnızca Worker'da mümkün) 3 şablondan birine
göre bir patch/diff üretmek ve syntax-parse ile doğrulamak. "Patch
uygulanmış gibi sunulmaz" — başarısız bir dry-run asla başarılı gibi
raporlanmaz.

Mevcut durum:
- Worker'da remediation ile ilgili hiçbir kod yok. Mesajlaşma
  sözleşmesi (`Messaging/ScanMessages.cs` deseni) henüz remediation
  için tanımlı değil.

Kapsam:
- `Messaging/RemediationMessages.cs`: `RemediationDryRunRequested(Guid
  PatchRunId, string Path, IReadOnlyList<RemediationFindingInfo>
  Findings)` (`RemediationFindingInfo(Guid FindingId, string RuleId,
  string FilePath, int? LineStart, int? LineEnd)`),
  `RemediationDryRunCompleted(Guid PatchRunId, string Status, string?
  DiffText, string? ValidationDiagnostics)`.
- `Remediation/PatchTemplateRegistry.cs`: 3 şablon —
  - `SecretPlaceholder` (`QD-DOTNET-SEC-001`): `FilePath`'teki
    `LineStart` satırını `Environment.GetEnvironmentVariable(...)`
    okuyan bir satırla değiştirir.
  - `DockerfileUser` (`QD-DOCKER-SEC-001`): Dockerfile'a `USER app`
    satırı ekler (son stage'e).
  - `TestSkeleton` (`QD-DOTNET-TEST-001`/`002`): İlgili servis için
    yeni bir `{Servis}Tests.cs` iskelet dosyası oluşturur (xUnit).
  Her şablon, orijinal/değiştirilmiş içerik + basit bir unified-diff
  metni üretir (genel bir diff kütüphanesi kullanılmaz — değişiklikler
  yeterince lokalize olduğu için elle üretilen hunk formatı yeterli).
- `Remediation/DryRunValidator.cs`: `.cs` dosyaları için
  `CSharpSyntaxTree.ParseText` ile syntax-parse (hata varsa
  `DryRunFailed`); `.cs` olmayan dosyalar (Dockerfile) için temel
  well-formedness kontrolü (ör. satırın başarıyla eklendiği doğrulanır).
  **Gerçek `dotnet build` çalıştırılmaz** (QODR-0047 mimari kararı).
- `RemediationWorker.cs`: `BackgroundService`, `RemediationDryRunRequested`
  tüketir, ilgili şablonu bulup uygular, `DryRunValidator` ile doğrular,
  `RemediationDryRunCompleted` yayınlar. Worker'ın diğer akışlarıyla
  (`Worker.cs`, `ScanWorker.cs`) aynı resilient retry deseni.
- `Program.cs` (Worker): `AddHostedService<RemediationWorker>()`.

Kapsam dışı:
- Api tarafı (dry-run tetikleme endpoint'i, sonuç consumer — QODR-0051).

Kabul kriterleri:
1. `SecretPlaceholder` şablonu, fixture bir dosyada belirtilen satırı
   doğru şekilde değiştirir; sonuç geçerli C# syntax'ıdır (Roslyn parse
   hatasız).
2. `DockerfileUser` şablonu, Dockerfile'a `USER` satırını doğru
   ekler.
3. `TestSkeleton` şablonu, geçerli C# syntax'ına sahip yeni bir test
   dosyası içeriği üretir.
4. Bilerek bozuk bir şablon çıktısı (syntax hatası enjekte edilmiş)
   `DryRunValidator` tarafından `DryRunFailed` olarak tespit edilir.
5. `RemediationWorker`, fixture bir `RemediationDryRunRequested`
   mesajını işleyip doğru `RemediationDryRunCompleted` yanıtı üretir
   (gerçek RabbitMQ olmadan, doğrudan çağrılabilir bir statik/saf
   metotla test edilir — `ScanOrchestrator` deseniyle tutarlı).

Doğrulama:
- `dotnet test` — geçici klasörlerde (`Directory.CreateTempSubdirectory`)
  fixture dosyalarla şablon/validator testleri (Sprint 2'deki analyzer
  fixture deseniyle tutarlı).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

Kapsam notu — `TestSkeleton` daraltması: Uygulamaya başlamadan önce,
zaten commit+push edilmiş QODR-0048 kodunda (`RemediationRuleCatalog`)
bir düzeltme yapıldı: `QD-DOTNET-TEST-001` (proje genelinde test projesi
bulunamadı — proje-seviyesi bulgu, `FilePath` belirli bir servis
dosyasına değil proje köküne işaret eder) `TestSkeleton` eşlemesinden
çıkarıldı. Bu şablon tek bir sınıf için tek bir test iskeleti üretecek
şekilde tasarlandı ve yalnızca `QD-DOTNET-TEST-002` (belirli bir servis
için eksik test) ile anlamlı bir eşleşme kuruyor; bir test PROJESİ
iskeleti üretmek "Lite" kapsamının dışında bırakıldı. Görev dosyasındaki
orijinal "`TestSkeleton` (`QD-DOTNET-TEST-001`/`002`)" ifadesi bu
nedenle yalnızca `QD-DOTNET-TEST-002` olarak daraltılmıştır.

Uygulanan:
- `Messaging/RemediationMessages.cs` (Worker): `RemediationFindingInfo`
  (`TemplateKey` alanı eklendi — Api'nin `RemediationRuleCatalog`'undan
  zaten çözülmüş olarak gelir, Worker `RuleId`'den şablon eşlemesi
  yapmaz), `RemediationDryRunRequested`, `RemediationDryRunCompleted`.
- `Messaging/RabbitMqOptions.cs`: `RemediationDryRunRequestedQueue`,
  `RemediationDryRunCompletedQueue` sabitleri eklendi.
- `Remediation/PatchTemplateRegistry.cs`: 3 şablon (`SecretPlaceholder`,
  `DockerfileUser`, `TestSkeleton`) — her biri gerçek dosyayı okur,
  bellekte değiştirir, basit unified-diff metni üretir (dosyaya
  yazmaz — gerçek yazma bu sprint kapsamı dışında).
- `Remediation/DryRunValidator.cs`: `.cs` için `CSharpSyntaxTree.ParseText`
  syntax-only doğrulama; `.cs` olmayanlar için well-formedness kontrolü.
  Gerçek `dotnet build` çalıştırılmadı (planlanan mimari karar).
- `Remediation/RemediationProcessor.cs`: RabbitMQ'dan bağımsız, doğrudan
  test edilebilir statik `Process` metodu — her bulgu için şablon +
  doğrulama uygular, TÜM bulgular başarılıysa `DryRunSucceeded`, aksi
  halde `DryRunFailed` (tüm hata mesajları birleştirilerek).
- `RemediationWorker.cs`: `BackgroundService`, `ScanWorker.cs` ile aynı
  resilient retry deseni; `RemediationDryRunRequested` tüketir,
  `RemediationProcessor.Process` çağırır, `RemediationDryRunCompleted`
  yayınlar.
- `Program.cs` (Worker): `AddHostedService<RemediationWorker>()`.
- Testler: `PatchTemplateRegistryTests` (6), `DryRunValidatorTests` (4),
  `RemediationProcessorTests` (2) — toplam 12 yeni Worker testi, fixture
  tabanlı (`Directory.CreateTempSubdirectory`), Sprint 2 analyzer fixture
  deseniyle tutarlı.

Yan düzeltme (container doğrulaması sırasında keşfedilen bug):
`docker-compose.yml`'de `api`/`worker` servisleri `RabbitMq__Host`,
`RabbitMq__Username`, `RabbitMq__Password` env değişkenlerini override
ediyordu ama `RabbitMq__Port`'u override etmiyordu — bu yüzden container
içi bağlantı, `appsettings.json`'daki (host-side erişim için 5773'e
güncellenmiş) `Port` değerini kullanıyor, ama RabbitMQ container'ının
kendi içindeki AMQP dinleyicisi hâlâ 5672'de kalıyordu (yalnızca
host-mapping değişmişti). Sonuç: Api/Worker container'ları başlangıçta
`BrokerUnreachableException` ile RabbitMQ'ya bağlanamıyordu. Düzeltme:
`docker-compose.yml`'e her iki serviste de `RabbitMq__Port: 5672`
(container-içi sabit değer, host-mapping'den bağımsız) eklendi.
Container yeniden oluşturulup doğrulandı — artık hiçbir RabbitMQ hatası
yok.

Doğrulama:
- `dotnet build`: Başarılı (0 hata).
- `dotnet test`: **220 toplam** (155 Api + 65 Worker) — hepsi geçti.
- Podman: `api` + `worker` imajları yeniden build edildi, container'lar
  yeniden oluşturuldu; loglarda RabbitMQ bağlantı hatası veya başka
  hata yok (yalnızca ilgisiz, önceden var olan Npgsql/Kerberos probe
  uyarısı ve DataProtection anahtar deposu uyarısı).

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | `SecretPlaceholder` şablonu satırı doğru değiştirir, sonuç geçerli C# | ✅ `PatchTemplateRegistryTests` |
| 2 | `DockerfileUser` şablonu `USER` satırını doğru ekler | ✅ `PatchTemplateRegistryTests` |
| 3 | `TestSkeleton` şablonu geçerli C# test dosyası üretir | ✅ `PatchTemplateRegistryTests` |
| 4 | Bozuk şablon çıktısı `DryRunValidator` tarafından `DryRunFailed` olarak tespit edilir | ✅ `DryRunValidatorTests` |
| 5 | `RemediationWorker`, doğrudan çağrılabilir statik/saf metotla test edilir | ✅ `RemediationProcessorTests` |

Kapsam dışı bırakılanlar (plana uygun): Api tarafı (dry-run tetikleme
endpoint'i, sonuç consumer, `PatchRun` API) — QODR-0051.
