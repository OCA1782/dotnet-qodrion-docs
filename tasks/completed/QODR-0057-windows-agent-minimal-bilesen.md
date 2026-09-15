## QODR-0057 — Windows Agent: Minimal Bileşen + Worker İletişim Sözleşmesi

Tür: Feature
Öncelik: High
Tahmini efor: 1.5-2 gün
Parent: QODR-0053 (Sprint 8 planı)
Bağımlılık: Sprint 3 (Worker/RabbitMQ altyapısı — mevcut consumer/
publisher desenleri)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (yeni proje: `src/Qodrion.WindowsAgent`,
  Worker tarafı: `src/Qodrion.Worker`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 1.1/5/6/7/15 — Windows Agent):
- Bölüm 5 (Sistem Mimarisi): "Windows local service/desktop helper";
  sorumluluğu ".NET Framework 4.x build/semantic analiz ve MSBuild
  workspace."
- Bölüm 6 (.NET Sürüm Matrisi): yalnızca **.NET Framework 4.6.2-4.8.1**
  ("Supported-but-legacy") katmanında devreye girer — "Build garantisi
  yok; Windows Agent varsa deep semantic denenir." "Windows Agent ile
  build/semantic **Faz 2'de** derinleştirilir" (bu sprintte yalnızca
  smoke-test seviyesi yeterlidir).
- Bölüm 15 (güvenlik): "Müşteri ortamında local çalışır. Kod/veri
  Qodrion sunucusuna gönderilmez."
- Bölüm 12'de (API tablosu) hiçbir Agent endpoint'i tanımlı değil —
  iletişim sözleşmesi bu görevde sıfırdan tasarlanır.

Kullanıcı kararı (QODR-0053'te alındı): Stub/health-only değil —
**minimal ama gerçek bir bileşen.** Gerçek `dotnet build`/`MSBuild` ile
çalışan bir smoke-test.

Mimari karar (QODR-0053'te netleşen): Agent, Worker ile aynı yerel
RabbitMQ broker'ına bağlanır (`windowsagent.build.requested`/
`.completed` kuyrukları) — "local-first" ilkesiyle tutarlı, Qodrion'un
barındırdığı bir buluta değil müşterinin kendi altyapısındaki broker'a
bağlanır. Gerçek kaynak kod hiçbir zaman mesaj payload'ında taşınmaz —
yalnızca yerel path (Agent zaten aynı makinede/ağda) ve yapılandırılmış
sonuç (pass/fail + hata özeti) Worker'a döner.

Kapsam:
- `src/Qodrion.WindowsAgent/` (yeni .NET konsol/Worker Service projesi,
  `Qodrion.Worker` ile aynı `BackgroundService` + RabbitMQ
  consumer/publisher deseni).
- `Messaging/WindowsAgentMessages.cs`: `WindowsAgentBuildRequested(Guid
  ScanRunId, string ProjectPath)`, `WindowsAgentBuildCompleted(Guid
  ScanRunId, string Status, int ErrorCount, string?
  DiagnosticsSummary)`.
- Agent tarafı: `dotnet build`'i (.NET Framework hedefli projeler için
  gerekiyorsa `MSBuild.exe`) bir alt process olarak çalıştırıp
  çıktısını (exit code + hata sayısı) parse eden minimal mantık —
  **derin semantic/`MSBuildWorkspace` analizi yok** (Faz 2).
- Worker tarafı: Agent'tan gelen sonucu tüketen yeni bir consumer
  (mevcut `ScanResultConsumer`/`RemediationResultConsumer` desenleriyle
  tutarlı — test edilebilir statik `HandleMessageAsync`); sonucun
  nereye yazılacağı (yeni bir `ScanRun` alanı mı, ayrı bir tablo mu) bu
  görevde karara bağlanıp belgelenir.
- Agent bağlı değilse/yanıt vermezse: mevcut static-only analiz akışı
  hiçbir şekilde etkilenmez (best-effort, "varsa denenir" ilkesi — bir
  timeout/best-effort mekanizması gerekir).

Kapsam dışı:
- Tam semantic/`MSBuildWorkspace` derinliği (cross-project symbol
  resolution vb.) — Faz 2.
- Kurulum paketi/installer, otomatik güncelleme, Windows Service olarak
  paketleme — yalnızca "çalışır" smoke-test seviyesi.
- Agent'ın kendi kimlik doğrulaması/RBAC entegrasyonu (Agent, müşteri
  ortamında tekil/güvenilir bir bileşen olarak kabul edilir — MVP'de
  ayrı bir auth katmanı yok).

Kabul kriterleri:
1. Agent, fixture bir `.csproj`/`.sln`'i gerçekten derler ve
   `WindowsAgentBuildCompleted` ile doğru sonucu (Succeeded/Failed +
   hata sayısı) bildirir.
2. Agent bağlı değilken (veya yanıt vermezken) mevcut static analiz
   akışı hatasız çalışmaya devam eder (regresyon yok — best-effort
   davranışı doğrulanır).
3. Hiçbir kaynak kod içeriği mesaj payload'ında taşınmaz — yalnızca
   path + yapılandırılmış sonuç; bu bir güvenlik testiyle (mesaj
   içeriğinin serialize edilmiş halinde dosya içeriği aranmaz)
   doğrulanır.
4. Başarısız bir derleme (kasıtlı syntax hatası enjekte edilmiş fixture)
   doğru şekilde `Failed` + hata sayısı ile raporlanır.

Doğrulama:
- `dotnet test` — Agent'ın build-çalıştırma mantığı fixture ile (gerçek
  `dotnet build` çağrısı dahil — geliştirme ortamında .NET SDK zaten
  mevcut); Worker consumer için mevcut fixture-mesaj deseni
  (`HandleMessageAsync` doğrudan çağrılır, RabbitMQ olmadan).
- Mümkünse Podman/local ortamda uçtan uca (Agent çalıştır → Worker'a
  bildir) manuel doğrulama.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

Mimari kararlar (bu görevde netleşen, dokümante edilen):
- **Konteynerleştirme yok**: Windows Agent, müşterinin kendi Windows
  makinesinde native çalışan bir bileşendir (bölüm 15: "müşteri
  ortamında local çalışır") — Api/Worker'ın aksine bir `Dockerfile`'ı
  yoktur ve `docker-compose.yml`'e eklenmedi; Podman/Linux konteyner
  stack'inin bir parçası değildir, bilinçli bir tasarım kararıdır.
- **Sonucun kayıt hedefi (görev dosyasında açık bırakılan soru)**:
  Worker'ın DB erişimi olmadığından (QODR-0008 sınırı), `WindowsAgentResultConsumer`
  bu MVP/smoke-test kapsamında sonucu yalnızca yapılandırılmış olarak
  loglar; `ScanRun`/`Finding` veri modeline entegrasyon (ör. Api'ye ayrı
  bir mesajla iletme) bilinçli olarak Faz 2'ye bırakıldı — kabul
  kriterleri bunu MVP zorunluluğu olarak istemiyor.
- **Tetikleme mekanizması**: `LegacyDotNetAnalyzer.HasSupportedButLegacyFramework`
  (yeni public statik metot) — bölüm 6'daki "Supported-but-legacy"
  (.NET Framework 4.6.2-4.8.1) katmanını tespit eder. `ScanWorker`,
  normal scan akışını tamamladıktan (ScanCompleted yayınından SONRA)
  best-effort bir `WindowsAgentBuildRequested` yayınlar — hem eligibility
  kontrolü hem yayın try/catch ile sarılı, hiçbir exception ana akışı
  etkilemez.

Uygulanan:
- `src/Qodrion.WindowsAgent/` (yeni proje, `Microsoft.NET.Sdk.Worker`,
  `Qodrion.Worker` ile aynı desen): `BuildRunner.cs` (gerçek `dotnet
  build` alt-process'i, exit code + tanılama satırı parse'ı — kaynak
  kod asla yakalanmaz, yalnızca derleyici metadata'sı),
  `WindowsAgentWorker.cs` (BackgroundService, `windowsagent.build.
  requested` tüketir → `BuildRunner` çalıştırır → `windowsagent.build.
  completed` yayınlar), `Messaging/` (mesaj sözleşmesi + RabbitMQ
  seçenekleri, host-side varsayılan port 5773).
- `Qodrion.slnx`'e yeni proje + test projesi eklendi.
- `src/Qodrion.Worker/`: `Messaging/WindowsAgentMessages.cs` (Agent'takinden
  kasıtlı ayrı kopya), `RabbitMqOptions.cs` (kuyruk sabitleri),
  `IWindowsAgentBuildPublisher`/`RabbitMqWindowsAgentBuildPublisher`
  (best-effort publish, mevcut desenle tutarlı), `WindowsAgentResultConsumer.cs`
  (test edilebilir statik `HandleMessage` — yukarıdaki kayıt-hedefi
  kararına göre yalnızca loglar), `Analyzers/LegacyDotNetAnalyzer.cs`
  (yeni `HasSupportedButLegacyFramework` statik metodu), `ScanWorker.cs`
  (best-effort tetikleme, `TryTriggerWindowsAgentAsync`), `Program.cs`
  (DI kayıtları).
- Testler: `BuildRunnerTests` (2, gerçek `dotnet build` çağrısıyla —
  biri başarılı biri kasıtlı syntax hatalı fixture, ikincisinde ayrıca
  serialize edilmiş mesaj payload'ının kaynak kod içermediği doğrulanır),
  `LegacyDotNetAnalyzerTests`'e 3 yeni test (`HasSupportedButLegacyFramework`),
  `WindowsAgentResultConsumerTests` (2), `RabbitMqWindowsAgentBuildPublisherTests`
  (1 — RabbitMQ'ya erişilemeyen host ile best-effort/exception-fırlatmama
  doğrulaması, kabul kriteri 2'nin mekanizması).

Uçtan uca manuel doğrulama (Podman + native Agent):
- Tam Podman stack (`postgres`/`rabbitmq`/`api`/`worker`) ayağa
  kaldırıldı; Agent bu makinede **native olarak** (`dotnet run`,
  host-side RabbitMQ portu 5773 üzerinden) çalıştırıldı — gerçek bir
  "müşteri ortamında local çalışan bileşen" senaryosu simüle edildi.
- RabbitMQ Management API üzerinden gerçek bir `WindowsAgentBuildRequested`
  mesajı, geçerli bir fixture projeye işaret ederek yayınlandı — Agent
  gerçekten derledi, `Status=Succeeded ErrorCount=0` ile doğru yanıt
  verdi; Worker container'ının logunda "Windows Agent build sonucu
  alındı" doğru şekilde göründü.
- Aynı akış, kasıtlı syntax hatası içeren bir fixture ile tekrarlandı:
  Agent `Status=Failed ErrorCount=2` ile doğru yanıt verdi, Worker
  bunu da doğru tükettti.

Doğrulama:
- `dotnet build`: 0 hata.
- `dotnet test`: **249 toplam** (170 Api + 77 Worker + 2 WindowsAgent) —
  hepsi geçti.
- Uçtan uca manuel doğrulama (yukarıda): başarılı VE başarısız build
  senaryoları, gerçek Podman + native Agent ile doğrulandı.

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Agent gerçekten derler, doğru sonucu bildirir | ✅ `BuildRunnerTests` + uçtan uca manuel doğrulama |
| 2 | Agent bağlı değilken static akış etkilenmez | ✅ `RabbitMqWindowsAgentBuildPublisherTests` (best-effort, exception fırlatmaz) + `TryTriggerWindowsAgentAsync`'in try/catch sarmalaması |
| 3 | Kaynak kod payload'da taşınmaz | ✅ `BuildRunnerTests` (serialize edilmiş mesaj kontrolü) |
| 4 | Başarısız derleme Failed+hata sayısıyla raporlanır | ✅ `BuildRunnerTests` + uçtan uca manuel doğrulama |

Kapsam dışı bırakılanlar (plana uygun): Tam semantic/`MSBuildWorkspace`
derinliği, kurulum paketi/installer, Agent'ın kendi auth/RBAC katmanı —
hepsi Faz 2. `ScanRun`/`Finding` veri modeline entegrasyon da Faz 2'ye
bırakıldı (yukarıda gerekçelendirildi).
