## QODR-0152 — Proje Listesi: Arşivle / Düzenle / Yeniden Başlat

Tür: Feature
Öncelik: Medium
Kaynak: Kullanıcının isteği — "projeler > liste > yeniden başlat - sil -
düzenle gibi fonksiyonlar da olmalı"

Repository: `C:/PROJECTS/dotnet-qodrion` (backend + frontend)

### Talep ve kapsam netleştirme

Kullanıcı, Projeler listesindeki her satıra "yeniden başlat", "sil" ve
"düzenle" fonksiyonları eklenmesini istedi. Üç mimari kısıtlama
nedeniyle doğrudan literal bir "sil"/"restart" uygulanamaz:

1. Qodrion hiçbir zaman hard-delete yapmaz (Users'daki "Pasif Et"
   deseni) — audit log append-only olduğundan, bir entity tamamen
   silinirse geçmiş audit kayıtları "hayalet" bir ID'ye işaret eder.
2. Gerçek local path/Git URL hiçbir zaman DB'ye açık yazılmaz (yalnızca
   hash) — bu yüzden "aynı ayarlarla yeniden tara" teknik olarak
   mümkün değil; path/URL'yi yeniden girmek gerekir.
3. Path/GitUrl, proje oluşturulduktan sonra düzenlenemez (kaynağın
   değişmesi, mevcut taramaların/bulguların hangi koda ait olduğu
   garantisini bozar).

`AskUserQuestion` ile kullanıcıya üç kısıtlamayı açıklayan sorular
soruldu, kullanıcı önerilen (Recommended) seçenekleri onayladı:

- **Sil → Arşivle**: Users'daki "Pasif Et" ile birebir aynı desen.
- **Yeniden Başlat → Kısayol**: Listeden doğrudan
  `/projects/{id}/scan/new` formuna (zaten var olan Git/Local Tabs'lı
  Yeni Scan formu) giden bir link.
- **Düzenle kapsamı → Ad, Domain, Kritiklik, Ignore rules**: yalnızca
  gerçekten DB'de tutulan alanlar; Path/GitUrl kasıtlı olarak
  düzenleme kapsamı dışında.

### Backend

- `Data/Entities/ProjectStatus.cs` (yeni) — `enum { Active, Archived }`.
- `Data/Entities/Project.cs` — `Status` alanı eklendi
  (`ProjectStatus.Active` varsayılan).
- `QodrionDbContext.cs` — `Project.Status` için
  `HasConversion<string>()`.
- Migration `AddProjectStatus` (`20261012083913`) — `dotnet ef
  migrations add` + `dotnet ef database update`. **Not**: migration,
  var olan satırlara `DEFAULT ''` uyguladı (EF, C# tarafındaki
  `= ProjectStatus.Active` varsayılanını DB migration'ına otomatik
  yansıtmaz); var olan 14 proje satırı için canlı DB'de bir düzeltme
  SQL'i (`UPDATE "Projects" SET "Status" = 'Active' WHERE "Status" =
  ''`) doğrudan postgres container'ı üzerinde çalıştırıldı. Yeni
  oluşturulan projeler için bu sorun yok (C# tarafı her zaman açıkça
  `Status = ProjectStatus.Active` set ediyor).
- `Projects/Dtos.cs` — `ProjectResponse`'a `Status` ve `IgnoreRules`
  (liste, düzenleme formunun pre-fill'i için) eklendi;
  `UpdateProjectRequest(Name, Domain, Criticality, IgnoreRules)` ve
  `UpdateProjectStatusRequest(Status)` yeni record'ları.
- `Projects/ProjectEndpoints.cs` — iki yeni endpoint, `UserEndpoints.cs`'in
  `PATCH /{id}/role` ve `PATCH /{id}/status` desenini birebir
  izliyor (tenant sahiplik kontrolü → 404, `Enum.TryParse` doğrulaması,
  audit log `From`/`To` metadata'sıyla):
  - `PATCH /api/projects/{id}` — Name/Domain/Criticality/IgnoreRules
    günceller, `audit.LogAsync(..., "ProjectUpdated", ...)`.
  - `PATCH /api/projects/{id}/status` — Active/Archived geçişi,
    `audit.LogAsync(..., "ProjectStatusChanged", ...)`.
  Her ikisi de `Policies.AdminOrReviewer` (proje oluşturma ile aynı
  yetki seviyesi).
- `ToResponse(Project)` güncellendi: `Status` ve `IgnoreRulesJson`'dan
  deserialize edilen `IgnoreRules` listesi döner.
- `tests/Qodrion.Api.Tests/ProjectEndpointsTests.cs` — 6 yeni test:
  arşivle/aktif et round-trip + audit log sayısı, geçersiz status
  değeri → 400, Viewer rolü arşivleyemiyor → 403, alan güncelleme
  (Name/Domain/Criticality/IgnoreRules) + audit log, başka bir
  tenant'ın projesini güncelleme → 404.

### Frontend

- `lib/api.ts` — `ProjectResponse` tipine `status`/`ignoreRules`
  eklendi; `updateProject()`/`updateProjectStatus()` fonksiyonları.
- `lib/queries/use-projects.ts` — `useUpdateProject()` ve
  `useUpdateProjectStatus()` mutation hook'ları (`use-users.ts`'teki
  `useUpdateUserStatus()` deseniyle aynı — başarıda `["projects"]` ve
  `["project"]` query key'lerini invalidate eder).
- `app/(app)/page.tsx`:
  - Yeni "Durum" sütunu (sıralanabilir) + "İşlemler" sütunu (yalnızca
    `canManageProjects` rolü — Admin/Reviewer — için görünür).
  - Yeni Durum filtre dropdown'ı (Tümü/Aktif/Arşivlenmiş),
    Kritiklik filtresiyle aynı desen.
  - `ProjectRow` bileşeni: Durum `Badge` (Aktif=outline,
    Arşivlenmiş=secondary + satır `opacity-60`), "Yeniden Başlat"
    (arşivlenmiş projede devre dışı — `/projects/{id}/scan/new`'e
    link), "Düzenle" (Dialog açar), "Arşivle"/"Aktif Et" (durum
    toggle, Users'daki `UserRow`'un `handleStatusToggle` deseniyle
    birebir aynı).
  - `EditProjectForm` bileşeni: Name/Domain/Criticality/IgnoreRules
    alanlarını proje değerleriyle pre-fill eder, `CreateUserForm`
    deseniyle aynı Dialog + form yapısı.

### Kapsam dışı (bilinçli)

- Path/GitUrl düzenleme — mimari olarak yok (bkz. yukarıdaki kısıt 3).
- Gerçek "aynı ayarlarla tek tıkla restart" — path/URL DB'de
  saklanmadığından mümkün değil; kullanıcı Yeni Scan formunda path'i
  (veya Git URL'sini) yeniden girmeli.
- Arşivlenmiş bir projenin scan geçmişi/bulguları gizlenmiyor —
  yalnızca listede "Arşivlenmiş" rozeti ve devre dışı "Yeniden
  Başlat" ile işaretleniyor; proje detay sayfası hâlâ erişilebilir.

### Doğrulama

- Backend: `dotnet test` → 485/485 geçti (368 Api + 115 Worker + 2
  WindowsAgent; yeni 6 test dahil).
- Frontend: `npx tsc --noEmit` → 0 hata.
- Canlı tarayıcı testi (Claude in Chrome, `podman compose build api
  web` + `up -d` sonrası): Projeler listesinde bir projeyi arşivledim
  (Durum rozeti "Arşivlenmiş" oldu, satır soluklaştı, "Yeniden
  Başlat" devre dışı kaldı) → Düzenle diyaloğunu açıp Kritiklik'i
  Normal'den High'a değiştirip kaydettim (listede anında yansıdı,
  Arşivlenmiş durumu korundu) → Aktif Et ile geri aldım → "Yeniden
  Başlat"a tıklayıp `/projects/{id}/scan/new` formuna (Local/Git Tabs
  dahil) doğru yönlendiğini doğruladım.

### Sonuç

Tamamlandı. Projeler listesi artık Arşivle/Aktif Et, Düzenle ve
Yeniden Başlat (kısayol) fonksiyonlarına sahip; hiçbiri hard-delete
veya DB'de saklanmayan path/URL alanlarını düzenleme gerektirmiyor.

Git izinleri: Değişiklik yapıldı; commit/push kullanıcı onayı bekliyor.
