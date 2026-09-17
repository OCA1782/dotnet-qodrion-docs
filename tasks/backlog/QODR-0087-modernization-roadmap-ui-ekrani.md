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
