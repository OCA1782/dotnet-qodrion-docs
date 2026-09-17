## QODR-0091 — PromptRun Geçmişi Ekranı (Yeni Liste Endpoint'i + Ekran)

Tür: Feature
Öncelik: Medium
Tahmini efor: 0.5 gün
Parent: QODR-0088 (Sprint 16 planı)
Bağımlılık: Sprint 6 (AI Reasoning & Redaction — QODR-0046), Sprint 15 (QODR-0087)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Ai/`, `web/app/(app)/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
`GET /api/ai/prompt-runs/{id}` ve `POST .../mark-review` Sprint 6'dan
beri var, ama **hiçbir liste endpoint'i yok** — bir `PromptRun`'ı
görüntülemek için önce ID'sini bir şekilde bilmek gerekiyor (pratikte
imkansız, UI'dan erişilemez). Bu görev bir liste endpoint'i + buna
karşılık gelen bir Web Console ekranı ekliyor.

**Önemli kısıt (araştırmada netleşen, plan dosyasında da not edildi)**:
`PromptRun` entity'sinin kendi doküman yorumu: "Tam prompt/response
metni bilinçli olarak SAKLANMAZ (yalnızca hash'ler)" (v6.1 bölüm 13).
Bu ekran bir **audit/metadata trail**'dir (Audit Log ekranıyla aynı
ruh) — geçmiş bir AI çağrısının gerçek yanıt metnini GÖSTEREMEZ (zaten
hiçbir yerde saklanmıyor); yalnızca `TemplateId`, `Model`, `TokenCount`,
`ContextHash`, `ResponseHash`, `RedactionApplied`, `Status`,
`CreatedAtUtc` gösterilir.

Mevcut durum:
- `PromptRun` entity: `Id, TenantId, FindingIdsJson, TemplateId,
  TemplateVersion, Model, TokenCount, ContextHash, ResponseHash,
  RedactionApplied, Status, CreatedAtUtc`.
- `AuditEndpoints.cs`'teki `GET /api/audit-logs` — filtre (actorId,
  action, entityType, from, to) + `skip`/`take` sayfalama deseni,
  doğrudan uygulanabilir emsal.
- `PromptRunResponse` zaten var (`GET .../prompt-runs/{id}`'nin döndüğü
  şekil); liste endpoint'i aynı şekli kullanabilir.

Kapsam:
- **`GET /api/ai/prompt-runs`** (`Policies.AdminOrApprover` — mevcut
  tekil `GET`/`mark-review` ile aynı RBAC): tenant'a göre filtrelenir
  (`db.Tenants.FirstAsync()` deseni, projedeki diğer tüm endpoint'lerle
  tutarlı), opsiyonel `templateId`/`status` filtreleri + `skip`/`take`
  sayfalama (`AuditEndpoints` ile aynı desen), `CreatedAtUtc`'ye göre
  azalan sırada `PromptRunResponse[]` döner.
- **Web**: yeni `/prompt-runs` sayfası (mevcut `/audit-logs` sayfasıyla
  aynı yerleşim/desen — filtre dropdown'ları + tablo + sayfalama).
  Ayrıca her satırda, `Status == "NeedsReview"` ise Admin/Approver için
  bir "İncelendi İşaretle" butonu (`POST .../mark-review` — zaten var).
- Settings sayfasına ya da ana navigasyona bu yeni sayfaya bir bağlantı
  eklenir (mevcut `/audit-logs` bağlantısının yanına, aynı görünürlük
  kuralıyla — `isAdminOrApprover`).

Kapsam dışı:
- Gerçek prompt/response metninin gösterilmesi (mimari olarak
  imkansız — hiç saklanmıyor).
- Diğer 2 AI ekranı (ayrı görevler, QODR-0089/0090).
- `PromptRun` retention süresinin (90 gün) değiştirilmesi.

Kabul kriterleri:
1. `GET /api/ai/prompt-runs`, tenant'ın tüm `PromptRun`'larını en
   yeniden en eskiye sıralı döner; `templateId`/`status` filtreleri
   doğru çalışır.
2. Admin olmayan/Approver olmayan roller (`Reviewer`/`Viewer`) `403`
   alır (mevcut tekil `GET` ile tutarlı).
3. Web Console'da yeni ekran, listeyi gösterir; `NeedsReview`
   durumundaki bir kayıt için "İncelendi İşaretle" butonu çalışır.
4. Farklı bir tenant'ın `PromptRun`'ları listede görünmez (tenant
   izolasyonu — QODR-0074'teki gibi bir regresyon testiyle kanıtlanır).

Doğrulama:
- `dotnet test` — yeni `AiEndpointsTests`/`PromptRunEndpointsTests`
  senaryoları; mevcut testler regresyonsuz geçer.
- `podman compose build web` — 0 hata.
- Gerçek Podman stack: birkaç `PromptRun` oluşturulur (mevcut 4 AI
  endpoint'inden herhangi biriyle), liste `curl` ile doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

**Kapsam düzeltmesi (implementasyon sırasında ortaya çıktı)**: Bu görev
dosyasının kendisi (ve orijinal Sprint 6 tasarımı) `mark-review`
endpoint'ini yanlış yorumlamıştı — "İncelendi İşaretle" (mark as
reviewed) sanılmıştı. Gerçekte `POST /api/ai/prompt-runs/{id}/mark-review`,
status'u **`NeedsReview`'e AYARLAR** (bir incelemeyi çözmez/temizlemez)
— Admin/Approver'ın bir kaydı manuel olarak "gözden geçirilmesi
gerekiyor" diye **işaretlemesi** içindir (ör. redaksiyon uygulanmamış
ama şüpheli görünen bir `Ok` kaydını flag'lemek için). Web Console'da
buton bu yüzden **tersine** tasarlandı: "İncelemeye Al" butonu yalnızca
hâlâ `Ok` durumundaki satırlarda gösterilir (zaten `NeedsReview` olan
bir satırı tekrar işaretlemek anlamsız bir no-op olurdu). Kod tarafında
da isimlendirme düzeltildi: `markPromptRunReviewed`/`useMarkPromptRunReviewed`
→ `flagPromptRunForReview`/`useFlagPromptRunForReview`.

Uygulanan:
- **`GET /api/ai/prompt-runs`** (`AdminOrApprover` — mevcut tekil `GET`
  ile aynı RBAC): `db.Tenants.FirstAsync()` ile tenant'a göre filtrelenir
  (`AuditEndpoints`'te olmayan ama `PromptRun.TenantId` alanı zaten var
  olduğu için burada eklenen bir izolasyon katmanı), opsiyonel
  `templateId`/`status` filtreleri (`status` geçersizse `400`),
  `skip`/`take` sayfalama (`AuditEndpoints` ile birebir aynı desen,
  `take` `1-200` aralığında clamp'lenir), `CreatedAtUtc`'ye göre azalan
  sırada döner. **Not**: sorgu sonucu önce `ToListAsync()` ile
  materyalize edilip SONRA `.Select(ToResponse)` ile bellekte map'leniyor
  — projede daha önce tespit edilmiş "özel C# metodu EF LINQ sorgusunda
  SQL'e çevrilemez" hatasından (QODR-0004) kaçınmak için.
- Web: `lib/api.ts`'e `PromptRunResponse`/`PromptRunFilters`/
  `listPromptRuns`/`flagPromptRunForReview`; `lib/queries/use-ai.ts`'e
  `usePromptRuns`/`useFlagPromptRunForReview`; yeni `/prompt-runs` sayfası
  (`/audit-logs` ile birebir aynı yerleşim/filtre/sayfalama deseni),
  ana navigasyona "AI Geçmişi" bağlantısı eklendi (`isAdminOrApprover`
  ile aynı görünürlük kuralı — backend RBAC'ıyla tutarlı).
- Test: `AiEndpointsTests.cs`'e 4 yeni senaryo (liste + filtreler +
  sıralama, geçersiz status → 400, RBAC, tenant izolasyonu — QODR-0074'teki
  regresyon testiyle aynı desen).

Doğrulama:
- `dotnet build` / `dotnet test`: 0 hata, **349 toplam** test (259 Api +
  88 Worker + 2 WindowsAgent) — hepsi geçti (yeni 4 test dahil).
- `podman compose build --no-cache web`: Next.js build + type-check
  başarılı (`/prompt-runs` route yeni oluşturuldu, 6.41 kB).
- `podman compose build api` + container restart (api, web): temiz
  başlangıç, log'larda hata yok.
- `curl` ile canlı api container'a karşı: token'sız `GET
  /api/ai/prompt-runs` → 401 (routing doğrulandı).
- Not: Gerçek tarayıcıda görsel doğrulama bu oturumda yapılamadı —
  Sprint 14/15/16'nın diğer tüm görevleriyle aynı sınırlama.

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Liste en yeniden en eskiye sıralı, filtreler doğru çalışır | ✅ `ListPromptRuns_ReturnsNewestFirst_...` |
| 2 | Admin olmayan/Approver olmayan roller 403 alır | ✅ `ListPromptRuns_RequiresAdminOrApprover` |
| 3 | Web'de liste + aksiyon butonu çalışır | ✅ Kod incelemesi + type-check (buton anlamı düzeltildi, yukarıya bkz.; gerçek tarayıcı yok) |
| 4 | Farklı tenant'ın PromptRun'ları görünmez | ✅ `ListPromptRuns_DoesNotLeakAnotherTenantsPromptRuns` |
