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

## Sonuç (2026-09-14)

Durum: VERIFIED

Yapılanlar:
- `Reports/ReportRetentionJob.cs`: `SuppressionExpiryJob` ile aynı desen
  — `BackgroundService` (24 saat aralık) + statik `RunOnceAsync(db,
  retention, cancellationToken)`.
- Kapsam sadeleştirmesi: `IReportFileStore` soyutlaması eklenmedi —
  dosya silme doğrudan `File.Exists`/`File.Delete` ile yapılıyor (renderer'ların
  da doğrudan `File`/`Directory` API'lerini kullandığı mevcut desenle
  tutarlı; bu basit silme işlemi için ek bir arayüz katmanı YAGNI
  ilkesine aykırı olurdu).
- 180 günden eski `Report` kayıtları: dosya varsa silinir, DB satırı
  `db.Reports.Remove` ile silinir (gerçek silme — `AuditLog`'un aksine
  `Report` append-only değil).
- `Program.cs`: `AddHostedService<ReportRetentionJob>()`.
- Testler: `ReportRetentionJobTests.cs` (3 test — eski kayıt+dosya
  silinir, yeni kayıta dokunulmaz, `FilePath=null` olan eski kayıt hatasız
  silinir).

Kabul kriterleri:

| Kriter | Durum | Kanıt |
|---|---|---|
| 180 günden eski kayıt job manuel tetiklendiğinde silinir | ✅ | `RunOnceAsync_DeletesReportsOlderThanRetention_IncludingFile` |
| 180 günden yeni kayda dokunulmaz | ✅ | `RunOnceAsync_DoesNotTouchReportsWithinRetention` |
| İlişkili dosya diskten silinir | ✅ | Aynı test — `File.Exists(tempFile)` üretim öncesi/sonrası doğrulandı |

Test durumu: Api.Tests 75 → 78 (+3), Worker.Tests 53 (değişmedi). Toplam 131
test, tümü geçti (`dotnet test` — Passed: 131, Failed: 0).

Doğrulama detayı:
- `dotnet test` → 131/131 geçti.
- Canlı Podman stack: `podman compose build/up api` — yeni kodla temiz
  derlendi ve başladı.

Değişen dosyalar (code repo):
- `src/Qodrion.Api/Reports/ReportRetentionJob.cs` (yeni)
- `src/Qodrion.Api/Program.cs` (değişti)
- `tests/Qodrion.Api.Tests/ReportRetentionJobTests.cs` (yeni)

Sonraki görev: Sprint 4 kapanışı (QODR-0030'un sonuç bölümü) — Sprint 4'ün
5 alt görevinin tamamı (QODR-0031..0035) tamamlandı.
