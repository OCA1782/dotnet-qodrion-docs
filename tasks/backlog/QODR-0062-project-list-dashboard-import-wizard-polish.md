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
