## QODR-0030 — Sprint 4: Report Center (Sprint Planı / İndeks)

Tür: Feature (çok parçalı / dalga bazlı — tek session'da bitmez)
Öncelik: High
Tahmini efor: 1 sprint (v6.1 Sprint 4)
Kaynak: v6.1 doküman — bölüm 12 (API Contract), bölüm 13 (Database
Design), bölüm 14 (Worker/Job Orchestration), bölüm 16 (Report
Generation içerik/bölümler), bölüm 18 (Sprint Backlog tablosu, Sprint 4
satırı).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

### Düzeltme notu
`QODR-0023` ve `QODR-0029` session kapanış notlarında Sprint 4'ün
kapsamı "Report Engine, Policy Lite" olarak yazılmıştı — bu, v6.1
dokümanının bölüm 18 Sprint Backlog tablosuyla **birebir uyuşmuyor**.
Doküman, ikisini ayrı sprintlere ayırıyor: **Sprint 4 = yalnızca Report
Center**; **Policy Lite & Governance = Sprint 5** (kendi Ana İşler/DoD
satırıyla). Bu görev dokümana sadık kalınarak planlanmıştır; Policy Lite
ayrı bir sprint planı (QODR-0023 sonrası ileride) olarak ele alınacaktır.

### Amaç
Sprint 3'te DB'ye yazılan `ScanRun`/`Finding`/`RiskScore` verilerinden,
farklı okuyucu kitlelerine (CTO/Yönetici, Tech Lead/Mimar, Developer/
DevSecOps) hitap eden yapılandırılmış raporlar (DOCX/PDF/Markdown)
üretmek; rapor geçmişi, durumu, indirme ve başarısız üretimler için
retry akışını API üzerinden sunmak.

### v6.1 Sprint 4 Definition of Done
"Rapor üretim ve retry akışı çalışır." (bölüm 18 Sprint Backlog
tablosu — Ana işler: "DOCX/PDF/Markdown, history/status/download/retry
API.")

### Rapor içeriği (bölüm 16 — 8 bölüm, okuyucu kitlesine göre)
Executive Summary, Technical Health Score, Top Critical Findings, Quick
Wins, Risk Heatmap, Technical Debt Register, Remediation Plan, Appendix
Evidence.

### Veri modeli (bölüm 13)
`Report`: `Id, ScanRunId, Format, Status, FilePath, GeneratedAtUtc,
TemplateVersion, CreatedAtUtc` — indeks `(ScanRunId, Status)`; **retention
180 gün** (bölüm 13'te belirtilen saklama süresi — temizleme job'u bu
sprintte ayrı bir alt görev olarak ele alınacak).

### API (bölüm 12)
| Method | Endpoint | Amaç |
|---|---|---|
| POST | `/api/reports` | Rapor oluşturma talebi (`scanRunId`, `format`: docx/pdf/md) |
| GET | `/api/scans/{scanId}/reports` | Bir scan'e ait rapor geçmişi |
| GET | `/api/reports/{reportId}` | Rapor durumu/detayı |
| GET | `/api/reports/{reportId}/download` | Dosya indirme (stream) |
| POST | `/api/reports/{reportId}/retry` | Başarısız (`Failed`) raporu yeniden üretme |

### Alt görevler (bağımlılık sırasına göre)

| # | Task ID | Başlık | Bağımlılık | Durum |
|---|---|---|---|---|
| 1 | QODR-0031 | Report DB Şeması + Mimari Karar (in-process kuyruk, kütüphane seçimi) | Sprint 3 | ✅ completed |
| 2 | QODR-0032 | Report İçerik Modeli (ScanRun/Finding/RiskScore → format-bağımsız 8 bölümlü model) | QODR-0031 | ✅ completed |
| 3 | QODR-0033 | Markdown + DOCX Renderer'ları | QODR-0032 | ✅ completed |
| 4 | QODR-0034 | PDF Renderer + ReportGenerationWorker + API endpoint'leri | QODR-0033 | ✅ completed |
| 5 | QODR-0035 | Report Retention Temizleme Job'u (180 gün) | QODR-0031 | ✅ completed |

Önerilen çalışma sırası: **0031 → 0032 → 0033 → 0034 → 0035** (0035,
yalnızca DB şemasına bağımlı olduğu için 0032-0034 ile paralel de
düşünülebilir, ama düşük öncelikli olduğundan en sona bırakıldı).

### Kararlaştırılması gereken teknik notlar (QODR-0031'de netleşecek)
- **Worker'a mı, Api'ye mi?** Rapor üretimi, dosya sistemi taraması
  gerektirmez — yalnızca zaten DB'de duran `ScanRun`/`Finding`/
  `RiskScore` verisini dönüştürür. Bu nedenle **RabbitMQ/Worker'a
  ihtiyaç yoktur**; Api içinde in-process bir arka plan kuyruğu
  (`System.Threading.Channels` + `BackgroundService`) yeterlidir — bu,
  QODR-0008'deki mesajlaşma desenine bilinçli bir istisnadır ve
  QODR-0031'de bir mimari karar kaydı olarak belgelenecektir.
- **Kütüphane seçimi**: Markdown için ek kütüphane gerekmez (düz string
  oluşturma). DOCX için `DocumentFormat.OpenXml` (Microsoft resmi,
  ücretsiz) önerilir. PDF için `QuestPDF` (modern, MIT benzeri Community
  lisansı — kişisel/küçük ölçekli kullanım için ücretsiz, kodda
  `QuestPDF.Settings.License = LicenseType.Community` ayarı gerekir)
  önerilir. Kesin seçim QODR-0031'de onaylanacak.
- **Dosya depolama**: MVP'de yerel disk (`appsettings`'te yapılandırılabilir
  bir kök klasör, ör. `Reports:StorageRoot`). Bulut depolama (S3/Blob)
  kapsam dışı.

### Kapsam dışı (bu sprint'te yapılmayacak)
- Policy Lite & Governance (Sprint 5 — ayrı sprint planı).
- AI-üretilmiş rapor anlatı metni (`POST /api/ai/generate-report-narrative`
  — bölüm 12.4, Sprint 6 "AI Reasoning & Redaction" kapsamındadır; bu
  sprintte raporlar şablon/statik içerik tabanlıdır).
- Web UI (Report Center listeleme/indirme/retry sayfası) — Sprint 2/3'te
  kurulan hâlihazırdaki desenle tutarlı olarak backend-only kalınır, web
  UI ileride ayrı bir görev olarak ele alınabilir.
- Bulut depolama, çoklu tenant rapor izolasyonu (MVP tek tenant).
- Report retention job'unun gerçek zamanlamalı (cron) çalıştırılması —
  bu sprintte `SuppressionExpiryJob` (QODR-0029) ile aynı desen
  (günlük `BackgroundService` + test edilebilir statik `RunOnceAsync`)
  kullanılacak.

### Ortak kabul kriterleri (sprint genelinde)
1. `POST /api/reports` ile bir `ScanRun` için rapor talebi oluşturulduğunda,
   `Report` kaydı `Queued` durumunda DB'ye yazılır ve arka planda
   işlenir.
2. Markdown, DOCX ve PDF formatlarının üçü de üretilebilir; her biri
   bölüm 16'daki 8 bölümü içerir.
3. `GET /api/reports/{reportId}/download` üretilen dosyayı doğru
   content-type ile döner.
4. Bir rapor üretimi başarısız olursa `Status=Failed` olur ve
   `POST /api/reports/{reportId}/retry` ile yeniden denenebilir.
5. 180 günden eski raporlar retention job'u tarafından temizlenir (test
   edilebilir kısa senaryo ile fixture'da doğrulanır).
6. Bu sprint'te de fixture/entegrasyon testleriyle doğrulama yapılır
   (Sprint 1-3'teki test deseniyle tutarlı — `WebApplicationFactory` +
   InMemory DB).

### Doğrulama stratejisi
- `dotnet test` — Api projesinde yeni testler (içerik modeli, renderer'lar,
  endpoint'ler, retention job).
- Mümkünse gerçek Podman stack üzerinde uçtan uca deneme: rapor talebi →
  arka plan işleme → indirme.

### Git izinleri
- Değişiklik: Evet
- Commit: Evet (her alt görev tamamlandığında, kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Not
Bu plan dosyası bir indekstir; her alt görev kendi `QODR-00XX` dosyasında
detaylandırılmıştır (`tasks/backlog/`).

## Sonuç (2026-09-14) — Sprint 4 Kapanışı

Durum: VERIFIED

Sprint 4'ün 5 alt görevinin tamamı tamamlandı:

| Görev | Konu | Kümülatif test sayısı |
|---|---|---|
| QODR-0031 | Report DB Şeması + Mimari Karar | 111 (58 Api + 53 Worker) |
| QODR-0032 | Report İçerik Modeli | 114 (61 Api + 53 Worker) |
| QODR-0033 | Markdown + DOCX Renderer'ları | 118 (65 Api + 53 Worker) |
| QODR-0034 | PDF Renderer + ReportGenerationWorker + API endpoint'leri | 128 (75 Api + 53 Worker) |
| QODR-0035 | Report Retention Temizleme Job'u | **131** (78 Api + 53 Worker) |

**Toplam: 131 otomatik test, hepsi geçiyor (Sprint 3 kapanışındaki
108'den +23 test).**

Ortak kabul kriterlerinin durumu:
1. ✅ `POST /api/reports` ile `Report` `Queued` olarak yazılır ve arka
   planda (in-process kuyruk üzerinden) işlenir (QODR-0034).
2. ✅ Markdown, DOCX ve PDF'in üçü de üretilebilir; her biri 8 bölümü
   içerir (QODR-0032/0033/0034; gerçek PDF üretimi `%PDF` magic byte'ı
   ile doğrulandı).
3. ✅ `GET /api/reports/{reportId}/download` doğru content-type ile
   döner (QODR-0034).
4. ✅ Üretim başarısız olduğunda `Status=Failed`, `retry` ile
   `Completed`'a ulaşır — hem gerçek bir hata senaryosu (var olmayan
   `ScanRunId`) hem de retry akışı ayrı ayrı test edildi (QODR-0034).
5. ✅ 180 günden eski raporlar retention job'u tarafından temizlenir
   (QODR-0035).
6. ✅ Fixture/entegrasyon testleriyle doğrulama yapıldı; her alt görev
   sonrası canlı Podman stack'te `podman compose build/up api` ile
   container'ın (QuestPDF/OpenXml dahil yeni bağımlılıklarla) temiz
   başladığı doğrulandı.

Önemli mimari not: Rapor üretimi, Sprint 3'ün RabbitMQ/Worker
mesajlaşma deseninden bilinçli olarak ayrıldı — yalnızca zaten DB'de
duran veriyi dönüştürdüğü için Api içinde in-process bir kuyrukla
(`System.Threading.Channels` + `BackgroundService`) işleniyor (bkz.
`architecture/report-uretimi-mimarisi.md`, QODR-0031).

Açık kalan tek nokta (Sprint 1'den beri devam eden): canlı Podman
stack'teki admin kullanıcısının şifresi bu ortamda bilinmiyor; bu
nedenle gerçek HTTP tarayıcı/manuel doğrulaması kullanıcıya kalmıştır.
Otomatik testler (`WebApplicationFactory` + gerçek renderer'lar/dosya
sistemi) bunun yerine güçlü bir güvence sağlıyor.

Sonraki adım: Sprint 5 (Policy Lite & Governance) — kullanıcı onayıyla
planlanacak.
