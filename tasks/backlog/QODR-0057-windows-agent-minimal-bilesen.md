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
