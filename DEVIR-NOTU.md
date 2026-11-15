# Qodrion — Devir Notu

**Bu dosya, yeni bir Claude Code session'ının bu projeye kaldığı yerden
devam edebilmesi için hazırlanmış tek seferlik bir aktarım/takip
notudur.** Yeni bir session açıldığında önce bu dosya, sonra (gerekirse)
ilgili `tasks/completed/QODR-XXXX-*.md` dosyaları okunmalı.

Kapsadığı dönem: 2026-10-11 — 2026-10-12 tarihli, çok uzun ve kesintisiz
tek bir çalışma session'ı (QODR-0148 — QODR-0154 ve öncesindeki
numaralandırılmamış bir UI/UX turu). Bu notun yazıldığı tarih: 2026-11-15
(session'ın kendisi 10-12'de bitti, bu devir notu geriye dönük olarak
şimdi derlendi).

## 0. Hızlı bağlam (proje kimliği)

- Code repo: `C:/PROJECTS/dotnet-qodrion` (GitHub: `OCA1782/dotnet-qodrion`, private)
- Docs repo: `C:/PROJECTS/docs/qodrion` (bu dosyanın da bulunduğu repo; GitHub: `OCA1782/dotnet-qodrion-docs`, private)
- Kalıcı proje kuralları: `docs/qodrion/CLAUDE.md`
- Ortak protokol: `docs/_shared/skills/task-execution/SKILL.md`
- Görev öneki: `QODR-XXXX`
- Stack: .NET 10 (`Qodrion.Api` + `Qodrion.Worker`), Next.js 16 + TypeScript (`web/`), PostgreSQL, RabbitMQ, Podman Compose.
- **Her iki repo da şu an temiz ve senkron**: `dotnet-qodrion@ceedd17`, `docs/qodrion@f335d1c` (origin/main ile birebir aynı, ahead/behind yok).

## 1. Bu session'da neler yapıldı (kronolojik)

### 1.1 Dry-run remediation akışı doğrulaması
Session başında zaten devam etmekte olan bir iş — uçtan uca çalıştığı
doğrulandı (ayrı bir task dosyası açılmadı, bu session'ın başlangıç
noktasıydı).

### 1.2 Kapsamlı UI/UX turu (ayrı bir QODR numarası almadı, sonradan QODR-0149/0150'nin bir kısmı oldu)
Kullanıcıdan gelen büyük bir talep listesi (6 madde) + 3 ek soru/istek:
- Risk Dashboard ve Scan Sonucu'ndaki risk skoru alanının çok daha
  anlaşılır/kapsamlı olması → **çözüldü**: `RiskFactorGrid` yeniden
  yazıldı (büyük skor + kısa özet + "Değer × Ağırlık = Katkı" dökümü),
  Scan Sonucu ekranındaki kart özet, Risk Dashboard'daki kart tam
  detaylı hale getirilerek **duplikasyon giderildi**.
- Heatmap'in hangi dosya/içerikle ilgili olduğunu gösterebilmesi → **çözüldü**:
  heatmap hücreleri artık tıklanabilir, eşleşen bulguları (dosya:satır,
  severity, rule) bir drill-down panelinde gösteriyor.
- Top Critical Findings detayının zenginleştirilmesi + info ikonu → **çözüldü**:
  `FindingDetailDialog` tamamen yeniden yazıldı (gruplu Konum/Confidence/
  Evidence alanları, öne çıkan Remediation Hint kartı).
  - Bu çalışma devam ederken kullanıcı iki ek soru sordu: (a) risk
    skorunun iki ekranda da olup olmaması gerektiği → yukarıdaki
    dedup ile cevaplandı; (b) "75" skorunun yanındaki açıklamanın
    okunaksız olması → `RiskFactorGrid` yeniden tasarımıyla çözüldü.
- Audit Log ve AI Geçmişi listelerine paging/sorting/filtering →
  **çözüldü**: `ServerPageControls` paylaşılan bileşeni, Audit Log'a
  sayfa boyutu kontrolü, AI Geçmişi'ne (prompt-runs) Template ID
  filtresi eklendi.
- "Açıkla ve Remediation Öner, AI ile ilgiliyse buton başlıklarında da
  gösterilsin" → **çözüldü**: butonlar "Açıkla (AI)"/"Remediation
  Öner (AI)" + `Sparkles` ikonuyla etiketlendi.
- Tüm ekranlara geri dönüş linki → **çözüldü**: yeni `BackLink`
  bileşeni 8 ekrana eklendi.

Bu maddelerin tamamı `dotnet-qodrion@3a07aa6` commit'inde, dokümantasyonu
`tasks/completed/QODR-0149-0150-ai-prompt-redesign-rule-knowledge-base.md`
içinde (bkz. aşağıda 1.4).

### 1.3 Heatmap "Kural Bilgisi" paneli ve AI özelliklerinin farklılaştırılması
Kullanıcı önce "kural bilgisi alanına bakıldığında çok kapsamlı bilgi
ve çözüm önerisi + görsel akış diyagramı olmalı" dedi, sonra "bu
varken Açıkla/Remediation Öner neden var, farklarını anlayabileceğimiz
şekilde göster" dedi. **Çözüldü** (QODR-0149/0150, bkz. 1.4):
- Rule Knowledge Base (`web/lib/rule-knowledge-base.ts`), 36 kuralın
  TAMAMI için `riskFlow`/`solutionSteps`/`references`/`howDetected`
  gibi alanlarla genişletildi.
- Yeni `RuleKnowledgePanel` bileşeni: renk kodlu 4 kutulu
  `RiskFlowDiagram` (rootCause→vulnerability→consequence→action) +
  numaralı çözüm adımları.
- AI prompt'ları (`ExplainFinding`/`SuggestRemediation`) v3'e
  yükseltildi: statik panelin genel içeriğini TEKRARLAMAMASI,
  bunun yerine bulgunun güncel lifecycle/risk-skoru durumuna
  odaklanması için yeniden yazıldı. Böylece statik panel (genel,
  her zaman aynı) ile AI butonları (dinamik, bulguya özel) arasındaki
  fark hem içerikte hem UI'da gerçek hale geldi.

### 1.4 PromptRun NeedsReview çözümlenebilir hale getirildi — QODR-0148
AI Geçmişi'nde bir kayıt `NeedsReview`'e düşünce kapatacak hiçbir yol
yoktu (tek yönlü, dead-end bir bayrak). **Çözüldü**: `PromptRunStatus`'a
`Reviewed` terminal durumu + `POST
/api/ai/prompt-runs/{id}/resolve-review` (Admin/Approver-only) +
frontend'de inline "İncelemeyi Tamamla" formu.
→ `dotnet-qodrion@c3d4c1c` içinde (bkz. 1.5, aynı commit'te).
→ Doküman: `tasks/completed/QODR-0148-promptrun-needsreview-cozumleme.md`

### 1.5 Uzak Git repo taraması (GitHub/Bitbucket/Azure DevOps, PAT ile) — QODR-0151
**En büyük mimari genişleme.** Kullanıcı önce gerçek local klasörleri
taramaya çalışırken "Path not found" hatası aldı → kök neden
araştırıldı (docker-compose.yml'de host-filesystem mount'u hiç yoktu)
→ `QODRION_SCAN_ROOT` ile düzeltildi (read-only bind mount). Sonra
kullanıcı kapsamı genişletip "git-bitbucket-tfs proje url bilgisi de
verebilmeliyim, private repolar da dahil (PAT/token ile)" dedi.

3 paralel Explore agent + 1 Plan agent ile araştırılıp kullanıcı
onayından geçen plan: `C:\Users\o.altun\.claude\plans\fizzy-snacking-wave.md`
(tam uygulandı, artık yalnızca tarihi referans).

**Mimari karar**: Worker'ın DB erişimi yok (QODR-0008/0012) → private
repo kimlik bilgisini (PAT) decrypt eden taraf **Api** olmak zorunda;
Worker'a doğrudan kimlik doğrulanmış clone URL'si mesaj kuyruğu
üzerinden geçiriliyor. **Belgelenmiş, kabul edilmiş trade-off**:
decrypt edilmiş PAT, mesaj kuyrukta beklerken RabbitMQ'nun veri
dizininde kısa süreliğine düz metin olarak duruyor — alternatifi yok.

Eklenenler: `TenantGitCredential` (tenant başına çoklu, şifreli
token), `GitCredentialResolver`/`GitCloneUrlBuilder` (Api), `git` CLI
tabanlı `GitCloneExecutor` (Worker, shallow clone + redaksiyon +
temp-klasör temizliği), Settings→Git Kimlik Bilgileri sekmesi,
Yeni Proje/Yeni Scan formlarında Local/Git Tabs.

→ `dotnet-qodrion@c3d4c1c` içinde.
→ Doküman: `tasks/completed/QODR-0151-uzak-git-repo-taramasi.md`

**Bilinçli kapsam dışı bırakılanlar (v1)**: SSH key auth, self-hosted
Git sunucuları (GitHub Enterprise/Bitbucket Server/Azure DevOps
Server), webhook/otomatik yeniden tarama, branch-listesi autocomplete,
"Test Connection" butonu.

### 1.6 Kapsamlı test fixture'ları (kalıcı kod değişikliği DEĞİL)
Kullanıcı "çok daha fazla, farklı türde bulgu görmek istiyorum" dedi
→ 36 kuralın ~24'ünü tetikleyen fixture dosyaları (C#, .csproj,
Dockerfile, CI YAML) container içine yazılıp tarandı (28 bulgu, Risk
Score Block 92). **Bu fixture'lar kalıcı değil** — yalnızca container
içinde `/tmp/comprehensive-test/` altında yaşadı, repoya hiç
girmedi. Bu egzersiz sırasında **gerçek, henüz düzeltilmemiş bir
analyzer kısıtı** keşfedildi (bkz. §3.1).

### 1.7 Projeler listesi — Arşivle/Düzenle/Yeniden Başlat — QODR-0152
Kullanıcı "projeler > liste > yeniden başlat - sil - düzenle gibi
fonksiyonlar da olmalı" dedi. Üç mimari kısıt (hiç hard-delete yok,
gerçek path/URL DB'de saklanmıyor, kaynak oluşturulduktan sonra
değişmez) `AskUserQuestion` ile açıklandı, kullanıcı önerilen üç
seçeneği onayladı:
- Sil → **Arşivle** (yeni `ProjectStatus` enum, Users'daki "Pasif Et"
  deseninin birebir karşılığı).
- Yeniden Başlat → **kısayol link** (`/projects/{id}/scan/new`'e).
- Düzenle → yalnızca **Ad/Domain/Kritiklik/Ignore rules** (Path/GitUrl
  kasıtlı olarak düzenlenemez).

→ `dotnet-qodrion@c3d4c1c` içinde.
→ Doküman: `tasks/completed/QODR-0152-proje-listesi-arsivle-duzenle-yeniden-baslat.md`

### 1.8 Login ekranına "Beni Hatırla" — QODR-0153
Kullanıcı isteği. **Çözüldü**: işaretlenmezse token `sessionStorage`'a
yazılıyor (varsayılan 60dk JWT, tarayıcı kapanınca oturum biter);
işaretlenirse `localStorage`'a yazılıyor ve backend 30 günlük çok
daha uzun ömürlü bir JWT üretiyor (`LoginRequest.RememberMe` →
`JwtTokenService.CreateToken`).

→ `dotnet-qodrion@78b6b96`.
→ Doküman: `tasks/completed/QODR-0153-login-beni-hatirla.md`

### 1.9 Local path host↔container çevirisi — QODR-0154 (bug fix)
Kullanıcı gerçek bir hata bildirdi: "CenterServiceDirectTest >
yeniden başlat > C:\PROJECTS\center-service ile full scan
başlatıyorum, 'Path not found or inaccessible' hatası alıyorum."

**Kök neden**: `QODRION_SCAN_ROOT` mount'u (§1.5'teki ilk versiyonu)
host klasörünü container'larda yalnızca `/host-projects/...` olarak
görünür kılıyordu; kullanıcı forma gerçek Windows yolunu yazıyordu
(form placeholder'ı da bunu teşvik ediyordu — `C:\Projeler\OrnekProje`).

**Çözüm**: Yeni `HostPathResolver` (saf statik fonksiyon), ham host
yolunu `QODRION_SCAN_ROOT`'un (artık `Scan__HostRoot` env değişkeniyle
container'a geçiriliyor) değerine göre otomatik `/host-projects/...`'e
çeviriyor; kök dışı bir yol için açık bir hata döndürüyor.

**Canlı doğrulandı**: Kullanıcının birebir bildirdiği senaryo
tekrarlandı, scan artık gerçekten tamamlanıyor (Risk Skoru 80, Block).

→ `dotnet-qodrion@ceedd17`.
→ Doküman: `tasks/completed/QODR-0154-local-path-host-container-cevirisi.md`

## 2. Dokümantasyon haritası (bu session'da üretilenler)

| QODR | Konu | Task dosyası | Session log |
|---|---|---|---|
| 0148 | NeedsReview çözümleme | `tasks/completed/QODR-0148-promptrun-needsreview-cozumleme.md` | `sessions/2026/10/QODR-0148-2026-10-11.md` |
| 0149-0150 | AI prompt redesign + Rule KB + UI/UX turu | `tasks/completed/QODR-0149-0150-ai-prompt-redesign-rule-knowledge-base.md` | `sessions/2026/10/QODR-0149-0150-2026-10-11.md` |
| 0151 | Uzak Git repo taraması | `tasks/completed/QODR-0151-uzak-git-repo-taramasi.md` | `sessions/2026/10/QODR-0151-2026-10-11-2026-10-12.md` |
| 0152 | Proje arşivle/düzenle/yeniden başlat | `tasks/completed/QODR-0152-proje-listesi-arsivle-duzenle-yeniden-baslat.md` | `sessions/2026/10/QODR-0152-2026-10-12.md` |
| 0153 | Login Beni Hatırla | `tasks/completed/QODR-0153-login-beni-hatirla.md` | `sessions/2026/10/QODR-0153-2026-10-12.md` |
| 0154 | Local path host-container çevirisi (bug fix) | `tasks/completed/QODR-0154-local-path-host-container-cevirisi.md` | `sessions/2026/10/QODR-0154-2026-10-12.md` |

Tüm bu dosyalar `docs/qodrion` reposuna commit + push edilmiş durumda
(`f335d1c`). Her birinin sonunda "Doğrulama" bölümü, gerçek test
sayıları ve canlı tarayıcı doğrulamasını içerir.

## 3. Açık riskler / bilinen sınırlamalar (bir sonraki session ilgilenebilir)

### 3.1 [RİSK — henüz düzeltilmedi] SecurityAnalyzer'ın SQL injection (SEC-005) tespiti data-flow izlemiyor
§1.6'daki fixture testinde keşfedildi: `SecurityAnalyzer`'ın
`IsDynamicSqlExpression` kontrolü (`src/Qodrion.Worker/Analyzers/SecurityAnalyzer.cs`)
yalnızca interpolated-string/concatenation ifadesi **doğrudan**
`new SqlCommand(...)` çağrısının argümanı olarak yazıldığında
eşleşiyor — önce bir local değişkene atanıp sonra kullanılırsa (çok
yaygın bir gerçek-dünya pattern'i) KAÇIRIYOR. Bu, düzeltilmesi gereken
gerçek bir false-negative kaynağı. Düzeltme, basit bir
data-flow/variable-tracking eklenmesini gerektirir (ör. Roslyn'in
`DataFlowAnalysis` API'si veya en azından tek-seviye "bu değişken
nereden geldi" izleme).

### 3.2 [Mimari trade-off, kabul edilmiş] Decrypt edilmiş Git PAT, RabbitMQ'da kısa süreliğine düz metin
§1.5'te belgelendiği gibi — alternatifi yok (Worker DB-free kalmalı),
ama bir güvenlik denetiminde mutlaka sorulacak bir madde; RabbitMQ'nun
kendi disk şifrelemesi/erişim kontrolü bu riski azaltan tek katman.

### 3.3 [Kullanılabilirlik, bilinçli v1 kapsamı dışı] Git tarama: SSH yok, self-hosted yok, Test Connection yok
§1.5'teki "Kapsam dışı" listesine bakın. Kullanıcı ileride GitHub
Enterprise/Bitbucket Server gibi on-prem bir sunucu isterse bu,
yeni bir QODR görevi olarak ele alınmalı (muhtemelen `Generic`
provider'ın URL builder'ı zaten var, ama host allowlist'i genişletilmeli).

### 3.4 [Küçük, zararsız] Migration `AddProjectStatus` DB'de `DEFAULT ''` bıraktı
§1.7'de (QODR-0152 task dosyasında) detaylandırıldı — canlı DB'de
elle düzeltildi, yeni satırlar için sorun yok, yalnızca tarihi bir not.

### 3.5 [Ortam] Podman machine şu an KAPALI
Bu devir notu yazılırken `podman ps` "Cannot connect to Podman"
hatası verdi — makine muhtemelen uzun aradan dolayı durmuş. Yeni
session, canlı doğrulama yapmadan önce `podman machine start` (veya
ilgili Podman Desktop/WSL başlatma adımı) çalıştırmalı, sonra
`podman compose up -d` ile stack'i ayağa kaldırmalı.

### 3.6 [Bilgi] AI sağlayıcısı şu an "Stub"
`appsettings.json`'daki `Ai:Provider: Stub` — yani "Açıkla (AI)"/
"Remediation Öner (AI)" butonları gerçek bir LLM'e gitmiyor,
deterministik bir echo-stub kullanıyor. Gerçek bir sağlayıcı
(muhtemelen Settings→AI Sağlayıcı sekmesinden tenant bazlı
yapılandırılan `TenantAiConfig`) bağlanmadan bu özelliklerin ürettiği
metin demo/placeholder niteliğindedir.

## 4. Öneriler (bu devir notunun hazırlanması sırasında fark edilenler)

1. **SEC-005 analyzer kısıtı (§3.1) bir sonraki sprint'e görev olarak
   alınmalı** — gerçek kod tabanlarında SQL injection'ın büyük kısmı
   muhtemelen "önce değişkene ata, sonra kullan" pattern'inde olur;
   şu anki haliyle analyzer bunların çoğunu kaçırıyor olabilir.
2. **Her QODR görevi için devir notu yazma alışkanlığı** (bu dosya
   gibi) periyodik olarak — ör. her 5-10 QODR'da bir — tekrarlanırsa,
   gelecekteki session'ların bootstrap maliyeti düşer. Şu anki
   düzen (her görev için ayrı task+session dosyası) iyi çalışıyor
   ama 150+ task dosyası arasından "nerede kaldık" sorusuna hızlı
   cevap yalnızca böyle bir özet dosyasıyla mümkün.
3. **"Test Connection" butonu (Git Kimlik Bilgileri)** — v1'de
   bilinçli olarak dışarıda bırakıldı ama kullanıcı deneyimi
   açısından düşük efor/yüksek değer bir ekleme: kayıtlı bir
   credential'ın gerçekten çalıştığını (token geçerli mi, repo'ya
   erişim var mı) kaydetmeden önce test edebilmek, yanlış/süresi
   dolmuş bir token'ı saklamayı önler.
4. **`QODRION_SCAN_ROOT` değiştiğinde var olan projelerin durumu** —
   şu an `Project.LocalPathHash` HAM path'ten hesaplanıyor (bilinçli
   karar, §QODR-0154 task dosyasında gerekçeli), bu yüzden kök
   değişse bile proje kimliği bozulmuyor. Ancak hiçbir yerde bu
   davranış kullanıcıya açıklanmıyor — Settings'e veya .env
   yorumuna kısa bir not eklenebilir.
5. **Podman machine'in session'lar arası kapanması** (§3.5) tekrarlayan
   bir sürtünme noktası gibi görünüyor (bu session'da da en az bir kez
   "tüm container'lar durmuş" durumuyla karşılaşıldığı önceki özette
   kayıtlı). Kalıcı bir çözüm için Podman'ın otomatik başlatma/health
   check ayarları araştırılabilir.

## 5. Yeni session için önerilen başlangıç mesajı

```
`task-execution` protokolünü kullan (docs/_shared/skills/task-execution/SKILL.md).
Bu projenin kuralları: C:/PROJECTS/docs/qodrion/CLAUDE.md
Önce C:/PROJECTS/docs/qodrion/DEVIR-NOTU.md dosyasını oku.
Code: C:/PROJECTS/dotnet-qodrion
Docs: C:/PROJECTS/docs/qodrion
Başlangıçta: podman machine'in açık olduğunu doğrula, gerekirse başlat;
sonra `podman compose up -d` ile stack'i ayağa kaldır.
Git izinleri: Değişiklik yap: Evet / Commit: Hayır / Push: Hayır
  (aksi açıkça belirtilmedikçe — bu repo için commit/push HER ZAMAN
  ayrıca ve açıkça onaylanır, bkz. CLAUDE.md).
```
