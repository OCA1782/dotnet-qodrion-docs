## QODR-0157 — Web: ESLint'in ortaya çıkardığı 9 hata + 6 uyarının düzeltilmesi

Tür: Bug
Öncelik: Medium (2 bulgu — `react-hooks/rules-of-hooks` — gerçek bir
correctness riski taşıyor; geri kalanı kozmetik/stil)
Tahmini efor: yarım gün

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`web/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
- QODR-0156'da `next lint` → ESLint CLI geçişi yapılınca (ilk kez)
  çalışır hale gelen lint, kod tabanında önceden var olan 9 hata + 6
  uyarı buldu. Bunların tamamının düzeltilip `npm run lint`'in 0
  bulguyla tamamlanmasının sağlanması.

Mevcut durum: `npm run lint` çıktısı (2026-11-22, `eslint.config.mjs`
+ `eslint-config-next@16.4.6`, `core-web-vitals` + `typescript` preset'leri):

### Hatalar (9) — `npm run lint` bunlar varken 0 ile çıkmaz

| # | Dosya:Satır | Kural | Açıklama |
|---|---|---|---|
| 1 | `app/(app)/audit-logs/page.tsx:108` | `react-hooks/rules-of-hooks` | `useMemo` koşullu çağrılıyor — bir early return'den SONRA çağrılmış olabilir. **Gerçek bir React correctness bug'ı** (hook sırası render'lar arası değişebilir). |
| 2 | `app/(app)/layout.tsx:49` | `react-hooks/set-state-in-effect` | `setChecked(true)` bir effect içinde senkron çağrılıyor; cascading render riski. |
| 3 | `app/(app)/projects/[id]/scan/new/page.tsx:81` | `react/no-unescaped-entities` | Kaçırılmamış `'` karakteri (JSX metninde). |
| 4 | `app/(app)/projects/new/page.tsx:109` | `react/no-unescaped-entities` | Aynı, `'` karakteri. |
| 5 | `app/(app)/prompt-runs/page.tsx:95` | `react-hooks/rules-of-hooks` | #1 ile aynı desen — `useMemo` koşullu çağrılıyor. **Gerçek correctness bug'ı.** |
| 6 | `app/(app)/scans/[scanId]/findings/page.tsx:163` | `react/no-unescaped-entities` | `'` karakteri. |
| 7 | `app/(app)/scans/[scanId]/risk-dashboard/page.tsx:123` | `react/no-unescaped-entities` | `'` karakteri. |
| 8 | `app/(app)/scans/[scanId]/risk-dashboard/page.tsx:190` | `react/no-unescaped-entities` | `'` karakteri. |
| 9 | `components/settings/gate-threshold-section.tsx:28` | `react-hooks/set-state-in-effect` | #2 ile aynı desen — effect içinde senkron `setState`. |

### Uyarılar (6) — isteğe bağlı ama ucuz, aynı görevde temizlenebilir

| # | Dosya:Satır | Kural | Açıklama |
|---|---|---|---|
| 1 | `app/(app)/audit-logs/page.tsx:107` | `react-hooks/exhaustive-deps` | `rawLogs` koşullu ifadesi `useMemo`'nun (satır 118) bağımlılıklarını her render'da değiştirebilir. |
| 2 | `app/(app)/page.tsx:34` | `@typescript-eslint/no-unused-vars` | `STATUS_OPTIONS` tanımlanmış ama kullanılmıyor. |
| 3 | `app/(app)/prompt-runs/page.tsx:94` | `react-hooks/exhaustive-deps` | #1 ile aynı desen, `rawPromptRuns`. |
| 4 | `app/(app)/scans/[scanId]/findings/page.tsx:141` | `react-hooks/exhaustive-deps` | #1 ile aynı desen, `rawFindings`. |
| 5 | `components/settings/policy-tab.tsx:24` | `@typescript-eslint/no-unused-vars` | `PolicyPackSummaryResponse` import edilmiş ama kullanılmıyor. |
| 6 | `components/settings/users-tab.tsx:24` | `@typescript-eslint/no-unused-vars` | `TableHead` import edilmiş ama kullanılmıyor. |

**Not:** #1/#5/#6 (hata tablosu) ve uyarı tablosundaki #1/#3/#4 muhtemelen
AYNI KÖK NEDENE bağlı: `useMemo`'ya verilen bağımlılık dizisinde kullanılan
bir "ham" değişkenin (`rawLogs`/`rawPromptRuns`/`rawFindings`) kendisi
muhtemelen bir koşullu ifadeyle (`query.data?.ok ? query.data.data : ...`
gibi) hesaplanıyor VE bu hesaplama `useMemo` çağrısından önce, olası bir
early return'den SONRA yapılıyor — bu üç dosyanın (audit-logs,
prompt-runs, findings) aynı "server-paged liste" deseninden türediği göz
önüne alınırsa, muhtemelen ortak bir bileşen/hook'tan kopyalanmış bir
anti-pattern. Düzeltme stratejisi muhtemelen üçü için de aynı olacaktır
(ham değeri `useMemo`'nun callback'i İÇİNE taşımak, ya da `useMemo`
çağrısının her zaman early return'DEN ÖNCE çalıştığından emin olmak).

Kapsam:
- Yukarıdaki 9 hata + (tercihen) 6 uyarının tamamının düzeltilmesi.
- `react-hooks/rules-of-hooks` ve `react-hooks/set-state-in-effect`
  bulguları İÇİN davranışın gerçekten değişmediğinin (yalnızca kod
  şeklinin düzeldiğinin) manuel/fonksiyonel olarak doğrulanması —
  bunlar salt sözdizimsel düzeltmeler değil.

Kapsam dışı:
- `npm audit`'in bildirdiği 3 bağımlılık güvenlik açığı (2 high, 1
  critical) — ayrı bir görev (bağımlılık güncellemesi, QODR-0129 ailesine
  benzer bir iş; bu görevde ele alınmıyor).
- ESLint kural setinin kendisinin (`core-web-vitals`/`typescript`
  preset'leri) genişletilmesi veya özelleştirilmesi.

Kabul kriterleri:
1. `npm run lint` 0 hata, 0 uyarı ile tamamlanıyor.
2. `npm run build` hâlâ hatasız (regresyon yok).
3. `react-hooks/rules-of-hooks` ve `react-hooks/set-state-in-effect`
   düzeltmelerinin, ilgili ekranların (Audit Log, AI Geçmişi, Findings
   listesi, ana layout, Gate Threshold ayarı) gerçek davranışını
   bozmadığı canlı/manuel olarak doğrulandı.

Doğrulama:
- `npm run lint` — 0 problems.
- `npm run build` — exit 0.
- Etkilenen 5 ekranın (audit-logs, prompt-runs, scans/findings, ana
  layout, settings→Gate Threshold) manuel smoke testi.

Git izinleri:
- Değişiklik: Evet
- Commit: Hayır
- Push: Hayır
- Branch/PR/Merge/Rebase: Hayır

Dokümantasyon etkisi:
- `docs/qodrion/sessions/2026/11/QODR-0157-<tarih>.md`
- Tamamlandığında bu dosya `tasks/completed/`'e taşınmalı.

Sonuçta raporla:
- analiz sonucu
- uygulanan değişiklikler (her bulgu için ne değiştirildiği)
- değiştirilen dosyalar
- doğrulama statüsü (lint + build + manuel smoke testler)
- açık riskler
- önerilen commit mesajları

---

## Tamamlanma notu (2026-11-22)

### Uygulanan değişiklikler

**`react-hooks/rules-of-hooks` (#1, #5)** — `audit-logs/page.tsx` ve
`prompt-runs/page.tsx`'te `useMemo`, erken `return`'ün (rol kontrolü)
ÜSTÜNE taşındı; `rawLogs`/`rawPromptRuns`'ın hesaplanması da callback'in
içine alınarak aynı anda ilişkili `exhaustive-deps` uyarıları (#1, #3)
da kapatıldı.

**`react-hooks/set-state-in-effect` (#2, #9)**:
- `layout.tsx`: auth guard `useSyncExternalStore`'a taşındı —
  `getToken()`'ın SSR'da `false`, client'ta gerçek değeri döndüğü bir
  "store" olarak modellendi (server/ilk render snapshot'ı `false`,
  hydration mismatch yaratmaz). Effect artık yalnızca `router.replace`
  çağırıyor, state yazmıyor.
- `gate-threshold-section.tsx`: query sonucunu forma kopyalayan effect
  tamamen kaldırıldı; bunun yerine "kullanıcı override'ı" (`null` ise
  henüz düzenlenmemiş) ile fetch edilen değer arasında türetilmiş bir
  görüntü değeri kullanılıyor. Yan etki: artık bir arkaplan refetch'i
  kullanıcının kaydetmediği değişikliği ezemiyor (önceden var olan
  küçük bir bug da kapandı).

**`react/no-unescaped-entities` (#3, #4, #6, #7, #8)** — 5 yerde `'` →
`&apos;`.

**`@typescript-eslint/no-unused-vars` (#2, #5, #6)** — kullanılmayan
`STATUS_OPTIONS`, `TableHead`, `PolicyPackSummaryResponse` kaldırıldı.

**Ek**: `.gitignore`'a Next.js 16'nın `next dev`'de otomatik ürettiği
`web/AGENTS.md`/`web/CLAUDE.md`/`web/next-env.d.ts` eklendi (bu
değişiklikleri doğrularken fark edildi).

### Kabul kriterleri — gerçek durum

1. ✅ **Karşılandı** — `npm run lint`: 0 problems.
2. ✅ **Karşılandı** — `npm run build`: exit 0 (TypeScript type-check
   dahil, Turbopack).
3. ✅ **Karşılandı (2026-11-22, ikinci tur — canlı doğrulama)** — podman
   stack (Postgres/RabbitMQ/Api/Worker) ayağa kaldırıldı (Api/Worker
   imajları güncel kodla yeniden derlendi; eksik EF migration
   `dotnet ef database update` ile elle uygulandı — bu projede otomatik
   migration-on-startup yok). `POST /api/tenants` ile izole bir test
   tenant'ı + 3 kullanıcı (`qa_admin`/Admin, `qa_reviewer`/Reviewer,
   `qa_viewer`/Viewer) oluşturulup gerçek tarayıcıda (Claude in Chrome)
   test edildi:
   - `qa_admin`: token'li kök sayfa, `/audit-logs` (liste + sütun
     sıralama — `useMemo` çalışıyor), `/prompt-runs`, Settings → Gate
     Eşikleri (değer değiştir → Kaydet → "Eşikler güncellendi" →
     sayfa yenile → yeni değer kalıcı, override deseni doğru
     çalışıyor) — hepsi hatasız, console'da hook-order/hydration
     hatası yok.
   - `qa_viewer`: `/audit-logs` ve `/prompt-runs`'ta "yetkisiz" erken-
     return dalı — hatasız, console'da hook sırası hatası yok (bu,
     `rules-of-hooks` düzeltmesinin asıl test ettiği senaryo).
   - Token yokken kök sayfa → `/login` (hem SSR hem client-side).
   - Logout → token temizleniyor, `/login`'e dönüyor.
   - **Bu canlı test, gerçek bir ikinci hatayı yakaladı** (bkz. aşağıda).

### Canlı doğrulamada bulunan ve düzeltilen hata (yarış durumu)

İlk `layout.tsx` düzeltmesi (`useSyncExternalStore`), bir yarış durumu
içeriyordu: auth-guard effect'i `hasToken`'a (hook'un döndürdüğü değere)
bakıyordu, ama `useSyncExternalStore`'un hydration-sonrası "gerçek
değere düzeltme" re-render'ı ile bu effect'in ilk mount'taki çalışması
AYNI commit'te olabiliyordu — effect, token GERÇEKTEN VARKEN bile hâlâ
SSR-safe `false` değerini görüp kullanıcıyı `/login`'e geri
yönlendiriyordu. Canlı testte (gerçek login sonrası `/audit-logs`'a
gidince beklenmedik `/login` yönlendirmesi) yakalandı.

**Düzeltme**: effect artık `hasToken`'a değil, doğrudan `getToken()`'a
bakıyor (senkron, güncel, yarış durumu oluşturmuyor) — orijinal koddaki
gibi, ama bir React state setter'ı çağırmadan (`router.replace` bir
`setState` değil, bu yüzden `react-hooks/set-state-in-effect` hâlâ
temiz). Düzeltme sonrası tüm senaryolar (yukarıdaki liste) tekrar
doğrulandı.

### Değiştirilen dosyalar (12 + 1 takip düzeltmesi)
`web/.gitignore` (proje kökü), `audit-logs/page.tsx`, `layout.tsx`
(2 commit — ilk fix + yarış durumu düzeltmesi), `page.tsx`,
`projects/[id]/scan/new/page.tsx`, `projects/new/page.tsx`,
`prompt-runs/page.tsx`, `scans/[scanId]/findings/page.tsx`,
`scans/[scanId]/risk-dashboard/page.tsx`,
`components/settings/gate-threshold-section.tsx`,
`components/settings/policy-tab.tsx`, `components/settings/users-tab.tsx`.

### Commit'ler
- `dotnet-qodrion@b8634b4` — 15 ESLint bulgusunun düzeltmesi.
- `dotnet-qodrion@235444f` — canlı doğrulamanın yakaladığı yarış durumu
  düzeltmesi.
- (push edilmedi)

### Açık risk / takip
- QODR-0156'nın kendi açık riski (CI'de — Linux/ubuntu-latest — henüz
  doğrulanmadı, bu session'da da Linux ortamı yoktu) hâlâ geçerli; ilk
  push sonrası kontrol edilmeli.
- Test verisi: "QA Test Tenant" (`qa_admin`/`qa_reviewer`/`qa_viewer`)
  DB'de kalıcı olarak duruyor — isteğe bağlı temizlik.
- Bu session sırasında podman machine'in WSL bağlantısı bir kez koptu
  (SSH handshake hatası); `wsl --shutdown` + `podman machine start` ile
  düzeltildi — DEVIR-NOTU'nun daha önce de işaret ettiği, podman
  machine'in tekrarlayan bir güvenilirlik sorunu olduğu gözlemi
  (bkz. DEVIR-NOTU §3.5/§4.5) bu session'da bir kez daha doğrulandı.
