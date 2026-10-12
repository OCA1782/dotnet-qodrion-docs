## QODR-0148 — PromptRun NeedsReview Durumunun Çözümlenebilir Hale Getirilmesi

Tür: Bug fix / Feature
Öncelik: Medium
Kaynak: AI Geçmişi (Prompt Runs) listesine paging/sorting/filtering
eklenirken fark edilen bir mimari eksiklik — kullanıcının "AI Geçmişi
list needs paging/sorting/filtering" isteği üzerine çalışılırken
keşfedildi.

Repository: `C:/PROJECTS/dotnet-qodrion` (backend + frontend)

### Sorun

`PromptRunStatus` enum'ı yalnızca `Ok`/`NeedsReview` değerlerine
sahipti. Bir `PromptRun` kaydı `NeedsReview`'e düştüğünde (AI
yanıtının grounding/validation kontrolünden geçemediği durumlar), bu
durumu kapatacak/çözümleyecek hiçbir aksiyon yoktu — `NeedsReview` tek
yönlü, terminal olmayan ama aynı zamanda hiçbir yere ilerlemeyen bir
bayraktı. AI Geçmişi ekranında bu kayıtlar kalıcı olarak "incelenmesi
gerekiyor" görünümünde kalıyordu.

### Çözüm

- `Data/Entities/PromptRunStatus.cs` — üçüncü bir değer: `Reviewed`
  (terminal durum, yalnızca bir Admin/Approver'ın NeedsReview kaydını
  incelemiş olarak kapatmasıyla set edilir).
- `Data/Entities/PromptRun.cs` — `ReviewedByUserId`, `ReviewedAtUtc`,
  `ReviewNote` alanları (NeedsReview → Reviewed geçişinin denetim
  izi, yalnızca bu geçişte set edilir).
- Migration `AddPromptRunReviewFields` (`20261011192622`).
- `Ai/AiEndpoints.cs` — `POST
  /api/ai/prompt-runs/{id}/resolve-review` (Admin/Approver-only):
  yalnızca `NeedsReview` durumundaki bir kayıttan geçerli, isteğe
  bağlı bir not alıp `Reviewed`'e geçiriyor.
- `lib/api.ts` — `resolveReview()` client fonksiyonu.
- `app/(app)/prompt-runs/page.tsx` — NeedsReview satırlarında inline
  bir "İncelemeyi Tamamla" formu (opsiyonel not alanı), daha önce
  dead-end olan durumu artık çözümlenebilir hale getiriyor.
- `tests/Qodrion.Api.Tests/AiResponseValidatorTests.cs` ve
  `PromptTemplateRegistryTests.cs` — `AiContext`'in yeni pozisyonel
  `LifecycleStatus` argümanına uyarlandı (bkz. QODR-0149/0150, aynı
  oturumda paralel ilerleyen bir değişiklik).

### Doğrulama

- `dotnet test` → ilgili testler yeşil.
- Canlı tarayıcı testi: bir NeedsReview kaydı üzerinde "İncelemeyi
  Tamamla" formu dolduruldu, kayıt `Reviewed` durumuna geçti ve
  listede artık aksiyon gerektirmeyen bir durum olarak görünüyor.

### Sonuç

Tamamlandı. `NeedsReview`, artık çözümlenebilir (terminal `Reviewed`
durumuna geçebilen), denetim izi bırakan bir durum.

Git izinleri: Değişiklik yapıldı; commit `dotnet-qodrion@c3d4c1c`
içinde (QODR-0151/QODR-0152 ile birlikte, paylaşılan EF migration
snapshot dosyası nedeniyle aynı commit'te).
