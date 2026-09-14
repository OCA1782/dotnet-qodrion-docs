## QODR-0035 — Report Retention Temizleme Job'u (180 gün)

Tür: Task
Öncelik: Medium
Tahmini efor: 0.5 gün
Parent: QODR-0030 (Sprint 4 planı)
Bağımlılık: QODR-0031 (DB şeması)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 13):
180 günden eski `Report` kayıtlarının (ve ilişkili dosyalarının) düzenli
olarak temizlenmesi.

Mevcut durum:
- `Report` entity'si `CreatedAtUtc` alanına sahip (QODR-0031); temizleme
  mantığı yok.

Kapsam:
- `Reports/ReportRetentionJob.cs`: `SuppressionExpiryJob` (QODR-0029)
  ile aynı desen — `BackgroundService` (günlük aralık) + test edilebilir
  statik `RunOnceAsync(QodrionDbContext db, IReportFileStore fileStore,
  TimeSpan retention, CancellationToken)` metodu.
- 180 günden eski `Report` kayıtları: ilişkili dosya diskten silinir,
  DB kaydı silinir (append-only olmayan, temizlenebilir bir tablo —
  `AuditLog`'un aksine).
- `Program.cs`: `AddHostedService<ReportRetentionJob>()`.

Kapsam dışı:
- Gerçek cron/zamanlama altyapısı (basit `Task.Delay` döngüsü yeterli,
  `SuppressionExpiryJob` deseniyle tutarlı).

Kabul kriterleri:
1. 180 günden eski bir `Report` kaydı (geçmiş `CreatedAtUtc` ile
   fixture'da oluşturulan) job manuel tetiklendiğinde silinir.
2. 180 günden yeni bir `Report` kaydına dokunulmaz.
3. İlişkili dosya (varsa) diskten silinir.

Doğrulama:
- `dotnet test` — fixture `Report` kayıtlarıyla (geçmiş/gelecek
  `CreatedAtUtc`), job'ı manuel tetikleyen birim testler.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
