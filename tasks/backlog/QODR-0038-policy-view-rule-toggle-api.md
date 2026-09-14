## QODR-0038 — Policy View + Rule Toggle API

Tür: Feature
Öncelik: High
Tahmini efor: 0.5-1 gün
Parent: QODR-0036 (Sprint 5 planı)
Bağımlılık: QODR-0037 (DB şeması + seed)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 4, 10 — API dokümanda tanımlı değil, bu görevde
tasarlanıyor):
- `GET /api/policies/active` — aktif pack (ad, version, tüm kuralların
  `isEnabled` durumu, kategori/severity).
- `PATCH /api/policies/rules/{ruleId}` — `isEnabled` (bool) +
  disable ederken zorunlu `reason` (string). Yalnızca Admin.
- Her enable/disable işlemi `AuditLog`'a yazılır
  (`PolicyRuleDisabled`/`PolicyRuleEnabled`).

Mevcut durum:
- `PolicyPack`/`PolicyRule` DB'de var, seed edilmiş (QODR-0037); bunları
  görüntüleyen/değiştiren bir endpoint yok.

Kapsam:
- `PolicyLite/Dtos.cs`: `PolicyRuleResponse`, `ActivePolicyResponse`,
  `UpdatePolicyRuleRequest(bool IsEnabled, string? Reason)`. (Not:
  QODR-0037'de `Policies/` klasörü, mevcut `Qodrion.Api.Auth.Policies`
  statik sınıfıyla namespace çakışması nedeniyle `PolicyLite/` olarak
  yeniden adlandırıldı.)
- `PolicyLite/PolicyEndpoints.cs`:
  - `GET /api/policies/active` (`AdminOnly` — bölüm 4 Settings ekranı
    kararıyla tutarlı).
  - `PATCH /api/policies/rules/{ruleId}` (`AdminOnly`) — disable
    (`IsEnabled=false`) isteğinde `Reason` boşsa `400`; enable
    isteğinde `Reason` opsiyonel. Var olmayan `ruleId` → `404`.
- `Program.cs`: `app.MapPolicyEndpoints()`.

Kapsam dışı:
- Disabled rule'ların scan pipeline'ına etkisi (QODR-0039).

Kabul kriterleri:
1. `GET /api/policies/active`, seed edilen tüm kuralları doğru
   `isEnabled=true` durumuyla döner.
2. Admin, `reason` ile bir kuralı disable edebilir; `reason` olmadan
   istek `400` döner.
3. Admin olmayan bir rol (`Reviewer`/`Approver`/`Viewer`) hem view hem
   toggle için `403` alır.
4. Disable/enable işlemi `AuditLog`'da doğru `action` adıyla görünür.
5. Var olmayan `ruleId` için `404`.

Doğrulama:
- `dotnet test` — `WebApplicationFactory` + InMemory DB ile view/toggle/
  yetki/audit senaryoları (Sprint 1-4'teki desenle tutarlı).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
