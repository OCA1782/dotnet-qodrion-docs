## QODR-0051 — Dry-Run Tetikleme Endpoint'i + Sonuç Consumer + Patch-Run API

Tür: Feature
Öncelik: High
Tahmini efor: 1 gün
Parent: QODR-0047 (Sprint 7 planı)
Bağımlılık: QODR-0049 (Plan API), QODR-0050 (Worker şablonları/dry-run)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 12 — endpoint isimleri var, şema yok):
- `POST /api/remediation-plans/{id}/dry-run` (`AdminOrReviewer`) —
  yalnızca `Status=Approved` iken; istek gövdesinde gerçek `Path`
  (DB'ye yazılmaz, QODR-0007 ilkesi).
- `GET /api/remediation-plans/{id}/validation-result` (authenticated).
- `GET /api/patch-runs/{id}` (authenticated).

Mevcut durum:
- Worker, dry-run isteğini işleyip sonucu mesajla geri dönebiliyor
  (QODR-0050); Api tarafında bunu tetikleyen/sonucu işleyen kod yok.

Kapsam:
- `Messaging/RemediationMessages.cs` (Api tarafı — Worker'daki
  eşdeğerinden kasıtlı ayrı, mevcut proje ayrımı deseniyle tutarlı).
- `Messaging/IRemediationDryRunPublisher.cs` +
  `RabbitMqRemediationDryRunPublisher.cs` (best-effort publish, mevcut
  desenle tutarlı).
- `Messaging/RemediationResultConsumer.cs`: `BackgroundService`,
  `RemediationDryRunCompleted` tüketir, `PatchRun.Status`'u günceller,
  diff metnini yerel diske yazıp `DiffRef`'e yol olarak kaydeder
  (`Reports:StorageRoot` deseniyle tutarlı bir `Remediation:StorageRoot`
  config'i), `ValidationDiagnostics`'i yazar. `DryRunCompleted`/
  `DryRunFailed`/`PatchGenerated` audit event'lerini yazar.
- `Remediation/RemediationPlanEndpoints.cs`'e ek: `dry-run` endpoint'i
  — `PatchRun` kaydı `Queued` olarak oluşturur, `DryRunStarted` audit'e
  yazılır, mesaj yayınlanır.
- `Remediation/PatchRunEndpoints.cs`: `GET /api/patch-runs/{id}`
  (diff içeriğini `DiffRef`'ten okuyup döner), `GET
  /api/remediation-plans/{id}/validation-result` (planın en güncel
  `PatchRun`'ının doğrulama sonucunu döner).
- `Program.cs`: DI kayıtları + endpoint mapping.

Kapsam dışı:
- Retention job (QODR-0052).

Kabul kriterleri:
1. `Approved` bir plan için dry-run tetiklendiğinde `PatchRun`
   `Queued` olarak oluşur; `PendingApproval`/`Rejected` bir plan için
   `409`.
2. Worker'dan gelen başarılı sonuç, `PatchRun.Status=DryRunSucceeded`
   yapar, diff dosyası diske yazılır, `GET /api/patch-runs/{id}` diff
   içeriğini doğru döner.
3. Worker'dan gelen başarısız sonuç, `PatchRun.Status=DryRunFailed`
   yapar — asla `DryRunSucceeded` gibi raporlanmaz.
4. `DryRunStarted`/`DryRunCompleted`/`DryRunFailed`/`PatchGenerated`
   audit event'leri doğru sırayla görünür.
5. Var olmayan plan/patch-run için `404`.

Doğrulama:
- `dotnet test` — `RemediationResultConsumer`'ın asıl mantığı test
  edilebilir bir statik metoda çıkarılır (`ScanResultConsumer.HandleMessageAsync`
  deseniyle tutarlı, QODR-0039), fixture mesajlarla doğrudan test
  edilir; endpoint'ler için `WebApplicationFactory` + InMemory DB.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

Uygulanan (planla birebir tutarlı):
- `Messaging/RemediationMessages.cs` (Api): `RemediationFindingInfo`,
  `RemediationDryRunRequested`, `RemediationDryRunCompleted` — Worker'daki
  eşdeğerinden kasıtlı ayrı.
- `Messaging/RabbitMqOptions.cs`: `RemediationDryRunRequestedQueue`,
  `RemediationDryRunCompletedQueue` sabitleri (Worker'daki değerlerle
  birebir aynı string'ler — `remediation.dryrun.requested`/`.completed`).
- `Messaging/IRemediationDryRunPublisher.cs` +
  `RabbitMqRemediationDryRunPublisher.cs`: best-effort publish
  (`RabbitMqScanRequestPublisher` deseniyle aynı — RabbitMQ erişilemezse
  exception fırlatmaz, yalnızca loglar).
- `Remediation/RemediationOptions.cs`: `Remediation:StorageRoot` config
  (`ReportsOptions` deseniyle aynı, varsayılan `./data/remediation`).
- `Messaging/RemediationResultConsumer.cs`: `BackgroundService` +
  test edilebilir statik `HandleMessageAsync` (`ScanResultConsumer`
  deseniyle aynı). Başarılı sonuçta diff metnini `{StorageRoot}/{PatchRunId}.diff`
  dosyasına yazar, `PatchRun.DiffRef`'i günceller, `DryRunCompleted` +
  `PatchGenerated` audit event'lerini yazar. Başarısız sonuçta yalnızca
  `DryRunFailed` yazar, `DiffRef` boş kalır — asla `DryRunSucceeded` gibi
  raporlanmaz (kabul kriteri 3).
- `Remediation/RemediationPlanEndpoints.cs`'e ek: `POST
  /api/remediation-plans/{id}/dry-run` — yalnızca `Approved` planlarda
  `PatchRun` (`Queued`) oluşturur, `DryRunStarted` audit'e yazar, ilgili
  `Finding`'lerden `RemediationRuleCatalog.GetTemplateKey` ile çözülmüş
  `RemediationFindingInfo` listesiyle mesaj yayınlar.
- `Remediation/PatchRunEndpoints.cs` (yeni): `GET /api/patch-runs/{id}`
  ve `GET /api/remediation-plans/{id}/validation-result` (planın en son
  `PatchRun`'ı, `CreatedAtUtc`'e göre) — ikisi de `DiffRef`'teki dosyayı
  okuyup `DiffText` olarak döner.
- `Program.cs`: DI kayıtları (`IRemediationDryRunPublisher`,
  `RemediationResultConsumer` hosted service, `RemediationOptions`) +
  `MapPatchRunEndpoints()`.
- `appsettings.json`: `Remediation:StorageRoot` bölümü eklendi.
- `tests/CustomWebApplicationFactory.cs`: `Reports:StorageRoot`
  deseniyle aynı şekilde `Remediation:StorageRoot`'u test-izole geçici
  klasöre yönlendirme eklendi.
- Testler: `RemediationResultConsumerTests` (3 — başarılı/başarısız
  sonuç, bilinmeyen `PatchRunId`), `PatchRunEndpointsTests` (8 —
  dry-run tetikleme, durum bazlı 409/404, diff okuma, validation-result).
  Toplam 11 yeni Api testi.

Doğrulama:
- `dotnet build`: Başarılı (0 hata).
- `dotnet test`: **231 toplam** (166 Api + 65 Worker) — hepsi geçti.
- Podman: `api`/`worker` imajları yeniden build edildi, tam stack
  (`postgres`, `rabbitmq`, `api`, `worker`, `web`) ayağa kaldırıldı;
  `rabbitmqctl list_queues` ile `remediation.dryrun.requested` ve
  `remediation.dryrun.completed` kuyruklarının doğru declare edildiği
  doğrulandı; RabbitMQ hazır olduktan sonra (ilk ~18sn'lik başlangıç
  gecikmesi sırasında beklenen, dayanıklı retry/backoff ile giderilen
  bağlantı hataları dışında) hiçbir kalıcı hata yok. Stack `podman
  compose down` ile temizlendi.

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Approved planda dry-run → `PatchRun Queued`; PendingApproval/Rejected → `409` | ✅ `PatchRunEndpointsTests` |
| 2 | Başarılı sonuç → `DryRunSucceeded`, diff diske yazılır, `GET /api/patch-runs/{id}` diff içeriğini döner | ✅ `RemediationResultConsumerTests`, `PatchRunEndpointsTests` |
| 3 | Başarısız sonuç → `DryRunFailed`, asla `DryRunSucceeded` gibi raporlanmaz | ✅ `RemediationResultConsumerTests` |
| 4 | `DryRunStarted`/`DryRunCompleted`/`DryRunFailed`/`PatchGenerated` audit event'leri doğru sırada | ✅ `PatchRunEndpointsTests`, `RemediationResultConsumerTests` |
| 5 | Var olmayan plan/patch-run için `404` | ✅ `PatchRunEndpointsTests` |

Kapsam dışı bırakılanlar (plana uygun): Retention job (diff dosyaları +
`PatchRun` kayıtlarının 180 gün sonra temizlenmesi) — QODR-0052, Sprint
7'nin son alt görevi.
