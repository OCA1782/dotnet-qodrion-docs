# ProjectFingerprintJob Mesajlaşma Tasarımı (QODR-0008)

## Karar: Worker DB-free kalır, sonuç mesaj yoluyla API'ye döner

QODR-0004'teki karar notu ("Analyzer motoru ve daha fazla entity geldiğinde
katman ayrımı tekrar değerlendirilecek") bu görevde tetiklenebilirdi
(Worker'ın DB'ye ihtiyaç duyması), ancak bunun yerine daha küçük bir
tasarım tercih edildi:

- **Qodrion.Worker, bu sprintte EF Core/Npgsql'e bağımlı değildir.**
  Yalnızca RabbitMQ tüketir/yayınlar ve dosya sistemini tarar.
- Fingerprint sonucu (`tech_stack_json`), Worker'dan
  `project.fingerprint.completed` kuyruğu üzerinden **Qodrion.Api**'ye
  döner; DB yazımını orada, mevcut `QodrionDbContext` ile çalışan bir
  `BackgroundService` (`ProjectFingerprintResultConsumer`) yapar.

**Gerekçe:** Worker'a şimdiden EF Core eklemek, `Data/` katmanının ayrı bir
`Qodrion.Infrastructure` projesine taşınmasını (migration'ların relocation'ı
dahil) gerektirirdi — bu, tek bir alan (`tech_stack_json`) güncellemesi
için orantısız bir refactor olurdu. Sprint 2'de Worker gerçekten analyzer
sonucu/finding yazacağı zaman bu ayrım tekrar değerlendirilmelidir; o
zaman gerekçe çok daha güçlü olacaktır.

## Mesaj akışı

```
POST /api/projects
  → DB: Project (LocalPathHash, TechStackJson=null)
  → RabbitMQ "project.fingerprint": { ProjectId, Path, IgnoreRules }
                                        (gerçek path yalnızca burada!)
Qodrion.Worker
  → tüketir, ProjectFingerprintScanner.Scan(Path, IgnoreRules)
  → RabbitMQ "project.fingerprint.completed": { ProjectId, Supported, Reason, TechStackJson }
Qodrion.Api (ProjectFingerprintResultConsumer, BackgroundService)
  → tüketir, Project.TechStackJson günceller
```

Gerçek dosya sistemi path'i **hiçbir zaman DB'ye yazılmaz**; yalnızca
`project.fingerprint` mesajının gövdesinde, API'den Worker'a giden tek
seferlik bir aktarımda taşınır.

## Mesaj sözleşmesi kasıtlı olarak duplike edildi

`ProjectFingerprintRequested`/`ProjectFingerprintCompleted` record'ları
hem `Qodrion.Api/Messaging/` hem `Qodrion.Worker/Messaging/` altında ayrı
ayrı tanımlıdır (JSON üzerinden haberleştikleri için ortak bir .NET tipine
ihtiyaç yoktur). Büyürse (çok daha fazla mesaj tipi eklenirse) ortak bir
`Qodrion.Contracts` paketine çıkarılması değerlendirilebilir; şu an için
2 küçük record'u paylaşmak amacıyla yeni bir proje açmak YAGNI ihlali
olurdu.

## Dayanıklılık (resiliency)

Hem `Qodrion.Worker` hem `Qodrion.Api`'deki
`ProjectFingerprintResultConsumer`, RabbitMQ'ya bağlanamazsa/bağlantı
koparsa süresiz 10 saniyelik backoff ile tekrar dener; `BackgroundService`
dışına exception fırlatmaz. Bu, **bu ortamda RabbitMQ hiç çalışmadığı
halde** tüm API testlerinin (host'un ayakta kalması gerektiği için)
sorunsuz geçmesiyle dolaylı olarak doğrulanmıştır.

## Doğrulanamayan kısım

Gerçek RabbitMQ üzerinden uçtan uca mesaj akışı (`project.created` →
Worker taraması → `completed` → DB güncellemesi) bu ortamda Docker/Podman
TLS sorunu nedeniyle çalıştırılıp doğrulanamadı (bkz. QODR-0002 session
kaydı). `ProjectFingerprintScanner`'ın kendisi (asıl iş mantığı) 5 unit
testle tam olarak doğrulanmıştır.
