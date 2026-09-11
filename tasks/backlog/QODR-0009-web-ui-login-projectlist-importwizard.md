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
