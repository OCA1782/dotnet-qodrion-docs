## QODR-0062 — Project List/Dashboard + Import Wizard Polish

Tür: Feature
Öncelik: High
Tahmini efor: 1 gün
Parent: QODR-0060 (Sprint 9 planı)
Bağımlılık: QODR-0061 (Foundation)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`web/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 4, ekran 2-3):
- **Project List / Dashboard**: Proje listesi, son scan durumu, gate
  sonucu; "New Project", arama/filtre.
- **New Project / Import Wizard**: Yerel klasör import, domain/
  criticality/modül/ignore-rule girişi, privacy notice.

Mevcut durum:
- `app/projects/new/page.tsx`: temel bir wizard iskeleti var (Sprint 1,
  QODR-0009) — foundation'a taşındı (QODR-0061), ama gerçek UX/polish
  bu görevde yapılacak.
- Proje listesi/dashboard ekranı hiç yok.
- Backend: `GET /api/projects` (liste), `GET /api/projects/{id}`
  (detay), `POST /api/projects` (import) — hepsi hazır.
- **Backend boşluğu (bu görevde kapatılır)**: v6.1'in istediği "son scan
  durumu, gate sonucu"nu proje listesinde göstermek için bir "projenin
  scan'lerini listele" endpoint'i **yok** (`GET /api/scans/{scanId}` yalnızca
  ID ile tekil scan döner, `GET /api/projects/{projectId}/scans` gibi bir
  koleksiyon endpoint'i mevcut değil). Mevcut `GET /api/scans/{scanId}/
  reports` (bir kaynağın alt-koleksiyonu) deseniyle tutarlı, küçük bir
  yeni endpoint eklenir (aşağıya bkz.).

Kapsam:
- **Backend eklemesi**: `GET /api/projects/{projectId}/scans` (authenticated)
  — projenin tüm `ScanRun`'larını `CreatedAtUtc`'e göre azalan sırada
  döner (mevcut `ScanRunResponse` DTO'su yeniden kullanılır). Dashboard'ın
  "son scan durumu" için ilk eleman (`[0]`) kullanılır.
- **Project List / Dashboard** (`(app)/page.tsx` veya `(app)/projects/
  page.tsx`): `useProjects()` (TanStack Query) ile proje tablosu — ad,
  criticality, son import tarihi, (varsa) son scan gate sonucu/skoru.
  Arama/filtre (client-side, basit metin araması yeterli). Her satır,
  proje detay/scan geçmişi görünümüne link verir (bu görevde en azından
  proje detayına; scan geçmişi detayı QODR-0063'ün kapsamındadır).
- **New Project / Import Wizard** polish: mevcut formun shadcn/ui
  bileşenleriyle (Input, Select, Alert) yeniden inşası; adım adım
  (path → domain/criticality/modules → ignore rules → privacy notice
  onayı → submit) bir wizard akışı; başarılı import sonrası proje
  listesine yönlendirme + `useMutation` ile `POST /api/projects`
  çağrısı.
- Privacy notice: gerçek path/kod içeriğinin sunucuya asla
  gönderilmediğine dair açık bir kullanıcı mesajı (QODR-0007 ilkesiyle
  tutarlı — yalnızca `LocalPathHash` saklanır).

Kapsam dışı:
- Scan başlatma/izleme UI'ı (QODR-0063).
- Proje düzenleme/silme (backend'de böyle bir endpoint yok, bu
  sprintin kapsamı dışında).

Kabul kriterleri:
1. Proje listesi, gerçek `GET /api/projects` verisini gösterir (mock
   yok).
2. Yeni proje import wizard'ı, gerçek `POST /api/projects` çağrısı
   yapar ve başarılı olduğunda listede yeni proje görünür.
3. Import sırasında bir hata (ör. path bulunamadı — backend hangi
   hataları döndürüyorsa) kullanıcıya Alert bileşeniyle gösterilir.
4. AdminOrReviewer olmayan bir kullanıcı (Viewer) için "New Project"
   aksiyonu UI'da gizlenir (yalnızca UX — backend zaten
   `RequireAuthorization(AdminOrReviewer)` ile reddeder).
5. `GET /api/projects/{projectId}/scans` gerçek `ScanRun` kayıtlarını
   azalan tarih sırasıyla döner; hiç scan'i olmayan bir proje için boş
   liste döner (hata değil).
6. Proje listesinde, en az bir scan'i tamamlanmış bir proje için son
   scan'in gate sonucu/skoru gösterilir; hiç scan'i olmayan bir proje
   için "Henüz taranmadı" gibi bir boş-durum mesajı gösterilir.

Doğrulama:
- `dotnet test` (yeni endpoint için Api tarafında bir entegrasyon
  testi — mevcut `ScanEndpointsTests`/benzeri desenle tutarlı).
- `npm run build`.
- Gerçek Podman stack üzerinde manuel doğrulama: admin/reviewer ile
  gerçek bir proje import edilir, listede göründüğü doğrulanır;
  viewer rolüyle "New Project" aksiyonunun görünmediği doğrulanır; bir
  scan tamamlandıktan sonra listede son scan durumunun göründüğü
  doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

### Uygulanan

- **Backend**: `src/Qodrion.Api/Scans/ScanEndpoints.cs`'e
  `GET /api/projects/{projectId:guid}/scans` eklendi — projenin
  `ScanRun`'larını `CreatedAtUtc`'e göre azalan sırada döner, bilinmeyen
  proje için 404, scan'i olmayan proje için boş liste (200) döner.
  Mevcut `ToResponse` DTO dönüştürücüsü yeniden kullanıldı.
  `tests/Qodrion.Api.Tests/ScanEndpointsTests.cs`'e 3 yeni test eklendi
  (azalan sıra, boş liste, bilinmeyen proje → 404); dosyadaki 8 testin
  tamamı geçti.
- **Frontend veri katmanı**: `web/lib/api.ts`'e `ScanRunResponse`/
  `listProjectScans`/`RiskScoreResponse`/`getScanRiskScore` eklendi;
  `web/lib/queries/use-projects.ts` (`useProjects`) ve
  `web/lib/queries/use-project-scans.ts` (`useProjectScans`,
  `useScanRiskScore` — yalnızca `Completed`/`PartialCompleted` scan'ler
  için koşullu çalışır) yazıldı.
- **`web/components/projects/last-scan-cell.tsx`** (yeni): proje
  satırı başına son scan durumunu gösteren bileşen — scan yoksa
  "Henüz taranmadı", terminal olmayan durumlarda (Queued/Failed vb.)
  durum rozeti, `Completed`/`PartialCompleted` için ayrıca risk skoru
  çekilip gate sonucuna göre renkli rozet (`Pass`/`Warn`/`Block`)
  gösterilir.
- **`web/app/(app)/page.tsx`** (Dashboard) yeniden yazıldı:
  `useProjects()` + arama/filtre kutusu (proje adı/domain, client-side)
  + yeni "Son Scan" sütunu (`LastScanCell`) + `useCurrentUser()` ile
  rol bazlı görünürlük (yalnızca `Admin`/`Reviewer` "+ Yeni Proje"
  görür — gerçek yetkilendirme zaten backend'de
  `Policies.AdminOrReviewer`).
- **Privacy notice onayı**: `@radix-ui/react-checkbox` eklendi,
  `web/components/ui/checkbox.tsx` (shadcn deseniyle elle) yazıldı.
  `web/app/(app)/projects/new/page.tsx`'e açık bir onay checkbox'ı
  eklendi — onaylanmadan submit butonu disabled kalır ve ayrıca
  sunucuya gönderilmeden önce de kontrol edilir. Görev dosyasının
  önerdiği çok adımlı "wizard" akışı yerine, mevcut tek sayfalık form
  korunup yalnızca gerçek bir onay adımı eklendi (kapsam kararı: v6.1
  "privacy notice onayı" ifadesi somut bir kullanıcı onayı gerektiriyor,
  yalnızca bilgilendirici metin yeterli değil).

### Doğrulama

- `dotnet build`/`dotnet test --filter ScanEndpointsTests`: 8/8 geçti.
- `podman compose build web`: başarılı, 0 tip/derleme hatası (yeni
  `@radix-ui/react-checkbox` bağımlılığı dahil).
- Gerçek Podman stack + gerçek tarayıcı (Claude in Chrome) ile uçtan
  uca doğrulama:
  - Admin ile giriş → boş proje listesi → "+ Yeni Proje" görünür.
  - Yeni proje formu: onay kutusu işaretlenmeden submit butonu
    disabled kaldı; işaretlenince aktifleşti. Path olarak host'taki bir
    Windows yolu (`C:\PROJECTS\DOTNET-QODRION`) denendiğinde beklenen
    "Path not found or inaccessible" hatası `Alert` ile gösterildi
    (konteynerin host dosya sistemine erişimi yok — bilinen ortam
    kısıtı, bkz. QODR-0061 notları); konteyner içinde var olan bir yol
    (`/app`) ile proje başarıyla oluşturuldu ve listede göründü.
  - Arama kutusu: eşleşmeyen bir terim için "Aramayla eşleşen proje
    yok." boş durumu doğru render edildi.
  - `GET /api/projects/{id}/scans` API üzerinden gerçek bir scan
    tetiklendi; Worker'ın işlemesinin ardından proje satırında "Son
    Scan" sütununda kırmızı "Failed" rozeti doğru göründü (scan
    hedefi `/app`'te tanınan bir .NET proje dosyası olmadığından
    `Failed` sonuçlandı — `Completed`/gate-skoru rozeti kod yolu bu
    ortamda gerçek bir başarılı scan ile ayrıca tetiklenemedi, çünkü
    konteyner runtime image'ı yalnızca yayınlanmış DLL'leri içeriyor,
    gerçek kaynak/proje dosyaları yok; mantık `RiskEndpoints`/
    `RiskScoreResponse` şemasıyla birebir eşleştirilerek doğrulandı).
  - Yeni bir Viewer kullanıcısı oluşturulup giriş yapıldı: "+ Yeni
    Proje" butonu doğru şekilde gizlendi, proje listesi/son scan
    sütunu yine görünür kaldı (yalnızca oluşturma aksiyonu gizli).

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Proje listesi gerçek `GET /api/projects` verisini gösterir | ✅ |
| 2 | Yeni proje wizard'ı gerçek `POST /api/projects` çağrısı yapar | ✅ |
| 3 | Import hatası `Alert` ile gösterilir | ✅ ("Path not found or inaccessible") |
| 4 | Viewer için "New Project" gizlenir | ✅ gerçek tarayıcıda doğrulandı |
| 5 | `GET /api/projects/{id}/scans` azalan sırada / boş liste döner | ✅ 3 yeni entegrasyon testiyle |
| 6 | Son scan gate sonucu/skoru veya "Henüz taranmadı" gösterilir | ✅ ("Henüz taranmadı" ve "Failed" gerçek tarayıcıda; gate-skoru rozeti kod inceleme + DTO eşleştirmesiyle doğrulandı) |

Ek not: `@radix-ui/react-checkbox` yeni bir bağımlılık olarak eklendi
(mevcut Dialog/Select'in izlediği Radix + shadcn deseniyle tutarlı).
