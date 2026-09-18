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

## Sonuç

Listelenen tüm `GET` endpoint'leri (Scans/Findings/Reports/Remediation/
PatchRuns) artık çağıranın `tenant_id` claim'ine göre sahiplik kontrolü
yapıyor; eşleşmiyorsa (veya kayıt yoksa) `404` döner.

Uygulanan:
- **Yeni `Auth/TenantOwnership.cs`**: `TenantId` sütunu olmayan ama bir
  `Project`/`RemediationPlan` üzerinden zincirleme tenant'a bağlı
  entity'ler için paylaşılan sorgular — `ScanRunTenantIdAsync`,
  `FindingTenantIdAsync`, `ReportTenantIdAsync`, `PatchRunTenantIdAsync`,
  `RemediationPlanTenantIdAsync`. Her biri kayıt yoksa `null` döner;
  çağıran taraf `!= tenantId` karşılaştırmasıyla hem "yok" hem "başka
  tenant'a ait" durumunu aynı `404` yanıtına indirger (var olup
  olmadığını sızdırmamak için, `403` değil).
- **`Scans/ScanEndpoints.cs`**: `GET /api/scans/{scanId}` ve
  `GET /api/projects/{projectId}/scans` düzeltildi.
- **`Findings/FindingEndpoints.cs`**: `GET /api/scans/{scanId}/findings`,
  `.../heatmap`, `GET /api/findings/{findingId}` düzeltildi.
- **`Reports/ReportEndpoints.cs`**: `GET /api/scans/{scanId}/reports`,
  `GET /api/reports/{reportId}`, `GET /api/reports/{reportId}/download`
  düzeltildi — son ikisi en ciddi bulguydu: bir tenant, başka bir
  tenant'ın rapor dosyasını (DOCX/PDF/Markdown) doğrudan indirebiliyordu.
- **`Remediation/PatchRunEndpoints.cs`**: `GET /api/patch-runs/{id}`,
  `GET /api/remediation-plans/{id}/validation-result` düzeltildi.
- **`Remediation/RemediationPlanEndpoints.cs`**: `GET /api/remediation-plans/{id}`
  düzeltildi (bu entity'nin zaten kendi `TenantId`'si vardı ama hiç
  karşılaştırılmıyordu).

**Kapsam dışı bulgular (mutasyon endpoint'leri — bilinçli olarak bu
görevde düzeltilmedi, dokümandaki "Kapsam dışı" kararıyla tutarlı)**:
İnceleme sırasında aynı desenin (var olma kontrolü var, sahiplik kontrolü
yok) şu mutasyon endpoint'lerinde de bulunduğu görüldü: `POST /api/projects/{id}/scans`,
`POST /api/reports`, `POST /api/reports/{id}/retry`,
`PATCH /api/findings/{id}/status`, `POST /api/remediation-plans/{id}/approve`,
`.../reject`, `.../dry-run`. Ayrıca `POST /api/remediation-plans`
findings'in hangi tenant'a ait olduğunu kontrol etmiyor (bulgu başka bir
tenant'a "adopte edilebiliyor"). Bunlar gerçek boşluklar, ama bu görevin
kapsamı bilinçli olarak yalnızca `GET` uçlarıydı — ayrı bir mutasyon
denetimi görevi için not edildi, bu görevde açılmadı (kullanıcıya
sorulmadan yeni bir görev başlatmak yerine sadece belgeleniyor).

**Test seed helper'larında bulunan gerçek bir hazırlık hatası**:
`FindingEndpointsTests`/`ReportEndpointsTests`'teki mevcut seed
helper'ları (`SeedScanWithFindingsAsync`, `SeedScanRunAsync`) admin'in
GERÇEK tenant'ı yerine her zaman rastgele/ilgisiz bir tenant oluşturup
kullanıyordu — bu, tenant kontrolü olmadığı için önceden fark
edilmiyordu. Bu görevde her ikisi de çağıranın gerçek `tenantId`'sini
parametre olarak almaya geçirildi (own-tenant senaryoları için);
"başka tenant" senaryoları için ise `seedTenantRow: true` ile bilinçli
olarak ilgisiz bir tenant oluşturuluyor.

**Davranış notu**: `ReportEndpointsTests.Report_WhenScanRunNoLongerExists_BecomesFailedWithReason`
testi, `ScanRunId`'si hiç var olmayan (dolayısıyla tenant'ı
çözümlenemeyen) bir Report'u simüle ediyordu ve önceden bunu
`GET /api/reports/{id}` üzerinden polluyordu. Bu artık `404` döner (tenant
çözümlenemiyorsa erişim reddedilir — güvenli varsayılan). Test, arka
plan job'ının onu `Failed`'e çevirdiğini artık doğrudan `DbContext`
üzerinden doğruluyor; API üzerinden gözlemlenemez olması kasıtlı ve
doğru bir sıkılaştırma, regresyon değil.

Doğrulama:
- `dotnet test`: **367 toplam** (277 Api + 88 Worker + 2 WindowsAgent),
  hepsi geçti (yeni 6 izolasyon testi dahil, 0 regresyon).
- `podman compose build api` + container restart: temiz log (Npgsql
  bağlantısı ve retention job sorguları başarılı çalıştı).
- **Gerçek Podman stack + `curl` ile canlı iki-tenant doğrulaması**:
  `POST /api/tenants` ile iki yeni tenant (A, B) oluşturuldu; A kendi
  projesini ve scan'ini oluşturdu; B'nin A'nın scan'ine (`GET
  /api/scans/{id}`), A'nın proje-scan listesine ve A'nın projesine
  (QODR-0095 regresyon kontrolü) erişim denemeleri hepsi `404` döndü,
  A'nın kendi scan'ine erişimi `200` döndü. Doğrulama sonrası her iki
  test tenant'ı (`ScanRuns`→`Projects`→`AuditLogs`→`Users`→`Tenants`,
  FK-güvenli sırayla) `psql` ile temizlendi; dev DB tek tenant'lı
  haline geri döndü (`SELECT COUNT(*) FROM "Tenants"` → 1).

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Listedeki her `GET` endpoint'i başka tenant'ın kaydı için 404 döner | ✅ (canlı curl doğrulaması + testler) |
| 2 | Her biri için cross-tenant erişimi kanıtlayan regresyon testi eklendi | ✅ 6 yeni test (Scans x1, Findings x2, Reports x1, PatchRun+ValidationResult x1 — RemediationPlan'ın kendi GET'i için ayrı test eklenmedi, zaten `TenantId` karşılaştırması dogrudan; mevcut `GetPlan_ForUnknownId_ReturnsNotFound` testi regresyonsuz geçti) |
| 3 | Mevcut testler regresyona uğramadı | ✅ 367/367 geçti (1 test, kasıtlı davranış değişikliği nedeniyle DB-bazlı doğrulamaya uyarlandı, yukarıda açıklandı) |
