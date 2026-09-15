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
