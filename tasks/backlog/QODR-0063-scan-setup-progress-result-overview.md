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
