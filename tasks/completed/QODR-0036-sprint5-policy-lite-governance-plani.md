## QODR-0036 — Sprint 5: Policy Lite & Governance (Sprint Planı / İndeks)

Tür: Feature (çok parçalı / dalga bazlı — tek session'da bitmez)
Öncelik: High
Tahmini efor: 1 sprint (v6.1 Sprint 5)
Kaynak: v6.1 doküman — bölüm 3 (MVP kapsamı), bölüm 4 (rol/RBAC matrisi
— Settings ekranı), bölüm 10 (Policy Lite Sınırı), bölüm 13 (Database
Design — PolicyPack/PolicyRule), bölüm 18 (Sprint Backlog tablosu,
Sprint 5 satırı).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

### v6.1 Sprint 5 Definition of Done
"Policy sınırı ve audit eventleri çalışır." (bölüm 18 Sprint Backlog
tablosu — Ana işler: "Built-in policy view, limited rule toggle,
suppression expiry, audit log.")

### Önemli not — "suppression expiry, audit log" zaten yapıldı
Doküman Sprint 5'in Ana İşler listesinde "suppression expiry" ve "audit
log"u tekrar sayıyor, ama bu ikisi **zaten tamamlandı**: audit log
Sprint 1'de (`QODR-0010`), suppression expiry job Sprint 3'te
(`QODR-0029`) uygulandı. Dokümanda bunun bir "yeniden doğrulama" notu
olduğuna dair açık bir ifade yok; docs-repo geçmişine bakılınca gerçek
yeni iş yalnızca **policy view + rule toggle** kısmıdır. Bu sprintte bu
iki madde, net iş olarak değil, **regresyon/konsolidasyon kontrolü**
olarak ele alınacaktır (bkz. QODR-0040).

### Policy Lite Sınırı (bölüm 10 — 6 kabiliyet, MVP kararı)

| Kabiliyet | MVP kararı | Faz 2+ |
|---|---|---|
| Built-in policy pack | Var — Qodrion varsayılan kuralları + gate davranışı gelir | Kuruma özel pack varyantları |
| Policy version görüntüleme | Var — aktif pack adı, version, etkilediği rule listesi görünür | Policy diff + approval workflow |
| Rule enable/disable | **Sınırlı — yalnızca Admin; riskli rule disable için reason + audit zorunlu** | Rol bazlı policy approval |
| Custom YAML editor | Yok | Var (syntax/schema validation, test run) |
| Custom gate threshold editor | Yok — varsayılan eşikler kullanılır | Var (kurum bazlı threshold governance) |
| Policy import/export | Yok | Var (YAML import/export, policy pack registry) |

### Veri modeli (bölüm 13)
`PolicyPack`: `Id, TenantId, Name, Version, ContentYaml, IsActive,
CreatedAtUtc`. `PolicyRule`: `Id, PolicyPackId, RuleId, RuleJson,
IsEnabled, DisabledReason, DisabledAtUtc, DisabledByUserId,
CreatedAtUtc`. Dokümanda ayrı bir retention süresi belirtilmemiş
(Suppression/AuditLog'un aksine); bu sprintte retention job'u kapsam
dışıdır.

### API — dokümanda **tanımlı değil**, bu sprintte sıfırdan tasarlanacak
Bölüm 12 (API Contract) hiçbir policy/rule endpoint'i içermiyor
(`GET /api/policies`, rule toggle vb. yok). Bu, önceki sprintlerden
farklı bir durum: endpoint şekli dokümandan değil, bu planın kendisinden
gelecek.

| Method | Endpoint | Amaç |
|---|---|---|
| GET | `/api/policies/active` | Aktif pack (ad, version, tüm rule'lar + `isEnabled` durumu) |
| PATCH | `/api/policies/rules/{ruleId}` | Rule enable/disable (`isEnabled`, disable için `reason` zorunlu) |

### RBAC (bölüm 4)
Settings ekranı (policy pack görünümünün yaşadığı yer) **Admin-only**.
Bu sprintte hem görüntüleme hem toggle **Admin-only** olarak
uygulanacak (dokümandaki tek açık referans bu yönde; Reviewer/Approver/
Viewer için ayrı bir izin belirtilmemiş — ileride gevşetilebilir bir
karar olarak not düşülür).

### Alt görevler (bağımlılık sırasına göre)

| # | Task ID | Başlık | Bağımlılık | Durum |
|---|---|---|---|---|
| 1 | QODR-0037 | PolicyPack/PolicyRule DB Şeması + Built-in Pack Seed | Sprint 4 | ✅ completed |
| 2 | QODR-0038 | Policy View + Rule Toggle API (Admin-only, audit'li) | QODR-0037 | ✅ completed |
| 3 | QODR-0039 | Scan Pipeline'da Disabled-Rule Filtrelemesi | QODR-0038 | ✅ completed |
| 4 | QODR-0040 | Suppression Expiry + Audit Log Regresyon/Konsolidasyon Kontrolü | QODR-0038 | ✅ completed |

Önerilen çalışma sırası: **0037 → 0038 → 0039 → 0040** (0040 son adım
olarak, yeni policy audit event'lerinin de mevcut audit altyapısına
doğru şekilde oturduğunu doğrular).

### Kararlaştırılması gereken teknik notlar
- **Rule kataloğu kaynağı**: `Qodrion.Api`, `Qodrion.Worker`'ın
  `RuleCatalog`'una referans veremez (proje ayrımı ilkesi — bkz.
  QODR-0008/0012 kararları). `PolicyRule.RuleJson`, Worker'daki tüm
  analyzer'ların ürettiği RuleId'lerin (yalnızca `RuleCatalog.All`'daki
  20 P0 kural değil, `DockerfileAnalyzer`/`TestDiscoveryAnalyzer` gibi
  P1 analyzer'ların da ürettiği kurallar dahil) Api tarafında bağımsız
  bir kopyası olarak seed edilecek. Tam liste QODR-0037'de Worker
  kaynak kodundan çıkarılıp sabitlenecek.
- **Disabled rule'un etkisi**: Worker DB'siz kalma ilkesini korur
  (QODR-0008); bu nedenle disabled-rule filtrelemesi Worker'da değil,
  **Api'nin `ScanResultConsumer`'ında**, bulgular DB'ye yazılmadan ve
  risk skoru hesaplanmadan hemen önce uygulanır. Bu, yalnızca **gelecekteki
  scan'leri** etkiler — geçmiş scan'lerdeki bulgular geriye dönük
  silinmez/gizlenmez (dokümanda bu konuda açık bir hüküm yok; bilinçli
  bir MVP kararı olarak QODR-0039'da belgelenecek).
- **Audit event isimleri**: `PolicyRuleDisabled`, `PolicyRuleEnabled`
  (mevcut `IAuditLogger`/`AuditLog` altyapısı, QODR-0010 deseniyle).

### Kapsam dışı (bu sprint'te yapılmayacak)
- Custom YAML editor, custom gate threshold editor, policy import/export
  (hepsi Faz 2+, bölüm 10).
- Kuruma özel policy pack varyantları, policy diff/approval workflow,
  rol bazlı policy approval (Faz 2+).
- Policy pack retention/temizleme job'u (dokümanda süre belirtilmemiş).
- Web UI (Settings ekranı) — Sprint 2-4'teki desenle tutarlı olarak
  backend-only kalınır.

### Ortak kabul kriterleri (sprint genelinde)
1. `GET /api/policies/active`, built-in pack'i (tüm rule'ların
   enable/disable durumuyla) doğru döner.
2. `PATCH /api/policies/rules/{ruleId}` ile Admin bir rule'u disable
   ederken `reason` zorunlu; Admin olmayan roller `403` alır.
3. Disable edilen bir rule'un bulguları, o rule disable edildikten
   sonra tamamlanan scan'lerde DB'ye yazılmaz/risk skoruna dahil
   edilmez.
4. Her rule enable/disable işlemi `AuditLog`'da görünür.
5. `SuppressionExpiryJob` ve mevcut audit log akışı hâlâ hatasız
   çalışıyor (regresyon).
6. Bu sprint'te de fixture/entegrasyon testleriyle doğrulama yapılır
   (Sprint 1-4'teki desenle tutarlı).

### Doğrulama stratejisi
- `dotnet test` — Api projesinde yeni testler (şema, endpoint'ler,
  pipeline filtreleme, regresyon).
- Mümkünse gerçek Podman stack üzerinde `podman compose build/up api`
  ile temiz başlama doğrulaması.

### Git izinleri
- Değişiklik: Evet
- Commit: Evet (her alt görev tamamlandığında, kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Not
Bu plan dosyası bir indekstir; her alt görev kendi `QODR-00XX` dosyasında
detaylandırılmıştır (`tasks/backlog/`).

## Sonuç (2026-09-14) — Sprint 5 Kapanışı

Durum: VERIFIED

Sprint 5'in 4 alt görevinin tamamı tamamlandı:

| Görev | Konu | Kümülatif test sayısı |
|---|---|---|
| QODR-0037 | PolicyPack/PolicyRule DB Şeması + Built-in Pack Seed | 138 (85 Api + 53 Worker) |
| QODR-0038 | Policy View + Rule Toggle API | 146 (93 Api + 53 Worker) |
| QODR-0039 | Scan Pipeline'da Disabled-Rule Filtrelemesi | 150 (97 Api + 53 Worker) |
| QODR-0040 | Suppression Expiry + Audit Log Regresyon Kontrolü | **151** (98 Api + 53 Worker) |

**Toplam: 151 otomatik test, hepsi geçiyor (Sprint 4 kapanışındaki
131'den +20 test).**

Ortak kabul kriterlerinin durumu:
1. ✅ `GET /api/policies/active`, built-in pack'i (26 kural, hepsi
   enable/disable durumuyla) doğru döner (QODR-0037/0038).
2. ✅ Disable ederken `reason` zorunlu; Admin olmayan roller (Reviewer/
   Approver/Viewer) `403` alır (QODR-0038).
3. ✅ Disable edilen bir kuralın bulguları, o andan sonra tamamlanan
   scan'lerde DB'ye yazılmaz/risk skoruna dahil edilmez — gerçek bir
   davranış farkı, yalnızca UI bayrağı değil (QODR-0039).
4. ✅ Her enable/disable `AuditLog`'da görünür (QODR-0038/0040).
5. ✅ `SuppressionExpiryJob` ve audit log akışı regresyonsuz çalışıyor
   (QODR-0040).
6. ✅ Fixture/entegrasyon testleriyle doğrulama yapıldı; her alt görev
   sonrası canlı Podman stack'te `podman compose build/up api` ile
   container'ın temiz başladığı doğrulandı.

Önemli notlar:
- **Doküman düzeltmesi**: Sprint 5, dokümanın bölüm 18 tablosuna göre
  yalnızca Policy Lite & Governance'tı — QODR-0023/QODR-0029'daki eski
  "Sprint 4: Report Engine, Policy Lite" notu QODR-0030'da düzeltilmişti;
  bu sprint o düzeltmenin ikinci yarısını (Policy Lite'ın kendisini)
  tamamladı.
- **API tasarım notu**: v6.1 dokümanı hiçbir policy endpoint'i
  tanımlamıyordu; `GET /api/policies/active` ve
  `PATCH /api/policies/rules/{ruleId}` bu sprintte sıfırdan tasarlandı.
- **Namespace çakışması**: `Policies/` klasörü, mevcut
  `Qodrion.Api.Auth.Policies` statik sınıfıyla çakıştığı için
  `PolicyLite/` olarak yeniden adlandırıldı (QODR-0037).
- **Test edilebilirlik iyileştirmesi**: `ScanResultConsumer.HandleAsync`
  `HandleMessageAsync` adıyla `public static` bir metoda çıkarıldı
  (QODR-0039) — Sprint 3-4'te RabbitMQ'ya bağımlı olduğu için doğrudan
  test edilemeyen scan-sonucu-işleme mantığı artık fixture mesajlarla
  doğrudan test edilebiliyor.
- **"Suppression expiry, audit log" konsolidasyonu**: Bu ikisi zaten
  Sprint 1/3'te tamamlanmıştı; bu sprintte yeniden inşa edilmedi,
  yalnızca regresyon doğrulandı ve yeni policy event'leriyle birlikte
  çalıştığı kanıtlandı (QODR-0040).

Açık kalan tek nokta (Sprint 1'den beri devam eden): canlı Podman
stack'teki admin kullanıcısının şifresi bu ortamda bilinmiyor; gerçek
HTTP tarayıcı/manuel doğrulaması kullanıcıya kalmıştır.

Sonraki adım: v6.1 yol haritasındaki Sprint 6 (AI Reasoning &
Redaction) — kullanıcı onayıyla planlanacak.
