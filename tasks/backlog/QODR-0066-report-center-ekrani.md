## QODR-0066 — Report Center Ekranı

Tür: Feature
Öncelik: High
Tahmini efor: 1 gün
Parent: QODR-0065 (Sprint 10 planı)
Bağımlılık: Sprint 9 (QODR-0060-0064, foundation + Scan Result Overview)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`web/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 4, ekran 9):
Rapor geçmişi, oluşturma, durum, indirme, retry.

Mevcut durum (backend — hepsi hazır, `ReportEndpoints.cs`):
- `POST /api/reports` (AdminOrReviewer) — `{ScanRunId, Format}`
  (`Markdown`/`Docx`/`Pdf`), `Queued` döner.
- `GET /api/scans/{scanId}/reports` (authenticated) — geçmiş.
- `GET /api/reports/{reportId}` (authenticated) — durum (`Queued`/
  `Generating`/`Completed`/`Failed` + `FailureReason`).
- `GET /api/reports/{reportId}/download` (authenticated) — binary,
  yalnızca `Completed` iken; aksi halde 409.
- `POST /api/reports/{reportId}/retry` (AdminOrReviewer) — yalnızca
  `Failed` iken.

Kapsam:
- Scan Result Overview'a (QODR-0063) "Generate Report" aksiyonu eklenir
  — format seçimi (Select: Markdown/DOCX/PDF), `POST /api/reports`
  çağrısı.
- Report Center (`(app)/scans/{scanId}/reports`): rapor geçmişi tablosu
  (format, durum badge, oluşturulma/tamamlanma tarihi). `Queued`/
  `Generating` durumundaki raporlar için TanStack Query polling (Scan
  Progress'teki desenle tutarlı — QODR-0063).
- `Completed` bir rapor için indirme butonu (`GET .../download` — blob
  response, tarayıcıda dosya indirme tetiklenir).
- `Failed` bir rapor için hata mesajı (`FailureReason`) + retry butonu
  (AdminOrReviewer).

Kapsam dışı:
- Rapor önizleme (indirmeden içeriği tarayıcıda gösterme) — yalnızca
  indirme, önizleme değil.

Kabul kriterleri:
1. Kullanıcı bir scan sonucundan gerçek bir rapor (3 formattan biri)
   oluşturabilir; oluşturma sırasında durum polling ile canlı güncellenir.
2. Tamamlanan bir rapor gerçekten indirilebilir (doğru dosya
   uzantısı/içerik türü).
3. Başarısız bir rapor (ör. `ScanRun` bulunamadığında oluşan senaryo)
   hata mesajıyla gösterilir ve retry edilebilir.
4. Viewer rolü için "Generate Report"/"Retry" aksiyonları gizlenir
   (yalnızca UX).

Doğrulama:
- `npm run build`.
- Gerçek Podman stack üzerinde manuel doğrulama: her 3 formatta
  gerçek rapor oluşturma + indirme.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
