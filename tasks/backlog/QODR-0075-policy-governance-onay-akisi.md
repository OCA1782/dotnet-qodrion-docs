## QODR-0075 — Policy Governance Onay Akışı (Rol Bazlı Approval)

Tür: Feature
Öncelik: High
Tahmini efor: 1 gün
Parent: QODR-0073 (Sprint 12 planı)
Bağımlılık: QODR-0074 (Çoklu Custom Policy Pack + YAML İçe/Dışa Aktarma)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/PolicyLite/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
v6.1 bölüm 10'un "Faz 2+" bıraktığı kalan iki kabiliyet: "policy diff
+ approval workflow" ve "rol bazlı policy approval". Sprint 5'te
(QODR-0038) rule enable/disable yalnızca Admin tarafından ve anında
uygulanıyordu; QODR-0074 ile pack activation da aynı anlık modele
sahip oldu. Bu görev, bir **öner → onayla/reddet** akışı ekler —
mevcut `RemediationPlan` onay akışıyla (QODR-0049-0052) kavramsal
olarak paralel bir desen.

Kapsam:
- **Yeni entity**: `PolicyChangeRequest` — `Id, TenantId, Type
  (RuleToggle | PackActivation), TargetId (RuleId veya PolicyPackId,
  string), ProposedChangeJson (ör. `{ "isEnabled": false, "reason":
  "..." }` veya `{ }` pack activation için), Status (Pending |
  Approved | Rejected), ProposedByUserId, ProposedAtUtc,
  ReviewedByUserId, ReviewedAtUtc, RejectionReason`.
- **`POST /api/policies/change-requests`** (Admin veya Reviewer):
  bir rule-toggle ya da pack-activation değişikliği önerir; hedef
  değişiklik **hemen uygulanmaz**, yalnızca `Pending` bir kayıt oluşur.
- **`GET /api/policies/change-requests`** (Admin, Reviewer veya
  Approver): bekleyen (ve isteğe bağlı geçmiş) önerileri listeler.
- **`POST /api/policies/change-requests/{id}/approve`** (Admin veya
  Approver): öneriyi onaylar — bu, mevcut rule-toggle (QODR-0038) veya
  pack-activation (QODR-0074) mantığını gerçekten tetikler ve
  `PolicyChangeRequest.Status`'u `Approved` yapar. **Four-eyes kuralı**:
  bir kullanıcı kendi önerdiği değişikliği onaylayamaz (`ProposedByUserId
  == currentUserId` ise `403`/`400`).
- **`POST /api/policies/change-requests/{id}/reject`** (Admin veya
  Approver): `reason` zorunlu; hiçbir etki yaratmaz, yalnızca
  `Rejected` + `RejectionReason` ile işaretlenir.
- **Mevcut doğrudan endpoint'ler korunur**: `PATCH
  /api/policies/rules/{ruleId}` ve `POST /api/policies/packs/{id}/activate`
  (QODR-0038/0074) Admin için hâlâ **doğrudan** çalışır — bu, acil
  durum/override yetkisi olarak bilinçli bir tasarım kararıdır (Admin
  zaten en yüksek yetkiye sahipti; onay akışı yalnızca Reviewer'a yeni
  bir "öner" kapasitesi ekliyor, mevcut Admin yetkisini kısıtlamıyor).
- **Audit event'leri**: `PolicyChangeRequested`, `PolicyChangeApproved`,
  `PolicyChangeRejected`.

Kapsam dışı:
- Çoklu onaylayıcı (2-of-3 approval), bildirim/e-posta entegrasyonu.
- Onay için zaman aşımı/otomatik red.
- Admin'in doğrudan endpoint'lerinin kaldırılması/kısıtlanması (bilinçli
  olarak bu görevde yapılmıyor, yukarıda gerekçelendirildi).
- Görsel "diff" gösterimi (ör. eski YAML'e karşı yeni YAML) — yalnızca
  `ProposedChangeJson`'daki yapılandırılmış veri saklanır; bir diff
  UI'ı QODR-0076'nın da kapsamı dışında.

Kabul kriterleri:
1. Reviewer bir rule-toggle önerisinde bulunabilir; bu, `PolicyRule.
   IsEnabled`'ı hemen değiştirmez — yalnızca `Pending` bir
   `PolicyChangeRequest` oluşturur.
2. Öneriyi yapmamış bir Approver (veya Admin) onaylayınca değişiklik
   gerçekten uygulanır (rule toggle ya da pack activation) ve audit'e
   yazılır.
3. Bir kullanıcı kendi önerisini onaylayamaz — denerse hata döner,
   hiçbir değişiklik uygulanmaz.
4. Reddedilen bir öneri hiçbir etki yaratmaz; `Status=Rejected`,
   `RejectionReason` dolu olur.
5. Admin, mevcut doğrudan endpoint'leri (rule toggle, pack activation)
   onay akışını atlayarak kullanmaya devam edebilir (regresyon yok).
6. Viewer rolü hiçbir change-request endpoint'ine erişemez (`403`).

Doğrulama:
- `dotnet test` — yeni `PolicyChangeRequestTests.cs` (öner/onayla/
  reddet/four-eyes/RBAC senaryoları); mevcut `PolicyEndpointsTests.cs`
  regresyonsuz geçer.
- Gerçek Podman stack: Reviewer ve Approver rolündeki gerçek
  kullanıcılarla (QODR-0069'daki gibi oluşturulan test kullanıcıları)
  gerçek bir öner→onayla akışı `curl` ile uçtan uca doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
