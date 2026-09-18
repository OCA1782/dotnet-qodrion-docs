## QODR-0099 — Worker/RabbitMQ Mesajlaşma Katmanında Tenant İzolasyonu İncelemesi

Tür: Investigation (güvenlik)
Öncelik: High
Tahmini efor: <0.5 gün
Kaynak: QODR-0096/0097'de iki kez "kapsam dışı" olarak not edilen kalem:
"Worker/RabbitMQ mesajlaşma katmanındaki tenant izolasyonu (mesajlar
zaten ProjectId/ScanRunId taşıyor, DB katmanından ayrı bir konu)".
Multi-tenant zincirinin (0093→0098) doğal devamı olarak seçildi.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Messaging/`,
  `src/Qodrion.Api/Reports/ReportGenerationWorker.cs`,
  `src/Qodrion.Worker/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
QODR-0094-0098, HTTP endpoint katmanındaki (GET+mutasyon+audit-logs)
tüm tenant-sahiplik boşluklarını kapattı. Bu görev, aynı sınıf riskin
Worker/RabbitMQ mesajlaşma katmanında da var olup olmadığını
araştırıyor — bulgu varsa düzeltiyor, yoksa neden gerçek bir risk
oluşturmadığını belgeliyor.

## Sonuç

**İnceleme tamamlandı — düzeltilecek gerçek bir tenant-izolasyon
boşluğu bulunamadı.** Bu, önceki görevlerdeki (0094-0098) bulgulardan
farklı bir sonuç; burada neden farklı olduğu önemli:

Sistemdeki 7 kuyruk (`project.fingerprint`/`.completed`,
`project.scan.requested`/`.completed`, `remediation.dryrun.requested`/
`.completed`, `windowsagent.build.requested`/`.completed`,
`windowsagent.heartbeat`) ve `ReportGenerationQueue` (RabbitMQ değil,
API içi bir .NET `Channel<Guid>`) tek tek incelendi:

- **`ScanResultConsumer.HandleMessageAsync`**, **`RemediationResultConsumer.
  HandleMessageAsync`**, **`ProjectFingerprintResultConsumer`**,
  **`ReportGenerationWorker.ProcessAsync`** — hepsi mesajdaki
  `ScanRunId`/`ProjectId`/`PatchRunId`/`ReportId`'yi doğrudan
  `db.X.FindAsync([id])` ile arıyor, tenant kontrolü YOK. Ama:
  1. Bu kuyruklara **yalnızca API kendisi** yayın yapıyor — hiçbir
     tenant/dış aktör RabbitMQ'ya doğrudan erişemiyor (network'te dahi
     expose değil, sadece API/Worker container'ları arasında).
  2. API, bir mesaj yayınlamadan ÖNCE zaten çağıranın o kaydın
     sahibi olduğunu doğruluyor (QODR-0094-0097'nin tam olarak
     sağladığı garanti — ör. `POST /api/projects/{id}/scans` artık
     `project.TenantId == callerTenantId` kontrolü yapıyor, ANCAK
     yayınlanan mesaj her zaman zaten doğrulanmış bir işlemin sonucu).
  3. Tüm korelasyon ID'leri (`ScanRunId`, `ProjectId`, `ReportId`,
     `PatchRunId`, `RemediationPlanId`) **global olarak benzersiz
     GUID'lerdir** — iki farklı tenant'ın aynı ID'ye sahip kayıtları
     asla olamaz, dolayısıyla bir mesajın "yanlış tenant'ın kaydına"
     yanlışlıkla yazılması yapısal olarak imkansız (isim/slug bazlı bir
     anahtar olsaydı durum farklı olurdu — burada değil).
  - Sonuç: mesaj işleyicileri zaten yalnızca DOĞRU tenant'ın kaydına
    ulaşabilir; ek bir `TenantId` karşılaştırması gerçek bir korumaya
    dönüşmez, sadece asla tetiklenmeyecek bir savunma kodu eklerdi.
- **`WindowsAgentHeartbeatConsumer`** — `WindowsAgentStatus` tablosu
  tenant'a özgü değil, **bilinçli olarak global bir tekil satır**
  (`FirstOrDefaultAsync()`, `TenantId` sütunu yok). Bu bir güvenlik
  boşluğu değil, mevcut mimarinin bir sonucu: sistemde tek bir paylaşımlı
  on-prem Windows Agent var (QODR-0057), tenant'a özel değil — "Agent
  bağlı mı" bilgisi hassas iş verisi değil, altyapı durumu (RabbitMQ/
  Postgres'in kendisi gibi paylaşımlı bir kaynak).
- **`WindowsAgentResultConsumer`** (Worker tarafı) — DB erişimi yok
  (QODR-0008 sınırı, bilinçli MVP kararı), sonucu sadece loglar; hiçbir
  tenant verisi işlemiyor.

**Genel prensip**: HTTP endpoint katmanındaki boşluk gerçekti çünkü
orada "kim çağırıyor" (JWT claim) ile "hangi kayda erişiyor" (route
parametresi) arasında bir doğrulama adımı EKSİKTİ. Mesajlaşma
katmanında bu iki şey hiç ayrışmıyor — mesajı kim "çağırdığı" zaten API
katmanında doğrulanmış oluyor, kuyruk sadece o doğrulanmış işlemin bir
devamı. Bu yüzden burada "aynı deseni ara" sezgisi (0096→0097'de doğru
çıkan) bu kez yanlış çıktı — kod değişikliği yapılmadı.

Doğrulama:
- Kod okuması: 7 RabbitMQ kuyruğu + 1 in-process queue, ilgili tüm
  consumer/worker sınıfları (`ScanResultConsumer`, `RemediationResultConsumer`,
  `ProjectFingerprintResultConsumer`, `WindowsAgentHeartbeatConsumer`,
  `ReportGenerationWorker`, `ScanWorker`, `RemediationWorker`,
  `WindowsAgentResultConsumer`) tek tek incelendi.
- Kod değişikliği yok, dolayısıyla `dotnet test`/`podman` doğrulaması
  gerekmedi (mevcut 374 test hâlâ geçerli, dokunulmadı).

Git izinleri:
- Değişiklik: Evet (yalnızca doküman, kod değişikliği yok)
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
