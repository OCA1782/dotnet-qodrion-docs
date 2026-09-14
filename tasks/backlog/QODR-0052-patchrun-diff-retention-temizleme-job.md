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
