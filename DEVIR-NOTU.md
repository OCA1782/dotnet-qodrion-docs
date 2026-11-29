# Qodrion — Devir Notu

**Bu dosya, yeni bir Claude Code session'ının bu projeye kaldığı yerden
devam edebilmesi için hazırlanmış, periyodik olarak güncellenen bir
aktarım/takip notudur.** Yeni bir session açıldığında önce bu dosya,
sonra (gerekirse) ilgili `tasks/completed/QODR-XXXX-*.md` dosyaları
okunmalı.

**Bu güncelleme tarihi: 2026-11-29.** Bu dosyanın önceki sürümü
(2026-10-11/12 session'ını kapsayan, 2026-11-15'te yazılmış hali) artık
**tarihi bir kayıt** — o dönemin tam anlatımı için git geçmişinde
`b9c77fd` commit'ine (docs repo) bakılabilir; bu sürüm onun yerini
tamamen alır ve **2026-11-21/22 tarihli QODR-0155/0156/0157
session'ını** ekler.

## 0. Hızlı bağlam (proje kimliği)

- Code repo: `C:/PROJECTS/dotnet-qodrion` (GitHub: `OCA1782/dotnet-qodrion`, private)
- Docs repo: `C:/PROJECTS/docs/qodrion` (bu dosyanın da bulunduğu repo; GitHub: `OCA1782/dotnet-qodrion-docs`, private)
- Kalıcı proje kuralları: `docs/qodrion/CLAUDE.md`
- Ortak protokol: `docs/_shared/skills/task-execution/SKILL.md`
- Görev öneki: `QODR-XXXX`
- Stack: .NET 10 (`Qodrion.Api` + `Qodrion.Worker` + `Qodrion.WindowsAgent`), Next.js 16 + TypeScript (`web/`), PostgreSQL, RabbitMQ, Podman Compose.

### ⚠️ KRİTİK — push durumu (bu, bu güncellemenin asıl nedeni)

**Her iki repo da local'de commit edilmiş ama GİTHUB'A PUSH EDİLMEMİŞ
durumda:**

| Repo | Local HEAD | origin/main'e göre |
|---|---|---|
| `dotnet-qodrion` | `235444f` | **ahead 5** — push edilmedi |
| `docs/qodrion` | `37da41c` | **ahead 5** — push edilmedi |

Yani **GitHub'daki kod ve dokümanlar hâlâ QODR-0154 (`ceedd17`/`f335d1c`)
seviyesinde** — QODR-0155/0156/0157'nin tamamı (güvenlik düzeltmeleri,
lockfile/lint düzeltmeleri, canlı doğrulama) yalnızca bu makinedeki
local working copy'de var. Her iki repo için de commit/push izni proje
varsayılanı gereği (bkz. `CLAUDE.md`) **her zaman ayrıca ve açıkça
onaylanır** — bu session'da da öyle oldu: tüm commit'ler kullanıcının
açık onayıyla yapıldı, ama **push hiç istenmedi/onaylanmadı**. Yeni bir
session, kullanıcı açıkça push isterse `git push` çalıştırmalı; aksi
halde bu local-ahead durumu bilinçli bir bekleme durumu olarak kabul
edilmeli, hata değil.

## 1. Bu dönemde (2026-11-21 — 2026-11-22) neler yapıldı

Kullanıcının talebi: `DEVIR-NOTU.md`, analiz dokümanları (v6.1 —
yetkin referans) ve proje kodunun detaylı incelenmesi; analiz
dokümanındaki talep/hedef/beklentilerle gelinen noktanın uyuşup
uyuşmadığının doğrulanması. Denetim sırasında bulunan güvenlik
açıklarının (kullanıcı onayıyla) düzeltilmesi.

### 1.1 QODR-0155 — v6.1 uyum denetimi + 5 güvenlik düzeltmesi

v6.1 PDF'i (yetkin referans) baştan sona okunup, 4 paralel salt-okunur
denetim ajanıyla (API/RBAC/veri modeli, Worker/analyzer/risk,
AI/remediation/rapor/policy, Web UI) kod tabanıyla satır satır
karşılaştırıldı. Her bulgu bizzat kod okunarak teyit edildi.

**Sonuç**: Devir notu (eski sürüm) güvenilir bulundu, ama `QODR-0059`
MVP kontrol listesindeki "7/7 kategori tam karşılandı" iddiası fazla
iyimser (çoğu kategori v6.1'in tarif ettiğinden daha sığ — ör.
analyzer'lar semantic model yerine syntax+isim heuristiği kullanıyor,
retention süreleri yapılandırılamıyor, AI hallucination guard'ı yalnızca
anahtar kelime eşleşmesi).

**Bulunup düzeltilen 5 güvenlik açığı**:
1. AI endpoint'lerinde (`explain-finding`/`suggest-remediation`/
   `generate-report-narrative`/`generate-modernization-roadmap`/
   prompt-runs get-mark-review-resolve-review) eksik tenant izolasyonu.
2. `/api/tenants`'ın hız sınırsız + audit'siz olması → saatte 3 ile
   sınırlandı, `TenantCreated` audit olayı eklendi.
3. `HostPathResolver`'daki path traversal (`..` ve ayraçsız prefix
   eşleşmesi — ör. "C:/PROJECTS" kökünün "C:/PROJECTSFOO"yu da
   kapsaması) → segment bazlı kanonikleştirmeyle düzeltildi.
4. `TenantGitCredential`'ın hiçbir host'a bağlı olmaması (bir GitHub
   token'ı keyfi bir host'a sızdırılabiliyordu) → zorunlu `Host` alanı
   eklendi (EF migration dahil), Web UI formu güncellendi.
5. Policy Lite devre-dışı-kural filtresinin tenant'a bakmaması → tenant-
   scope'landı.

Tüm düzeltmeler test edildi (513/513 backend test geçti).

→ Doküman: `tasks/completed/QODR-0155-v6-1-uyum-denetimi-ve-guvenlik-duzeltmeleri.md`
→ Rapor: `architecture/qodr-0155-v6-1-uyum-denetimi.md` (tam karşılaştırma)
→ `architecture/qodr-0059-mvp-cikis-kriterleri-kontrol-listesi.md`'ye
  bu denetime işaret eden bir düzeltme notu eklendi (özgün metin
  korunarak).
→ `dotnet-qodrion@6704d7a`

### 1.2 QODR-0156 — Web: Windows build lockfile + `next lint` kırıklığı

QODR-0155 doğrulaması sırasında Windows'ta `node`/`npm` kurulup `web/`
build'i çalıştırılırken, kod değişikliklerinden tamamen bağımsız iki
gerçek sorun bulundu:

1. `package-lock.json` Windows dışı (muhtemelen Alpine/musl Linux)
   bir makinede üretilmişti; Windows'a özgü native binary paketleri
   (`lightningcss-win32-x64-msvc`, `@tailwindcss/oxide-win32-x64-msvc`)
   lockfile'da hiç yoktu → `npm ci` Windows'ta build'i tamamlayamıyordu.
   **Düzeltme**: mevcut `*-linux-x64-musl` girdilerinin AYNI minimal
   şeklini (yalnız `os`/`cpu` farklı) taklit eden 2 yeni "stub" girdi
   eklendi (+34 satır, 0 sürüm değişikliği). `npm ci` artık Windows'ta
   da çalışıyor.
2. `next lint` (Next.js 16.3.6'da tamamen kaldırılmış) → ESLint CLI'a
   geçildi (`eslint@^10.15.0` + `eslint-config-next@^16.4.6`,
   `eslint.config.mjs` flat config).

→ Doküman: `tasks/completed/QODR-0156-web-windows-build-lockfile-ve-next-lint-kirikligi.md`
→ `dotnet-qodrion@d1a4c2a` (lockfile), `dotnet-qodrion@453a85e` (eslint)

### 1.3 QODR-0157 — ESLint'in ortaya çıkardığı 15 bulgunun düzeltilmesi + canlı doğrulama

ESLint ilk kez çalışınca kod tabanında önceden var olan 9 hata + 6
uyarı bulundu (QODR-0155/0156'dan bağımsız). Tamamı düzeltildi:

- **2 gerçek correctness bug'ı** (`react-hooks/rules-of-hooks`):
  `audit-logs`/`prompt-runs` sayfalarında `useMemo`, rol kontrolü
  nedeniyle koşullu bir erken `return`'den SONRA çağrılıyordu.
- **2 effect-içi-senkron-setState** sorunu: `layout.tsx`'teki auth
  guard `useSyncExternalStore`'a, `gate-threshold-section.tsx`'teki
  form-doldurma "override deseni"ne geçirildi.
- 5 kaçırılmamış tırnak/kesme işareti + 3 kullanılmayan değişken/import.

**Sonra podman stack ayağa kaldırılıp (Postgres/RabbitMQ/Api/Worker,
Api+Worker imajları güncel kodla yeniden derlendi) gerçek rol-bazlı
canlı doğrulama yapıldı** (izole bir "QA Test Tenant" + `qa_admin`/
`qa_reviewer`/`qa_viewer` kullanıcılarıyla, Claude in Chrome ile gerçek
tarayıcı testleri). **Bu canlı test gerçek bir İKİNCİ hata buldu**:
`layout.tsx`'in ilk `useSyncExternalStore` düzeltmesi, token gerçekten
varken bile bazen `/login`'e yönlendiriyordu (hydration-sonrası
düzeltme re-render'ı ile effect'in ilk çalışması arasındaki bir yarış
durumu). Bu da düzeltilip tekrar doğrulandı.

Session sırasında podman machine'in WSL bağlantısı bir kez daha koptu
(SSH handshake hatası) — `wsl --shutdown` + `podman machine start` ile
düzeltildi (bkz. §3.5, tekrarlayan bir sorun).

→ Doküman: `tasks/completed/QODR-0157-web-eslint-bulgularinin-duzeltilmesi.md`
→ Session kayıtları: `sessions/2026/11/QODR-0157-2026-11-22.md`
→ `dotnet-qodrion@b8634b4` (15 bulgu), `dotnet-qodrion@235444f` (canlı
  doğrulamanın yakaladığı yarış durumu)

## 2. Dokümantasyon haritası (bu dönemde üretilenler)

| QODR | Konu | Task dosyası | Session log |
|---|---|---|---|
| 0155 | v6.1 uyum denetimi + güvenlik düzeltmeleri | `tasks/completed/QODR-0155-v6-1-uyum-denetimi-ve-guvenlik-duzeltmeleri.md` | `sessions/2026/11/QODR-0155-2026-11-21.md` |
| 0156 | Web Windows build lockfile + next lint | `tasks/completed/QODR-0156-web-windows-build-lockfile-ve-next-lint-kirikligi.md` | `sessions/2026/11/QODR-0156-2026-11-21.md`, `QODR-0156-2026-11-22.md` |
| 0157 | ESLint bulguları + canlı doğrulama | `tasks/completed/QODR-0157-web-eslint-bulgularinin-duzeltilmesi.md` | `sessions/2026/11/QODR-0157-2026-11-22.md` |

Ek: `architecture/qodr-0155-v6-1-uyum-denetimi.md` (v6.1 ↔ kod tam
karşılaştırma raporu).

**Bu dosyalar `docs/qodrion` reposuna commit edilmiş, ama PUSH
EDİLMEMİŞ** (bkz. yukarıdaki "⚠️ KRİTİK" bölümü).

## 3. Açık riskler / bilinen sınırlamalar

### 3.0 [YENİ — kritik, operasyonel] Her iki repo da push edilmedi
Bkz. §0. Yeni session, kullanıcıdan açık onay almadan push
yapmamalı; ama bu durumu session başında kullanıcıya hatırlatmalı.

### 3.1 [RİSK — henüz düzeltilmedi] SecurityAnalyzer'ın SQL injection (SEC-005) tespiti data-flow izlemiyor
Eski devir notundan taşındı, hâlâ geçerli: `SecurityAnalyzer`'ın
`IsDynamicSqlExpression` kontrolü (`src/Qodrion.Worker/Analyzers/SecurityAnalyzer.cs`)
yalnızca interpolated-string/concatenation ifadesi doğrudan
`new SqlCommand(...)` çağrısının argümanı olarak yazıldığında
eşleşiyor — önce bir local değişkene atanıp sonra kullanılırsa KAÇIRIYOR.
QODR-0155 denetiminde de teyit edildi (bkz. uyum denetimi raporu §3).

### 3.2 [Mimari trade-off, kabul edilmiş] Decrypt edilmiş Git PAT, RabbitMQ'da kısa süreliğine düz metin
Eski devir notundan taşındı, hâlâ geçerli — bkz. QODR-0151.

### 3.3 [YENİ] DataProtection key persistence yok
QODR-0155 denetiminde bulundu: `AddDataProtection()`'da
`PersistKeysTo…` yok; container yeniden başlarsa şifreli Git PAT'leri
ve AI API key'leri çözülemez hale gelebilir. Henüz düzeltilmedi.

### 3.4 [YENİ] v6.1'in spec'inde olup kodda sığ kalan alanlar
QODR-0155 denetiminin bulduğu, düzeltilmesi ayrı sprint'ler gerektiren
kalemler (tam liste `architecture/qodr-0155-v6-1-uyum-denetimi.md`'de):
analyzer'larda gerçek semantic model/gitleaks/OSV eksikliği, AI
hallucination guard'ın yapısal olmaması, retention sürelerinin
yapılandırılamaması, Differential Scan'in hâlâ olmaması, Legacy
lifecycle registry'nin tarih duyarsız olması (**.NET 8/9 artık
gerçekten EOL — 10 Kasım 2026 geçti**, ama analyzer hâlâ "12 ay içinde
EOL" diyor).

### 3.5 [Ortam, TEKRARLAYAN] Podman machine WSL bağlantısı kopuyor
Eski devir notunda da vardı, **bu dönemde bir kez daha yaşandı** (SSH
handshake hatası, `wsl --shutdown` + `podman machine start` ile
düzeltildi). Kalıcı bir çözüm (otomatik health-check/restart)
araştırılmalı — artık iki ayrı session'da tekrarlanan bir desen.

### 3.6 [Bilgi] AI sağlayıcısı şu an "Stub" olabilir
Eski devir notundan taşındı — `appsettings.json`'daki `Ai:Provider`
tenant bazlı da ayarlanabiliyor (`TenantAiConfig`, QODR-0155 denetiminde
doğrulandı), ama varsayılan hâlâ Stub. Yeni oluşturulan "QA Test
Tenant" de Stub kullanıyor (bkz. §3.8).

### 3.7 [YENİ] CI'de (Linux) henüz doğrulanmadı
QODR-0156'nın lockfile düzeltmesi yalnızca Windows'ta test edildi
(mantıksal olarak Linux'u etkilememesi gerekiyor — yalnızca yeni,
`os`-kısıtlı girdiler eklendi — ama bu session'da Linux ortamı yoktu).
**İlk push'tan sonra** `.github/workflows/ci.yml`'nin `web-build`
job'unun (ubuntu-latest) gerçekten yeşil kaldığı kontrol edilmeli.

### 3.8 [YENİ, zararsız] "QA Test Tenant" DB'de kalıcı duruyor
QODR-0157'nin canlı doğrulaması için oluşturulan izole test tenant'ı
(`qa_admin`/`qa_reviewer`/`qa_viewer`, şifre `Str0ngP@ssw0rd!`) local
Postgres'te hâlâ duruyor. Gerçek kullanıcı verisini etkilemiyor,
isteğe bağlı temizlenebilir.

### 3.9 [YENİ, düşük öncelik] `npm audit`: 3 bağımlılık açığı (2 high, 1 critical)
QODR-0156/0157 sırasında fark edildi, henüz ele alınmadı — ayrı bir
bağımlılık güncelleme görevi gerektirir (QODR-0129 ailesine benzer).

## 4. Öneriler

1. **Push kararı kullanıcıyla netleştirilmeli** (bkz. §0/§3.0) — bu en
   acil madde, çünkü GitHub'daki kod şu an 7 commit (5+5, iki repo)
   geride.
2. **CI doğrulaması** (§3.7) ilk push'tan hemen sonra yapılmalı.
3. **SEC-005 analyzer kısıtı** (§3.1) hâlâ bir sonraki sprint'e görev
   olarak alınmalı önerisi geçerliliğini koruyor.
4. **DataProtection key persistence** (§3.3) — container restart'larda
   veri kaybı riski; bir sonraki güvenlik turunda ele alınmalı.
5. **Podman machine'in tekrarlayan WSL sorunu** (§3.5) artık iki kez
   gözlemlendi — kalıcı bir çözüm (health-check/otomatik restart script'i)
   araştırılmalı.

## 5. Yeni session için önerilen başlangıç mesajı

```
`task-execution` protokolünü kullan (docs/_shared/skills/task-execution/SKILL.md).
Bu projenin kuralları: C:/PROJECTS/docs/qodrion/CLAUDE.md
Önce C:/PROJECTS/docs/qodrion/DEVIR-NOTU.md dosyasını oku.
Code: C:/PROJECTS/dotnet-qodrion
Docs: C:/PROJECTS/docs/qodrion
ÖNEMLİ: Her iki repo da local'de commit edilmiş ama push edilmemiş
durumda (dotnet-qodrion@235444f, docs/qodrion@37da41c, her ikisi de
origin/main'in 5 commit ilerisinde) — bunu bana hatırlat, push
konusunda açıkça sormadan push yapma.
Başlangıçta: podman machine'in açık olduğunu doğrula, gerekirse başlat
(WSL bağlantı sorunu yaşanırsa `wsl --shutdown` + `podman machine
start` dene); sonra `podman compose up -d` ile stack'i ayağa kaldır.
Git izinleri: Değişiklik yap: Evet / Commit: Hayır / Push: Hayır
  (aksi açıkça belirtilmedikçe — bu repo için commit/push HER ZAMAN
  ayrıca ve açıkça onaylanır, bkz. CLAUDE.md).
```
