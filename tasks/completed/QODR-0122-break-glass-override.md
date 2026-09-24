## QODR-0122 — Break-Glass Override (Blocked Gate Aşma)

Tür: Feature (net-new, orta boy)
Öncelik: Medium
Tahmini efor: ~1 gün
Kaynak: QODR-0118 planının 4. (son) alt görevi — v6.1 PRD kapsam
boşluğu araştırmasında tespit edildi (2026-09-23).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Risk/`,
  `src/Qodrion.Api/Data/`, `web/app/(app)/scans/[scanId]/risk-dashboard/`)
- Docs: `C:/PROJECTS/docs/qodrion`

### Bağlam

v6.1 §4/§9/§15, Approver'ın gerekçe + süre sınırlı bir şekilde Block
gate'i aşabilmesini ve zorunlu bir `SecurityGateBypassed` audit
event'i üretmesini istiyor. `QODR-0027` bunu Sprint 5'e ertelemişti,
hiçbir sonraki görev gerçekleştirmedi — `GateEvaluator.cs` saf bir
score→Pass/Warn/Block fonksiyonu, hiçbir override yolu yok.

Araştırmadan netleşen önemli bir gerçek: `GateResult`, bu sistemde
hiçbir eylemi PROGRAMATIK olarak engellemiyor (hiçbir endpoint
"GateResult==Block ise reddet" kontrolü yapmıyor — yalnızca rapor/AI
context/risk dashboard'da GÖSTERİLİYOR). Yani "release'i aşma" burada
somut bir CI/CD entegrasyonu değil, "bu Block kararının bilinçli ve
denetlenebilir şekilde reddedildiğini kaydetme" anlamına geliyor —
tam olarak PRD'nin "audit edilebilir istisna" ruhuyla tutarlı.

### Tasarım kararları

- Yeni `GateOverride` entity'si (ScanRunId, TenantId, ApproverUserId,
  Reason, ExpiresAtUtc, CreatedAtUtc) — RiskScore'a alan eklemek yerine
  ayrı bir kayıt (denetim izi + "en son override" sorgusu için temiz).
- Yeni `POST /api/scans/{scanId}/gate-override` (`Policies.AdminOrApprover`):
  - `Reason` zorunlu (boş bırakılamaz).
  - `ValidHours` zorunlu, 1-72 aralığında (PRD'nin "süre sınırlı"
    gereksinimi — sınırsız/kalıcı override yok).
  - Yalnızca `RiskScore.GateResult == Block` iken çalışır (409 aksi
    halde).
  - Zaten AKTİF (süresi dolmamış) bir override varsa 409 (mükerrer
    override yok — yeni bir tanesi istenirse süresi dolmasını
    beklemeli ya da bu MVP'de tekrar override endpoint'i çağrılamaz).
  - Zorunlu `SecurityGateBypassed` audit event'i (PRD'nin kendi
    isimlendirmesiyle).
- `GET /api/scans/{scanId}/risk-score` yanıtı genişletilir:
  `IsGateOverridden` (bool, yalnızca AKTİF override varsa true),
  `GateOverrideExpiresAtUtc`, `GateOverrideReason`.
- **Bonus düzeltme (bu endpoint'i genişletirken keşfedildi)**:
  `GET /api/scans/{scanId}/risk-score` hiç tenant kontrolü yapmıyordu
  (yalnızca `RequireAuthorization()`) — QODR-0096/0097 ile aynı sınıf
  bir boşluk, aynı düzeltme deseniyle kapatıldı.
- Web: Risk Dashboard sayfasına, Block gate + Approver/Admin rolü
  varken görünen bir "Break-Glass Override" formu (gerekçe + saat) +
  aktif bir override varsa gösterilen bir banner.

Kapsam dışı:
- Rapor render'larının (Docx/Markdown/Pdf) override durumunu
  yansıtması — Report Center'a ayrı bir takip görevi olarak
  bırakılabilir, bu görevin kabul kriterlerinde yok.
- Gerçek bir CI/CD webhook/entegrasyonu ("release'i fiilen durdurma") —
  sistemde zaten böyle bir mekanizma yok, bu görevin kapsamında değil.

Kabul kriterleri:
1. `GateResult != Block` iken override denemesi 409 döner.
2. Geçerli bir override (Reason + 1-72 arası ValidHours, Approver/Admin)
   başarılı olur, `SecurityGateBypassed` audit event'i yazılır.
3. Aktif bir override varken ikinci bir override denemesi 409 döner.
4. `GET /api/scans/{scanId}/risk-score`, aktif bir override varken
   `IsGateOverridden=true` + `GateOverrideExpiresAtUtc`/`GateOverrideReason`
   döner; süresi dolmuş bir override için `false` döner.
5. `GET /api/scans/{scanId}/risk-score` artık başka bir tenant'ın
   scan'i için 404 dönüyor (bonus düzeltme).

Doğrulama:
- `dotnet test` — yeni testler + mevcut testler regresyonsuz.
- EF Core migration gerçek dev Postgres'e uygulanır.
- `podman compose build web` — type-check temiz.
- Gerçek Podman stack: Critical+Security bulgusu olan (otomatik Block)
  bir scan tetiklenip, Approver rolüyle override yapılıp
  `SecurityGateBypassed` audit event'inin gerçekten yazıldığı ve
  `risk-score` yanıtının `IsGateOverridden=true` döndüğü canlı
  doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Sonuç

Kapsamdaki tüm maddeler uygulandı:

- `Data/Entities/GateOverride.cs` (yeni) + migration `AddGateOverride`
  (dev Postgres'e uygulandı).
- `POST /api/scans/{scanId}/gate-override` (`Policies.AdminOrApprover`) —
  Reason zorunlu, ValidHours 1-72, yalnızca Block iken çalışır, aktif
  override varsa 409, zorunlu `SecurityGateBypassed` audit event'i.
- `GET /api/scans/{scanId}/risk-score` yanıtı genişletildi:
  `IsGateOverridden`/`GateOverrideExpiresAtUtc`/`GateOverrideReason`.
- **Bonus düzeltme**: `GET /api/scans/{scanId}/risk-score` artık tenant
  kontrolü yapıyor (daha önce herhangi bir authenticated kullanıcı
  başka bir tenant'ın risk skorunu görebiliyordu).
- Web: Risk Dashboard'a Block gate + Approver/Admin rolü varken
  görünen bir "Break-Glass Override" formu + aktif override varken
  gösterilen bir banner.

Kabul kriterleri doğrulaması:
1. ✅ `GateResult != Block` iken override 409 — unit testle doğrulandı.
2. ✅ Geçerli override başarılı olur, `SecurityGateBypassed` yazılır —
   hem unit testte hem CANLI Podman'da (gerçek bir Critical+Security
   bulgusuyla otomatik Block edilen bir scan, Approver rolüyle override
   edildi, audit log'da gerçek event doğrulandı) teyit edildi.
3. ✅ Aktif override varken ikinci override 409 — hem unit testte hem
   canlı olarak (`HTTP 409`) doğrulandı.
4. ✅ `risk-score` yanıtı aktif override'ı doğru yansıtıyor
   (`GateResult` HAM DEĞERİ "Block" olarak korunuyor, `IsGateOverridden`
   ayrı bir bilgi katmanı) — canlı doğrulandı.
5. ✅ Başka bir tenant'ın scan'i için `risk-score` artık 404 dönüyor —
   unit testle doğrulandı.

Testler:
- `dotnet test tests/Qodrion.Api.Tests` → 344/344 geçti (9 yeni test:
  `RiskEndpointsTests`e tenant-isolation + 7 gate-override testi).
- `podman compose build web` → type-check temiz.
- Canlı Podman: gerçek bir hardcoded-secret bulgusuyla (Critical+Security,
  otomatik Block) bir scan tetiklendi; Approver rolüyle override
  yapıldı; `risk-score` yanıtının `IsGateOverridden=true` döndüğü,
  `SecurityGateBypassed` audit event'inin gerçekten yazıldığı ve
  mükerrer override denemesinin 409 döndüğü doğrulandı.

Durum: Tamamlandı (2026-09-24). QODR-0118 planının 4/4 alt görevi
tamamlandı — plan kapandı.
