## QODR-0097 — Mutasyon Endpoint'lerinde Tenant Sahiplik Denetimi (Scans/Reports/Findings/Remediation)

Tür: Bugfix (güvenlik)
Öncelik: High
Tahmini efor: 0.5-1 gün
Kaynak: QODR-0096 implementasyonu sırasında keşfedildi ve kapsam dışı
bırakıldı (yalnızca `GET` uçları düzeltildi). Bu görev, aynı "var olma
kontrolü var, sahiplik kontrolü yok" deseninin mutasyon (`POST`/`PATCH`)
endpoint'lerindeki kalıntısını kapatıyor.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Scans/`,
  `src/Qodrion.Api/Reports/`, `src/Qodrion.Api/Findings/`,
  `src/Qodrion.Api/Remediation/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
QODR-0094/0095/0096, `Projects`/`Users`/`PolicyPack`/`PromptRun`/
`RemediationPlan` (oluşturma) ve tüm `GET` uçlarını kapsayan tenant
kontrollerini tamamladı. Bu sırada aynı dosyaların mutasyon uçlarında
kalan şu boşluklar not edildi ve bilinçli olarak bu göreve devredildi:

- `Scans/ScanEndpoints.cs`: `POST /api/projects/{projectId}/scans` —
  `project`'i `FindAsync(projectId)` ile buluyor, tenant kontrolü yok.
  Başka bir tenant'ın projesi için scan başlatılabiliyor.
- `Reports/ReportEndpoints.cs`: `POST /api/reports` — `scanRun`'ı
  `FindAsync` ile buluyor, tenant kontrolü yok. `POST
  /api/reports/{reportId}/retry` — aynı boşluk.
- `Findings/FindingEndpoints.cs`: `PATCH /api/findings/{findingId}/status`
  — en ciddi bulgu: herhangi bir Admin/Approver/Reviewer, başka bir
  tenant'ın bulgusunun lifecycle status'unu değiştirebiliyor (ör.
  `Suppressed`/`AcceptedRisk`'e çekebiliyor — gerçek bir veri bütünlüğü
  ve güvenlik riski).
- `Remediation/RemediationPlanEndpoints.cs`:
  - `POST /api/remediation-plans` — `findings`'i `FindingIds`'e göre
    çekiyor ama bu bulguların ÇAĞIRANIN tenant'ına ait olup olmadığını
    kontrol etmiyor (bir bulgu başka bir tenant'ın remediation planına
    "adopte edilebiliyor").
  - `POST /api/remediation-plans/{id}/approve`, `.../reject`,
    `.../dry-run` — `plan`'ı `FindAsync` ile buluyor, tenant kontrolü
    yok (plan zaten kendi `TenantId`'sine sahip, ama hiç
    karşılaştırılmıyor).

Kapsam:
- Yukarıdaki 7 mutasyon endpoint'i için: hedef kayıt/kayıtlar bulunduktan
  sonra çağıranın `principal.GetTenantId()`'siyle eşleşip eşleşmediği
  kontrol edilir; eşleşmiyorsa `404` (var olup olmadığını sızdırmamak
  için, QODR-0094/0095/0096'daki kararla tutarlı).
- `Auth/TenantOwnership.cs`'teki mevcut yardımcı sorgular (QODR-0096)
  yeniden kullanılır; gerekirse yeni bir yardımcı eklenir (ör.
  `ProjectTenantIdAsync`, doğrudan `Project.TenantId` için gerekmeyebilir
  çünkü zaten entity üzerinde mevcut).
- `POST /api/remediation-plans` için: bulunan her `Finding`'in
  `ScanRun.Project.TenantId`'sinin çağıranın tenant'ıyla eşleştiği
  doğrulanır; eşleşmeyen varsa `404` (hangi finding'in eşleşmediğini
  sızdırmadan, genel bir "bulunamadı" mesajıyla — mevcut "bulunamadı"
  davranışıyla tutarlı).

Kapsam dışı:
- `GET` endpoint'leri — QODR-0096'da tamamlandı.
- Worker/RabbitMQ mesajlaşma katmanı.
- Audit-logs (QODR-0094'te bilinçli olarak kapsam dışı bırakıldı, ayrı
  bir karar).

Kabul kriterleri:
1. Yukarıdaki 7 mutasyon endpoint'i, çağıranın tenant'ına ait olmayan
   bir kayıt için `404` döner.
2. `POST /api/remediation-plans`, başka bir tenant'ın bulgusunu içeren
   bir istek için `404` döner.
3. Her biri için cross-tenant erişimin engellendiğini kanıtlayan bir
   regresyon testi eklenir (QODR-0094/0095/0096'daki
   `SeedOtherTenantAdminAndLoginAsync` deseniyle tutarlı).
4. Mevcut testlerin hiçbiri regresyona uğramaz.

Doğrulama:
- `dotnet test` — yeni izolasyon testleri + mevcut testler regresyonsuz.
- Gerçek Podman stack: `curl` ile iki tenant oluşturulur, çapraz mutasyon
  denemelerinin `404` döndüğü doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

Taslakta listelenen 7 mutasyon endpoint'inin tümü çağıranın `tenant_id`
claim'ine göre sahiplik kontrolü yapacak şekilde düzeltildi.

Uygulanan:
- **`Scans/ScanEndpoints.cs`**: `POST /api/projects/{projectId}/scans`
  düzeltildi.
- **`Reports/ReportEndpoints.cs`**: `POST /api/reports` ve
  `POST /api/reports/{reportId}/retry` düzeltildi.
- **`Findings/FindingEndpoints.cs`**: `PATCH /api/findings/{findingId}/status`
  düzeltildi — en ciddi bulgu: herhangi bir Admin/Reviewer/Approver
  başka bir tenant'ın bulgusunun lifecycle status'unu değiştirebiliyordu.
  Zaten mevcut `ScanRun`/`Project` include'ları sayesinde ek bir sorguya
  gerek kalmadı; sondaki gereksiz ikinci `tenantId` hesaplaması
  (audit log için) kaldırıldı, en baştaki tek hesaplama yeniden
  kullanıldı.
- **`Remediation/RemediationPlanEndpoints.cs`**: `POST /api/remediation-plans`
  artık her bulunan `Finding`'in `ScanRun.Project.TenantId`'sinin
  çağıranla eşleştiğini doğruluyor (aksi halde bir bulgu başka bir
  tenant'ın planına "adopte edilebiliyordu"); `approve`/`reject`/`dry-run`
  düzeltildi (plan zaten kendi `TenantId`'sine sahipti, ama hiç
  karşılaştırılmıyordu).

**Test fixture'larında bulunan gerçek bir hazırlık hatası (yine)**:
`RemediationPlanEndpointsTests`, `PatchRunEndpointsTests` ve
`FindingLifecycleTests`'teki `SeedEligibleFindingAsync`/
`SeedIneligibleFindingAsync`/`SeedFindingAsync` helper'ları — QODR-0096'da
`FindingEndpointsTests`/`ReportEndpointsTests`'te bulunanla aynı desende
— admin'in GERÇEK tenant'ı yerine ilgisiz bir rastgele tenant
kullanıyordu. Tenant kontrolü olmadığı için önceden zararsızdı; bu
görevde tümü çağıranın gerçek `tenantId`'sini parametre olarak almaya
geçirildi. `FindingLifecycleTests`'teki iki `SuppressionExpiryJob_*`
testi hiçbir HTTP çağrısı yapmadığı için (doğrudan arka plan job'ını
test ediyor) rastgele bir `Guid.NewGuid()` ile bırakıldı — tenant
eşleşmesi orada anlamsız.

Doğrulama:
- `dotnet test`: **373 toplam** (283 Api + 88 Worker + 2 WindowsAgent),
  hepsi geçti (yeni 6 izolasyon testi dahil, 0 regresyon).
- `podman compose build api` + container restart: temiz.
- **Gerçek Podman stack + `curl` ile canlı iki-tenant mutasyon
  doğrulaması**: iki yeni tenant (A, B) oluşturuldu; A kendi projesini
  ve scan'ini oluşturdu; B'nin A'nın projesi için scan başlatma
  denemesi VE A'nın ScanRun'ı için rapor üretimi başlatma denemesi
  ikisi de `404` döndü. Test verisi sonrasında `psql` ile temizlendi
  (dev DB tek tenant'lı haline geri döndü).

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | 7 mutasyon endpoint'i başka tenant'ın kaydı için 404 döner | ✅ (canlı curl doğrulaması: Scans+Reports; testler: tümü) |
| 2 | `POST /api/remediation-plans` başka tenant'ın bulgusu için 404 döner | ✅ `CreatePlan_WithAnotherTenantsFinding_ReturnsNotFound` |
| 3 | Her biri için cross-tenant regresyon testi eklendi | ✅ 6 yeni test (Scans x1, Reports x2, Findings x1, RemediationPlan create+approve/reject/dry-run x2) |
| 4 | Mevcut testler regresyona uğramadı | ✅ 373/373 geçti (3 test dosyasındaki seed fixture hatası düzeltildi, davranış değişikliği değil) |
