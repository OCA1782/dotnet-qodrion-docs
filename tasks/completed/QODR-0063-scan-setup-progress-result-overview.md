## QODR-0063 — Scan Setup + Scan Progress + Scan Result Overview

Tür: Feature
Öncelik: High
Tahmini efor: 1.5 gün
Parent: QODR-0060 (Sprint 9 planı)
Bağımlılık: QODR-0061 (Foundation), QODR-0062 (Dashboard — proje detayından buraya link verilir)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`web/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 4, ekran 4-6):
- **Scan Setup**: Scan tipi + analyzer seçimi, build/test opsiyonu,
  timeout.
- **Scan Progress**: Canlı job takibi (queued/running/partial/fail),
  retry/cancel.
- **Scan Result Overview**: Genel skor, gate, top risk, quick win.

Mevcut durum (backend gerçeği — bu görevde UI, mevcut API'nin fiilen
sunduğuyla sınırlı tutulur):
- `POST /api/projects/{projectId}/scans` yalnızca `Path` (gerçek yerel
  path — istekte taşınır, DB'ye yazılmaz) alır; analyzer SEÇİMİ,
  build/test opsiyonu veya timeout parametresi **desteklemez** — Worker
  her zaman `ScanOrchestrator.DefaultAnalyzers`'ın tamamını çalıştırır.
- `GET /api/scans/{scanId}` — `Status`/`Profile`/`ScoreSummaryJson`
  döner; retry/cancel endpoint'i **yok**.
- `GET /api/scans/{scanId}/risk-score` — skor, gate, 5 faktör kırılımı,
  Legacy Obsolescence Index.
- `GET /api/scans/{projectId}/scans` (QODR-0062'de eklenir) — proje
  scan geçmişi.

Kapsam:
- **Scan Setup** (`(app)/projects/{id}/scan/new`): gerçek path girişi
  (QODR-0007 ilkesi — form her scan'de yeniden istenir, hiçbir yerde
  kalıcı saklanmaz), `POST /api/projects/{projectId}/scans` çağrısı.
  **Kapsam daraltması (bilinçli)**: Analyzer seçimi/build-test opsiyonu/
  timeout alanları backend'de desteklenmediğinden, bu UI'da
  gösterilmez — yalnızca "Full Scan" (backend'in tek desteklediği
  profil) başlatılabilir. Bu, v6.1'in ekran spesifikasyonunun UI
  tarafında backend'in gerçek yeteneğinden daha geniş olduğu bir
  durumdur; form alanları backend'e eklendiğinde genişletilebilir
  (Faz 2+ takip notu, bu görevde uygulanmaz).
- **Scan Progress** (`(app)/scans/{scanId}`): TanStack Query
  `useQuery` ile `GET /api/scans/{scanId}`'i **polling** eder
  (`refetchInterval` — ör. 2sn, `Status` terminal bir durumda
  [`Completed`/`PartialCompleted`/`Failed`/`Cancelled`] olduğunda
  durur). Durum rozeti (Badge — Queued/DiscoveryRunning/
  AnalyzerRunning/RiskScoring/Completed/PartialCompleted/Failed/
  Cancelled). **Retry/Cancel butonu yok** (backend'de karşılığı yok —
  kapsam dışı, aşağıya bkz.).
- **Scan Result Overview** (`(app)/scans/{scanId}/results` veya aynı
  sayfanın `Completed` durumundaki hali): `GET /api/scans/{scanId}/
  risk-score` ile genel skor + gate rozeti (Pass/Warn/Block, renk
  kodlu) + 5 faktör kırılımı + Legacy Obsolescence Index/kategori.
  "Top Critical Findings"/"Quick Wins" için QODR-0064'ün Finding List
  ekranına filtreli link (ör. `?severity=Critical,High`).

Kapsam dışı:
- Analyzer seçimi, build/test opsiyonu, timeout UI'ı (backend
  desteklemiyor — yukarıda gerekçelendirildi).
- Retry/Cancel aksiyonu (backend'de endpoint yok).
- Finding List/Detail'in kendisi (QODR-0064).

Kabul kriterleri:
1. Kullanıcı proje detayından bir scan başlatabilir; `POST /api/
   projects/{projectId}/scans` çağrısı yapılır ve kullanıcı Scan
   Progress ekranına yönlendirilir.
2. Scan Progress ekranı, gerçek bir scan'in durumunu (Queued →
   AnalyzerRunning → Completed, gerçek Podman stack'te) canlı olarak
   (polling ile, sayfa yenilemeden) gösterir.
3. Scan tamamlandığında (`Completed`/`PartialCompleted`), Scan Result
   Overview gerçek risk skorunu/gate sonucunu/LOI'yi gösterir.
4. `Failed` durumundaki bir scan için `Reason` (varsa) kullanıcıya
   gösterilir.

Doğrulama:
- `npm run build`.
- Gerçek Podman stack üzerinde manuel doğrulama: gerçek bir proje
  import edilip scan başlatılır, Scan Progress'in canlı güncellendiği
  (network sekmesinde polling istekleri gözlemlenerek) ve sonuçta Scan
  Result Overview'ın doğru veriyi gösterdiği doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

### Uygulanan

Backend değişikliği gerekmedi — gereken tüm endpoint'ler
(`POST /api/projects/{id}/scans`, `GET /api/scans/{scanId}`,
`GET /api/scans/{scanId}/risk-score`, `GET /api/projects/{id}/scans`)
zaten mevcuttu.

- **`web/lib/api.ts`**: `getProject`, `getScan`, `startScan` eklendi.
- **`web/lib/roles.ts`** (yeni): `canManageProjects()` — Dashboard'da
  zaten var olan inline rol kontrolü buraya çıkarıldı (proje detayında
  da aynı kural gerektiğinden, tekrar yerine paylaşılan bir yardımcı).
- **`web/lib/queries/use-projects.ts`**: `useProject(id)` eklendi.
- **`web/lib/queries/use-scan.ts`** (yeni): `useScan(scanId)` — terminal
  duruma (`Completed`/`PartialCompleted`/`Failed`/`Cancelled`) ulaşana
  kadar 2 saniyede bir polling yapan `refetchInterval`; `useStartScan
  (projectId)` mutation'ı.
- **`web/components/scans/scan-status-badge.tsx`** (yeni):
  `LastScanCell`'den (QODR-0062) çıkarılan, bir scan'in durumunu/gate
  rozetini gösteren paylaşılan bileşen — hem Dashboard'da hem proje
  detayının scan geçmişi tablosunda kullanılıyor.
- **`web/app/(app)/projects/[id]/page.tsx`** (yeni): Proje detayı — ad/
  domain/kritiklik, scan geçmişi tablosu (her satır `ScanStatusBadge` +
  scan detayına link), rol bazlı "Yeni Scan Başlat" butonu.
- **`web/app/(app)/projects/[id]/scan/new/page.tsx`** (yeni): Scan
  Setup — yalnızca path girişi (backend analyzer seçimi/timeout
  desteklemediğinden, görev dosyasındaki bilinçli kapsam daraltması
  korunarak), yalnızca "Full Scan" başlatılabilir, başarılı olunca
  `/scans/{scanId}`'e yönlendirme.
- **`web/app/(app)/scans/[scanId]/page.tsx`** (yeni): Scan Progress +
  Result Overview — `useScan` ile polling, terminal olmayan durumlarda
  "Scan çalışıyor: {status}" mesajı; `Failed` için `scoreSummaryJson`
  içindeki `reason` alanı parse edilip gösterilir; `Cancelled` için
  basit bilgi mesajı; `Completed`/`PartialCompleted` için risk skoru,
  5 faktör kırılımı, Legacy Obsolescence Index/kategori ve QODR-0064'ün
  Finding List ekranına (henüz yok) filtreli bir "Top Critical
  Findings" linki (görev dosyasının önerdiği ileri referans).
- **Dashboard** (`(app)/page.tsx`): proje adı artık `/projects/{id}`'e
  link veriyor; inline rol kontrolü `canManageProjects()`'e taşındı.

### Doğrulama

- `podman compose build web`: başarılı, 0 tip/derleme hatası.
- Gerçek Podman stack + gerçek tarayıcı (Claude in Chrome) ile uçtan
  uca doğrulama:
  - Proje detay sayfası: mevcut (Failed) scan geçmişi doğru göründü,
    "Yeni Scan Başlat" ile Scan Setup'a gidildi.
  - **Gerçek bir "Completed" scan senaryosu** (QODR-0062'de ortam
    kısıtı nedeniyle tetiklenemeyen durum): `podman cp` ile gerçek bir
    `.csproj` içeren kaynak (`src/Qodrion.Worker`) hem `api` hem
    `worker` konteynerine `/tmp/scan-target` olarak kopyalandı (kalıcı
    bir compose/volume değişikliği yapılmadan, yalnızca doğrulama
    amaçlı). Bu path ile başlatılan scan gerçekten `Queued` →
    `Completed` durumuna geçti (3 gerçek finding bulundu).
  - Scan Progress sayfası, "Queued" durumunu canlı yakaladı ("Scan
    çalışıyor: Queued", 2sn polling mesajı).
  - Scan tamamlandığında Result Overview gerçek veriyi gösterdi:
    "Completed" rozetiyle, gate `Warn (65)`, 5 faktör kırılımı
    (Severity 70, Business Criticality 50, Blast Radius 40, Test
    Coverage Risk 100, Confidence 87), Legacy Obsolescence Index 8
    (Düşük).
  - Dashboard'daki "Son Scan" sütunu da aynı `Warn (65)` rozetini
    gösterdi — QODR-0062'de yalnızca statik olarak doğrulanabilen
    gate-skoru rozeti kod yolu artık gerçek veriyle de doğrulandı.
  - Daha önce (QODR-0062'de) `PathNotFound`/`NoRecognizedDotNetProjectFiles`
    ile başarısız olan scan'ler için "Failed" rozeti + `Sebep: ...`
    mesajı doğru göründü.
  - "Top Critical Findings" linkine gidildiğinde, hedef sayfa henüz
    var olmadığından (QODR-0064'ün kapsamı) Next.js'in standart 404
    sayfası göründü — çökme/hata yok, beklenen ileri referans.

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Proje detayından scan başlatılabilir, Progress'e yönlendirir | ✅ |
| 2 | Scan Progress gerçek durumu canlı (polling) gösterir | ✅ Queued yakalandı, network'te 2sn polling doğrulandı |
| 3 | Tamamlanan scan için risk skoru/gate/LOI gösterilir | ✅ gerçek `Completed` scan ile |
| 4 | `Failed` scan için `Reason` gösterilir | ✅ (`PathNotFound`, önceki `NoRecognizedDotNetProjectFiles`) |

Ek not: Bu ortamda `api`/`worker` konteynerlerine host dosya sistemi
mount edilmediğinden, gerçek bir "Completed" senaryosu test etmek için
konteyner içine `podman cp` ile geçici bir kaynak kopyalandı — bu,
docker-compose.yml'de kalıcı bir değişiklik değildir, yalnızca bu
doğrulama oturumu için konteyner dosya sistemine yapılan geçici bir
ekleme (konteyner yeniden oluşturulduğunda kaybolur).
