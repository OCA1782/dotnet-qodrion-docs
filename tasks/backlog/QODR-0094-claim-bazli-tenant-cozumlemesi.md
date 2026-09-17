## QODR-0094 — Claim-Bazlı Tenant Çözümlemesi (17 Çağrı Yeri)

Tür: Bugfix/Refactor
Öncelik: Medium-High
Tahmini efor: 1 gün
Parent: QODR-0093 (Multi-Tenant Temel Altyapısı planı)
Bağımlılık: Sprint 1 (Auth/JWT altyapısı)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Auth/`, `src/Qodrion.Api/Ai/`, `src/Qodrion.Api/PolicyLite/`, `src/Qodrion.Api/Projects/`, `src/Qodrion.Api/Remediation/`, `src/Qodrion.Api/Risk/`, `src/Qodrion.Api/Users/`, `src/Qodrion.Api/Reports/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
Birçok endpoint "tenant"ı `db.Tenants.FirstAsync()` ile (tablodaki
ilk/herhangi bir tenant) çözümlüyor — çağıran kullanıcının **gerçek**
tenant üyeliğinden değil. Bu görev tüm bu çağrı yerlerini, JWT'nin
zaten taşıdığı `tenant_id` claim'inden çözümlemeye geçiriyor.

Mevcut durum (araştırmadan netleşen):
- **JWT zaten `tenant_id` claim'i taşıyor**: `Auth/JwtTokenService.cs`
  (satır ~19), `new("tenant_id", user.TenantId.ToString())` — token
  üretiminde hiçbir değişiklik gerekmiyor.
- **`ClaimsPrincipalExtensions.cs`'te yalnızca `GetUserId()` var** —
  `GetTenantId()` diye bir şey yok, eklenmesi gerekiyor.
- **`User` entity'sinde `TenantId` zaten var** (`Guid TenantId`).
- **17 çağrı yeri** (`db.Tenants.FirstAsync()`, tümü authenticated
  endpoint'ler altında):
  1. `Ai/AiCompletionPostProcessor.cs:75` — `PersistPromptRunAsync`
     paylaşılan yardımcı metodu (4 AI endpoint'i + QODR-0092'nin
     `ReportContentBuilder`'daki 2 arka-plan çağrısı tarafından
     kullanılıyor — **özel durum**, aşağıya bkz.).
  2. `Ai/AiEndpoints.cs:175` — `GET /api/ai/prompt-runs` (liste,
     `AdminOrApprover`).
  3-12. `PolicyLite/PolicyEndpoints.cs` — 10 çağrı yeri (satır 28, 47,
     97, 132, 144, 169, 197, 207, 236, 302) — `GET/POST /api/policies/*`
     endpoint'lerinin tümü.
  13. `Projects/ProjectEndpoints.cs:64` — `POST /api/projects`.
  14. `Remediation/RemediationPlanEndpoints.cs:48` — `POST /api/remediation-plans`.
  15-16. `Risk/RiskEndpoints.cs:45,73` — `GET`/`PATCH /api/risk/gate-thresholds`.
  17. `Users/UserEndpoints.cs:38` — `POST /api/users` — **en kritik
      olan**: yeni kullanıcının tenant'ını, oluşturan admin'in kendi
      tenant'ından değil, "ilk bulunan" tenant'tan alıyor. Bugün yalnızca
      tek tenant olduğu için yanlış davranış hiç gözlemlenmedi, ama bu
      endpoint'in "current user'ın tenant'ı" kavramının doğru
      tanımlanmasını sağlaması gerekiyor (QODR-0095'in sign-up akışının
      üzerine kurulacağı temel).
- **Özel durum — `PersistPromptRunAsync`**: bu yardımcı metot hem HTTP
  endpoint context'inden (principal mevcut) hem de arka planda çalışan
  `ReportGenerationWorker`'dan (principal YOK — `ReportContentBuilder.
  BuildAsync` → `BuildModernizationRoadmapAsync`/`BuildNarrativeAsync`
  → `PersistPromptRunAsync`) çağrılıyor. Bu yüzden `PersistPromptRunAsync`
  kendi içinde `db.Tenants.FirstAsync()` çağırmaya **devam edemez** —
  imzası `Guid tenantId` parametresi alacak şekilde değişmeli. Çağıranlar:
  - `AiEndpoints.cs`'teki 4 endpoint handler'ı → `principal.GetTenantId()`.
  - `ReportContentBuilder.cs`'teki `BuildModernizationRoadmapAsync`/
    `BuildNarrativeAsync` → zaten yüklenmiş olan `scanRun.Project?.TenantId`
    (bu iki private metoda da bir `Guid tenantId` parametresi eklenmesi
    gerekir, `BuildAsync`'ten geçirilir). `Project` teorik olarak null
    olabilir (orphaned scan run) — bu durumda AI çağrısı hiç yapılmadan
    ilgili bölüm "SkippedNoFindings"/"GenerationFailed" benzeri güvenli
    bir duruma düşürülür (implementasyon sırasında en uygun davranışa
    karar verilir).
- **Mevcut tenant-izolasyon testlerinin bir kusuru**: `PolicyPackImportExportTests.cs`
  ve `AiEndpointsTests.cs`'teki mevcut izolasyon testleri, ikinci
  tenant'ı çağıranın tenant'ından **sonra** ekliyor — bu yüzden
  `db.Tenants.FirstAsync()` hâlâ (yanlışlıkla) doğru tenant'ı
  döndürüyor ve testler yalnızca eksik `Where(TenantId==)` filtrelerini
  yakalıyor, `FirstAsync()` kısayolunun kendisini değil. Bu görev bu
  testleri güçlendirmeli (ikinci tenant'ı önce ekleyerek ya da JWT'nin
  claim'ine dayandığını doğrudan kanıtlayan bir senaryoyla).

Kapsam:
- `Auth/ClaimsPrincipalExtensions.cs`'e `GetTenantId()` eklenir
  (`GetUserId()` ile aynı desen, `"tenant_id"` claim'ini `Guid`'e
  parse eder).
- Yukarıdaki 17 çağrı yeri (+ `PersistPromptRunAsync`'in imza
  değişikliği ve 6 çağıranı) `principal.GetTenantId()` (veya arka plan
  yollarında `project.TenantId`) kullanacak şekilde güncellenir. Her
  handler'da `ClaimsPrincipal principal` parametresi yoksa eklenir
  (minimal API otomatik bind eder, ek konfigürasyon gerekmez).
- `Users/UserEndpoints.cs`'teki `POST /api/users`, yeni kullanıcıyı
  **çağıran admin'in kendi tenant'ına** atar (`principal.GetTenantId()`).
- Mevcut tenant-izolasyon testleri (`PolicyPackImportExportTests.cs`,
  `AiEndpointsTests.cs`) güçlendirilir — ikinci tenant/kullanıcı JWT
  claim'i üzerinden gerçekten farklı bir tenant'a ait olacak şekilde
  kurulur, sıralamaya bağımlı olmayan bir kanıt sağlanır.
- Yeni bir tenant-izolasyon testi `Users/UserEndpointsTests.cs`'e (veya
  en yakın karşılığına): iki farklı tenant'ın admin'i kendi `POST
  /api/users` çağrısını yapar, her ikisinin de oluşturduğu kullanıcının
  **kendi** tenant'ına ait olduğu doğrulanır.

Kapsam dışı:
- Yeni bir tenant'ın gerçekten oluşturulabileceği bir sign-up akışı
  (ayrı görev, QODR-0095 — bu görev yalnızca **var olan** tenant'ların
  doğru izole edildiğini garanti eder).
- `AuditEndpoints.cs`'teki `GET /api/audit-logs`'un (bu görevin
  kapsamındaki 17 listede yok — zaten `db.Tenants.FirstAsync()`
  kullanmıyor, hiç tenant filtresi yok) tenant'a göre filtrelenmesi —
  ayrı, daha büyük bir kapsam dışı bırakma kararı (bu görevde
  incelenmedi, gelecekte ayrı bir görev gerektirebilir).

Kabul kriterleri:
1. `GetTenantId()` doğru `Guid`'i döner (geçersiz/eksik claim için
   `null`).
2. 17 çağrı yerinin tümü artık `principal.GetTenantId()` (veya arka
   plan yollarında `project.TenantId`) kullanıyor; `db.Tenants.
   FirstAsync()` bu 17 yerin hiçbirinde kalmıyor (grep ile doğrulanır).
3. `POST /api/users`, yeni kullanıcıyı çağıran admin'in tenant'ına
   atar — iki farklı tenant admin'inin oluşturduğu kullanıcılar
   birbirine karışmaz.
4. Güçlendirilmiş izolasyon testleri, sıralamadan bağımsız olarak
   gerçek claim-bazlı çözümlemeyi kanıtlar (ikinci tenant/kullanıcı
   önce eklenip test edilse bile doğru sonuç).
5. `PersistPromptRunAsync`'in arka plan (`ReportGenerationWorker`)
   çağrı yolu regresyonsuz çalışır — QODR-0079/0092'nin rapor
   üretimi + AI enjeksiyonu davranışı bozulmaz.

Doğrulama:
- `dotnet test` — mevcut testler regresyonsuz geçer; güçlendirilmiş
  izolasyon testleri + yeni `UserEndpoints` testi eklenir.
- `podman compose build api` + container restart: temiz başlangıç.
- Gerçek Podman stack: mevcut tek tenant üzerinden tüm ana akışların
  (proje oluşturma, scan, policy, remediation, AI) regresyonsuz
  çalıştığı doğrulanır (tek tenant olduğu için davranış görünürde
  değişmemeli — yalnızca kod yolu değişiyor).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
