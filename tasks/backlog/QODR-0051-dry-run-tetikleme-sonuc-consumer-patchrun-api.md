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
