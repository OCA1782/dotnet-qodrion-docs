## QODR-0052 — PatchRun/Diff Artifact Retention Temizleme Job'u (180 gün)

Tür: Task
Öncelik: Medium
Tahmini efor: 0.25-0.5 gün
Parent: QODR-0047 (Sprint 7 planı)
Bağımlılık: QODR-0048 (DB şeması)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 13 — retention tablosu):
"Patch/diff artifact: 180 gün; Rollback/review için gerekli." — 180
günden eski `PatchRun` kayıtlarının (ve ilişkili diff dosyalarının)
düzenli olarak temizlenmesi.

Mevcut durum:
- `PatchRun.CreatedAtUtc` alanına sahip (QODR-0048); temizleme mantığı
  yok.

Kapsam:
- `Remediation/PatchRunRetentionJob.cs`: `ReportRetentionJob` ile aynı
  desen (dosya + DB satırı birlikte silinen — `SuppressionExpiryJob`/
  `PromptRunRetentionJob`'dan farklı olarak burada da bir dosya var,
  `Report`'takiyle aynı durum) — `BackgroundService` (günlük aralık) +
  test edilebilir statik `RunOnceAsync(QodrionDbContext db, TimeSpan
  retention, CancellationToken)`.
- 180 günden eski `PatchRun` kayıtları: `DiffRef`'teki dosya varsa
  diskten silinir, DB kaydı silinir.
- `Program.cs`: `AddHostedService<PatchRunRetentionJob>()`.

Kapsam dışı:
- Gerçek cron/zamanlama altyapısı (basit `Task.Delay` döngüsü yeterli).

Kabul kriterleri:
1. 180 günden eski bir `PatchRun` kaydı (+ ilişkili diff dosyası) job
   manuel tetiklendiğinde silinir.
2. 180 günden yeni bir `PatchRun` kaydına dokunulmaz.
3. `DiffRef` boş (henüz dry-run tamamlanmamış) eski bir kayıt hatasız
   silinir.

Doğrulama:
- `dotnet test` — fixture `PatchRun` kayıtlarıyla (geçmiş/gelecek
  `CreatedAtUtc`, dosyalı/dosyasız), job'ı manuel tetikleyen birim
  testler (`ReportRetentionJobTests` deseniyle tutarlı).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

Uygulanan (planla birebir tutarlı, `ReportRetentionJob` deseni):
- `Remediation/PatchRunRetentionJob.cs`: `BackgroundService` (24 saatlik
  kontrol aralığı) + test edilebilir statik `RunOnceAsync(QodrionDbContext
  db, TimeSpan retention, CancellationToken)`. 180 günden eski `PatchRun`
  kayıtları: `DiffRef` doluysa dosya diskten silinir (yoksa sessizce
  atlanır), ardından DB satırı silinir.
- `Program.cs`: `AddHostedService<PatchRunRetentionJob>()` eklendi
  (`RemediationResultConsumer` kaydından hemen sonra).
- Testler: `PatchRunRetentionJobTests` (3) — 200 gün önce oluşturulmuş +
  diff dosyalı kayıt silinir (dosya da silinir); 10 gün önce oluşturulmuş
  kayıda dokunulmaz; `DiffRef=null` olan 181 gün önceki kayıt hatasız
  silinir.

Doğrulama:
- `dotnet build`: 0 hata.
- `dotnet test`: **234 toplam** (169 Api + 65 Worker) — hepsi geçti.
- Podman: `api` imajı yeniden build edildi, tam stack ayağa kaldırıldı;
  başlangıç retry/backoff'u dışında hata yok; `rabbitmqctl list_queues`
  ile 6 kuyruğun sağlam kaldığı doğrulandı. Stack temizlendi (`podman
  compose down`).

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | 180 günden eski `PatchRun` (+ diff dosyası) job tetiklendiğinde silinir | ✅ `PatchRunRetentionJobTests` |
| 2 | 180 günden yeni bir kayda dokunulmaz | ✅ `PatchRunRetentionJobTests` |
| 3 | `DiffRef` boş eski bir kayıt hatasız silinir | ✅ `PatchRunRetentionJobTests` |

## Sprint 7 (Remediation Lite) tamamlandı

`QODR-0048` → `QODR-0052` tüm alt görevleriyle tamamlandı. `QODR-0047`
(sprint plan/indeks dosyası) da bu doğrultuda `completed`'e taşınabilir.
