# QODR-0171 — FindingEvidence, RepositorySnapshot, RiskScore scope/thresholds_json

Durum: **uygulandı ve doğrulandı** (2026-12-04; backend 749/749 Docker+PostgreSQL, web test+typecheck+lint; **GitHub CI ve E2E push sonrası doğrulanmalı**). Kaynak: v6.1 §13 (veri modeli), `architecture/qodr-0166-v61-izlenebilirlik-matrisi.md`.

## Kapsam ve kararlar
| v6.1 §13 | Uygulama |
|---|---|
| `FindingEvidence` (id, finding_id, evidence_type, location, snippet_hash, redacted_snippet) | Tablo `FindingEvidences` (DbSet adı `FindingEvidences`; `FindingEvidence` tip adıyla çakışır). Her bulgu için bir satır: `Location` = `dosya[:satır[-satır]]`, `SnippetHash` = analizör kanıt hash'i (Gitleaks'te sır değerinin hash'i; değer asla saklanmaz), `RedactedSnippet` ≤ 500 karakter (kırpılır). Bulgu silinince CASCADE. Politika filtresine takılan bulgunun kanıtı yazılmaz; incremental carry-forward bulgularının kanıtı (bağlam dahil) taşınır. |
| `RepositorySnapshot` (id, project_id, commit_sha, branch, file_hash_index, artifact_ref) + `ScanRun.snapshot_id` | Tablo `RepositorySnapshots` + `ScanRun.SnapshotId` (FK, SetNull) + idx `(ProjectId, CreatedAtUtc)` (= idx_snapshot_project_time). **Worker** `GitRepositoryInfo` ile clone silinmeden önce HEAD commit/dal bulur (`ScanCompleted.CommitSha/Branch`, opsiyonel → geriye dönük uyumlu; Git yoksa/commit yoksa null, detached HEAD'de dal null); **API** kimlik ya da dosya dizini varsa snapshot yazar. `ScanRunResponse.commitSha/branch` döner. |
| `RiskScore` scope_type/scope_id/thresholds_json + idx_score_scope | `ScopeType` (şimdilik "Scan"), `ScopeId` (= ScanRunId), `ThresholdsJson` `{warn, block, criticalSecurityAutoBlock, source: default\|tenant}` (gate'in HESAPLANDIĞI eşikler; sonradan değişse de denetlenebilir). `GET /api/scans/{id}/risk-score` bunları döner. idx `(ScopeType, ScopeId)`. Tek-scan-tek-skor `ScanRunId` unique'i korunur. |
| Raporlar kanıtı yeni modelden okur | `ReportContentBuilder` kanıt ekini `FindingEvidences`'tan okur; kayıt yoksa (geri doldurulmamış) `Finding` alanlarına düşer. |
| API | `GET /api/findings/{id}` yanıtında `evidence[]` (OpenAPI + TS tipleri + UI "Kanıt (konum)" bölümü). Liste uçları kanıtı döndürmez (yük). |

### Bilinçli sapmalar (v6.1'den)
1. **file_hash_index:** tam dosya→hash dizini büyük ve geçici (7 gün retention, QODR-0119) olduğundan `ScanRun.FileHashesJson`'da kaldı (incremental scan oradan okur). Snapshot'ta dizinin **özeti** tutulur: `FileCount` + `FileHashIndexSha256` (sıralı çiftlerin SHA256'sı; kalıcı, sıra bağımsız). `artifact_ref` kaynak arşivi saklanmadığından (code no-storage) rezerve/null.
2. **redacted_snippet:** kolon, uzunluk sınırı ve mesaj alanı (`ScanFindingMessage.RedactedSnippet`) hazır; **Worker şimdilik doldurmaz** — güvenilir redaction/AST dilimleme QODR-0170'tir. O zamana dek `RedactedSnippet` null'dır (yanlışlıkla sır sızdırmamak için).
3. **Tenant kolonu yok:** `FindingEvidences`/`RepositorySnapshots` tenant'a Finding/Project üzerinden bağlanır (mevcut `Finding`/`ScanRun` deseni).
4. `Finding.EvidenceType/EvidenceHash` geriye dönük uyumluluk için kaldı (API sözleşmesi, mevcut testler); tek doğruluk kaynağı yeni tablo, eskiler ayna.

## Migration
`20261204165440_AddFindingEvidenceRepositorySnapshotRiskScope`: 2 tablo + 4 kolon + indeksler/FK. **Geri doldurma:** mevcut her bulgu için `FindingEvidences` satırı (tip, konum, hash; bağlam NULL), mevcut `RiskScores.ScopeId = ScanRunId` (eşikler bilinmediğinden `ThresholdsJson` NULL). `gen_random_uuid()` PostgreSQL 13+ (compose: 16).

## Testler
- Api `FindingEvidenceAndSnapshotTests` (12): kanıt satırları (konum biçimleri, hash, kırpma, politika filtresi, carry-forward), snapshot (kimlik, dizin özeti, sıra bağımsız parmak izi, kimlik yoksa snapshot yok, bozuk dizin), RiskScore scope + varsayılan/tenant eşikleri, rapor kanıt eki (yeni model + eski satır fallback'i), API (bulgu detayı evidence, scan commit/branch, risk-score scope/thresholds).
- Api `FindingEvidenceMigrationTests` (**GERÇEK PostgreSQL**): önceki migration'a kadar şema → eski satırlar ham SQL → son migration → kanıt/risk skoru geri dolduruldu; CASCADE.
- Worker `GitRepositoryInfoTests` (4, gerçek git): commit+dal (kök ve alt klasör), detached HEAD, commit'siz depo, Git olmayan klasör (hata yok).
- Web: bulgu diyaloğu kanıt bölümü (var/yok), `contract.test.ts` (FindingEvidenceResponse sözleşme kilidi); ScanRunResponse sözleşmesi güncellendi.
- OpenAPI anlık görüntüsü + `openapi.d.ts` güncellendi (`FindingResponse.evidence`, `ScanRunResponse.commitSha/branch`, `RiskScoreResponse` DTO alanları; detay ucuna `.Produces<FindingResponse>()`).

## Doğrulama (2026-12-04, Docker)
Backend **749 test, 0 hata, 0 atlama** (Api 565, Worker 176, WindowsAgent 8; PostgreSQL testleri dahil); satır kapsamı Api %94,0 · Worker %92,5 · WindowsAgent %82,5. Web: bkz. DEVIR-NOTU (tam takım sonucu). E2E koşulmadı.

## Kalanlar
Worker'ın redakte bağlam üretmesi (QODR-0170); `RiskScore` modül/kategori kapsamları; snapshot'ın UI'da gösterimi (şimdilik yalnız API); `RepositorySnapshots` için retention kararı (kimlik verisi, kalıcı; ihtiyaç olursa ayrı görev).
