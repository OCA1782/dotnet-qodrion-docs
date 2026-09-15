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
