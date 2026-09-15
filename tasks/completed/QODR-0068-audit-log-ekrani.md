## QODR-0068 — Audit Log Ekranı

Tür: Feature
Öncelik: Medium
Tahmini efor: 0.5 gün
Parent: QODR-0065 (Sprint 10 planı)
Bağımlılık: Sprint 9 (QODR-0060-0064, foundation)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`web/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 4, ekran 11):
Kritik aksiyon geçmişi, proje/kullanıcı/event/tarihe göre filtre.

Mevcut durum (backend — hazır):
- `GET /api/audit-logs` (AdminOrApprover) — `actorId`/`action`/
  `entityType`/`from`/`to` filtreleri + `skip`/`take` sayfalama.
  Yanıt: `{Id, ActorId, Action, EntityType, EntityId, MetadataJson,
  TimestampUtc}`.

Kapsam:
- `(app)/audit-logs`: Tablo (Timestamp, Action, EntityType + EntityId,
  ActorId, `MetadataJson`'ın okunabilir bir özeti — ham JSON `<pre>`
  içinde veya basit key-value listesi olarak).
- Filtre paneli: Action (serbest metin veya bilinen action'ların
  bir listesi — ör. `RemediationPlanCreated`, `DryRunStarted`,
  `FindingStatusChanged` vb.), EntityType, tarih aralığı (from/to date
  picker).
- Sayfalama (skip/take, "sonraki/önceki").
- Ekran, yalnızca Admin/Approver rolüne sahip kullanıcılara nav'da
  görünür (backend zaten `AdminOrApprover` ile kısıtlıyor).

Kapsam dışı:
- Proje bazlı filtre (backend'de `EntityId` bir proje/scan/finding/plan
  ID'si olabilir ama ayrı bir `projectId` filtre parametresi yok — bu
  görevde eklenmez, yalnızca mevcut filtrelerle sınırlı kalınır).

Kabul kriterleri:
1. Admin/Approver, gerçek audit log kayıtlarını (`GET /api/audit-logs`)
   görüntüleyebilir.
2. Action/EntityType/tarih aralığı filtreleri gerçek sorguları
   doğru şekilde daraltır.
3. Reviewer/Viewer rolündeki bir kullanıcı için bu ekran nav'da
   görünmez (backend zaten 403 döner, bu yalnızca UX).

Doğrulama:
- `npm run build`.
- Gerçek Podman stack üzerinde manuel doğrulama: önceki görevlerde
  (remediation plan, finding status değişikliği) üretilmiş gerçek
  audit kayıtlarının doğru filtrelenip göründüğü doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

### Uygulanan

Backend değişikliği gerekmedi — `GET /api/audit-logs` zaten hazırdı.

- **`web/lib/api.ts`**: `AuditLogResponse`/`AuditLogFilters`,
  `listAuditLogs` eklendi.
- **`web/lib/queries/use-audit-logs.ts`** (yeni): `useAuditLogs`.
- **`web/app/(app)/audit-logs/page.tsx`** (yeni): Action/EntityType
  (bilinen değerlerin bir listesi — kod tabanındaki tüm
  `audit.LogAsync` çağrıları taranarak çıkarıldı: 12 action, 6 entity
  type) + tarih aralığı filtreleri, sayfalama, metadata'nın
  pretty-printed JSON `<pre>` gösterimi. Sayfaya rol kontrolü de
  eklendi (Admin/Approver değilse nazik bir uyarı mesajı — backend
  zaten 403 döner, bu yalnızca UX).
- **`web/app/(app)/layout.tsx`**: rol bazlı "Audit Log" nav linki
  eklendi.
- **Küçük bir refactor (DRY)**: `lib/roles.ts`'teki
  `canApproveFindings` → `isAdminOrApprover` olarak yeniden adlandırıldı
  ve genelleştirildi — üç farklı ekranda (Finding Detail, Remediation
  Plan onayı, şimdi Audit Log) aynı `Policies.AdminOrApprover` kuralını
  yansıtan tek bir fonksiyon haline getirildi (önceki isim "bulgu onayı"
  bağlamına özgüydü, Audit Log ile ilgisi yoktu). Çağrı yerleri
  güncellendi; `podman compose build web`'in tip kontrolü, hiçbir
  kullanım yerinin gözden kaçmadığını doğruladı.

### Doğrulama

- `podman compose build web`: başarılı, 0 tip/derleme hatası.
- Gerçek Podman stack + gerçek tarayıcı (Claude in Chrome), Admin ile:
  - Nav'da "Audit Log" linki göründü; sayfa QODR-0067'de bu oturumda
    üretilmiş **gerçek** audit kayıtlarını (RemediationPlanCreated,
    RemediationApproved, RemediationRejected, DryRunStarted/Completed/
    Failed, PatchGenerated) doğru şekilde, metadata'sıyla birlikte
    gösterdi (sistem-tetikli kayıtlar için `actorId` "sistem" olarak
    gösterildi).
  - Action filtresi `RemediationRejected` seçilince tam olarak
    beklenen tek kaydı gösterdi.
  - Başlangıç tarihi gelecek bir tarihe (17.09.2026) ayarlanınca doğru
    şekilde "Filtreyle eşleşen kayıt yok." gösterdi.
  - Reviewer ile: nav'da "Audit Log" linki gizliydi; sayfaya doğrudan
    URL ile gidildiğinde nazik bir "Admin veya Approver rolü
    gereklidir" mesajı gösterildi (çökme/ham hata yok).

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Admin/Approver gerçek audit log kayıtlarını görüntüleyebilir | ✅ |
| 2 | Action/EntityType/tarih aralığı filtreleri gerçek sorguları daraltır | ✅ |
| 3 | Reviewer/Viewer için ekran nav'da görünmez | ✅ (+ doğrudan URL erişiminde nazik mesaj) |
