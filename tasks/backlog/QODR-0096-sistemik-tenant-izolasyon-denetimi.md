## QODR-0096 — Sistemik Tenant İzolasyon Denetimi (Scans/Findings/Reports/Remediation/PatchRuns)

Tür: Bugfix (güvenlik)
Öncelik: High
Tahmini efor: 1-1.5 gün
Kaynak: QODR-0095 implementasyonu sırasında keşfedildi. `GET /api/projects`
(liste) ve `GET /api/projects/{id}` hiçbir tenant filtresi/kontrolü
yapmıyordu — QODR-0095'te düzeltildi. Ama aynı desen (object-existence
kontrolü var, tenant-sahiplik kontrolü yok) API'nin büyük bölümünde
tekrarlanıyor gibi görünüyor; bu görev bunu tam olarak haritalayıp
düzeltiyor.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Scans/`, `src/Qodrion.Api/Findings/`, `src/Qodrion.Api/Reports/`, `src/Qodrion.Api/Remediation/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
QODR-0095'te ilk kez ikinci bir tenant'ın gerçekten var olabilmesi
sağlandı. Bu, önceden "hiçbir zaman tetiklenemeyecek" (tek tenant'lı
MVP'de zararsız) olan bir sınıf yetkilendirme boşluğunu gerçek bir
cross-tenant veri sızıntısı riskine çevirdi. QODR-0094/0095 yalnızca
`Tenant`/`Project`/`User`/`PromptRun`/`PolicyPack`/`PolicyChangeRequest`/
`RemediationPlan`/`GateThresholdConfig` gibi **doğrudan `TenantId`
sütunu olan** entity'leri kapsadı. Bu görev, `TenantId`'si olmayan ama
bir `Project`/`ScanRun` üzerinden zincirleme tenant'a bağlı entity'leri
(Scans, Findings, Reports, PatchRuns) kapsıyor.

Mevcut durum (ilk taramadan netleşen, ayrıntılı denetim gerekiyor):
Aşağıdaki endpoint'lerin her biri yalnızca "kayıt var mı" kontrolü
yapıyor, "bu kayıt ÇAĞIRANIN tenant'ına mı ait" kontrolü yapmıyor
(implementasyon sırasında her biri tek tek doğrulanmalı — bu liste bir
başlangıç noktası, kesin değil):
- `Scans/ScanEndpoints.cs`: `GET /api/scans/{scanId}` (`db.ScanRuns.FindAsync`
  benzeri), `GET /api/projects/{projectId}/scans`.
- `Findings/FindingEndpoints.cs`: `GET /api/findings/{findingId}`
  (zaten `scanId` üzerinden değil, doğrudan `findingId` ile — bir
  `ScanRun`/`Project` join'i gerektiriyor). `GET /api/scans/{scanId}/findings`
  ve `.../heatmap` de `scanId`'nin çağıranın tenant'ına ait olup
  olmadığını kontrol etmiyor olabilir (mevcut kod `scanId`'nin var
  olduğunu doğruluyor, ama hangi tenant'a ait olduğunu değil).
- `Reports/ReportEndpoints.cs`: `GET /api/scans/{scanId}/reports`,
  `GET /api/reports/{reportId}`, `GET /api/reports/{reportId}/download`.
- `Remediation/PatchRunEndpoints.cs`: `GET /api/patch-runs/{id}`,
  `GET /api/remediation-plans/{id}/validation-result`.
- `Remediation/RemediationPlanEndpoints.cs`: `GET /api/remediation-plans/{id}`
  (zaten `RemediationPlan.TenantId` var — bu daha kolay, doğrudan
  karşılaştırılabilir).

Kapsam:
- Yukarıdaki her endpoint için: hedef kayıt bulunduktan sonra, zincirleme
  ilişki üzerinden (`ScanRun.Project.TenantId`, `Finding.ScanRun.Project.
  TenantId`, `Report.ScanRun.Project.TenantId`, `PatchRun.RemediationPlan.
  TenantId` vb.) çağıranın `principal.GetTenantId()`'siyle eşleşip
  eşleşmediği kontrol edilir; eşleşmiyorsa `404` (var olup olmadığını
  sızdırmamak için, `403` değil — QODR-0094'teki `UserEndpoints`
  kararıyla tutarlı).
- Her endpoint için mevcut EF Core sorgusuna gerekli `.Include()`
  zincirleri eklenir (performans notu: bazı sorgular zaten `Include`
  kullanıyor olabilir, bazıları eklenmesi gerekebilir).
- Sistemik bir yardımcı metot değerlendirilir (implementasyon sırasında
  karar verilir) — ör. `ScanRunOwnershipAsync(db, scanId, tenantId)` gibi
  paylaşılan bir kontrol, her endpoint'te tekrar tekrar aynı join'i
  yazmaktan kaçınmak için.

Kapsam dışı:
- `POST`/`PATCH`/mutasyon endpoint'leri — bu görev yalnızca `GET`
  (okuma) endpoint'lerini kapsıyor. Mutasyon endpoint'lerinin de aynı
  boşluğa sahip olup olmadığı ayrı bir tarama gerektirir (bu görevde
  keşfedilirse not edilir, ama kapsamlı bir mutasyon denetimi bu
  görevin birincil hedefi değil).
- `AuditEndpoints.cs`'teki `GET /api/audit-logs` (QODR-0094'te bilinçli
  olarak kapsam dışı bırakıldı, ayrı bir karar).
- Worker/RabbitMQ mesajlaşma katmanındaki tenant izolasyonu (mesajlar
  zaten `ProjectId`/`ScanRunId` taşıyor, DB katmanından ayrı bir konu).

Kabul kriterleri:
1. Yukarıdaki listedeki her `GET` endpoint'i, çağıranın tenant'ına ait
   olmayan bir kayıt için `404` döner (var olan bir kayıt için bile).
2. Her biri için, ikinci bir tenant seed edilip cross-tenant erişimin
   engellendiğini kanıtlayan bir regresyon testi eklenir (QODR-0094/0095'teki
   `SeedOtherTenantAdminAndLoginAsync` deseniyle tutarlı).
3. Mevcut (tek tenant'lı) testlerin hiçbiri regresyona uğramaz.

Doğrulama:
- `dotnet test` — yeni izolasyon testleri + mevcut testler regresyonsuz.
- Gerçek Podman stack: `curl` ile iki tenant oluşturulur (QODR-0095'in
  `POST /api/tenants`'ı ile), her biri kendi scan/finding/report/
  remediation verisini oluşturur, çapraz erişimin `404` döndüğü
  doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
