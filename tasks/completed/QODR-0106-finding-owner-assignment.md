## QODR-0106 — Finding Owner Assignment

Tür: Feature (orta boy)
Öncelik: Medium
Tahmini efor: <0.5 gün
Kaynak: QODR-0064'te not edilen kalem; QODR-0104 planının 2. alt görevi.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Data/Entities/Finding.cs`,
  `src/Qodrion.Api/Findings/`, `web/components/findings/finding-detail-dialog.tsx`)
- Docs: `C:/PROJECTS/docs/qodrion`

### Araştırmadan netleşen kapsam kararı

`GET /api/users` (atanabilecek kullanıcı listesini çekmek için gerekli)
zaten bilinçli olarak `AdminOnly` — Reviewer/Approver bu listeyi
çekemiyor. Bu görev bu sınırı genişletmiyor (Users yönetim ekranlarını
etkileyecek daha büyük bir karar olurdu); bu yüzden atama özelliği de
tutarlı olarak yalnızca Admin'e açık.

Kapsam:
- `Finding` entity'sine `Guid? AssignedToUserId` alanı eklenir (EF Core
  migration) — `RemediationPlan.ApprovedByUserId` ile aynı desen (düz
  scalar kolon, navigation property yok).
- `PATCH /api/findings/{findingId}/assignee` (Admin) — body:
  `{ userId: Guid | null }`. `userId` verilmişse hedef kullanıcının
  ÇAĞIRANIN tenant'ına ait olduğu doğrulanır (aksi halde `400` —
  cross-tenant atama engellenir). `null` ataması kaldırır.
- `FindingResponse`'a `assignedToUserId` eklenir.
- Web Console: `finding-detail-dialog.tsx`'e (yalnızca Admin rolü için)
  kullanıcı seçici + "Ata"/"Atamayı Kaldır" kontrolü eklenir.

Kapsam dışı:
- `GET /api/users`'ın erişim kapsamının genişletilmesi.
- Atanan kullanıcıya bildirim/e-posta gönderimi.
- Findings listesinde "bana atananlar" filtresi (ayrı bir görev
  olabilir).

Kabul kriterleri:
1. Admin bir bulguyu tenant içindeki bir kullanıcıya atayabilir/
   atamasını kaldırabilir.
2. Başka bir tenant'ın kullanıcısına atama denemesi `400` döner.
3. Web Console'da atama kontrolü çalışır (Admin-only).

Doğrulama:
- `dotnet test` — yeni testler + mevcut testler regresyonsuz.
- `podman compose build web` — type-check temiz.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

`Finding.AssignedToUserId` (`Guid?`, düz scalar kolon) eklendi + EF
Core migration (`20260921074359_AddFindingAssignedToUser`) oluşturuldu
ve dev Postgres'e uygulandı. `PATCH /api/findings/{findingId}/assignee`
(Admin-only) eklendi: `userId` verilmişse hedef kullanıcının çağıranın
tenant'ına ait olduğu doğrulanır (aksi halde `400`), `null` ataması
kaldırır, `FindingAssigneeChanged` audit log'u yazar. `FindingResponse`'a
`assignedToUserId` eklendi.

Web Console: `web/lib/roles.ts`'e `isAdmin()` eklendi (`GET /api/users`
zaten Admin-only olduğu için tutarlılık); `finding-detail-dialog.tsx`'e
Admin-only bir `FindingAssigneeControl` (kullanıcı seçici `<Select>`)
eklendi.

Doğrulama:
- `dotnet test`: yeni 4 test (atama/kaldırma+audit log, cross-tenant
  atama denemesi `400`, Reviewer'ın atayamaması `403`, başka tenant'ın
  bulgusu için `404`), 0 regresyon.
- `podman compose build web`: `Compiled successfully`, type-check temiz.
- **Gerçek Podman stack**: migration gerçek dev Postgres'e uygulandı
  (`ALTER TABLE "Findings" ADD "AssignedToUserId" uuid;`); canlı
  `curl` ile bilinmeyen bir finding için `assignee` çağrısının `404`
  döndüğü doğrulandı (gerçek bir Finding'in canlı stack'te
  oluşturulması, gerçek statik analiz taraması gerektirdiğinden bu
  oturumda pratik değildi — endpoint'in tam davranışı testlerle
  deterministik olarak kanıtlandı).

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Admin bir bulguyu tenant içindeki kullanıcıya atayabilir/kaldırabilir | ✅ test |
| 2 | Başka tenant'ın kullanıcısına atama `400` döner | ✅ test |
| 3 | Web Console'da atama kontrolü çalışır (Admin-only) | ✅ kod incelemesi + type-check |
