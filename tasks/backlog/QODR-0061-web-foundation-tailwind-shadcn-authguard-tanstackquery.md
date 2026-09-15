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
