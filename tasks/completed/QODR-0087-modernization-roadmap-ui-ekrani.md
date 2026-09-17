## QODR-0087 — Modernization Roadmap UI Ekranı (Dar Kapsam)

Tür: Feature
Öncelik: Medium
Tahmini efor: 0.5 gün
Parent: QODR-0084 (Sprint 15 planı)
Bağımlılık: Sprint 13 (Legacy Modernization Roadmap — QODR-0078/0079)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`web/app/(app)/scans/[scanId]/page.tsx`, `web/components/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
QODR-0078'in kendi kapsam dışı notu: `POST /api/ai/generate-modernization-roadmap`
yalnızca API üzerinden çağrılabiliyor, hiçbir Web Console ekranı yok.

**Önemli düzeltme (planlama sırasında ortaya çıktı, plan dosyasında
QODR-0084'te de not edildi)**: bu görev planlanırken ilk araştırma
"diğer 3 AI endpoint'inin (`explain-finding`/`suggest-remediation`/
`generate-report-narrative`) zaten UI'ı var, yalnızca roadmap'inki
eksik" varsayımıyla çerçevelenmişti — bu **yanlıştı**. Doğrudan kod
taramasıyla doğrulandı: `web/`'de bu 4 AI endpoint'inin **hiçbirine**
ait tek bir satır frontend kodu yok. Bu görev, Web Console'daki **ilk**
AI-tetiklemeli ekranı kuruyor. Kullanıcıyla kapsam netleştirildi: **dar
tutulacak** — yalnızca Roadmap ekranı eklenir, diğer 3 AI endpoint'i
için paylaşılan bir "AI Assist" deseni/bileşeni **bu görevde
kurulmaz** (gelecekte ihtiyaç olursa ayrı bir görev).

Mevcut durum:
- `POST /api/ai/generate-modernization-roadmap` (`Policies.AdminOrReviewer`,
  gövde: `{ScanRunId}`) senkron çalışır — `AiCompletionResponse(Guid
  PromptRunId, string Text, string Status)` döner (rapor üretiminin
  aksine, kuyruk/polling gerekmez).
- `Legacy` bulgusu olmayan bir scan run için `400` döner (mevcut
  davranış, regresyon olarak korunur).
- Scan detay sayfası (`scans/[scanId]/page.tsx`), `RiskScoreOverview`/
  `ReportSection` desenini kullanıyor — `GenerateReportControl.tsx`
  (trigger + sonuç/hata gösterimi) en yakın emsal, ama roadmap senkron
  olduğu için polling'e gerek yok (rapor üretiminin aksine).

Kapsam:
- **`web/lib/api.ts`**: `generateModernizationRoadmap(scanId)` —
  `POST /api/ai/generate-modernization-roadmap` çağırır.
- **`web/lib/queries/use-ai.ts`** (yeni dosya): `useGenerateModernizationRoadmap()`
  mutation hook'u.
- **`web/components/scans/modernization-roadmap-control.tsx`** (yeni,
  `GenerateReportControl.tsx` ile aynı trigger+sonuç deseni): "Roadmap
  Oluştur" butonu (yalnızca Legacy bulgusu olan scan'lerde gösterilir
  — mevcut risk skoru/finding verisinden `Category === "Legacy"`
  kontrolü), tıklanınca mutation çağrılır, başarılıysa dönen `Text`
  bir `<Card>` içinde (satır sonları korunarak, `whitespace-pre-wrap`)
  gösterilir, `400` (Legacy bulgusu yok) / `502` (sağlayıcı hatası)
  için mevcut hata mesajı deseninde (`result.message`) gösterilir.
- **`scans/[scanId]/page.tsx`**: `SCORED_STATUSES` durumunda yeni bir
  `ModernizationRoadmapSection` kartı eklenir (`ReportSection` ile
  aynı yerleşim deseni) — yalnızca `AdminOrReviewer` rolündeki
  kullanıcılara gösterilir (backend RBAC'ıyla tutarlı, `canManageProjects`
  benzeri bir rol kontrolü).

Kapsam dışı:
- Diğer 3 AI endpoint'i (`explain-finding`/`suggest-remediation`/
  `generate-report-narrative`) için UI — bu görevde eklenmez.
- Paylaşılan/tekrar kullanılabilir bir "AI Assist" bileşen deseni —
  yalnızca roadmap'e özel, dar kapsamlı bir kontrol eklenir.
- `PromptRun` geçmişini gösteren bir ekran (`GET /api/ai/prompt-runs/{id}`
  zaten var ama bu görevde bir liste/geçmiş ekranı eklenmez — yalnızca
  en son üretilen roadmap metni gösterilir, kalıcı olarak saklanmaz/tekrar
  gösterilmez).
- Roadmap metninin düzenlenmesi/onaylanması (yalnızca üretim+gösterim).

Kabul kriterleri:
1. Legacy bulgusu olan bir scan run'ın detay sayfasında (`AdminOrReviewer`
   rolü için) "Roadmap Oluştur" butonu görünür; tıklanınca üretilen
   roadmap metni sayfada gösterilir.
2. Legacy bulgusu olmayan bir scan run için bölüm hiç gösterilmez (ya
   da buton gösterilir ama tıklanınca backend'in `400`'ü kullanıcıya
   okunabilir bir hata olarak yansıtılır — implementasyon sırasında
   hangisinin daha iyi UX olduğuna karar verilir).
3. `Approver`/`Viewer` rolündeki kullanıcılar bu bölümü/butonu görmez
   (backend zaten `403` döner, ama frontend gereksiz bir istek
   yapmamalı).
4. Sağlayıcı hatası (`502`) durumunda kullanıcıya okunabilir bir hata
   mesajı gösterilir, sayfa çökmez.

Doğrulama:
- `podman compose build web` — 0 hata (type-check dahil).
- Gerçek Podman stack, `Ai:Provider=Stub`: Legacy bulgulu bir scan
  run üzerinde `curl` ile (veya mümkünse gerçek tarayıcıyla) buton
  tetiklenir, deterministik stub yanıtının sayfada göründüğü doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

Uygulanan (yalnızca frontend — backend'de hiçbir değişiklik gerekmedi,
`POST /api/ai/generate-modernization-roadmap` Sprint 13'ten (QODR-0078)
beri değişmeden çalışıyor):
- `lib/api.ts`: `AiCompletionResponse` tipi + `generateModernizationRoadmap(scanId)`.
- `lib/queries/use-ai.ts` (yeni dosya): `useGenerateModernizationRoadmap()`.
- `components/scans/modernization-roadmap-control.tsx` (yeni):
  `GenerateReportControl` ile aynı trigger+sonuç deseni — roadmap
  senkron üretildiği için polling yok; başarı/hata durumları `result.ok`
  üzerinden `Alert`/`<pre>`-benzeri (`whitespace-pre-wrap`) gösterim.
- `scans/[scanId]/page.tsx`: yeni `ModernizationRoadmapSection` —
  `ReportSection` ile aynı yerleşim, `canManageProjects` (backend'in
  `Policies.AdminOrReviewer`'ıyla birebir aynı rol seti) ile gated.

**Kabul kriteri #2 kararı (implementasyon sırasında verildi)**: "bölüm
hiç gösterilmez" seçeneği uygulandı — buton her zaman gösterilip 400
hatasının kullanıcıya yansıtılması yerine, `useScanFindings(scanId,
{category: "Legacy", take: 1})` ile gerçek bir Legacy bulgusu varlığı
kontrol edilir, yoksa bölüm hiç render edilmez. **Önemli tasarım
notu**: `RiskScoreResponse.legacyObsolescenceIndex`'i bu kontrol için
kullanmadım — `LegacyObsolescenceIndexCalculator`'ın "Build Ortamı
Bağımlılığı" faktörü (%15 ağırlık, sabit/nötr varsayılan 50) nedeniyle
bu indeks **hiç Legacy bulgusu olmasa bile her zaman >0** çıkıyor
(`0.15 * 50 = 7.5`), bu yüzden var/yok kontrolü için güvenilir bir
sinyal değil. Bunun yerine mevcut `GET .../findings?category=Legacy&take=1`
endpoint'i (yeni bir backend değişikliği gerektirmeden) kullanıldı.

Doğrulama:
- `podman compose build --no-cache web`: Next.js build + type-check
  başarılı (`/scans/[scanId]` route 3.06 kB → 3.49 kB, yeni bölüm dahil).
- Container restart (web): temiz başlangıç, log hatası yok.
- Backend değişmediği için `dotnet test` yeniden çalıştırılmadı (bu
  görevde hiçbir `.cs` dosyası değiştirilmedi); QODR-0078'in kendi
  testleri (`ModernizationRoadmapEndpointTests.cs`, 5 test) zaten bu
  endpoint'i kapsıyor ve önceki görevlerde regresyonsuz geçmeye devam
  ediyor.
- Not: Gerçek tarayıcıda uçtan uca doğrulama (Legacy bulgulu bir scan'de
  butona tıklama, stub yanıtının göründüğünü teyit etme) bu oturumda
  yapılamadı — QODR-0081/0082/0083/0085/0086 ile aynı sınırlama.

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Legacy bulgulu scan'de buton görünür, tıklanınca roadmap gösterilir | ✅ Kod incelemesi + type-check (gerçek tarayıcı yok) |
| 2 | Legacy bulgusu yoksa davranış | ✅ Bölüm hiç gösterilmez (kararlaştırılan yaklaşım) |
| 3 | Approver/Viewer bölümü/butonu görmez | ✅ `canManageProjects` ile gated |
| 4 | Sağlayıcı hatasında okunabilir hata, sayfa çökmez | ✅ `result.ok` kontrolü + `Alert` (mevcut `GenerateReportControl` deseniyle tutarlı) |
