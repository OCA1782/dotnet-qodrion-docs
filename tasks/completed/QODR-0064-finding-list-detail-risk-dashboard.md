## QODR-0064 — Finding List/Detail + Risk Dashboard

Tür: Feature
Öncelik: High
Tahmini efor: 1.5 gün
Parent: QODR-0060 (Sprint 9 planı)
Bağımlılık: QODR-0061 (Foundation), QODR-0063 (Scan Result Overview'dan buraya link verilir)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`web/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 4, ekran 7-8):
- **Finding List / Detail**: Bulgu yönetimi (evidence/severity/status'a
  göre), durum değişikliği, sahip atama, accepted risk, suppress,
  evidence detayı.
- **Risk Dashboard**: Kategori skoru, Legacy Obsolescence Index, gate
  sonucu.

Mevcut durum (backend gerçeği):
- `GET /api/scans/{scanId}/findings` — `severity`/`category`/`status`
  filtreleri + `skip`/`take` sayfalama.
- `GET /api/findings/{findingId}` — tekil detay.
- `PATCH /api/findings/{findingId}/status` — `FindingLifecycleStatus`:
  `Open → InReview` (Reviewer+), `InReview → AcceptedRisk` (yalnızca
  Approver, `Reason`+`ExpiresAt` zorunlu, 90 gün üst sınır — backend
  kontrol ediyor), `InReview → Suppressed` (Approver, `Reason`+
  `ExpiresAt` zorunlu), `→ FalsePositive`, `Fixed`/`Reopened` (sistem
  tarafından scan sonucu otomatik atanır, kullanıcı bu ikisine manuel
  geçiş yapamaz — backend'in izin verdiği geçişlerle sınırlı kalınır).
  **"Sahip atama" (owner assignment) backend'de yok** — kapsam dışı
  (aşağıya bkz.).
- `GET /api/scans/{scanId}/risk-score` — QODR-0063'te zaten tüketiliyor
  (Scan Result Overview); bu görev aynı endpoint'i daha detaylı bir
  "Risk Dashboard" görünümünde (heatmap dahil) sunar.
- **Risk heatmap (kategori × severity kırılımı) için ayrı bir endpoint
  yok** — `RiskHeatmapSection` yalnızca `ReportContentBuilder`
  (rapor üretimi) içinde iç kullanım için var, bir API endpoint'i
  olarak dışa açılmamış. Bu görev, heatmap'i **client-side** olarak
  `GET /api/scans/{scanId}/findings`'in TÜM sonuçlarından (sayfalama
  olmadan, `take` üst sınırı 200 — bu sınırın altında kalan projeler
  için doğru çalışır, üstü için kapsam dışı not edilir) kategori ×
  severity grupla/say işlemiyle client'ta hesaplar.

Kapsam:
- **Finding List** (`(app)/scans/{scanId}/findings`): Tablo (RuleId,
  Title, Category, Severity badge, Confidence, LifecycleStatus badge,
  FilePath). Severity/Category/Status filtreleri (shadcn Select),
  sayfalama (skip/take, "sonraki/önceki" butonları).
- **Finding Detail** (dialog veya ayrı sayfa): Tüm alanlar + evidence
  bilgisi (`EvidenceType`/`EvidenceHash`/`AnalyzerName`/
  `RemediationHint`). Durum değişikliği aksiyonları — backend'in izin
  verdiği geçişlere göre koşullu butonlar (`Open` iken "Start Review";
  `InReview` iken Approver için "Accept Risk"/"Suppress" — `Reason`
  + `ExpiresAt` inputlu bir Dialog; herkese `Reviewer+` için
  "Mark False Positive").
- **Risk Dashboard** (`(app)/scans/{scanId}/risk-dashboard`): Genel
  skor + gate (QODR-0063'ten paylaşılan bileşen), 5 faktör kartı
  (Severity/BusinessCriticality/BlastRadius/TestCoverageRisk/
  Confidence), Legacy Obsolescence Index + kategori, client-side
  hesaplanan kategori × severity heatmap (basit renkli tablo/grid).

Kapsam dışı:
- Sahip (owner) atama — backend'de karşılık yok.
- 200'den fazla bulgulu bir scan için tam/doğru heatmap (sayfalama
  sınırı nedeniyle) — büyük ölçekli projelerde bu, gerçek bir heatmap
  API endpoint'i gerektirir (Faz 2+ takip notu, bu görevde
  uygulanmaz).

Kabul kriterleri:
1. Finding List, gerçek `GET /api/scans/{scanId}/findings` verisini
   filtrelenebilir/sayfalanabilir şekilde gösterir.
2. Bir Reviewer, `Open` bir bulguyu `InReview`'a taşıyabilir; bir
   Approver, `InReview` bir bulguyu (Reason+ExpiresAt ile)
   `AcceptedRisk`/`Suppressed` yapabilir.
3. Reviewer (Approver olmayan) bir kullanıcı için "Accept Risk"/
   "Suppress" aksiyonları UI'da gizlenir (yalnızca UX — backend zaten
   403 döner).
4. Risk Dashboard, gerçek risk skorunu/gate'i/LOI'yi ve doğru
   hesaplanmış bir kategori × severity heatmap'i gösterir.

Doğrulama:
- `npm run build`.
- Gerçek Podman stack üzerinde manuel doğrulama: gerçek bulgulu bir
  scan üzerinde filtreleme, durum değişikliği (Reviewer ve Approver
  rolleriyle ayrı ayrı) ve Risk Dashboard'ın doğru veriyi gösterdiği
  doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

### Uygulanan

Backend değişikliği gerekmedi — `GET /api/scans/{scanId}/findings`,
`GET /api/findings/{findingId}`, `PATCH /api/findings/{findingId}/status`
zaten mevcuttu ve görev kapsamı için yeterliydi.

- **`web/lib/api.ts`**: `FindingResponse`/`FindingFilters`,
  `listScanFindings`, `getFinding`, `updateFindingStatus` eklendi.
- **`web/lib/roles.ts`**: `canReviewFindings()` (Admin/Reviewer/Approver
  — `Open→InReview` ve `→FalsePositive`) ve `canApproveFindings()`
  (yalnızca Admin/Approver — backend'in `isApprover` kontrolüyle
  birebir, **Reviewer tek başına yeterli değil**) eklendi.
- **`web/lib/queries/use-findings.ts`** (yeni): `useScanFindings`,
  `useFinding`, `useUpdateFindingStatus` (başarı sonrası ilgili liste/
  detay query'lerini invalidate eder).
- **Paylaşılan bileşenler çıkarıldı** (DRY — QODR-0062/0063'te
  `scan-status-badge.tsx` ve scan sonucu sayfasında tekrar eden gate
  rozeti/faktör kırılımı kodu tek yerde toplandı):
  `components/scans/gate-badge.tsx` (`GateBadge`),
  `components/scans/risk-factor-grid.tsx` (`RiskFactorGrid`) — hem
  `scans/[scanId]/page.tsx` hem yeni Risk Dashboard bunları kullanıyor.
- **`components/findings/severity-badge.tsx`** (yeni): `SeverityBadge`,
  `LifecycleStatusBadge`.
- **`components/findings/finding-detail-dialog.tsx`** (yeni): tüm
  finding alanları + evidence; role'e ve mevcut `lifecycleStatus`'a göre
  koşullu aksiyon butonları (`İncelemeye Al`, `Riski Kabul Et`/
  `Suppress` — Reason+ExpiresAt inputlu inline form, max 90 gün —
  `Yanlış Pozitif`, backend'in "herhangi bir durumdan" kuralına uygun
  şekilde her zaman kullanılabilir).
- **`app/(app)/scans/[scanId]/findings/page.tsx`** (yeni): Finding List
  — Severity/Category/Status filtreleri (shadcn Select), skip/take
  sayfalama, satıra tıklayınca Finding Detail dialog'u açılır. URL'deki
  `?severity=` parametresi (QODR-0063'ün "Top Critical Findings"
  linkinden gelen) başlangıç filtresi olarak okunur.
- **`app/(app)/scans/[scanId]/risk-dashboard/page.tsx`** (yeni): Risk
  Skoru (paylaşılan `GateBadge`/`RiskFactorGrid`) + client-side
  hesaplanan kategori × severity heatmap (`GET .../findings?take=200`
  sonuçlarından gruplanır, renk yoğunluğu bulgu sayısına göre).
- `scans/[scanId]/page.tsx`'e "Risk Dashboard" linki eklendi (QODR-0063'ten
  bu yana var olan "Top Critical Findings" linkinin yanına).

### Doğrulama

- `podman compose build web`: başarılı, 0 tip/derleme hatası.
- Gerçek Podman stack + gerçek tarayıcı (Claude in Chrome), üç gerçek
  finding'i olan bir scan üzerinde (QODR-0063'te oluşturulan) 3 farklı
  rolle uçtan uca doğrulama:
  - **Reviewer**: Finding List'te filtreler ve tüm 3 bulgu doğru
    göründü. `Open` bir bulguyu açıp "İncelemeye Al" ile `InReview`'a
    taşıdı — gerçek `PATCH` çağrısı (200), diyalog ve arkasındaki tablo
    satırı anında güncellendi. Yalnızca "Yanlış Pozitif" görünür
    kaldı, "Riski Kabul Et"/"Suppress" doğru şekilde gizliydi.
  - **Approver**: Aynı `InReview` bulguyu açtığında "Riski Kabul Et"/
    "Suppress"/"Yanlış Pozitif" üçü de göründü. Reason + ExpiresAt
    (90 gün sınırlı) formunu doldurup "Riski Kabul Et"i onayladı —
    gerçek `PATCH` (200), durum `AcceptedRisk`'e geçti (amber rozet),
    hem dialog hem tablo satırı anında güncellendi.
  - **Viewer**: Aynı sayfaları görüntüleyebildi (liste + detay), ama
    Finding Detail dialog'unda **hiçbir aksiyon butonu** görünmedi
    (footer tamamen boş) — yalnızca UX gizleme, gerçek yetkilendirme
    backend'de.
  - **Risk Dashboard**: gerçek risk skoru (`Warn (65)`, 5 faktör, LOI 8
    Düşük) ve doğru hesaplanmış heatmap (Test/Medium=1, DockerCi/
    High=1, DockerCi/Medium=1, diğer tüm hücreler 0) gerçek veriyle
    doğrulandı.

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Finding List filtrelenebilir/sayfalanabilir gerçek veri gösterir | ✅ |
| 2 | Reviewer Open→InReview, Approver InReview→AcceptedRisk/Suppressed yapabilir | ✅ gerçek PATCH çağrılarıyla doğrulandı |
| 3 | Reviewer (Approver olmayan) için Accept/Suppress gizli | ✅ (Viewer için de tüm aksiyonlar gizli — ek doğrulama) |
| 4 | Risk Dashboard gerçek skor/gate/LOI + doğru heatmap gösterir | ✅ |

Ek not: Bu görevde ayrıca üç yeni test kullanıcısı (Reviewer, Approver;
Viewer QODR-0062'den zaten vardı) oluşturuldu — bu, kalıcı bir repo
değişikliği değil, yalnızca bu doğrulama oturumunun local dev
veritabanına eklenen disposable test verisidir.
