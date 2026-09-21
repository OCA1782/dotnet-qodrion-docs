## QODR-0101 — Audit Log Ekranında Proje Filtresi

Tür: Feature (küçük)
Öncelik: Medium
Tahmini efor: <0.5 gün
Kaynak: QODR-0068'de not edilen kalem; QODR-0100 planının 1. alt görevi.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Audit/AuditEndpoints.cs`,
  `web/app/(app)/audit-logs/page.tsx`, `web/lib/api.ts`)
- Docs: `C:/PROJECTS/docs/qodrion`

### Araştırmadan netleşen kapsam sınırı

`AuditLog.EntityType` şu değerleri alabiliyor: `Project`, `User`,
`Finding`, `RemediationPlan`, `PatchRun`, `PolicyRule`, `PolicyPack`,
`PolicyChangeRequest`, `GateThresholdConfig`. Bunlardan yalnızca ikisi
bir projeye net şekilde bağlanabilir:
- `Project` — doğrudan (kaydın kendisi).
- `Finding` — zincirleme (`Finding.ScanRunId` → `ScanRun.ProjectId`).

Diğerleri (`User`, `RemediationPlan`/`PatchRun` — bir plan birden fazla
projenin bulgusunu içerebilir, `PolicyPack`/`PolicyRule`/
`PolicyChangeRequest`/`GateThresholdConfig`) tasarım itibariyle
tenant-seviyesinde, bir projeye özgü değil. Bu, bir bug değil, mevcut
veri modelinin doğal sonucu — proje filtresi aktifken bu tür kayıtların
listede görünmemesi **doğru** davranış (yanlış negatif değil).

Kapsam:
- `GET /api/audit-logs`'a opsiyonel `Guid? projectId` parametresi
  eklenir. Verildiğinde sorgu şu birleşime indirgenir:
  `(EntityType == "Project" && EntityId == projectId)` VEYA
  `(EntityType == "Finding" && o Finding'in ScanRun'ı bu projeye ait)`.
- Web Console: audit-logs sayfasına proje seçici (dropdown, `useProjects()`)
  eklenir.

Kapsam dışı:
- `ScanRun`/`Report` entity'leri için audit log YAZMA — şu anda bu
  entity'ler için hiç audit log üretilmiyor (ayrı bir görev; bu görev
  yalnızca MEVCUT log'ları filtreliyor).
- `RemediationPlan`/`PatchRun` için "hangi projeye ait" hesaplaması —
  birden fazla projenin bulgusunu içerebileceğinden anlamsız/yanıltıcı
  olur, bilinçli olarak dışarıda bırakıldı.

Kabul kriterleri:
1. `?projectId=X` verildiğinde yalnızca o projeye ait `Project`/`Finding`
   kayıtları döner.
2. `projectId` olmadan davranış değişmez (geriye dönük uyumlu).
3. Web Console'da proje seçici filtre olarak çalışır.

Doğrulama:
- `dotnet test` — yeni test + mevcut testler regresyonsuz.
- `podman compose build web` — type-check temiz.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

`GET /api/audit-logs`'a opsiyonel `Guid? projectId` parametresi
eklendi. Verildiğinde: önce o projeye ait `ScanRun`'lardaki `Finding`
ID'leri (string olarak) tek bir sorguyla toplanır, sonra ana sorgu
`(EntityType == "Project" && EntityId == projectIdText) ||
(EntityType == "Finding" && findingIdsForProject.Contains(EntityId))`
ile filtrelenir (EF Core `List<string>.Contains` → SQL `IN`, güvenilir
şekilde çevrilir).

Web Console: `audit-logs/page.tsx`'e `useProjects()` ile beslenen bir
proje seçici eklendi; `AuditLogFilters`/`listAuditLogs` (`api.ts`)
`projectId` parametresini destekler.

Doğrulama:
- `dotnet test`: yeni test (`GetAuditLogs_FilteredByProjectId_
  OnlyReturnsProjectAndItsFindingEntries`) dahil tüm testler geçti
  (toplam sayı QODR-0103 ile birlikte aşağıda raporlanıyor).
- **Web build/type-check (sonraki oturumda tamamlandı, 2026-09-21)**:
  önceki oturumdaki `podman compose build web` başarısızlığının
  gerçek nedeni bulundu — Alpine CDN'e özgü bir kesinti değil, podman
  machine'in (WSL VM) DNS çözümlemesi genel olarak bozulmuştu (host
  yeniden başlatma/ağ değişikliğinden sonra, `google.com` bile
  çözülemiyordu). `podman machine stop` + `start` ile DNS düzeldi;
  `podman compose build web` bu kez **başarılı** oldu (`Compiled
  successfully`, `/audit-logs` route'u temiz derlendi).

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | `?projectId=X` yalnızca o projeye ait kayıtları döner | ✅ test |
| 2 | `projectId` olmadan davranış değişmez | ✅ mevcut testler regresyonsuz |
| 3 | Web Console'da proje seçici çalışır | ✅ `podman compose build web` başarılı (2026-09-21) |
