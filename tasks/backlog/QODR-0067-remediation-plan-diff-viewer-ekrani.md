## QODR-0067 — Remediation Plan / Diff Viewer Ekranı

Tür: Feature
Öncelik: High
Tahmini efor: 1.5 gün
Parent: QODR-0065 (Sprint 10 planı)
Bağımlılık: Sprint 9 (QODR-0060-0064, foundation + Finding List)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`web/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 4, ekran 10):
Onaylı düzeltme akışı: plan oluşturma, approve/reject, dry-run,
validation sonucu, patch run/diff görüntüleme.

Mevcut durum (backend — hepsi hazır):
- `POST /api/remediation-plans` (AdminOrReviewer) — `{FindingIds,
  Strategy?}`; yalnızca uygunluk kataloğundaki (`RemediationRuleCatalog`)
  kurallara ait bulgular kabul edilir, aksi halde `400`.
- `GET /api/remediation-plans/{id}` (authenticated).
- `POST .../approve` / `POST .../reject` (AdminOrApprover) — reject
  için `Reason` zorunlu.
- `POST .../dry-run` (AdminOrReviewer) — yalnızca `Approved` iken;
  istek gövdesinde gerçek `Path` (DB'ye yazılmaz).
- `GET .../validation-result` (authenticated) — planın en son
  `PatchRun`'ı.
- `GET /api/patch-runs/{id}` (authenticated) — `Status`, `DiffText`
  (diskten okunmuş diff metni), `ValidationDiagnostics`.

Kapsam:
- Finding List'e (QODR-0064) "Create Remediation Plan" aksiyonu —
  seçilen (uygunluk kataloğuna göre işaretli) bulgulardan çoklu seçim
  ile plan oluşturma (`POST /api/remediation-plans`); uygun olmayan bir
  bulgu seçilirse backend'in `400` hatası kullanıcıya gösterilir.
- Remediation Plan Detay (`(app)/remediation-plans/{id}`): plan
  durumu (`PendingApproval`/`Approved`/`Rejected`) badge, bulgu
  listesi. Approver için Approve/Reject butonları (Reject için Reason
  input'lu Dialog). `Approved` durumda Reviewer için "Trigger Dry-Run"
  butonu (gerçek Path input'lu — QODR-0007 ilkesi, kalıcı saklanmaz).
- **Diff Viewer**: `PatchRun.DiffText`'in monospace/syntax-highlight'lı
  (basit bir `<pre>` + shadcn tipografi yeterli, tam bir diff-viewer
  kütüphanesi eklemek bu görevin kapsamı dışında) gösterimi.
  `ValidationDiagnostics` (varsa, `DryRunFailed` durumunda) ayrı bir
  Alert'te gösterilir — **asla `DryRunSucceeded` gibi
  gösterilmez** (backend zaten bunu garanti ediyor, UI yalnızca
  `Status` alanını olduğu gibi yansıtır).
- Dry-run tetiklendikten sonra `PatchRun` durumu için polling (Scan
  Progress'teki desenle tutarlı).

Kapsam dışı:
- Gerçek bir "syntax-highlighted diff" kütüphanesi (ör.
  `react-diff-viewer`) entegrasyonu — düz metin gösterimi yeterli.
- Rollback aksiyonu — backend'de yok (v6.1: yalnızca kullanıcıya
  gösterilecek bir talimat metni, API endpoint'i değil); bu görevde en
  azından statik bir "nasıl geri alınır" metni (ör. `git apply -R`
  önerisi) Diff Viewer'a eklenir.

Kabul kriterleri:
1. Uygun bulgulardan gerçek bir remediation planı oluşturulabilir;
   uygun olmayan bir bulgu seçildiğinde backend hatası doğru gösterilir.
2. Approver, planı onaylayıp/reddedebilir (Reject için Reason
   zorunlu); Reviewer için bu aksiyonlar gizlenir.
3. Onaylı bir plan için dry-run tetiklenip, sonucun (başarılı/
   başarısız) ve diff metninin doğru gösterildiği doğrulanır.
4. Başarısız bir dry-run, asla başarılı gibi gösterilmez —
   `ValidationDiagnostics` açıkça görünür.

Doğrulama:
- `npm run build`.
- Gerçek Podman stack üzerinde manuel doğrulama: gerçek bir plan
  oluşturulup onaylanıp dry-run tetiklenir, hem başarılı hem
  (kasıtlı bozuk bir fixture ile) başarısız senaryo doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
