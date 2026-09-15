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

## Sonuç

### Uygulanan

Backend değişikliği gerekmedi — `POST /api/reports`,
`GET /api/scans/{scanId}/reports`, `GET /api/reports/{reportId}`,
`GET /api/reports/{reportId}/download`, `POST /api/reports/{reportId}/
retry` zaten hazırdı.

- **`web/lib/api.ts`**: `ReportResponse`, `listScanReports`,
  `createReport`, `retryReport`, `downloadReport` eklendi.
  `downloadReport`, `fetch` + `Authorization` header + blob + gizli
  `<a download>` deseniyle çalışır (tarayıcı native `<a href>` linki
  Bearer token taşıyamayacağından); dosya adı client-side format'a
  göre üretilir (`Content-Disposition` cross-origin fetch'te CORS
  `exposeHeaders` yapılandırılmadığından güvenilir okunamayabilir —
  backend değişikliği gerektirmeyen bilinçli bir tercih).
- **`web/lib/queries/use-reports.ts`** (yeni): `useScanReports`
  (`Queued`/`Generating` varken 2sn'de bir polling — QODR-0063'teki
  `useScan` deseniyle tutarlı), `useCreateReport`, `useRetryReport`.
- **`web/components/reports/generate-report-control.tsx`** (yeni):
  format seçimi (Select: Markdown/DOCX/PDF) + "Rapor Oluştur" — hem
  Scan Result Overview'da hem Report Center'da paylaşılan.
- **`web/app/(app)/scans/[scanId]/reports/page.tsx`** (yeni): Report
  Center — rapor geçmişi tablosu, `Completed` için "İndir",
  `Failed` için hata mesajı + "Retry" (yalnızca AdminOrReviewer).
- **`web/app/(app)/scans/[scanId]/page.tsx`**: Scan Result Overview'a
  "Rapor" bölümü eklendi (rol bazlı `GenerateReportControl` + "Rapor
  Merkezi" linki).

### Doğrulama

- `podman compose build web`: başarılı, 0 tip/derleme hatası.
- Gerçek Podman stack + gerçek tarayıcı (Claude in Chrome) ile uçtan
  uca doğrulama (Admin ile), gerçek bir tamamlanmış scan üzerinde:
  - Her 3 formatta (Markdown, DOCX, PDF) gerçek rapor oluşturuldu;
    her biri gerçekten `Completed` oldu (worker bu ortamda saniyeler
    içinde işliyor).
  - Bir raporu `Failed` durumuna getirip (test amaçlı DB'de doğrudan
    işaretlenerek — gerçek bir üretim hatası bu ortamda organik olarak
    tetiklenemedi) "Retry" butonuyla yeniden kuyruğa alındığında
    gerçekten `Completed`'a döndüğü doğrulandı.
  - **Viewer rolüyle**: Report Center'da "Yeni Rapor" (oluşturma)
    bölümü tamamen gizliydi, ama rapor geçmişi ve "İndir" butonları
    görünür kaldı — v6.1'in "İndirme Viewer+; oluşturma Reviewer+"
    kuralıyla birebir eşleşiyor.
  - İndirme endpoint'i `curl` ile 3 format için de doğrulandı: doğru
    `Content-Type` (`text/markdown`/`.../wordprocessingml.document`/
    `application/pdf`) ve geçerli dosya içeriği (`file` komutuyla
    "Microsoft Word 2007+", "PDF document" olarak doğrulandı).
  - Gerçek tarayıcıda "İndir" butonuna tıklayıp gerçek bir dosya
    indirmesi **kullanıcı onayıyla bilinçli olarak atlandı** (bkz.
    Ortam notu) — bu, indirme endpoint'inin doğruluğunu düşürmez,
    yalnızca uçtan uca "tarayıcı dosya kaydetme" adımının bu oturumda
    tetiklenmediği anlamına gelir.

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Gerçek rapor oluşturma + canlı durum güncellemesi | ✅ (canlı polling'in Chrome arka plan sekme throttling'i nedeniyle bu ortamda gözlemlenmesi sınırlı — bkz. not; mutation-tetikli anlık invalidation + reload ile doğrulandı) |
| 2 | Tamamlanan rapor gerçekten indirilebilir (doğru içerik türü) | ✅ `curl` ile 3 formatta da doğrulandı |
| 3 | Başarısız rapor hata mesajıyla gösterilir ve retry edilebilir | ✅ gerçek `PATCH`/`POST retry` ile doğrulandı |
| 4 | Viewer için Generate/Retry gizlenir | ✅ |

### Ortam notu: canlı polling'in bu ortamda gözlemlenme sınırı

`useScanReports`/`useScan` (QODR-0063) polling'i doğru şekilde
uygulanmış olsa da, Claude in Chrome'un kontrol ettiği sekme
`document.hidden === true`/`visibilityState: "hidden"` döndürüyor
(otomasyon sekmesi Chrome tarafından "arka plan" sayılıyor) — bu,
Chrome'un arka plan sekmelerdeki JS timer'ları (dolayısıyla TanStack
Query'nin `refetchInterval`'ı) agresif şekilde throttle etmesine yol
açıyor. Bu yüzden bu oturumda "canlı" polling isteklerini ağ
sekmesinde ardışık olarak gözlemlemek mümkün olmadı; bunun yerine
doğrulama, mutation'ların tetiklediği anlık `invalidateQueries`
yenilemesi (throttle'dan etkilenmez) + `curl` ile gerçek backend
durumu + sayfa yeniden yüklemesiyle yapıldı. Gerçek bir kullanıcının
odaklı/görünür bir sekmede kullanımı bu kısıtlamaya tabi değildir.
