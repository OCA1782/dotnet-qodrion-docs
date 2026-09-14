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

## Sonuç (2026-09-14)

Durum: VERIFIED

Yapılanlar:
- `PolicyLite/Dtos.cs`: `PolicyRuleResponse` (RuleJson'dan Category/
  Severity/Title deserialize edilir), `ActivePolicyResponse`,
  `UpdatePolicyRuleRequest`.
- `PolicyLite/PolicyEndpoints.cs`:
  - `GET /api/policies/active` (`AdminOnly`) — aktif pack'i (en güncel
    `IsActive` pack, `CreatedAtUtc` ile seçilir) tüm kurallarıyla döner.
  - `PATCH /api/policies/rules/{ruleId}` (`AdminOnly`) — disable
    isteğinde `Reason` boşsa `400`; enable ederken `DisabledReason`/
    `DisabledAtUtc`/`DisabledByUserId` temizlenir. Var olmayan pack/rule
    → `404`.
  - Her iki işlem de `AuditLog`'a `PolicyRuleDisabled`/`PolicyRuleEnabled`
    olarak yazılır (`EntityId` = `PolicyRule.Id`, `RuleId`/`Reason`
    metadata'da — mevcut audit deseniyle tutarlı, diğer entity'lerin
    PK'sını `EntityId` olarak kullanma kuralına uyulur).
- `Program.cs`: `app.MapPolicyEndpoints()`.
- Testler: `PolicyEndpointsTests.cs` (8 test — view, disable+audit,
  gerekçesiz disable 400, re-enable+audit, bilinmeyen rule 404,
  Reviewer/Approver/Viewer'ın hem view hem toggle için 403 aldığı
  `[Theory]` testi).

Kabul kriterleri:

| Kriter | Durum | Kanıt |
|---|---|---|
| `GET /api/policies/active` tüm kuralları `isEnabled=true` ile döner | ✅ | `Admin_CanViewActivePolicy_WithAllRulesEnabled` |
| Admin `reason` ile disable edebilir; gerekçesiz `400` | ✅ | `Admin_CanDisableRule_WithReason_AndAuditLogIsWritten`, `DisableRule_WithoutReason_ReturnsBadRequest` |
| Admin olmayan roller view+toggle için `403` | ✅ | `NonAdminRoles_CannotViewOrToggle_ReturnsForbidden` (Reviewer/Approver/Viewer) |
| Disable/enable `AuditLog`'da doğru action adıyla görünür | ✅ | `Admin_CanDisableRule_...`, `Admin_CanReEnableRule_AndAuditLogIsWritten` |
| Var olmayan `ruleId` için `404` | ✅ | `ToggleUnknownRule_ReturnsNotFound` |

Test durumu: Api.Tests 85 → 93 (+8), Worker.Tests 53 (değişmedi). Toplam 146
test, tümü geçti (`dotnet test` — Passed: 146, Failed: 0).

Değişen dosyalar (code repo):
- `src/Qodrion.Api/PolicyLite/Dtos.cs` (yeni)
- `src/Qodrion.Api/PolicyLite/PolicyEndpoints.cs` (yeni)
- `src/Qodrion.Api/Program.cs` (değişti)
- `tests/Qodrion.Api.Tests/PolicyEndpointsTests.cs` (yeni)

Sonraki görev: QODR-0039 (Scan Pipeline'da Disabled-Rule Filtrelemesi).
