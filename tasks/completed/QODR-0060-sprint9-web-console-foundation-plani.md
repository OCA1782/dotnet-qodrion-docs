## QODR-0060 — Sprint 9: Web Console UI — Foundation + Temel Ürün Akışı (Plan / İndeks)

Tür: Feature (çok parçalı / dalga bazlı — tek session'da bitmez)
Öncelik: High
Tahmini efor: 1 sprint
Kaynak: v6.1 doküman — bölüm 4 (MVP ekran haritası — 12 ekran, RBAC rol
tablosu), bölüm 12 (API — bu sprintte tüketilecek, zaten var olan
endpoint'ler). Bu, **Faz 2**'nin ilk sprint'idir — v6.1 dokümanının
kendisi MVP (Sprint 0-8) ile kapandığından (bkz. QODR-0059 MVP kapanış
notu), bu sprintin kapsam/sıralama kararları artık v6.1 tarafından
değil doğrudan bu plan dosyası tarafından belirlenir.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`web/`)
- Docs: `C:/PROJECTS/docs/qodrion`

### Neden şimdi Web Console?

Sprint 0-8 boyunca (bkz. QODR-0009'dan sonraki tüm sprint planları)
"Web UI ... backend-only kalınır" kararı bilinçli ve tutarlı şekilde
sürdürüldü — tüm 8 sprint'in ürettiği zengin API yüzeyinin (Auth,
Users, Projects, Scans, Findings, Risk, Reports, Policy, Ai,
Remediation, Audit — toplam ~30 endpoint) hiçbiri için gerçek bir
kullanıcı arayüzü yok; yalnızca Sprint 1'den kalma bir login + import
wizard iskeleti var (`web/app/login/page.tsx`,
`web/app/projects/new/page.tsx`). Kullanıcı kararıyla (bu planlama
session'ında) Faz 2'nin önceliği bu boşluğu kapatmak olarak belirlendi.

### v6.1 bölüm 4 — 12 ekran haritası (referans)

| # | Ekran | Amaç | Rol erişimi | Sprint |
|---|---|---|---|---|
| 1 | Login / Local Access | Oturum, first-admin setup | Herkes (kurulum: ilk kullanıcı) | Mevcut (iskelet var) |
| 2 | Project List / Dashboard | Proje listesi, son scan durumu, gate sonucu | Viewer+ | **Sprint 9** |
| 3 | New Project / Import Wizard | Yerel klasör/Git import | Admin/Reviewer | **Sprint 9** (mevcut iskelet polish) |
| 4 | Scan Setup | Analyzer seçimi, timeout | Reviewer/Admin | **Sprint 9** |
| 5 | Scan Progress | Canlı job takibi, retry/cancel | Reviewer+ | **Sprint 9** |
| 6 | Scan Result Overview | Genel skor, gate, top risk, quick win | Viewer+ | **Sprint 9** |
| 7 | Finding List / Detail | Bulgu yönetimi, durum değişikliği | Durum değişikliği Reviewer+; risk kabul Approver | **Sprint 9** |
| 8 | Risk Dashboard | Kategori skoru, LOI, gate | Viewer+ | **Sprint 9** |
| 9 | Report Center | Rapor geçmişi/indirme | İndirme Viewer+; oluşturma Reviewer+ | Sprint 10 (QODR-0065) |
| 10 | Remediation Plan / Diff Viewer | Onaylı düzeltme akışı | Onay Approver | Sprint 10 (QODR-0065) |
| 11 | Audit Log | Kritik aksiyon geçmişi | Admin/Approver | Sprint 10 (QODR-0065) |
| 12 | Settings | Kullanıcı/RBAC, retention, policy, agent durumu | Admin | Sprint 10 (QODR-0065) |

Sprint 9 kapsamı: **1-8 numaralı ekranlar** (temel ürün akışı — proje
import etme, scan başlatma/izleme, sonuç/bulgu/risk görüntüleme).
Sprint 10 kapsamı: **9-12 numaralı ekranlar** (tamamlayıcı/yönetim
ekranları) — ayrı bir plan dosyasında (QODR-0065) detaylandırılacaktır.

### Kullanıcı kararları (bu planlama session'ında alındı)

1. **Stil/component yaklaşımı**: Tailwind CSS + shadcn/ui (Radix
   tabanlı, kopyala-yapıştır bileşenler — npm bağımlılığı değil, kod
   olarak projeye eklenir). Mevcut sıfır-bağımlılık durumundan
   (yalnızca `next`/`react`/`react-dom`) bilinçli bir sapma.
2. **Data fetching**: TanStack Query (React Query) — mevcut
   `lib/api.ts`'teki `apiFetch<T>`/per-endpoint fonksiyonlar (`login`,
   `listProjects` vb.) **atılmaz**, TanStack Query bunların üzerine
   ince bir `useQuery`/`useMutation` katmanı olarak eklenir (cache,
   otomatik yeniden çekme — özellikle Scan Progress ekranının polling
   ihtiyacı için).
3. **İki sprint'e bölünme**: Sprint 9 (bu plan) temel ürün akışını,
   Sprint 10 tamamlayıcı/yönetim ekranlarını kapsar.

### Mimari kararlar (bu planlamada netleşen)

- **Auth guard**: JWT `localStorage`'da tutulduğundan (bkz. mevcut
  `lib/auth.ts`), sunucu tarafı (Next.js `middleware.ts`) bir koruma
  **yapamaz** (middleware `localStorage`'a erişemez). Guard, client-side
  bir layout wrapper olarak uygulanır (`(app)/layout.tsx` — mount'ta
  `getToken()` kontrolü, yoksa `/login`'e yönlendirme).
- **Rol-bazlı UI görünürlüğü, bir güvenlik sınırı DEĞİLDİR**: `GET
  /api/me`'yi saran bir `useCurrentUser()` hook'u, yalnızca UI'da
  butonları/aksiyonları göstermek/gizlemek için kullanılır (ör.
  "Approve" butonu yalnızca Approver/Admin'e görünür). Gerçek yetkilendirme
  her zaman sunucu tarafında (mevcut `RequireAuthorization(Policies.*)`)
  uygulanır — client-side gizleme yalnızca UX'tir, backend zaten
  bağımsız olarak reddeder.
- **Route grouping**: Next.js App Router route groups — `(auth)/login`
  (guard'sız), `(app)/...` (guard'lı, tüm korumalı ekranlar).
- **API kapsamı boşluğu (Sprint 10 için not)**: Settings ekranının
  "Windows Agent health" gereksinimi için **hiçbir backend endpoint'i
  yok** (`GET /api/windows-agent/status` gibi bir şey mevcut değil) —
  bu, Sprint 10'da (QODR-0065/ilgili alt görev) hem küçük bir backend
  eklemesi hem bir UI parçası gerektirecek.

### Alt görevler (bağımlılık sırasına göre)

| # | Task ID | Başlık | Bağımlılık | Durum |
|---|---|---|---|---|
| 1 | QODR-0061 | Foundation: Tailwind/shadcn kurulumu, layout/nav shell, auth guard, TanStack Query entegrasyonu | Yok | completed |
| 2 | QODR-0062 | Project List/Dashboard + Import Wizard polish | QODR-0061 | completed |
| 3 | QODR-0063 | Scan Setup + Scan Progress + Scan Result Overview | QODR-0061, QODR-0062 | completed |
| 4 | QODR-0064 | Finding List/Detail + Risk Dashboard | QODR-0061, QODR-0063 | completed |

Önerilen çalışma sırası: sıralı (**0061 → 0062 → 0063 → 0064**) — her
biri bir öncekinin layout/guard/query altyapısını kullanır.

**Sprint 9 durumu: tamamlandı** (4/4 alt görev completed). Sonraki
adım Sprint 10 (QODR-0065-0069, bkz. bu dosyanın üst kısmındaki 12
ekran haritası — Report Center, Remediation Plan/Diff Viewer, Audit
Log, Settings).

### Kapsam dışı (bu sprint'te yapılmayacak)

- Report Center, Remediation/Diff Viewer, Audit Log, Settings ekranları
  — Sprint 10 (QODR-0065).
- Gerçek bir tasarım sistemi/marka kimliği çalışması (renk paleti,
  logo vb.) — shadcn/ui'nin varsayılan (nötr) teması kullanılır.
- E2E tarayıcı test otomasyonu (Playwright vb.) — bu sprintte manuel
  tarayıcı doğrulaması yeterlidir; otomasyon ayrı bir takip görevi
  olarak değerlendirilebilir.
- Mobil/responsive derinlemesine optimizasyon — temel responsive
  davranış (Tailwind'in varsayılan breakpoint'leri) yeterlidir, özel
  mobil UX tasarımı kapsam dışı.
- Backend'de yeni endpoint/DTO değişikliği — bu sprint yalnızca
  **mevcut** API'yi tüketir (Windows Agent health endpoint'i istisnası
  Sprint 10'a bırakıldı, yukarıda not edildi).

### Ortak kabul kriterleri (sprint genelinde)

1. Kullanıcı login olup, proje import edip, scan başlatıp, sonucu
   (skor/gate/bulgular/risk dashboard) tarayıcıda görüntüleyebilir —
   uçtan uca, gerçek Podman stack üzerinde manuel doğrulanır.
2. Her ekran, ilgili API endpoint'inin döndürdüğü gerçek veriyi
   gösterir (mock/sahte veri yok).
3. Approve/reject gibi rol-kısıtlı aksiyonlar, backend zaten reddettiği
   için UI'da da (buton gizleme yoluyla) tutarlı şekilde kısıtlanır —
   ancak bu YALNIZCA UX'tir, gerçek yetkilendirme sınaması backend'e
   aittir (yukarıdaki mimari karara bkz.).
4. Kimliği doğrulanmamış bir kullanıcı korumalı bir sayfaya
   erişmeye çalıştığında `/login`'e yönlendirilir.
5. Sayfa genelinde tutarlı bir layout (nav/sidebar) ve hata/loading
   durumları (TanStack Query'nin `isLoading`/`isError` durumları)
   kullanılır.

### Doğrulama stratejisi

- `npm run build` (Next.js production build, tip hatası/lint hatası
  yok).
- Gerçek Podman stack (`postgres`/`rabbitmq`/`api`/`worker`/`web`)
  üzerinde manuel tarayıcı doğrulaması — her ekran için golden path +
  en az bir hata/boş-durum senaryosu.
- Birim testi kapsamı bu sprintte sınırlıdır (frontend test altyapısı
  henüz yok) — her alt görev, en azından `npm run build`'ın başarılı
  olduğunu ve manuel doğrulamanın yapıldığını kanıtlamalıdır.

**Ortam notu (QODR-0061'de netleşen)**: Bu geliştirme makinesinde
Node.js/npm kurulu değil — `npm run build`, Podman'ın `web/Dockerfile`
build aşaması (`node:20-alpine`) üzerinden doğrulanıyor. Bu yüzden bir
JS birim test çerçevesi (Vitest vb.) bu sprintte kurulmadı (yerelde
interaktif çalıştırılamayacağından) — doğrulama Podman build + gerçek
tarayıcı testiyle (Claude in Chrome eklentisi) yapılıyor.

**Kritik keşif (QODR-0061'de bulunup düzeltildi)**: Api'de hiçbir zaman
CORS yapılandırılmamıştı — gerçek bir tarayıcıdan ilk test denemesi bunu
ortaya çıkardı (tarayıcı OPTIONS preflight'ına 405 dönüyordu, Web
Console'un TÜM işlevselliğini bloke ediyordu). `AddCors`/`UseCors`
eklenerek düzeltildi. Bu, bu sprintin PLAN aşamasında öngörülmemiş ama
foundation'ın gerçek çalışması için zorunlu bir düzeltmeydi.

### Git izinleri

- Değişiklik: Evet
- Commit: Evet (her alt görev tamamlandığında, kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Not

Bu plan dosyası bir indekstir; her alt görev kendi `QODR-00XX`
dosyasında detaylandırılmıştır (`tasks/backlog/`). Sprint 10 (Report
Center/Remediation/Audit/Settings) ayrı bir plan dosyasında
(`QODR-0065`) detaylandırılmıştır.
