# QODR-0155 — v6.1 Analiz Dokümanı ↔ Kod Tabanı Uyum Denetimi

Tarih: 2026-11-21
Tür: Analysis + Security Fix
Durum: Tamamlandı (denetim + 5 güvenlik düzeltmesi uygulandı, doğrulandı)

## 0. Görevin kaynağı ve yöntemi

Kullanıcı talebi: `docs/qodrion/DEVIR-NOTU.md`, analiz dokümanları ve proje
kodunun detaylı incelenmesi; analiz dokümanındaki talep/hedef/beklentilerle
gelinen noktanın uyuşup uyuşmadığının doğrulanması.

Yöntem:
- Yetkin referans doküman `Qodrion_Urun_Gereksinim_Teknik_Tasarim_ve_Uygulama_Baslangic_Dokumani_v6_1_AI_Katmani_Gorunur_Final.pdf`
  (bkz. `CLAUDE.md` "Kaynak analiz dokümanları") baştan sona okundu
  (pdftotext ile metne çevrilip).
- İki eski (v5.2.6.2) analiz dokümanı da okunup v6.1 ile karşılaştırıldı
  (bkz. §6).
- Kod tabanı 4 paralel, salt-okunur denetim ajanıyla (API/RBAC/veri modeli,
  Worker/analyzer/kural kataloğu/risk modeli, AI/remediation/rapor/policy,
  Web UI) satır satır incelendi; her ajanın iddiası bu session'da bizzat
  kodu okuyarak teyit edildi (aşağıdaki tüm bulgular doğrulanmış, tahmini
  değildir).
- `dotnet test` ile 492 test (375 Api + 115 Worker + 2 WindowsAgent)
  çalıştırılıp tamamının geçtiği doğrulandı (denetim başlangıcında).

## 1. Özet sonuç

**Devir notu (`DEVIR-NOTU.md`) güvenilir** — anlattığı 9 iş kalemi kodda
gerçekten var ve doğru anlatılmış (tek küçük sapma: belirttiği docs HEAD
`f335d1c` değil, devir notunun kendi commit'i `b9c77fd`'ydi; BackLink 8 değil
9 ekranda).

**`QODR-0059` MVP kontrol listesindeki "7/7 kategori tam karşılandı" iddiası
ise fazla iyimser.** v6.1'in kelimesi kelimesine beklentileriyle
karşılaştırıldığında:

| v6.1 çıkış kriteri | QODR-0059 iddiası | Bu denetimin bulgusu |
|---|---|---|
| Product (import + scan) | ✅ | ✅ Doğrulandı |
| Risk (30 kural, canonical schema) | ✅ | ✅ 36 kural, hepsi fiilen üretiliyor — ama bkz. §3 analyzer derinliği |
| Security (score/gate/LOI) | ✅ | ⚠️ Ağırlıklar doğru; Blast Radius ve Test Coverage Risk sahte sinyal (constant/proxy); kategori skoru yok; Build/Test→Block yok |
| Report (no-storage/redaction/RBAC/audit/retention/Agent) | ✅ | ⚠️ Retention süreleri doğru ama yapılandırılamaz; FindingEvidence/RepositorySnapshot entity'leri yok; Windows Agent yalnızca `dotnet build` smoke test |
| Remediation (rapor üretimi) | ✅ | ✅ 3 format, 8 bölüm başlığı var; içerik spec'ten ince (bkz. §4) |
| Quality (remediation plan akışı) | ✅ | ⚠️ Dry-run "temp sandbox + build" değil, yerinde syntax parse; local branch hiç üretilmiyor, yalnızca diff |
| Documentation (precision/recall) | ✅ | ⚠️ Golden Repo testi totolojik (TP = "manifest'te var"); gerçek-repo/performans testi repoda yok |

## 2. Güvenlik bulguları — bu görevde düzeltildi

Aşağıdaki 5 madde kod okuması ile teyit edilip, **bu görev kapsamında
düzeltilip test edildi** (bkz. §7 "Uygulanan düzeltmeler").

| # | Bulgu | Kanıt (düzeltme öncesi) |
|---|---|---|
| G1 | AI uç noktalarında (`explain-finding`/`suggest-remediation`/`generate-report-narrative`/`generate-modernization-roadmap`/prompt-run get-mark-review-resolve-review) tenant izolasyonu yoktu — yalnızca kaydın VAR OLUP OLMADIĞI kontrol ediliyordu. Bir tenant, başka bir tenant'ın bulgusu için AI çıktısı alabiliyordu. | `AiEndpoints.cs` (6 nokta) |
| G2 | `POST /api/tenants` kimlik doğrulamasız, hız sınırsız ve audit'siz; login ekranından link'li. | `AuthEndpoints.cs:47` |
| G3 | `HostPathResolver`'daki ham string `StartsWith` karşılaştırması: (a) `..` segmentleriyle mount kökü dışına çıkılabiliyordu, (b) "C:/PROJECTS" kökü "C:/PROJECTSFOO" gibi bir kardeş dizini de "altında" sayıyordu (ayraçsız prefix eşleşmesi). | `HostPathResolver.cs` |
| G4 | `TenantGitCredential` hiçbir host'a bağlı değildi — yalnızca `Provider` (URL imzalama biçimi) tutuluyordu. Yetkili bir kullanıcı, GitHub için kaydedilmiş bir token'ı `GitUrl` alanına yazılan KEYFİ bir host'a yönlendirip token'ı dışarı sızdırabiliyordu. | `GitCredentialResolver.cs`, `GitCloneUrlBuilder.cs` |
| G5 | Policy Lite'ın devre-dışı-kural filtresi tenant'a bakmıyordu — bir tenant'ın kapattığı kural, TÜM tenant'ların o scan'deki bulgularını filtreliyordu. | `ScanResultConsumer.cs:202-205` |

## 3. Worker/Analyzer derinliği — v6.1 iddiası ile kodun yaptığı fark

- Analyzer child-process izolasyonu yok (spec: "Crash ana worker'ı
  düşürmez"); 10 analyzer tek `foreach` içinde in-process çalışıyor, yalnızca
  managed exception yakalanıyor.
- RabbitMQ retry/dead-letter queue yok; her consumer `BasicNack(requeue:
  false)` yapıyor, başarısız mesaj düşüyor.
- **Differential Scan Lite yok** (v6.1'de "MVP Lite" olarak tanımlı);
  `buildTestEnabled` yok; `scanMode` yok (`Profile` hep `"Full"`).
- "Roslyn semantic model" yok — yalnız syntax ağacı + isim heuristiği.
- "GitleaksSecretScanner" gerçek gitleaks değil, 3 regex.
- NuGet vulnerable/outdated listesi birer kayıtlık hardcoded liste; gerçek
  OSV.dev sorgusu var ama opt-in, varsayılan kapalı, sessizce başarısız
  oluyor.
- SEC-002..005 heuristikleri yüzeysel (ör. SEC-004, `new Destination()`'ı
  weak-crypto sanabiliyor); SEC-005 (SQL injection) yalnız değişkene
  atanmadan doğrudan `new SqlCommand(...)`'e geçilen ifadeyi yakalıyor.
- Legacy lifecycle registry hardcoded ve **tarih duyarsız**: bugün
  (2026-11-21) .NET 8/9 destek süresi (10 Kasım 2026) dolmuş olmasına rağmen
  kod hâlâ Medium "12 ay içinde EOL" üretiyor; Ek B'nin "güncellenebilir
  registry" şartı karşılanmıyor.

## 4. AI katmanı — v6.1 iddiası ile kodun yaptığı fark

- AST Context Slicer yok; AI hiç kod görmüyor, yalnızca metadata.
- Hallucination guard: yanıt RuleId **veya** Category **veya** Severity
  kelimesini içeriyorsa "evidence içinde" sayılıyor — dosya/satır/kural
  doğrulaması yok.
- Forbidden-remediation guard İngilizce keyword listesi; prompt'lar Türkçe.
- Redaction yalnızca 4 regex (AWS key, private-key header, `key=value`,
  email) — JWT/bearer, bare connection string, TC kimlik no yok.
- Persona bazlı narrative yok; AI patch/diff taslağı yok (patch'ler
  tamamen deterministik şablon).
- UI'da AI çıktısının Stub sağlayıcıdan geldiği kullanıcıya açıkça
  belirtilmiyor.

## 5. Veri modeli / retention / RBAC

- `FindingEvidence` ve `RepositorySnapshot` entity'leri hiç yok; `RiskScore`
  içinde `thresholds_json`/scope yok.
- Retention süreleri (30/7/180/180/90/90 gün) doğru ama `static readonly`
  sabit — config dosyası/endpoint yok. Suppression kaydı için 365 günlük
  temizleme job'ı yok. `SuppressionExpiring` ön-bildirimi yok.
- `RollbackGuidanceShown` audit event'i hiçbir yerde yazılmıyor.
- Audit append-only yalnızca ChangeTracker guard'ı ile sağlanıyor; DB
  seviyesinde koruma yok.
- Approver-only politika yok; Admin her approve/accept-risk/break-glass
  kontrolünü geçiyor (spec Admin'i ayar/kullanıcı/policy/audit ile
  sınırlıyor, onay yetkisini yalnız Approver'a veriyor).
- Policy Lite kapsam aşımı: YAML import/export, pack registry, diff,
  change-request onay akışı, gate threshold editörü — hepsi var; v6.1 bunları
  Faz 2 diyor (zararsız ama bilinçli kapsam kararı olarak kayıt altına
  alınmalı).

## 6. v5.2.6.2'de olup v6.1'in sessiz kaldığı kalemler

(v6.1'in kendisi bunları kapsam dışı bırakmış; kod tabanının eksiği değil —
yalnızca kapsam kararı olarak kayıt altına alınıyor.)

Notification Center / Task Inbox; DevOps/Agent Operator rolü; sekmeli
Project Detail ekranı; Security/Legacy/Quick scan profilleri; risk trendi;
AI provider "local-only mode" + LLM kapalıyken AI'sız rapor fallback'i;
Roslyn SyntaxRewriter ile deterministik yama; beş ayrı gate (Build/Test,
Security, Policy, Release Risk, Post-Remediation); Legacy Obsolescence
Index'in v5'teki %30/20/20/15/15 formülü; audit event kataloğu
(FindingCreated, PolicyPackChanged, RiskAccepted, SecretRedacted,
AiPromptExecuted…); Golden Repo admin ekranı.

## 7. Uygulanan düzeltmeler (bu görev kapsamında)

### G1 — AI endpoint tenant izolasyonu
- `AiEndpoints.cs`: `explain-finding`/`suggest-remediation` artık
  `TenantOwnership.FindingTenantIdAsync`; `generate-report-narrative`/
  `generate-modernization-roadmap` artık `TenantOwnership.ScanRunTenantIdAsync`
  ile tenant'a bağlı var-olma kontrolü yapıyor (önceki kod yalnızca
  `AnyAsync` ile var olup olmadığına bakıyordu).
- `prompt-runs/{id}` GET, `mark-review`, `resolve-review`: `FindAsync(id)`
  yerine `FirstOrDefaultAsync(p => p.Id == id && p.TenantId == tenantId)`.

### G2 — `/api/tenants` hız sınırı + audit
- `Program.cs`: yeni `"tenant-signup"` rate-limit policy'si (IP başına
  saatte 3) — `login` policy'siyle aynı desen.
- `AuthEndpoints.cs`: endpoint `.RequireRateLimiting("tenant-signup")` ile
  işaretlendi; her başarılı oluşturma artık ayrı bir `TenantCreated` audit
  olayı yazıyor (önceden yalnızca `UserCreated` vardı).
- Not: endpoint bilinçli olarak kimlik doğrulamasız kalmaya devam ediyor
  (QODR-0095'teki tasarım kararı — yeni bir tenant'ın kendi admin'ini
  kaydedebilmesinin tek yolu). G1 kapatıldığı için art niyetli bir
  tenant'ın oluşturulması artık başka bir tenant'ın verisine erişim
  sağlamıyor.

### G3 — HostPathResolver path traversal
- `HostPathResolver.cs` tamamen yeniden yazıldı: girdi ve kök önce segment
  bazlı kanonikleştiriliyor (`.`/`..` çözülüyor), ardından TAM segment
  listesi karşılaştırılıyor (ayraçsız substring prefix eşleşmesi yerine).
- 5 yeni regresyon testi eklendi (`HostPathResolverTests.cs`): `..` ile kök
  dışına çıkış, kardeş dizin (`PROJECTSFOO`), container-native yoldaki `..`
  ile mount kökü dışına çıkış, meşru içerideki `..` gezinmesinin hâlâ
  çalıştığının doğrulanması.

### G4 — Git credential host-binding (en büyük değişiklik)
- `TenantGitCredential`'a `Host` alanı eklendi (nullable — eski satırlar
  `null` kalır ve artık **kullanılamaz** olarak reddedilir, rotasyon = sil +
  yeniden oluştur, zaten bu entity'nin tasarım deseni).
- `CreateGitCredentialRequest`/`GitCredentialResponse`'a `Host` eklendi;
  `GitCredentialEndpoints.cs` host'u zorunlu kılıyor, normalize ediyor
  (lowercase) ve `Uri.CheckHostName` ile doğruluyor (Dns/IPv4/IPv6 kabul —
  self-hosted/Generic sağlayıcı IP ile çalışabilir).
- `GitCredentialResolver.cs`: yeni `ResolveStatus.HostMismatch` — credential
  yalnızca kayıtlı olduğu host için kullanılabilir.
- `ScanEndpoints.cs` ve `ProjectEndpoints.cs`: `HostMismatch` durumu artık
  açık bir `400 BadRequest` ile reddediliyor.
- EF migration: `20261121132210_AddTenantGitCredentialHost` (nullable
  `text` kolonu).
- Web UI (`git-credentials-section.tsx`, `api.ts`,
  `use-git-credentials.ts`, proje/scan formlarındaki credential
  dropdown'ları): `Host` alanı forma eklendi, listede rozet olarak
  gösteriliyor, host'u olmayan eski kayıtlar "host yok" uyarısıyla
  işaretleniyor.
- Yeni test dosyası `GitCredentialEndpointsTests.cs` (8 test: host zorunlu,
  geçersiz host reddi, lowercase normalizasyon + token'ın asla
  döndürülmediği doğrulaması, self-hosted/IP host kabulü, Admin-only).
- `ScanEndpointsTests.cs`'e 2 yeni test: farklı host için credential
  kullanımının reddi, eşleşen host'ta başarı.

### G5 — Policy Lite tenant-scope
- `ScanResultConsumer.cs`: devre-dışı kural sorgusu artık
  `r.PolicyPack!.TenantId == project.TenantId` ile scan'in projesinin
  tenant'ına scope'lanıyor (`project` null ise — teorik olarak
  olmamalı — güvenli taraf: hiçbir kural filtrelenmiyor).
- Yeni regresyon testi: başka bir tenant'ın devre dışı bıraktığı kuralın bu
  tenant'ın bulgularını etkilemediği doğrulandı.

## 8. Doğrulama

- `dotnet build` (tüm solution): 0 hata.
- `dotnet test` (tüm solution, düzeltmelerden sonra): **396 Api + 115
  Worker + 2 WindowsAgent = 513 test, hepsi geçti** (önceki 492'den +21:
  G1 için 9, G3 için 5, G4 için 10, G5 için 1 yeni test — 4 mevcut test
  dosyası da, kendi test fixture'larının FARKEDİLMEDEN AYNI açığı
  (tenant'a bakmayan AI kontrolü) doğruladığı ortaya çıktığı için, admin'in
  gerçek tenant'ını kullanacak şekilde düzeltildi: `AiEndpointsTests.cs`,
  `ModernizationRoadmapEndpointTests.cs`, `AiProviderSelectionTests.cs`).
- Web UI (`git-credentials-section.tsx`, `api.ts`,
  `use-git-credentials.ts`, iki form sayfası): bu ortamda `node`/`npm`
  kurulu değil — **derleme/type-check ÇALIŞTIRILAMADI**, yalnızca manuel
  kod incelemesiyle doğrulandı (tip tanımları ve kullanım yerleri tutarlı).
  Bir sonraki session'da `npm run build` ile doğrulanmalı.
- Commit/push yapılmadı (proje varsayılan git izinleri: Değişiklik: Evet,
  Commit/Push: Hayır — bkz. `CLAUDE.md`); tüm değişiklikler working tree'de
  bekliyor, kullanıcı onayı bekleniyor.

## 9. Açık riskler / bir sonraki session'a bırakılanlar

1. **Web UI derleme doğrulanmadı** (bkz. §8) — `npm run build` + `npm run
   lint` (not: `next lint`, Next 16'da kaldırıldı, muhtemelen zaten bozuk —
   bu da ayrı bir takip konusu).
2. **DataProtection key persistence** — `AddDataProtection()`'da
   `PersistKeysTo…` yok; container yeniden başlarsa şifreli Git PAT'leri ve
   AI API key'leri çözülemez hale gelebilir (bu görevde düzeltilmedi,
   kapsam dışı bırakıldı).
3. **§3-§5'teki analyzer derinliği / AI guard yapısı / retention
   yapılandırılabilirliği** — bunlar sprint ölçeğinde işler; spec'e tam
   uyum isteniyorsa ayrı görevler olarak planlanmalı.
4. **Legacy lifecycle registry'nin tarih duyarlı hale getirilmesi** — .NET
   8/9 artık gerçekten EOL; `LegacyDotNetAnalyzer`'ın severity'si bunu
   yansıtmıyor.
5. **QODR-0059'un "7/7 tam karşılandı" özeti** bu denetimle güncellenmedi
   (bilinçli — tarihi kayıt korunuyor, bkz. dosyanın sonundaki yeni not).

## 10. Kaynaklar

- `C:/PROJECTS/docs/analysis/qodrion/Qodrion_Urun_Gereksinim_Teknik_Tasarim_ve_Uygulama_Baslangic_Dokumani_v6_1_AI_Katmani_Gorunur_Final.pdf`
- `C:/PROJECTS/docs/analysis/qodrion/Qodrion_Kararli_Konsolide_Proje_Surec_Teknik_Analiz_v5_2_6_2.pdf`
- `C:/PROJECTS/docs/analysis/qodrion/Qodrion_v5_2_6_2-IS_AKISI_Yatay_Gorsel_Akis_Final_Duzeltilmis.pdf`
- `docs/qodrion/DEVIR-NOTU.md`
- `docs/qodrion/architecture/qodr-0059-mvp-cikis-kriterleri-kontrol-listesi.md`
