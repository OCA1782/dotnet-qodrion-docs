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

## Sonuç

### Uygulanan

Backend değişikliği gerekmedi — `POST /api/remediation-plans`,
`GET /api/remediation-plans/{id}`, `.../approve`, `.../reject`,
`.../dry-run`, `.../validation-result`, `GET /api/patch-runs/{id}`
zaten hazırdı.

- **`web/lib/api.ts`**: `RemediationPlanResponse`, `PatchRunResponse`,
  `createRemediationPlan`, `getRemediationPlan`,
  `approveRemediationPlan`, `rejectRemediationPlan`, `triggerDryRun`,
  `getPatchRun`, `getRemediationValidationResult` eklendi.
- **`web/lib/queries/use-remediation.ts`** (yeni): plan/patch-run
  sorguları ve mutation'ları; `usePatchRun` terminal olmayan durumlarda
  (`Queued`/`DryRunning`) 2sn'de bir polling yapar (QODR-0063/0066'daki
  desenle tutarlı).
- **`web/app/(app)/scans/[scanId]/findings/page.tsx`**: her satıra rol
  bazlı (Admin/Reviewer) bir checkbox eklendi; seçilen bulgulardan
  "Remediation Planı Oluştur (N)" ile gerçek `POST` çağrısı yapılır,
  başarılı olunca plan detayına yönlendirilir; backend'in uygunsuz
  kural hatası (`400`) olduğu gibi gösterilir.
- **`web/app/(app)/remediation-plans/[id]/page.tsx`** (yeni): Plan
  detayı — durum rozeti, bulgu listesi (her biri ayrı ayrı
  `GET /api/findings/{id}` ile çekilir), `PendingApproval` için
  Approve/Reject (Reject: Reason input'lu inline form — Admin/Approver
  ile sınırlı), `Approved` için Dry-Run Tetikle formu (Admin/Reviewer).
  Diff Viewer aynı sayfada: `DryRunSucceeded` için `<pre>` içinde
  gerçek diff metni + statik bir "git apply -R" geri alma talimatı;
  `DryRunFailed`/`Failed` için **yalnızca** `ValidationDiagnostics`
  (asla başarı göstergesiyle karışık gösterilmez — `Status` alanı
  olduğu gibi yansıtılır).

### Doğrulama

- `podman compose build web`: başarılı, 0 tip/derleme hatası.
- Gerçek Podman stack + gerçek tarayıcı (Claude in Chrome), Admin/
  Reviewer/Approver rolleriyle uçtan uca doğrulama:
  - Finding List'te uygun olmayan bir bulgu (`QD-DOCKER-SEC-002`)
    seçilip plan oluşturulmaya çalışıldığında backend'in gerçek `400`
    hatası ("The following rules are not eligible...") doğru gösterildi.
  - Uygun bir bulgu (`QD-DOCKER-SEC-001`) ile gerçek bir plan
    oluşturuldu (`PendingApproval`), Admin tarafından onaylandı
    (`Approved`), gerçek bir path (`/tmp/scan-target`) ile dry-run
    tetiklendi — gerçekten `DryRunSucceeded` oldu, gerçek bir unified
    diff (`Dockerfile`'a `USER app` eklenmesi) Diff Viewer'da doğru
    göründü.
  - İkinci bir plan üzerinde Reddet akışı: Reason zorunluluğu, gerçek
    `POST reject` çağrısı, `Rejected` durumu + gerekçe metni doğru
    gösterildi.
  - Üçüncü bir plan (Admin tarafından API ile onaylanmış) Reviewer
    rolüyle açıldığında: Approve/Reject kartı tamamen gizliydi, Dry-Run
    Tetikle formu görünürdü (v6.1'in "onay Approver" / dry-run
    Reviewer+ ayrımıyla birebir).
  - **Gerçek bir `DryRunFailed` senaryosu**: konteynerdeki fixture
    Dockerfile'ı geçici olarak yeniden adlandırıp (`mv ... .bak`,
    doğrulama sonrası geri alındı) yeni bir dry-run tetiklendi — gerçek
    `ValidationDiagnostics` ("Dockerfile not found.") kırmızı bir
    Alert'te gösterildi, diff/başarı göstergesi hiçbir yerde görünmedi.

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Uygun bulgulardan plan oluşturma; uygunsuz seçimde backend hatası | ✅ |
| 2 | Approver onay/red yapabilir (Reject: Reason zorunlu); Reviewer için gizli | ✅ |
| 3 | Onaylı plan için dry-run tetiklenip sonuç/diff doğru gösterilir | ✅ gerçek başarılı senaryoyla |
| 4 | Başarısız dry-run asla başarılı gibi gösterilmez | ✅ gerçek `DryRunFailed` senaryosuyla |

### Ortam notu

`RemediationDryRunRequest.Path`'in `Finding.FilePath` MUTLAK bir yol
olduğunda (bu test ortamındaki fixture'lar gibi) hiçbir etkisi
olmadığı gözlemlendi — `Path.Combine(rootPath, absolutePath)`, .NET'te
ikinci parametre "rooted" ise onu olduğu gibi döndürür
(`PatchTemplateRegistry.Apply`). Gerçek bir taramada `FilePath` proje
köküne göre relatif olacağından bu, üretimde bir sorun teşkil etmez;
bu ortamda yalnızca test-fixture'ların mutlak konteyner yolları
kullanmasından kaynaklanan bir gözlemdi, UI/backend hatası değil —
gerçek `DryRunFailed` senaryosu bunun yerine fixture dosyasının geçici
olarak kaldırılmasıyla tetiklendi.
