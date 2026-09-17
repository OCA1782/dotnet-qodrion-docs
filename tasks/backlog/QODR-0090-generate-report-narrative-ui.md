## QODR-0090 — Generate Report Narrative UI (Report Center)

Tür: Feature
Öncelik: Medium
Tahmini efor: 0.25 gün
Parent: QODR-0088 (Sprint 16 planı)
Bağımlılık: Sprint 4 (Report Center), Sprint 15 (QODR-0087 — trigger+sonuç deseni)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`web/app/(app)/scans/[scanId]/reports/page.tsx`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
`POST /api/ai/generate-report-narrative` (`AdminOrReviewer`, `{ScanRunId}`
alır) Sprint 6'dan beri var ama hiç UI'ı yok. Rapor Merkezi ekranına,
QODR-0087'nin roadmap kontrolüyle aynı desende bir kontrol eklenir.

Mevcut durum:
- `scans/[scanId]/reports/page.tsx`: mevcut raporların listesi + yeni
  rapor oluşturma formu (`GenerateReportControl`) var; narrative için
  hiçbir şey yok.
- `POST /api/ai/generate-report-narrative`, scan run'ın tüm bulgularını
  (kategori ayrımı yapmadan, `generate-modernization-roadmap`'in aksine)
  context olarak kullanır; hiç bulgu yoksa `400` döner.

Kapsam:
- `lib/api.ts`: `generateReportNarrative(scanId)` (mevcut
  `AiCompletionResponse` tipini kullanır).
- `lib/queries/use-ai.ts`: `useGenerateReportNarrative()`.
- `components/scans/report-narrative-control.tsx` (yeni,
  `ModernizationRoadmapControl` ile birebir aynı desen — buton + sonuç
  metni, senkron).
- `reports/page.tsx`'e, mevcut rapor listesi/oluşturma bölümünün
  yanına/üstüne eklenir (`AdminOrReviewer` — `canManageProjects` ile
  gated).

Kapsam dışı:
- Narrative'in gerçek bir rapora enjekte edilmesi (roadmap'in aksine —
  QODR-0079'un yaptığı gibi bir enjeksiyon mekanizması bu görevde
  kurulmaz; yalnızca bağımsız üretim+gösterim).
- Diğer 2 AI ekranı (ayrı görevler, QODR-0089/0091).

Kabul kriterleri:
1. Bulgusu olan bir scan run için Admin/Reviewer "Narrative Oluştur"
   butonunu görüp tıklayabilir; üretilen metin sayfada gösterilir.
2. Approver/Viewer butonu görmez.
3. Hiç bulgusu olmayan bir scan run için (nadiren mümkün — regresyon
   testi) backend'in `400`'ü okunabilir bir hata olarak gösterilir.
4. Sağlayıcı hatasında (`502`) okunabilir hata, sayfa çökmez.

Doğrulama:
- `podman compose build web` — 0 hata.
- Backend'de değişiklik yok; `dotnet test` yeniden çalıştırılmaz.
- Gerçek Podman stack, `Ai:Provider=Stub`: `curl` ile smoke-test.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
