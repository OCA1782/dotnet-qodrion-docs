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
