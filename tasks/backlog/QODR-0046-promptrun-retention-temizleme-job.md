## QODR-0046 — PromptRun Retention Temizleme Job'u (90 gün)

Tür: Task
Öncelik: Medium
Tahmini efor: 0.25-0.5 gün
Parent: QODR-0041 (Sprint 6 planı)
Bağımlılık: QODR-0042 (DB şeması)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 13 — retention tablosu):
"Prompt metadata log: 90 gün" ve "Redacted snippet: 90 gün" — 90 günden
eski `PromptRun` kayıtlarının düzenli olarak temizlenmesi.

Mevcut durum:
- `PromptRun.CreatedAtUtc` alanına sahip (QODR-0042); temizleme mantığı
  yok.

Kapsam:
- `Ai/PromptRunRetentionJob.cs`: `SuppressionExpiryJob`/`ReportRetentionJob`
  ile aynı desen — `BackgroundService` (günlük aralık) + test edilebilir
  statik `RunOnceAsync(QodrionDbContext db, TimeSpan retention,
  CancellationToken)` metodu.
- 90 günden eski `PromptRun` kayıtları silinir (dosya sistemi teması
  yok — `PromptRun` zaten yalnızca metadata/hash tutuyor, silinecek
  ayrı bir dosya yok).
- `Program.cs`: `AddHostedService<PromptRunRetentionJob>()`.

Kapsam dışı:
- Gerçek cron/zamanlama altyapısı (basit `Task.Delay` döngüsü yeterli).

Kabul kriterleri:
1. 90 günden eski bir `PromptRun` kaydı (geçmiş `CreatedAtUtc` ile
   fixture'da oluşturulan) job manuel tetiklendiğinde silinir.
2. 90 günden yeni bir `PromptRun` kaydına dokunulmaz.

Doğrulama:
- `dotnet test` — fixture `PromptRun` kayıtlarıyla (geçmiş/gelecek
  `CreatedAtUtc`), job'ı manuel tetikleyen birim testler.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
