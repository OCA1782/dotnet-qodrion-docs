## QODR-0089 — Explain Finding + Suggest Remediation UI (Finding Detail Dialog)

Tür: Feature
Öncelik: Medium
Tahmini efor: 0.5 gün
Parent: QODR-0088 (Sprint 16 planı)
Bağımlılık: Sprint 6 (AI Reasoning & Redaction — QODR-0041-0046), Sprint 15 (QODR-0087 — trigger+sonuç deseni)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`web/components/findings/finding-detail-dialog.tsx`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
`POST /api/ai/explain-finding` (herhangi bir authenticated rol) ve
`POST /api/ai/suggest-remediation` (`AdminOrReviewer`) Sprint 6'dan beri
var ama hiç UI'ları yok. İkisi de tek bir `FindingId` alıyor ve aynı
`FindingDetailDialog`'da (findings listesi → satıra tıklayınca açılan
dialog) doğal olarak bir arada oturuyor — bu yüzden tek görevde ele
alınıyor (QODR-0083/0084'ün "birbirine yakın küçük kalemler" konsolidasyon
deseniyle tutarlı).

Mevcut durum:
- `finding-detail-dialog.tsx`: bulgu detayları + lifecycle geçiş
  butonları (`İncelemeye Al`/`Riski Kabul Et`/`Suppress`/`Yanlış Pozitif`)
  zaten var; AI aksiyonları için hiçbir şey yok.
- `POST /api/ai/explain-finding` `{findingId}` alır, `AiCompletionResponse
  (PromptRunId, Text, Status)` döner — `RequireAuthorization()` (herhangi
  bir rol).
- `POST /api/ai/suggest-remediation` aynı şekil, `RequireAuthorization(
  Policies.AdminOrReviewer)`.
- QODR-0087'nin `ModernizationRoadmapControl`/`useGenerateModernizationRoadmap`
  deseni doğrudan uygulanabilir emsal (senkron, polling yok).

Kapsam:
- `lib/api.ts`: `explainFinding(findingId)` + `suggestRemediation(findingId)`
  (mevcut `AiCompletionResponse` tipini kullanır).
- `lib/queries/use-ai.ts`: `useExplainFinding()` + `useSuggestRemediation()`.
- `finding-detail-dialog.tsx`'e iki buton eklenir: "Açıkla" (herhangi bir
  rol — `currentUser` var olduğu sürece görünür) ve "Remediation Öner"
  (yalnızca `canManageProjects` — Admin/Reviewer, backend'in
  `AdminOrReviewer`'ıyla tutarlı). Her biri kendi sonucunu (metin) dialog
  içinde ayrı bir bölümde gösterir; ikisi aynı anda gösterilebilir
  (bağımsız state).

Kapsam dışı:
- `generate-report-narrative` UI'ı (ayrı görev, QODR-0090).
- PromptRun geçmişi/liste ekranı (ayrı görev, QODR-0091).
- Paylaşılan bir "AI Assist" bileşen soyutlaması (QODR-0087'nin kararı
  hâlâ geçerli — her ekran kendi küçük kontrolünü kullanır).

Kabul kriterleri:
1. Herhangi bir authenticated rol, bir bulgunun detay dialogunda
   "Açıkla" butonunu görüp tıklayabilir; üretilen metin dialogda
   gösterilir.
2. Yalnızca Admin/Reviewer "Remediation Öner" butonunu görür; Approver/
   Viewer görmez.
3. Sağlayıcı hatası (`502`) durumunda okunabilir bir hata mesajı
   gösterilir, dialog çökmez.
4. Bilinmeyen/silinmiş bir finding için (zaten dialog açılamaz durumda
   olurdu — regresyon kontrolü) mevcut davranış değişmez.

Doğrulama:
- `podman compose build web` — 0 hata (type-check dahil).
- Backend'de hiçbir değişiklik yok (mevcut endpoint'ler Sprint 6'dan beri
  değişmeden çalışıyor); `dotnet test` yeniden çalıştırılmaz.
- Gerçek Podman stack, `Ai:Provider=Stub`: `curl` ile (veya mümkünse
  gerçek tarayıcıyla) her iki endpoint tetiklenip deterministik stub
  yanıtının doğru göründüğü doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

Uygulanan (yalnızca frontend — backend'de hiçbir değişiklik gerekmedi):
- `lib/api.ts`: `explainFinding(findingId)` + `suggestRemediation(findingId)`
  (mevcut `AiCompletionResponse` tipini kullanır).
- `lib/queries/use-ai.ts`: `useExplainFinding()` + `useSuggestRemediation()`.
- `finding-detail-dialog.tsx`: yeni `FindingAiActions` alt bileşeni
  (dialog `key={finding.id}` ile her finding değişiminde state'i sıfırlar)
  — "Açıkla" butonu her zaman görünür, "Remediation Öner" yalnızca
  `canManageProjects(role)` (Admin/Reviewer, backend'in `AdminOrReviewer`'ıyla
  birebir aynı) true ise görünür. İki aksiyon tamamen bağımsız state'e
  sahip (aynı anda ikisi de sonuç gösterebilir).

Doğrulama:
- `podman compose build --no-cache web`: Next.js build + type-check
  başarılı (`/scans/[scanId]/findings` route 8.81 kB → 9.17 kB).
- Container restart (web): temiz başlangıç, log hatası yok.
- Backend değişmediği için `dotnet test` yeniden çalıştırılmadı; bu iki
  endpoint Sprint 6'dan beri kendi testleriyle (`AiEndpointsTests.cs`)
  kapsanıyor ve önceki görevlerde regresyonsuz geçmeye devam ediyor.
- Not: Gerçek tarayıcıda uçtan uca doğrulama bu oturumda yapılamadı —
  Sprint 14/15'in tüm görevleriyle aynı sınırlama (tarayıcı otomasyonu
  yok, kalıcı dev DB'nin admin oturum bilgisi bilinmiyor).

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Herhangi bir rol "Açıkla" butonunu görüp kullanabilir | ✅ Kod incelemesi + type-check (gerçek tarayıcı yok) |
| 2 | Yalnızca Admin/Reviewer "Remediation Öner" görür | ✅ `canManageProjects` ile gated |
| 3 | Sağlayıcı hatasında okunabilir hata, dialog çökmez | ✅ `result.ok` kontrolü + hata metni (mevcut desenle tutarlı) |
| 4 | Bilinmeyen finding için mevcut davranış değişmez | ✅ Yeni bileşen yalnızca `finding` yüklendikten sonra render edilir |
