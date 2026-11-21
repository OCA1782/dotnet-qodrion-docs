# QODR-0059 — MVP Çıkış Kriterleri Kontrol Listesi

Tarih: 2026-09-15
Sprint: 8 (Beta Hardening) — kapanış görevi

v6.1 bölüm 19'daki 7 kategori, kanıt referanslarıyla birlikte
aşağıda değerlendirilmiştir. Not (görev dosyasında da belirtildiği
gibi): v6.1'in kendi tablo yapısında "Report" satırı aslında
redaction/RBAC/audit gibi güvenlik-bitişik konuları, "Remediation"
satırı ise rapor üretim akışını kapsıyor — bu doküman, isimlendirme
karışıklığını çözmek için her satırın YANINA gerçek modül karşılığını
da yazar.

## 1. Product — ✅ Karşılandı

**Çıkış kriteri**: Kullanıcı .NET Framework 4.0+ veya modern .NET
projeyi import edip scan başlatabilir.

- `POST /api/projects` (import) — QODR-0007.
- `POST /api/projects/{projectId}/scans` (scan başlatma) —
  `src/Qodrion.Api/Scans/ScanEndpoints.cs`.
- `.NET Framework 4.0+` tespiti: `LegacyDotNetAnalyzerTests.
  ClassicFramework40_ProducesCriticalEolFinding` (v4.0'dan v4.8.1'e
  kadar tüm klasik sürümler + modern `net5.0`+ sürümleri kapsanıyor).
- Uçtan uca (Api → RabbitMQ → Worker → analyzer'lar → Api) akış,
  QODR-0056'nın performans ölçümünde gerçek bir repo (Polly, 105.925
  LOC) üzerinde fiilen çalıştırılıp doğrulandı.

## 2. Risk — ✅ Karşılandı (güncellendi: bkz. "2026-10-05 güncellemesi")

**Çıkış kriteri**: 30 MVP kuralı çalışır; canonical finding schema ile
bulgu üretir.

**Durum MVP kapanışında (2026-09-15, orijinal metin)**: `BuiltInRuleCatalog`'da
(Api) 26 `RuleId` tanımlıydı (Architecture 5, Security 5,
ConfigDependency 5, Legacy 5, DockerCi 3, Test 3). QODR-0055'in gerçek
repo doğrulaması sırasında ampirik olarak doğrulandı ki Security
kategorisindeki 5 kuraldan yalnızca `QD-DOTNET-SEC-001`
(`GitleaksSecretScanner`) fiilen bir analyzer tarafından üretiliyordu —
`SEC-002` (auth attribute eksikliği), `SEC-003` (CORS), `SEC-004`
(weak crypto), `SEC-005` (SQL injection) katalogda tanımlı ama hiçbir
analyzer bunları üretmiyordu. Fiilen üretilen benzersiz `RuleId` sayısı
22'ydi (26 değil, 30 hiç değil).

Canonical finding schema (`Finding` record — `RuleId/Title/Category/
Severity/Confidence/FilePath/LineStart/LineEnd/EvidenceType/
EvidenceHash/AnalyzerName/AnalyzerVersion/RemediationHint`) o zaman da
tutarlı şekilde her analyzer tarafından üretiliyordu — bu kısım o
zaman da tam karşılanıyordu.

### 2026-10-05 güncellemesi — Faz 2 takibi tamamlandı

Aşağıda önerilen Faz 2 takibi iki ayrı post-MVP sprintte fiilen
uygulandı:

- **QODR-0085** — 4 eksik Security analyzer'ı (auth attribute kontrolü,
  CORS policy kontrolü, weak crypto tespiti, SQL injection heuristiği)
  eklendi; `SEC-002..005` artık fiilen bir analyzer tarafından
  üretiliyor. Security kategorisi 5/5 fiilen üretilir hale geldi.
- **QODR-0121** — 9 yeni kural eklendi (`QD-DOTNET-QUAL-001..005` — yeni
  bir `Maintainability` analyzer/kategorisi, `QD-CICD-001/002`,
  `QD-DOTNET-TEST-003/004`). Katalog 26'dan **35 kurala** çıktı (7
  kategori: Architecture 5, ConfigDependency 5, DockerCi 5, Legacy 5,
  Maintainability 5, Security 5, Test 5).
- **QODR-0135** — Golden Repo fixture'ı bu 9 yeni kuralı kapsayacak
  şekilde genişletildi (30 → 38 beklenen bulgu); gerçek ölçülen
  Critical/High precision **%100** (TP=16, FP=0), 35 kuralın 29'u
  fixture'da kapsanıyor (kapsanmayan 6'sı bilinçli: yapısal olarak
  karşılıklı dışlayıcı `TEST-001`/`005` ve henüz Golden Repo'da izole
  tetikleyicisi olmayan diğerleri).

Sonuç: v6.1'in orijinal "30 kural" hedefi sayısal olarak aşıldı (35),
ve MVP kapanışında bilinçli olarak ertelenen Security boşluğu
kapatıldı. Bu kategori artık "tam karşılandı" olarak işaretlenmiştir.

## 3. Security — ✅ Karşılandı

**Çıkış kriteri**: Static risk score, category score, Legacy
Obsolescence Index ve Pass/Warn/Block gate çalışır.

- `RiskScoreCalculator` + `GateEvaluator` — QODR-0027.
- `LegacyObsolescenceIndexCalculator` — QODR-0028.
- Her ikisi de `ScanResultConsumer.HandleMessageAsync` içinde her scan
  sonrası otomatik çalışıyor (bkz. `RiskScores` tablosu, `GateResult`
  alanı).

## 4. Report *(v6.1'deki gerçek karşılığı: redaction/RBAC/audit/retention/Windows Agent)* — ✅ Karşılandı

**Çıkış kriteri**: Code no-storage, redaction, RBAC, audit log,
retention policy ve Windows Agent local-first ilkesi uygulanır.

- **Code no-storage**: Yalnızca `LocalPathHash` (SHA256) persist
  edilir, gerçek path/kod asla DB'ye yazılmaz — QODR-0007 (kod
  incelemesiyle doğrulanmış, `Project.LocalPathHash`).
- **Redaction**: `RedactionMiddleware`/context builder — QODR-0043.
- **RBAC**: Rol yönetimi + policy'ler (`AdminOnly`/`AdminOrApprover`/
  `AdminOrReviewer`/`AdminOrReviewerOrApprover`) — QODR-0006.
- **Audit log**: `AuditLogger`, append-only `AuditLog` tablosu —
  QODR-0010; her kritik aşamada (`RemediationPlanCreated`,
  `DryRunStarted`, vb.) yazılıyor.
- **Retention policy**: `ReportRetentionJob` (QODR-0035),
  `PromptRunRetentionJob` (QODR-0046), `PatchRunRetentionJob`
  (QODR-0052) — hepsi 180 gün, test edilmiş.
- **Windows Agent local-first**: QODR-0057 — native Windows bileşeni
  (konteyner değil), kod içeriği hiçbir zaman mesaj payload'ında
  taşınmaz (test + uçtan uca manuel doğrulama ile kanıtlanmış).

## 5. Remediation *(v6.1'deki gerçek karşılığı: rapor üretim akışı)* — ✅ Karşılandı

**Çıkış kriteri**: DOCX/PDF/Markdown rapor üretimi, history, status,
download ve retry akışı çalışır.

- 3 format renderer — QODR-0033 (Markdown/DOCX), QODR-0034 (PDF).
- `POST /api/reports`, `GET /api/scans/{id}/reports` (history),
  `GET /api/reports/{id}` (status), `GET /api/reports/{id}/download`,
  `POST /api/reports/{id}/retry` — `ReportEndpoints.cs`,
  `ReportEndpointsTests` ile tam kapsanıyor.
- QODR-0058: 150 bulgu, özel karakterler, boş sonuç seti, uzun metin
  alanlarıyla dayanıklılık doğrulandı; gerçek bir Markdown tablo
  bozulması hatası bulunup düzeltildi.

## 6. Quality *(v6.1'deki gerçek karşılığı: remediation plan akışı)* — ✅ Karşılandı

**Çıkış kriteri**: Approve/reject/dry-run/validation/patch-runs akışı
çalışır; ana branch etkilenmez.

- `RemediationPlan`/`PatchRun` şeması + uygunluk kataloğu — QODR-0048.
- Plan API (create/approve/reject + audit) — QODR-0049.
- Worker patch şablonları + dry-run doğrulama — QODR-0050.
- Dry-run tetikleme + sonuç consumer + patch-run API — QODR-0051.
- Retention job — QODR-0052.
- **Ana branch etkilenmez**: Gerçek git branch/commit işlemi hiçbir
  zaman yapılmaz — yalnızca diff METNİ üretilir (bilinçli mimari
  karar, bkz. QODR-0047/QODR-0050).

## 7. Documentation *(v6.1'deki gerçek karşılığı: Golden Repo/gerçek repo doğrulama metrikleri)* — ✅ Karşılandı

**Çıkış kriteri**: Golden Repo precision %85+, real repo Critical/High
recall %75+, false positive %15 altında.

- Golden Repo precision: **%100** (15/15 Critical/High, 30/30 toplam
  bulgu) — QODR-0054.
- Gerçek repo (5 açık kaynak .NET reposu) recall: **%93.5** (58/62,
  bağımsız ground-truth ile) — QODR-0055.
- Gerçek repo false positive oranı: **%3.2** (2/62) — QODR-0055.
- Bonus: QODR-0055 sırasında ciddi bir false-positive kaynağı
  (`GitleaksSecretScanner`'ın tırnaksız değer eşleşmesi) keşfedilip
  düzeltildi — bu düzeltme olmasaydı gerçek false-positive oranı
  **~%90** olacaktı (5 repo genelinde 395 Critical/High bulgunun 356'sı
  yanlış pozitifti).

## Özet Tablo

| # | Kategori | Durum | Ana kanıt |
|---|---|---|---|
| 1 | Product | ✅ Karşılandı | QODR-0007, ScanEndpoints, QODR-0056 |
| 2 | Risk | ✅ Karşılandı (2026-10-05 itibarıyla) | QODR-0012, QODR-0055, QODR-0085, QODR-0121, QODR-0135 (35/35 kural fiilen üretiliyor) |
| 3 | Security | ✅ Karşılandı | QODR-0027, QODR-0028 |
| 4 | Report (redaction/RBAC/audit/retention/Agent) | ✅ Karşılandı | QODR-0006, 0007, 0010, 0035, 0043, 0046, 0052, 0057 |
| 5 | Remediation (rapor üretimi) | ✅ Karşılandı | QODR-0033, 0034, 0058 |
| 6 | Quality (remediation plan akışı) | ✅ Karşılandı | QODR-0048..0052 |
| 7 | Documentation (precision/recall) | ✅ Karşılandı | QODR-0054, 0055 |

**7/7 kategori tam karşılandı** (2026-10-05 itibarıyla). MVP
kapanışında (2026-09-15) Risk kategorisi, dokümante edilmiş bir
bilinçli kapsam farkı nedeniyle (30 hedeflenen kural yerine 22'si
fiilen üretiliyordu) "kısmen karşılandı" olarak işaretlenmişti; bu
görevin önerdiği Faz 2 takibi QODR-0085/0121/0135 ile tamamlanıp
kategori "tam karşılandı"ya yükseltildi (bkz. yukarıda bölüm 2,
"2026-10-05 güncellemesi").

## MVP Kapanış Özeti (Sprint 0-8)

Sprint 0'dan (proje altyapısı) Sprint 8'e (beta hardening) kadar 59
görev (`QODR-0001`-`QODR-0059`, `QODR-0021` bir alt-karar olarak başka
bir göreve gömülü) tamamlandı:

- **Sprint 0-1**: Proje altyapısı, Auth/RBAC, Project Import, Web UI
  temeli, Audit Log temeli.
- **Sprint 2**: 7 analyzer (Architecture/Security/ConfigDependency/
  Legacy/DockerCi/Test), 22 fiilen üretilen kural.
- **Sprint 3**: Scan/Finding DB şeması, orchestration, risk score/gate,
  Legacy Obsolescence Index, finding lifecycle/suppression.
- **Sprint 4**: Report Center — 3 format renderer, retention.
- **Sprint 5**: Policy Lite — kural enable/disable, pipeline filtreleme.
- **Sprint 6**: AI reasoning — PromptRun şeması, redaction, template
  registry, AI endpoint'leri, retention.
- **Sprint 7**: Remediation Lite — plan/patch-run şeması, approve/
  reject/dry-run/patch-run akışı, retention.
- **Sprint 8**: Beta hardening — Golden Repo precision, gerçek repo
  recall/FP (bir ciddi güvenlik-tarama hatası keşfedip düzeltildi),
  performans (~5s / 50k-300k LOC hedefi), Windows Agent minimal
  bileşeni (uçtan uca doğrulandı), rapor render dayanıklılığı (bir
  Markdown tablo hatası keşfedip düzeltildi).

**Toplam test sayısı (bu görev itibarıyla)**: 262 (183 Api + 77 Worker
+ 2 WindowsAgent) — hepsi geçiyor.

**v6.1 dokümanı burada kapanır** (kendi ifadesiyle) — bundan sonraki
çalışma doğrudan task/issue/repository yapısı ve sprint yürütme
çıktılarıdır; yeni bir kapsam revizyon dokümanı planlanmıyor. MVP
kapanışında önerilen Faz 2 kapsamından **eksik Security analyzer'ları**
ve **Golden Repo/precision-recall'un genişletilmesi** post-MVP
sprintlerde (QODR-0060 ve sonrası — N-of-M governance, incremental
scan, retention job'ları, AI reasoning sertleştirme, bağımlılık/güvenlik
denetimleri dahil) fiilen tamamlandı (bkz. yukarıdaki "2026-10-05
güncellemesi"). Faz 2'nin kalan iki kalemi (**Windows Agent derin
semantic analiz**, **gerçek git branch/patch uygulama**) hâlâ bilinçli
olarak kapsam dışıdır — bunlar mimari olarak daha büyük kararlar
gerektirir (bkz. sırasıyla QODR-0057 ve QODR-0047/0050 kararları) ve
ayrı bir sprint planlaması olmadan ele alınmamıştır.

### 2026-11-21 güncellemesi — v6.1 doküman ↔ kod uyum denetimi (QODR-0155)

Bu dosyanın "7/7 kategori tam karşılandı" özeti, v6.1'in madde madde
beklentileriyle (uygulama derinliği, güvenlik sınırları) satır satır
karşılaştırıldığında fazla iyimser bulundu — kategorilerin tamamı
*bir şekilde* mevcut ama birçoğu v6.1'in tarif ettiğinden daha sığ
(ör. analyzer'lar semantic model yerine syntax+isim heuristiği
kullanıyor, retention süreleri yapılandırılamıyor, AI hallucination
guard'ı yalnızca anahtar kelime eşleşmesi). Ayrıca denetim sırasında
5 gerçek güvenlik açığı bulunup düzeltildi (AI endpoint'lerinde tenant
izolasyonu eksikliği, path traversal, Git credential'ların host'a
bağlı olmaması, vb.). Bu satırların **yeniden işaretlenmesi yerine**,
tam karşılaştırma ve düzeltmeler ayrı bir dokümanda tutuluyor:
bkz. `qodr-0155-v6-1-uyum-denetimi.md`. Bu dosyanın yukarısındaki
özgün metin, MVP kapanışının (2026-09-15) ve 2026-10-05
güncellemesinin tarihi kaydı olarak değiştirilmeden bırakılmıştır.
