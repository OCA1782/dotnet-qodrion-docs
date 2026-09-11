## QODR-0009 — Web UI: Login, Project List/Dashboard, Import Wizard

Tür: Feature
Öncelik: High
Tahmini efor: 1-1.5 gün
Parent: QODR-0003 (Sprint 1 planı)
Bağımlılık: QODR-0006 (RBAC), QODR-0007 (Project Import API)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`web/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 4):
- **Login / Local Access**: login, logout, current user, first admin setup.
- **Project List / Dashboard**: proje adı, tech stack, son scan durumu
  (bu sprintte boş/placeholder), overall health (placeholder), yeni proje
  ekle.
- **New Project / Import Wizard**: path, domain, criticality, modules,
  ignore rules, privacy notice.

Mevcut durum:
- `web/` yalnızca Sprint 0'dan kalan statik bir placeholder sayfa içeriyor
  (`app/page.tsx`); API entegrasyonu, form, state yönetimi yok.
- **Bu ortamda Node.js kurulu değil** — bu görev, kullanıcının Node.js
  kurulu bir ortamda çalıştırıp doğrulaması gerekecektir (bkz. QODR-0002
  session kaydı, "Ek Bulgu" bölümü, benzer kısıt).

Kapsam:
- API client katmanı (fetch tabanlı, `NEXT_PUBLIC_API_BASE_URL` env
  değişkenini kullanan basit bir wrapper).
- `/login` sayfası + first-admin-setup akışı.
- `/` (Project List) — API'den proje listesini çeker, boş durum ("İlk
  projenizi ekleyin") ve hata durumu (DB/API erişilemez) gösterir.
- `/projects/new` (Import Wizard) — çok adımlı form: path, domain,
  criticality, ignore rules; submit sonrası proje listesine yönlendirme.
- Oturum durumu (basit: cookie/localStorage tabanlı, MVP seviyesinde;
  gerçek güvenlik sertleştirmesi ileride).

Kapsam dışı:
- Scan Setup, Scan Progress, Finding List/Detail, Risk Dashboard, Report
  Center, Remediation ekranları (Sprint 2+; ilgili backend'leri henüz yok).

Kabul kriterleri:
1. `npm run build` hatasız tamamlanır (kullanıcı ortamında doğrulanacak).
2. Login olmadan Project List'e erişim `/login`'e yönlendirir.
3. Proje oluşturma formu, API'ye `POST /api/projects` isteği atar ve
   başarı/hata durumunu kullanıcıya gösterir.
4. Boş durum ve hata durumu ekranları v6.1 bölüm 9 ("Hata, Boş Durum ve
   Güven Mesajları") ile tutarlıdır.

Doğrulama:
- `npm run build` / `npm run lint` (kullanıcı ortamında).
- Manuel tarayıcı testi: login → import wizard → project list akışı.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

---

## Sonuç (2026-09-11)

Durum: **NOT_VERIFIED (yapısal olarak eksiksiz, ortam kısıtı nedeniyle
çalıştırılıp doğrulanamadı)** → completed olarak kapatıldı; kabul kriteri
1 zaten bu ortam kısıtını öngörmüştü.

### Oluşturulanlar
- `lib/auth.ts`: `getToken/setToken/clearToken` (localStorage tabanlı,
  MVP seviyesinde).
- `lib/api.ts`: fetch tabanlı API client — `getAuthStatus, firstAdminSetup,
  login, listProjects, createProject`; `NEXT_PUBLIC_API_BASE_URL` env
  değişkenini kullanır; ağ hatalarını da (`ok:false, status:0`) yakalar.
- `app/login/page.tsx`: `/api/auth/status`'a göre first-admin-setup veya
  login formunu gösterir; başarılı kurulum sonrası otomatik login dener.
- `app/page.tsx` (Project List): token yoksa `/login`'e yönlendirir; boş
  durum, hata durumu ve tablo görünümü (tech stack "İşleniyor..." /
  "Hazır") ayrı ele alınır.
- `app/projects/new/page.tsx` (Import Wizard): name/path/domain/criticality/
  ignoreRules formu; 401/403/400 durumlarını ayrı mesajlarla ele alır.

### Doğrulama sonuçları
| Kriter | Durum | Kanıt |
|---|---|---|
| 1. `npm run build` hatasız | ⚠️ NOT_VERIFIED | **Bu ortamda Node.js/npm kurulu değil** (bkz. QODR-0002 session kaydı, aynı kısıt); dosyalar elle, TypeScript/JSX sözdizimine özenle uyularak yazıldı, `React.*` tip referansları yerine `import type {...} from "react"` kullanılarak olası ambient-namespace belirsizliği önlendi |
| 2. Login olmadan yönlendirme | ✅ Yapısal olarak doğru (kod incelemesi) | `app/page.tsx`: `useEffect`'te `getToken()` yoksa `router.replace("/login")` |
| 3. Proje oluşturma formu API'ye istek atar | ✅ Yapısal olarak doğru | `createProject()` çağrısı + 400/401/403 dallanması |
| 4. Boş/hata durumu mesajları | ✅ Yapısal olarak doğru | "Henüz proje eklenmedi" + local-first güven notu; API'ye ulaşılamazsa ayrı mesaj |

### Açık risk / kullanıcının yapması gereken
`cd web && npm install && npm run build && npm run dev` çalıştırılıp:
- Gerçek derleme hatası olup olmadığının,
- Login → Import Wizard → Project List akışının tarayıcıda gerçekten
  çalıştığının

doğrulanması gerekiyor. Olası küçük TypeScript hataları (ör. tip
uyuşmazlığı) bu ortamda derleyici çalıştırılamadığı için gözden kaçmış
olabilir.

### Sprint 1 durumu
QODR-0009 ile Sprint 1'in planlanan 7 alt görevinin tamamı (0004, 0005,
0006, 0010, 0007, 0008, 0009) tamamlandı. v6.1 Sprint 1 Definition of
Done ("Admin/Reviewer/Viewer rol sınırları çalışır; proje import edilir")
backend tarafında test kanıtıyla, frontend tarafında yapısal
tamamlanmışlıkla karşılanmıştır.

### Sonraki görev
Kullanıcının Docker/Podman ve Node.js doğrulamalarını yapması, ardından
Sprint 2 (Analyzer Engine v1) planlaması.

### Güncelleme (2026-09-11, sonradan) — npm/Next.js build doğrulandı
`QODR-0022` kapsamında `podman compose build` gerçekten çalıştırıldı;
`web/Dockerfile` içinde `npm install` + `npm run build` (Next.js) **hatasız
tamamlandı** — TypeScript derleyicisi de dahil, elle yazılan `web/`
kodunda hiçbir hata bulunmadı. Kriter 1 ("npm run build hatasız
tamamlanır") artık **VERIFIED**. Container `200` ile yanıt veriyor;
tarayıcıda gerçek login→import wizard→project list akışının manuel
tıklanarak test edilmesi hâlâ kullanıcıya kalmış bir adımdır (bu ortamda
tarayıcı yok).
