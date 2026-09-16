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

## Sonuç

### Uygulanan

- **Yeni entity**: `PolicyChangeRequest` (`Type`, `TargetId`,
  `ProposedChangeJson`, `Status`, `ProposedByUserId`/`CreatedAtUtc`,
  `ReviewedByUserId`/`ReviewedAtUtc`/`RejectionReason`) + 2 enum
  (`PolicyChangeType`: RuleToggle/PackActivation,
  `PolicyChangeRequestStatus`: Pending/Approved/Rejected). Migration:
  `AddPolicyChangeRequests` (gerçek Postgres'e uygulandı).
- **4 yeni endpoint**: `POST /api/policies/change-requests`
  (Admin/Reviewer önerir — hedef değişiklik hemen uygulanmaz), `GET
  /api/policies/change-requests` (Admin/Reviewer/Approver listeler),
  `POST .../{id}/approve` (Admin/Approver onaylar — **four-eyes**:
  kendi önerisini onaylayamaz, `400`), `POST .../{id}/reject`
  (Admin/Approver, `reason` zorunlu).
- **Kod paylaşımı**: `ApplyRuleToggle`/`ActivatePackAsync` yardımcı
  metotlarına çıkarıldı — hem mevcut doğrudan endpoint'ler (`PATCH
  .../rules/{ruleId}`, `POST .../packs/{id}/activate`, QODR-0038/0074)
  hem de onaylanan bir change-request **aynı** mantığı çalıştırır;
  mantık iki yerde ayrı ayrı yazılmadı.
- **Admin'in doğrudan yetkisi korundu** (bilinçli tasarım kararı,
  task dosyasında gerekçelendirildi): `PATCH .../rules/{ruleId}` ve
  `POST .../packs/{id}/activate` onay akışını atlayarak Admin için
  hâlâ anında çalışır.
- **Audit event'leri**: `PolicyChangeRequested`, `PolicyChangeApproved`,
  `PolicyChangeRejected` (mevcut `PolicyRuleEnabled/Disabled` ve
  `PolicyPackActivated` event'leri, onay sırasında da doğru şekilde
  yazılmaya devam ediyor — `ApplyRuleToggle`/`ActivatePackAsync`
  paylaşımı sayesinde).
- 9 yeni test (`PolicyChangeRequestTests.cs`): Reviewer önerir (anında
  uygulanmaz), Approver onaylar (rule toggle + pack activation, her
  ikisi de gerçekten uygulanıyor + audit'e yazılıyor), four-eyes
  (kendi önerisini onaylayamama), reddetme (gerekçeli, etkisiz),
  gerekçesiz reddetmenin `400` dönmesi, Admin'in doğrudan endpoint'i
  hâlâ kullanabilmesi (regresyon), Viewer'ın hiçbirine erişememesi,
  Reviewer'ın onaylayamaması (yalnızca önerme/listeleme).

### Doğrulama

- `dotnet build`: 0 hata. `dotnet ef migrations add
  AddPolicyChangeRequests` hatasız üretildi, gerçek Postgres'e
  `dotnet ef database update` ile uygulandı.
- `dotnet test tests/Qodrion.Api.Tests`: **221/221** geçti
  (regresyonsuz; +9 yeni test, önceki 212'ye ek).
- Gerçek Podman stack: gerçek `reviewertest`/`approvertest` kullanıcılarıyla
  (QODR-0069'dan kalma) uçtan uca doğrulandı — Reviewer bir rule-toggle
  önerdi (`QD-DOTNET-SEC-002` disable), aktif policy hâlâ enabled
  gösterdi (henüz uygulanmadı), Approver onayladı, aktif policy artık
  disabled + `disabledReason` doğru gösterdi, `PolicyChangeRequested`/
  `PolicyChangeApproved` audit'te göründü. Four-eyes de gerçek
  Admin token'ıyla doğrulandı (kendi önerisini onaylamaya çalışınca
  `400`). Doğrulama sonrası kural tekrar enable edildi, geçici
  change-request/audit kayıtları veritabanından temizlendi.

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Reviewer önerir, hemen uygulanmaz | ✅ testle + gerçek stack'te doğrulandı |
| 2 | Approver (önerici hariç) onaylayınca gerçekten uygulanır + audit | ✅ testle + gerçek stack'te doğrulandı |
| 3 | Kullanıcı kendi önerisini onaylayamaz | ✅ testle + gerçek stack'te doğrulandı |
| 4 | Reddedilen öneri etkisiz kalır | ✅ testle doğrulandı |
| 5 | Admin doğrudan endpoint'leri kullanmaya devam edebilir | ✅ testle doğrulandı |
| 6 | Viewer hiçbir change-request endpoint'ine erişemez | ✅ testle doğrulandı |

### Sprint 12 notu

QODR-0074 + QODR-0075 tamamlandı. Sıradaki ve son alt görev QODR-0076
(Web Console — Policy Yönetimi Ekranı Genişletmesi), backend'in
tamamını (çoklu pack, import/export, onay akışı) arayüze taşıyacak.
