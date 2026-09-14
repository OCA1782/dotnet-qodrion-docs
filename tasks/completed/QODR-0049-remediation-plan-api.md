## QODR-0049 — Remediation Plan API (create/approve/reject) + Audit

Tür: Feature
Öncelik: High
Tahmini efor: 1 gün
Parent: QODR-0047 (Sprint 7 planı)
Bağımlılık: QODR-0048 (DB şeması + uygunluk kataloğu)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 4, 11, 12 — endpoint isimleri var, şema yok):
- `POST /api/remediation-plans` (`AdminOrReviewer`) — `findingIds`,
  `strategy`. Yalnızca `RemediationRuleCatalog`'a uygun finding'ler
  kabul edilir.
- `GET /api/remediation-plans/{id}` (authenticated).
- `POST /api/remediation-plans/{id}/approve` (`AdminOrApprover`).
- `POST /api/remediation-plans/{id}/reject` (`AdminOrApprover`) —
  `reason` zorunlu.
- Her aşama `AuditLog`'a yazılır (`RemediationPlanCreated`,
  `RemediationApproved`, `RemediationRejected`).

Mevcut durum:
- `RemediationPlan`/`PatchRun` DB'de var (QODR-0048); bunları
  yönetecek bir endpoint yok.

Kapsam:
- `Remediation/Dtos.cs`: `CreateRemediationPlanRequest(List<Guid>
  FindingIds, string Strategy)`, `RejectRemediationPlanRequest(string
  Reason)`, `RemediationPlanResponse(...)`.
- `Remediation/RemediationPlanEndpoints.cs`: 4 endpoint (create, get,
  approve, reject). Create: her `FindingId`'nin var olduğunu ve
  `RemediationRuleCatalog`'a uygun olduğunu doğrular (uygun olmayan
  varsa `400`); tüm plan `PendingApproval` olarak başlar. Approve/reject:
  yalnızca `PendingApproval` durumundaki bir plana uygulanabilir (aksi
  `409`).
- `Program.cs`: `app.MapRemediationPlanEndpoints()`.

Kapsam dışı:
- Dry-run tetikleme/patch üretimi (QODR-0050/0051).

Kabul kriterleri:
1. Uygun finding'lerle plan oluşturma `201` döner, `PendingApproval`
   durumunda kayıt oluşur, `RemediationPlanCreated` audit'e yazılır.
2. Uygun olmayan bir `RuleId`'ye sahip finding içeren istek `400` döner.
3. Approver, `reason` ile bir planı reddedebilir; Approver olmayan rol
   approve/reject için `403` alır.
4. `PendingApproval` olmayan bir plana approve/reject isteği `409`
   döner.
5. Var olmayan plan/finding için `404`.

Doğrulama:
- `dotnet test` — `WebApplicationFactory` + InMemory DB ile
  create/approve/reject/yetki/audit senaryoları (Sprint 1-6'daki
  desenle tutarlı).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç (2026-09-14)

Durum: VERIFIED

Yapılanlar:
- `Remediation/Dtos.cs`, `Remediation/RemediationPlanEndpoints.cs`: 4
  endpoint (create/get/approve/reject), planlanan RBAC ile.
- Create: `FindingId`'lerin var olduğu (`404` aksi hâlde) ve
  `RemediationRuleCatalog`'a uygun olduğu (`400` aksi hâlde) doğrulanır;
  `Strategy` boşsa `"AutoTemplate"` varsayılanı kullanılır.
- Approve/reject: yalnızca `PendingApproval` durumundaki bir plana
  uygulanabilir (`409` aksi hâlde); reject `Reason` zorunlu (`400`
  aksi hâlde).
- Her aşama `AuditLog`'a yazılır (`RemediationPlanCreated`,
  `RemediationApproved`, `RemediationRejected`).
- Testler: `RemediationPlanEndpointsTests.cs` (8 test — uygun finding
  ile oluşturma + audit, uygun olmayan finding `400`, bilinmeyen
  finding `404`, Approver onaylama + audit, Reviewer'ın approve/reject
  için `403` aldığı, gerekçesiz reject `400`, `PendingApproval` olmayan
  plana ikinci approve/reject `409`, bilinmeyen plan `404`).
- Canlı Podman stack: `podman compose build/up api` — temiz derlendi ve
  başladı.

Kabul kriterleri:

| Kriter | Durum | Kanıt |
|---|---|---|
| Uygun finding'lerle oluşturma `201`, `PendingApproval`, audit'e yazılır | ✅ | `CreatePlan_WithEligibleFinding_Succeeds_AndAuditLogIsWritten` |
| Uygun olmayan `RuleId` içeren istek `400` | ✅ | `CreatePlan_WithIneligibleFinding_ReturnsBadRequest` |
| Approver `reason` ile reddedebilir; yetkisiz rol `403` | ✅ | `Reviewer_CannotApproveOrRejectPlan_ReturnsForbidden`, `Reject_WithoutReason_ReturnsBadRequest` |
| `PendingApproval` olmayan plana istek `409` | ✅ | `ApproveOrReject_OnNonPendingPlan_ReturnsConflict` |
| Var olmayan plan/finding için `404` | ✅ | `CreatePlan_WithUnknownFinding_ReturnsNotFound`, `GetPlan_ForUnknownId_ReturnsNotFound` |

Test durumu: Api.Tests 147 → 155 (+8), Worker.Tests 53 (değişmedi). Toplam 208
test, tümü geçti (`dotnet test` — Passed: 208, Failed: 0).

Değişen dosyalar (code repo):
- `src/Qodrion.Api/Remediation/Dtos.cs` (yeni)
- `src/Qodrion.Api/Remediation/RemediationPlanEndpoints.cs` (yeni)
- `src/Qodrion.Api/Program.cs` (değişti)
- `tests/Qodrion.Api.Tests/RemediationPlanEndpointsTests.cs` (yeni)

Sonraki görev: QODR-0050 (Worker Patch Şablonları + Dry-Run Doğrulama
Job'u).
