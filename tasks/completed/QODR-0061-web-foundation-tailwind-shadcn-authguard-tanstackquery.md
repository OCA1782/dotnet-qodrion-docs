## QODR-0061 — Foundation: Tailwind/shadcn Kurulumu, Layout/Nav Shell, Auth Guard, TanStack Query Entegrasyonu

Tür: Task
Öncelik: High
Tahmini efor: 1 gün
Parent: QODR-0060 (Sprint 9 planı)
Bağımlılık: Yok (temel altyapı görevi)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`web/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (QODR-0060'ta alınan kullanıcı kararları):
Sonraki tüm ekran görevlerinin (QODR-0062-0064, Sprint 10) üzerine
inşa edeceği ortak altyapı: stil sistemi, layout/navigasyon, kimlik
doğrulama koruması, veri çekme katmanı.

Mevcut durum:
- `web/`: yalnızca `app/page.tsx`, `app/login/page.tsx`,
  `app/projects/new/page.tsx`, `lib/api.ts` (`apiFetch<T>` + birkaç
  per-endpoint fonksiyon), `lib/auth.ts` (`localStorage` token store).
- `package.json`: yalnızca `next`/`react`/`react-dom` — UI kit, data
  fetching kütüphanesi, test çerçevesi yok.
- Auth guard yok — hiçbir sayfa korumalı değil.

Kapsam:
- **Tailwind CSS** kurulumu (React 19/Next.js 15 uyumlu güncel sürüm).
- **shadcn/ui** kurulumu (`npx shadcn init` — bileşenler proje içine
  kod olarak eklenir) — bu sprintte gereken temel bileşen seti: Button,
  Card, Table, Badge, Dialog, Input, Select, Skeleton (loading),
  Alert (hata durumları). Sonraki ekranlar ihtiyaç duydukça ek
  bileşen ekleyebilir.
- **TanStack Query** kurulumu: `QueryClientProvider` (root layout'a
  eklenir), mevcut `lib/api.ts` fonksiyonlarını saran `useQuery`/
  `useMutation` custom hook'ları için bir konvansiyon belirlenir (ör.
  `lib/queries/` klasörü, `useProjects()`, `useProject(id)` gibi).
  Mevcut `apiFetch`/per-endpoint fonksiyonlar **değiştirilmez**, yalnızca
  sarılır.
- **Layout/nav shell**: `(app)/layout.tsx` — sidebar (proje listesi,
  ekran linkleri) + topbar (kullanıcı adı, logout). `(auth)/login`
  route group'u guard'sız kalır.
- **Auth guard**: `(app)/layout.tsx` mount'ta `getToken()` kontrolü —
  token yoksa `router.replace('/login')`. `useCurrentUser()` hook'u
  (`GET /api/me`'yi TanStack Query ile sarar) — kullanıcı adı/rolü
  layout'ta ve rol-bazlı UI görünürlüğü için diğer ekranlarda kullanılır.
- Mevcut `app/login/page.tsx` ve `app/projects/new/page.tsx`'in yeni
  layout/stil sistemine taşınması (bu görevde yalnızca temel taşıma;
  içerik/akış değişikliği QODR-0062'nin kapsamındadır).
- (Karar bu görevde verilir) Bir test çerçevesi (Vitest + React
  Testing Library) kurulumu — QODR-0060'ın doğrulama stratejisi
  notuna göre.

Kapsam dışı:
- Dashboard/Scan/Finding/Risk ekranlarının gerçek içeriği (sonraki
  görevler).
- Özel marka kimliği/logo/renk paleti — shadcn/ui varsayılan teması.

Kabul kriterleri:
1. `npm run build` başarılı (tip hatası yok).
2. Login olmadan `(app)` altındaki bir sayfaya gidildiğinde `/login`'e
   yönlendirilir.
3. Login olduktan sonra layout'ta kullanıcı adı/rolü doğru gösterilir
   (`useCurrentUser` gerçek `/api/me` verisiyle).
4. En az bir örnek ekran (mevcut proje listesi/login), yeni Tailwind/
   shadcn bileşenleriyle render edilir (görsel olarak eski inline-style
   sürümden farklı, tutarlı bir görünüm).
5. TanStack Query DevTools (opsiyonel, geliştirme modunda) veya en
   azından bir `useQuery` çağrısının doğru çalıştığı (loading → data
   geçişi) manuel olarak doğrulanır.

Doğrulama:
- `npm run build`.
- Gerçek Podman stack üzerinde manuel tarayıcı doğrulaması (login,
  guard yönlendirmesi, layout görünümü).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

### Ortam gerçeği: yerel Node.js/npm yok

Bu geliştirme makinesinde Node.js/npm **hiç kurulu değil** (`node`/`npm`
komutları bulunamadı — ne Git Bash'te ne PowerShell'de). Bu yüzden
`npm run build`/`npm install` yerel olarak çalıştırılamadı. Doğrulama
mekanizması olarak `web/Dockerfile`'ın kendi `node:20-alpine` build
aşaması (`podman compose build web`) "derleyici" olarak kullanıldı —
her kod değişikliği Podman imaj build'iyle doğrulandı (gerçek `npm
install` + `npm run build` + tip kontrolü, konteyner içinde). Bu,
görev dosyasının "Vitest + Testing Library kurulumu (bu görevde karara
bağlanır)" notuna karşılık **bilinçli bir karardır**: bu ortamda yerel
bir JS test çalıştırıcısı zaten interaktif çalıştırılamayacağından
(Node yok), bu sprintte bir JS birim test çerçevesi kurulmadı —
doğrulama Podman build + gerçek tarayıcı testiyle yapıldı. İleride bu
makineye Node kurulursa veya CI'da çalışacaksa, bir test çerçevesi
eklenmesi ayrı bir görev olarak değerlendirilebilir.

### Kritik keşif: CORS hiç yapılandırılmamıştı

Gerçek bir tarayıcıda (Claude in Chrome eklentisi ile) ilk test
denemesinde `/api/auth/status` çağrısı başarısız oldu — ağ isteklerini
incelemek, tarayıcının OPTIONS preflight isteğine Api'nin **405** ile
yanıt verdiğini gösterdi. Api'de **hiçbir zaman CORS middleware'i
yapılandırılmamış** — bugüne kadar Api yalnızca `curl`/`gh api`/sunucu-
sunucu çağrılarıyla test edildiğinden (hiç gerçek bir tarayıcıdan JS
`fetch` çağrısı yapılmadığından) bu boşluk fark edilmemişti. Bu, Web
Console'un TÜM işlevselliğini bloke eden temel bir boşluktu.

Düzeltme: `src/Qodrion.Api/Program.cs`'e `AddCors`/`UseCors` eklendi
(`Cors:AllowedOrigins` config, appsettings.json'da `["http://localhost:
3000"]`), `UseHttpsRedirection()` ile `UseAuthentication()` arasına
yerleştirildi (doğru middleware sırası — preflight OPTIONS istekleri
auth middleware'inden ÖNCE karşılanmalı). Düzeltme sonrası: OPTIONS
→ 204, GET → 200.

### Uygulanan

- `web/package.json`: Tailwind CSS v4, `@tailwindcss/postcss`,
  `tw-animate-css`, TanStack Query, `class-variance-authority`,
  `clsx`, `tailwind-merge`, `lucide-react`, `@radix-ui/react-dialog`,
  `@radix-ui/react-select`, `@radix-ui/react-slot` eklendi.
- `web/postcss.config.mjs`, `web/app/globals.css` (Tailwind v4 +
  shadcn CSS değişkenleri, light/dark tema), `web/components.json`
  (shadcn config), `web/lib/utils.ts` (`cn()`).
- `web/components/ui/`: `button.tsx`, `card.tsx`, `badge.tsx`,
  `input.tsx`, `skeleton.tsx`, `alert.tsx`, `table.tsx`, `dialog.tsx`,
  `select.tsx` — 9 bileşen, elle (npm/shadcn CLI olmadan) standart
  shadcn/ui "new-york" stiline birebir uygun şekilde yazıldı, Podman
  build ile derleme hatasız doğrulandı.
- `web/lib/query-provider.tsx` (TanStack `QueryClientProvider`),
  `web/lib/queries/use-current-user.ts` (`GET /api/me`'yi saran hook).
- `web/lib/api.ts`'e `getMe()` eklendi (mevcut `apiFetch` deseni
  korunarak).
- Route group'lara taşıma: `app/(auth)/login/page.tsx`,
  `app/(app)/layout.tsx` (auth guard + sidebar/topbar), `app/(app)/
  page.tsx` (proje listesi), `app/(app)/projects/new/page.tsx` —
  hepsi shadcn bileşenleriyle restyle edildi (içerik/akış değişmedi).
- `src/Qodrion.Api/Program.cs`/`appsettings.json`: CORS düzeltmesi
  (yukarıda).

### Uçtan uca doğrulama (gerçek tarayıcı, Claude in Chrome eklentisi)

- Tam Podman stack ayağa kaldırıldı (`web` dahil — ilk kez).
- Fresh bir Postgres volume'unda `dotnet ef database update` ile şema
  oluşturuldu (operasyonel not: bu proje şemayı otomatik migrate
  etmiyor, `dotnet-ef` global tool ile elle uygulanması gerekiyor —
  bağlantı dizesinde `SSL Mode=Disable` gerekti, aksi halde bağlantı
  timeout oluyordu).
- Gerçek tarayıcıda: first-admin kurulum formu dolduruldu → gerçek API
  çağrısı → otomatik giriş → `/`'e yönlendirme → layout'ta gerçek
  kullanıcı adı/rolü (`Test Admin (Admin)`) doğru göründü → boş proje
  listesi doğru render edildi.
- New Project wizard: shadcn `Select` (Radix) açılıp kapanması,
  gerçek form gönderimi (`POST /api/projects`) test edildi — Api
  konteynerinin host path'ini göremediği için beklenen "Path not
  found or inaccessible" hatası, `Alert` bileşeniyle doğru şekilde
  kullanıcıya gösterildi (gerçek backend hata mesajı, mock değil).
- Logout: token temizlendi, `/login`'e yönlendirildi.
- **Guard doğrulaması**: token temizlendikten sonra doğrudan
  `/projects/new`'e gidildiğinde `/login`'e yönlendirildiği doğrulandı.

### Doğrulama

- `podman compose build web`: başarılı (0 tip/derleme hatası) —
  hand-written shadcn bileşenleri ilk denemede derlendi.
- `dotnet build`/`dotnet test`: 262 toplam, hepsi geçti (CORS
  değişikliği geriye dönük uyumlu, regresyon yok).
- Gerçek tarayıcı testi: yukarıda detaylandırıldı.

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | `npm run build` başarılı | ✅ (Podman `node:20-alpine` build aşamasıyla) |
| 2 | Login olmadan korumalı sayfaya gidince `/login`'e yönlendirme | ✅ gerçek tarayıcıda doğrulandı |
| 3 | Login sonrası layout'ta gerçek kullanıcı adı/rolü | ✅ "Test Admin (Admin)" doğru göründü |
| 4 | En az bir ekran yeni Tailwind/shadcn ile render edilir | ✅ tüm mevcut ekranlar (login/dashboard/wizard) |
| 5 | TanStack Query çalışıyor (loading→data) | ✅ `useCurrentUser` gerçek veriyle doğrulandı |

Ek olarak keşfedilip düzeltilen (kapsam genişletmesi, gerekçeli):
Api'de CORS yapılandırması eksikti — bu düzeltilmeden Web Console'un
hiçbir ekranı çalışamazdı.
