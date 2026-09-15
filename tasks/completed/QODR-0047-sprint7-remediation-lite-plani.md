## QODR-0047 — Sprint 7: Remediation Lite (Sprint Planı / İndeks)

Tür: Feature (çok parçalı / dalga bazlı — tek session'da bitmez)
Öncelik: High
Tahmini efor: 1 sprint (v6.1 Sprint 7)
Kaynak: v6.1 doküman — bölüm 1/1.1/1.1.2 (AI Katmanı — remediation'a
etkisi), bölüm 2 (PRD-004, PRD-009), bölüm 3 (MVP kapsamı), bölüm 4
(RBAC, Remediation Plan/Diff Viewer ekranı), bölüm 9 (risk model —
finding-seviyesi tier yok), bölüm 11 (Remediation Implementation —
ana spesifikasyon), bölüm 12 (API), bölüm 13 (veri modeli, retention),
bölüm 14 (DryRunValidationJob), bölüm 15 (RBAC/audit), bölüm 16
(Report Center — Remediation Plan bölümü), bölüm 18 (Sprint Backlog,
Sprint 7 satırı), bölüm 19 (MVP çıkış kriterleri).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

### v6.1 Sprint 7 Definition of Done
"Onaysız değişiklik yapılamaz." (bölüm 18 Sprint Backlog tablosu —
Ana işler: "Approve/reject/dry-run/validation/patch-runs API, diff
viewer, local branch/patch.")

### MVP çıkış kriteri (bölüm 19 — bu sprint bunu karşılamalı)
"Approve/reject/dry-run/validation/patch-runs akışı çalışır; ana branch
etkilenmez."

### Bölüm 11 — Remediation Implementation (ana spesifikasyon)

**İzinli (MVP'de) vs yasak remediation:**

| İzinli | Yasak |
|---|---|
| README/ADR taslağı | Auth/authorization logic değiştirme |
| Test skeleton ve mock önerileri | Payment/order/invoice transaction mantığı |
| Logging/TODO düşük riskli yamalar | DB migration oluşturma/çalıştırma |
| Secret placeholder + env var önerisi | Repository/architecture migration refactor |
| Dockerfile USER önerisi | Package major version upgrade |
| Local branch veya .patch/diff üretimi | Ana branch'e doğrudan yazma, otomatik merge |

**Aşamalar + zorunlu audit event'leri:** Plan (`RemediationPlanCreated`)
→ Reject (`RemediationRejected`) / Approve (`RemediationApproved`) →
Dry-run (`DryRunStarted`/`DryRunCompleted`/`DryRunFailed`) → Output
(`PatchGenerated`) → Rollback (`RollbackGuidanceShown` — kullanıcıya
gösterilen bir mesaj, API endpoint'i değil; otomatik revert yok).

### Mimari karar — patch üretimi Worker'da yapılır
Gerçek bir patch/diff üretmek, kullanıcının gerçek proje dosyalarına
erişim gerektirir — bu erişim yalnızca `Qodrion.Worker`'da vardır
(`Qodrion.Api`'de yoktur, QODR-0008 sınırı). **Kullanıcı kararı**:
Sprint 3'teki Scan Orchestration deseniyle (Api → RabbitMQ → Worker →
RabbitMQ → Api) aynı şekilde ilerlenecek — Api bir
`RemediationDryRunRequested` mesajı yayınlar (gerçek `Path` istekte
taşınır, DB'ye yazılmaz — QODR-0007 ilkesi), Worker gerçek dosyaya
erişip patch/diff'i üretir + dry-run doğrulamasını yapar, sonucu
`RemediationDryRunCompleted` ile Api'ye geri döner.

### Mimari karar — patch içeriği deterministic/statik şablonlarla üretilir
**Kullanıcı kararı**: AI'a bağlı değil — Sprint 6'nın stub-first
felsefesiyle tutarlı olarak, her `RuleId` için sabit bir şablon
kullanılır (bkz. aşağıdaki kapsam daraltması).

### Kapsam daraltması — 5 "izinli" kategoriden 3'ü bu sprintte
Bölüm 11'in 5 izinli kategorisinden ikisi (README/ADR taslağı, genel
logging/TODO yaması) belirli bir `Finding`/`RuleId`'ye net bir şekilde
bağlanamıyor (proje-seviyesi eylemler, kural-tetikli değil). Bu
sprintte yalnızca **RuleId'ye doğrudan bağlanabilen 3 şablon** ele
alınacak:

| Şablon | RuleId | Değişiklik türü |
|---|---|---|
| `SecretPlaceholder` | `QD-DOTNET-SEC-001` | Var olan satırı env var okuyan bir satırla değiştirir |
| `DockerfileUser` | `QD-DOCKER-SEC-001` | Dockerfile'a `USER` satırı ekler |
| `TestSkeleton` | `QD-DOTNET-TEST-001`/`002` | Yeni bir `{Servis}Tests.cs` iskelet dosyası oluşturur |

README/ADR taslağı ve genel logging/TODO şablonları Faz 2+'ya
bırakılıyor (kural-tetikli olmayan, proje-seviyesi eylemler için ayrı
bir tasarım gerektiriyor).

### Dry-run doğrulaması — syntax-parse-only (build değil)
Bölüm 11 dry-run'ı "syntax/build uygunluğu" olarak tanımlıyor.
QODR-0011/0017'deki mevcut teknik kararla (Roslyn
`CSharpSyntaxTree.ParseText`, `MSBuildWorkspace` değil) tutarlı olarak,
dry-run **yalnızca syntax-parse** yapar (`.cs` dosyaları için), gerçek
`dotnet build` çalıştırmaz. Bu karar, ayrıca **Windows Agent
bağımlılığını da ortadan kaldırır**: syntax parse, framework-agnostiktir
(modern .NET ve legacy .NET Framework projelerinde aynı şekilde
çalışır) — bölüm 1.1'deki "build/semantic derinlik gerekiyorsa local
Windows Agent kullanılır" notu bu nedenle bu sprintte devreye girmez
(Windows Agent zaten Sprint 8'e planlı, bu sprintte hiçbir bağımlılık
yaratılmıyor).

### Veri modeli
`RemediationPlan`: `Id, TenantId, FindingIdsJson, Strategy, Status
(PendingApproval/Approved/Rejected), RejectionReason, ApprovedByUserId,
ApprovedAtUtc, CreatedAtUtc`.
`PatchRun`: `Id, RemediationPlanId, Status (Queued/DryRunning/
DryRunSucceeded/DryRunFailed/Failed), DiffRef, ValidationDiagnostics,
CreatedAtUtc, CompletedAtUtc`. `DiffRef`, `Report.FilePath` deseniyle
tutarlı olarak yerel diske yazılan diff dosyasının yolu (inline metin
DB'de saklanmaz). Retention: 180 gün (bölüm 13, Report ile aynı süre).

### API (bölüm 12 — endpoint isimleri var, şema yok; bu sprintte tasarlanıyor)
| Method | Endpoint | Policy |
|---|---|---|
| POST | `/api/remediation-plans` | `AdminOrReviewer` |
| GET | `/api/remediation-plans/{id}` | Authenticated |
| POST | `/api/remediation-plans/{id}/approve` | `AdminOrApprover` |
| POST | `/api/remediation-plans/{id}/reject` | `AdminOrApprover` |
| POST | `/api/remediation-plans/{id}/dry-run` | `AdminOrReviewer` (yalnızca `Status=Approved` iken) |
| GET | `/api/remediation-plans/{id}/validation-result` | Authenticated |
| GET | `/api/patch-runs/{id}` | Authenticated |

RBAC gerekçesi: bölüm 4 rol tablosunda Reviewer "remediation plan
oluşturma" yapar ama "remediation approve" yasaktır; Approver
"remediation approve/reject" yapar. Bu roller Sprint 1'de (`QODR-0006`)
zaten kuruldu — yeni bir rol gerekmiyor.

### Rollback — API'de yok, yalnızca kullanıcı talimatı
Bölüm 11: rollback `git apply -R` veya local branch silme ile
kullanıcı tarafından manuel yapılır; sistem yalnızca
`RollbackGuidanceShown` audit event'i + kullanıcıya gösterilecek bir
talimat metni üretir. Bu sprintte bir rollback endpoint'i **yoktur**.

### Alt görevler (bağımlılık sırasına göre)

| # | Task ID | Başlık | Bağımlılık | Durum |
|---|---|---|---|---|
| 1 | QODR-0048 | RemediationPlan/PatchRun DB Şeması + Remediation Uygunluk Kataloğu | Sprint 6 | completed |
| 2 | QODR-0049 | Remediation Plan API (create/approve/reject) + Audit | QODR-0048 | completed |
| 3 | QODR-0050 | Worker Patch Şablonları + Dry-Run Doğrulama Job'u | QODR-0048 | completed |
| 4 | QODR-0051 | Dry-Run Tetikleme Endpoint'i + Sonuç Consumer + Patch-Run API | QODR-0049, QODR-0050 | completed |
| 5 | QODR-0052 | PatchRun/Diff Artifact Retention Temizleme Job'u (180 gün) | QODR-0048 | completed |

**Sprint 7 tamamlandı (2026-09-15)** — tüm alt görevler `completed`.

Önerilen çalışma sırası: **0048 → 0049 → 0050 → 0051 → 0052** (0049 ve
0050 birbirinden bağımsız olduğu için paralel de düşünülebilir, ama
tek session akışında sıralı ilerlenecek).

### Kapsam dışı (bu sprint'te yapılmayacak)
- README/ADR taslağı, genel logging/TODO şablonu (kural-tetikli değil
  — Faz 2+).
- Gerçek `dotnet build` ile dry-run (yalnızca syntax-parse — yukarıda
  gerekçelendirildi).
- Gerçek git branch oluşturma (`LibGit2Sharp`/git CLI) — yalnızca diff
  metni üretilir; "local branch" seçeneği bölüm 11'de "veya" ile
  sunulmuş, bu sprintte yalnızca diff/patch metni yolu izleniyor.
- Rollback API'si (yukarıda gerekçelendirildi — yalnızca kullanıcı
  talimatı).
- Windows Agent, Golden Repo/precision-recall doğrulaması (Sprint 8).
- Remediation Plan / Diff Viewer web UI ekranı — Sprint 2-6'daki
  desenle tutarlı olarak backend-only kalınır.

### Ortak kabul kriterleri (sprint genelinde)
1. `POST /api/remediation-plans`, yalnızca remediation-uygun
   (RuleId'si 3 şablondan birine eşleşen) finding'lerden bir plan
   oluşturur; uygun olmayan finding içeren istek `400` döner.
2. Approver olmayan bir kullanıcı approve/reject yapamaz (`403`);
   reject için `reason` zorunlu.
3. Yalnızca `Approved` durumundaki bir plan için dry-run tetiklenebilir;
   `PendingApproval`/`Rejected` durumunda `409`.
4. Dry-run, Worker'da gerçek dosyaya erişip 3 şablondan birine göre bir
   diff üretir ve syntax-parse ile doğrular; başarısız bir parse
   `DryRunFailed` olarak işaretlenir (asla "patch uygulanmış gibi"
   sunulmaz).
5. Üretilen diff, ana branch'e hiçbir şekilde yazılmaz/uygulanmaz —
   yalnızca `PatchRun.DiffRef` üzerinden görüntülenebilir bir dosyadır.
6. Her aşama (`RemediationPlanCreated`, `RemediationApproved`,
   `RemediationRejected`, `DryRunStarted`, `DryRunCompleted`/
   `DryRunFailed`, `PatchGenerated`) `AuditLog`'da görünür.
7. 180 günden eski `PatchRun` kayıtları (ve diff dosyaları) retention
   job'u tarafından temizlenir.
8. Bu sprint'te de fixture/entegrasyon testleriyle doğrulama yapılır
   (Sprint 1-6'daki desenle tutarlı).

### Doğrulama stratejisi
- `dotnet test` — Api ve Worker projelerinde yeni testler (şema,
  plan API, patch şablonları, dry-run validator, sonuç consumer,
  retention).
- Mümkünse gerçek Podman stack üzerinde `podman compose build/up
  api worker` ile temiz başlama doğrulaması.

### Git izinleri
- Değişiklik: Evet
- Commit: Evet (her alt görev tamamlandığında, kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Not
Bu plan dosyası bir indekstir; her alt görev kendi `QODR-00XX` dosyasında
detaylandırılmıştır (`tasks/backlog/`).
