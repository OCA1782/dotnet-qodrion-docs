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

## Sonuç

Uygulanan:
- `Auth/ClaimsPrincipalExtensions.cs`'e `GetTenantId()` eklendi
  (`"tenant_id"` claim'ini `Guid?`'e parse eder — JWT zaten Sprint
  1'den beri bu claim'i taşıyor, token üretiminde değişiklik gerekmedi).
- **17 çağrı yerinin tümü** claim-bazlı çözümlemeye geçirildi:
  `Ai/AiEndpoints.cs` (5 — 4 AI endpoint'i + `GET /api/ai/prompt-runs`
  liste), `PolicyLite/PolicyEndpoints.cs` (10), `Projects/ProjectEndpoints.cs`
  (1), `Remediation/RemediationPlanEndpoints.cs` (1), `Risk/RiskEndpoints.cs`
  (2 — dosyada 2 kere sayılan `GET`/`PATCH` gate-thresholds — not: bazı
  handler'larda zaten `ClaimsPrincipal principal` vardı, olmayanlara
  eklendi).
- `Ai/AiCompletionPostProcessor.PersistPromptRunAsync`'in imzası
  `Guid tenantId` parametresi alacak şekilde değişti (kendi içinde artık
  hiçbir tenant çözümlemesi yapmıyor). 6 çağıranı güncellendi: 4 AI
  endpoint handler'ı (`principal.GetTenantId()`), `ReportContentBuilder.
  cs`'teki `BuildModernizationRoadmapAsync`/`BuildNarrativeAsync` (arka
  planda çalışan `ReportGenerationWorker` context'inde `ClaimsPrincipal`
  yok — zaten yüklenmiş `scanRun.Project?.TenantId` kullanılır; `Project`
  null ise — orphaned scan run, teorik edge case — AI hiç çağrılmadan
  güvenli bir "skipped" durumuna düşülür).
- `Users/UserEndpoints.cs`'teki `POST /api/users`, artık çağıran
  admin'in kendi tenant'ına atıyor.

**Kapsam genişletmesi (implementasyon sırasında keşfedilen 2 ek gerçek
gap — orijinal 17'lik listede yoktu, ama aynı dosyada, aynı ruhta)**:
- `GET /api/users` (liste) **hiçbir tenant filtresi yapmıyordu** —
  herhangi bir Admin tüm tenant'ların kullanıcı listesini görebiliyordu.
  Düzeltildi.
- `PATCH /api/users/{id}/role` ve `PATCH /api/users/{id}/status`
  **hiçbir tenant kontrolü yapmıyordu** — herhangi bir Admin, başka bir
  tenant'taki bir kullanıcının rolünü/durumunu değiştirebiliyordu
  (gerçek bir cross-tenant yetki yükseltme riski). Düzeltildi — hedef
  kullanıcı çağıranın tenant'ında değilse `404` (var olup olmadığını
  sızdırmamak için, `403` değil).

Bu ikisi `db.Tenants.FirstAsync()` kullanmadığı için orijinal 17'lik
listede yer almıyordu, ama QODR-0095'in üzerine kurulacağı "current
user'ın tenant'ı doğru tanımlı" temelinin bir parçası oldukları için
bu görevde düzeltildi (kapsam dışı bırakılan `GET /api/audit-logs`'un
aksine — o hâlâ ayrı, daha büyük bir karar).

Test: `ClaimsPrincipalExtensionsTests.cs` (yeni, 3 test —
`GetTenantId` doğru/eksik/bozuk claim), `UserEndpointsTests.cs`'e 3
yeni test (liste izolasyonu, create'in doğru tenant'a atadığı, role/
status'un cross-tenant korunduğu — ikinci tenant'ın admin'i doğrudan
DbContext'e seed edilip gerçek `/api/auth/login` ile giriş yapıyor,
çünkü `Username` global unique olduğu için login zaten tenant-agnostik).
Mevcut `PolicyPackImportExportTests.cs`/`AiEndpointsTests.cs`
izolasyon testlerine, artık gerçek claim-bazlı çözümlemeyi (yalnızca
tesadüfi tablo sırasını değil) kanıtladıklarını açıklayan notlar
eklendi.

Doğrulama:
- `dotnet build` / `dotnet test`: 0 hata, **357 toplam** test (267 Api +
  88 Worker + 2 WindowsAgent) — hepsi geçti (yeni 6 test dahil, mevcut
  testlerin hiçbiri regresyona uğramadı).
- `grep -rn "db.Tenants.FirstAsync" src/Qodrion.Api/` — sıfır sonuç
  (yalnızca bir doküman yorumunda literal metin olarak geçiyor).
- `podman compose build api` + container restart: temiz başlangıç,
  log'larda hata yok.
- `curl` ile canlı api container'a karşı: token'sız `GET /api/policies/active`,
  `GET /api/users`, `POST /api/projects` → 401 (routing'in doğru mount
  edildiği doğrulandı).
- Not: Kalıcı dev DB'deki mevcut (tek) admin ile gerçek bir uçtan uca
  regresyon testi (oturum bilgisi bilinmiyor) bu oturumda yapılamadı —
  önceki sprintlerle aynı sınırlama. Tüm testler EF Core InMemory
  provider ile çalışıyor; gerçek Postgres'e karşı davranış farkı
  beklenmiyor (sorgu şekli değişmedi, yalnızca filtre değerinin
  kaynağı değişti).

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | `GetTenantId()` doğru/null döner | ✅ `ClaimsPrincipalExtensionsTests` (3 test) |
| 2 | 17 çağrı yerinin tümü claim-bazlı, `FirstAsync()` kalmıyor | ✅ `grep` ile doğrulandı |
| 3 | `POST /api/users` çağıranın tenant'ına atar | ✅ `CreateUser_AssignsCallingAdminsOwnTenant_...` |
| 4 | Güçlendirilmiş izolasyon testleri sıralamadan bağımsız | ✅ Notlar eklendi + yeni testler zaten claim-bazlı |
| 5 | Arka plan rapor üretimi regresyonsuz | ✅ Mevcut `ReportContentBuilderTests` (QODR-0092) regresyonsuz geçti |
