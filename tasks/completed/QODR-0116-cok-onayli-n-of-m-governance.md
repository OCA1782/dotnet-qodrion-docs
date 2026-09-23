## QODR-0116 — Çok Onaylı (N-of-M) Governance

Tür: Feature (net-new, orta-büyük boy)
Öncelik: Medium
Tahmini efor: ~1 gün
Kaynak: QODR-0113'te araştırılıp ertelenmişti (gerçekten büyük bir
değişiklik olduğu tespit edilmişti); kullanıcı kararı gözden geçirip
tamamlanmasını istedi (2026-09-23). QODR-0114 planının 2. alt görevi.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/PolicyLite/`,
  `src/Qodrion.Api/Remediation/`, `src/Qodrion.Api/Data/`)
- Docs: `C:/PROJECTS/docs/qodrion`

### Bağlam

Bugün hem `PolicyChangeRequest.Approve` hem `RemediationPlan.Approve`
tek bir Admin/Approver çağrısıyla ANINDA `Approved`'a geçiyor
(bkz. `PolicyEndpoints.cs`, `RemediationPlanEndpoints.cs`). Bu görev,
her iki akışa da opsiyonel bir "N-of-M" eşiği ekliyor: bir kayıt
oluşturulurken `RequiredApprovalCount` (varsayılan 1 — geriye dönük
uyumlu) belirtilebilir; eşik 1'den büyükse, `Approved`'a geçiş ancak
o kadar FARKLI kullanıcı onayladığında gerçekleşir.

### Tasarım kararları

- Yeni, iki tür arasında paylaşılan bir `GovernanceApproval` tablosu
  (`EntityType` discriminator: `PolicyChangeRequest`/`RemediationPlan`,
  `EntityId`, `ApproverUserId`, `ApprovedAtUtc`) — ayrı iki join tablosu
  yerine tek bir tablo (iki gerçek çağıran site zaten var, bu bir
  varsayımsal genelleme değil).
- `(EntityType, EntityId, ApproverUserId)` üzerinde unique index —
  aynı kullanıcının aynı kaydı iki kez onaylaması DB seviyesinde de
  engellenir.
- `PolicyChangeRequest`/`RemediationPlan`'a `RequiredApprovalCount`
  (int, varsayılan 1) eklenir. Oluşturma isteklerine opsiyonel
  `RequiredApprovalCount` (1-10 aralığı, null = 1) eklenir.
- Approve endpoint'leri: onay her zaman bir `GovernanceApproval` satırı
  olarak KAYDEDİLİR (aynı kullanıcı ikinci kez onaylarsa 409); eşik
  henüz karşılanmadıysa kayıt `Pending`/`PendingApproval` durumunda
  kalır ve 200 OK ile "kaç/kaç onaylandı" bilgisi döner; eşik
  karşılanınca mevcut "gerçekten uygula" mantığı (rule toggle/pack
  activation/plan approval) HİÇ DEĞİŞMEDEN çalışır.
- `PolicyChangeRequest`'in mevcut "four-eyes" kuralı (öneriyi yapan
  kişi onaylayamaz) korunur — bu kişinin onayı hiçbir zaman kabul
  edilmez, N ne olursa olsun.
- Reddetme (reject) davranışı DEĞİŞMİYOR: tek bir Admin/Approver'ın
  reddi, kaç kişi onaylamış olursa olsun kaydı anında `Rejected`
  yapar (oybirliği gerektirmiyor — bilinçli tasarım: veto tek taraflı).
- Yeni bir "onaylayanlar listesi" görüntüleme endpoint'i EKLENMİYOR
  (kapsam dışı); DTO'lara yalnızca `ApprovedCount`/`RequiredApprovalCount`
  sayaçları eklenir.

Kapsam:
- `Data/Entities/GovernanceApproval.cs` (yeni) + `GovernanceEntityType`
  enum.
- `PolicyChangeRequest`/`RemediationPlan` entity'lerine
  `RequiredApprovalCount` (int, default 1).
- `QodrionDbContext` — yeni `DbSet`, index'ler, yeni migration.
- Paylaşılan `Governance/GovernanceApprovalHelper.cs` (yeni, statik) —
  onay kaydı + distinct-onaylayan-sayısı mantığı, her iki endpoint
  dosyası tarafından kullanılır.
- `PolicyEndpoints.cs`'in `change-requests/{id}/approve`'u ve
  `RemediationPlanEndpoints.cs`'in `{id}/approve`'u yukarıdaki mantığa
  göre yeniden yazılır.
- `CreatePolicyChangeRequestRequest`/`CreateRemediationPlanRequest`'e
  opsiyonel `RequiredApprovalCount` (1-10, null=1).
- `PolicyChangeRequestResponse`/`RemediationPlanResponse`'a
  `ApprovedCount`/`RequiredApprovalCount` eklenir.
- Web Console: değişiklik önerme/plan oluşturma formlarına opsiyonel
  "gerekli onay sayısı" alanı + bekleyen kayıt görünümüne "X/Y onaylandı"
  göstergesi (varsa mevcut sayfalar).

Kapsam dışı:
- Onaylayanların kimliklerinin listelendiği ayrı bir görüntüleme
  endpoint'i.
- Reddetmede oybirliği/çoklu-red mantığı.
- Zaman aşımlı onay (ör. "48 saat içinde onaylanmazsa otomatik iptal").

Kabul kriterleri:
1. `RequiredApprovalCount` verilmezse (veya 1 ise) davranış birebir
   eskisiyle aynı kalır (mevcut testler regresyonsuz).
2. `RequiredApprovalCount > 1` iken tek bir onay kaydı `Pending`
   durumunu değiştirmez; eşik karşılanınca (farklı kullanıcılardan)
   kayıt gerçekten `Approved`'a geçer ve yan etkiler (rule toggle/pack
   activation/plan approval) uygulanır.
3. Aynı kullanıcının ikinci onay denemesi 409 döner, sayaç artmaz.
4. `PolicyChangeRequest` için öneriyi yapan kullanıcının onayı hiçbir
   zaman kabul edilmez (N ne olursa olsun).

Doğrulama:
- `dotnet test` — yeni testler + mevcut testler regresyonsuz.
- `podman compose build web` — type-check temiz (UI değişikliği varsa).
- EF Core migration gerçek dev Postgres'e uygulanır
  (`dotnet ef database update`, `127.0.0.1` ile).
- Gerçek Podman stack üzerinde: `RequiredApprovalCount=2` ile bir
  change-request/plan oluşturulup iki farklı kullanıcıyla onaylanarak
  eşik-sonrası geçiş canlı doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Sonuç

Kapsamdaki tüm maddeler uygulandı:

- `Data/Entities/GovernanceApproval.cs` (yeni) + `GovernanceEntityType`
  enum — `PolicyChangeRequest`/`RemediationPlan` arasında paylaşılan
  tek bir onay tablosu, `(EntityType, EntityId, ApproverUserId)`
  üzerinde unique index ile DB seviyesinde de mükerrer onay engeli.
- `PolicyChangeRequest`/`RemediationPlan` entity'lerine
  `RequiredApprovalCount` (int, varsayılan 1, `HasDefaultValue(1)`).
- `Governance/GovernanceApprovalHelper.cs` (yeni, statik) —
  `RecordApprovalAsync` (aynı kullanıcı ikinci kez onaylarsa `null`
  döner) + `GetApprovedCountAsync`; her iki endpoint dosyası tarafından
  paylaşılıyor.
- `PolicyEndpoints.cs`'in `change-requests/{id}/approve`'u ve
  `RemediationPlanEndpoints.cs`'in `{id}/approve`'u: onay her zaman
  kaydedilir; eşik karşılanmadıkça kayıt `Pending`/`PendingApproval`
  kalır; eşik karşılanınca mevcut "gerçekten uygula" mantığı (rule
  toggle/pack activation/plan approval) hiç değişmeden çalışır.
  Four-eyes kuralı (öneriyi yapan kişi onaylayamaz) korundu.
- `CreatePolicyChangeRequestRequest`/`CreateRemediationPlanRequest`'e
  opsiyonel `RequiredApprovalCount` (1-10, null=1) + doğrulama.
- `PolicyChangeRequestResponse`/`RemediationPlanResponse`'a
  `ApprovedCount`/`RequiredApprovalCount` (N+1'den kaçınan toplu sorgu
  ile hesaplanıyor).
- EF Core migration `AddGovernanceApprovals` — gerçek dev Postgres'e
  uygulandı (`127.0.0.1` ile).
- Web Console: `PolicyTab`'da hem kural-toggle önerisi hem pack-
  activation önerisi için opsiyonel "Gerekli onay" sayı alanı +
  bekleyen öneri satırında "X/Y onaylandı" göstergesi; Findings
  sayfasında remediation planı oluşturma akışına aynı opsiyonel alan;
  Remediation Plan detay sayfasında aynı "X/Y onaylandı" göstergesi.

Kabul kriterleri doğrulaması:
1. ✅ `RequiredApprovalCount` verilmezse (varsayılan 1) davranış birebir
   eskisiyle aynı — mevcut tüm testler (Policy + Remediation) hiçbir
   değişiklik olmadan regresyonsuz geçti.
2. ✅ `RequiredApprovalCount > 1` iken tek bir onay `Pending` durumunu
   değiştirmiyor; farklı bir kullanıcının ikinci onayı eşiği
   karşılayınca kayıt gerçekten `Approved`'a geçiyor ve yan etkiler
   uygulanıyor — hem unit/entegrasyon testleriyle hem canlı Podman
   üzerinde (2 farklı Approver kullanıcısıyla bir RuleToggle önerisi
   uçtan uca) doğrulandı.
3. ✅ Aynı kullanıcının ikinci onay denemesi 409 döner, sayaç artmaz —
   hem testte hem canlı ortamda doğrulandı.
4. ✅ `PolicyChangeRequest` için öneriyi yapan kullanıcının onayı hâlâ
   hiçbir zaman kabul edilmiyor (mevcut `UserCannotApproveTheirOwnChangeRequest`
   testi değişmeden geçmeye devam ediyor).

Testler:
- `dotnet test tests/Qodrion.Api.Tests` → 320/320 geçti (8 yeni test:
  `PolicyChangeRequestTests` + `RemediationPlanEndpointsTests`'e 4'er
  yeni test — eşik-öncesi/eşik-sonrası geçiş, mükerrer onay 409,
  aralık-dışı `RequiredApprovalCount` 400).
- `dotnet test tests/Qodrion.Worker.Tests` → 96/96 geçti (etkilenmedi,
  regresyon kontrolü).
- `podman compose build web` → tip kontrolü ve prod build temiz.
- Canlı Podman doğrulaması: `RequiredApprovalCount=2` ile bir
  RuleToggle önerisi oluşturulup 2 farklı Approver kullanıcısıyla
  onaylandı — ilk onaydan sonra kural hâlâ `isEnabled:true`, ikinci
  (farklı) onaydan sonra `isEnabled:false` + `disabledReason` doğru
  şekilde uygulandı; aynı approver'ın tekrar onay denemesi canlı olarak
  HTTP 409 döndü.

Durum: Tamamlandı (2026-09-23).
