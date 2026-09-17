## QODR-0086 — PolicyPack Rule-Level Diff (Change Request + Import Preview)

Tür: Feature
Öncelik: Medium
Tahmini efor: 1 gün
Parent: QODR-0084 (Sprint 15 planı)
Bağımlılık: Sprint 12 (Custom Policy Governance — QODR-0074/0075/0076)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/PolicyLite/`, `web/components/settings/policy-tab.tsx`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
QODR-0075 ve QODR-0076'nın ikisinin de ayrı ayrı ertelediği "görsel
diff" kalemi. Araştırmadan netleşen (varsayılandan daha ciddi) gerçek
durum: bugün `PolicyChangeRequestResponse` yalnızca `Type`+`TargetId`
(ham bir GUID/rule-id string)+`Status` döner — **önerilen değişikliğin
kendisi (`ProposedChangeJson`) API'de hiçbir zaman açığa çıkmaz**.
Reviewer/Approver, bir `RuleToggle` önerisinin kuralı enable mi disable
mi edeceğini, ya da bir `PackActivation` önerisinin hangi pack'e
(hangi isim/versiyon) geçileceğini **göremiyor** — yalnızca bir GUID
görüyor. Bu görev hem bu temel görünürlük boşluğunu kapatıyor hem de
istenen kural-seviyesi diff'i (`PackActivation` önerileri ve YAML
import önizlemesi için) ekliyor.

Mevcut durum:
- `PolicyChangeRequest.ProposedChangeJson` DB'de saklanıyor
  (`RuleToggleChange(bool IsEnabled, string? Reason)` veya
  `{PolicyPackId}` şekli) ama hiçbir endpoint bunu deserialize edip
  response'a koymuyor.
- `GET /api/policies/packs` yalnızca özet döner (`Id, Name, Version,
  IsActive, CreatedAtUtc`) — rule listesi yok.
- `GET /api/policies/packs/{id}/export` bir pack'in kurallarını YAML
  metni olarak döner (round-trip için), ama yapılandırılmış (JSON)
  rule listesi olarak dönmez.
- `web/components/settings/policy-tab.tsx`'teki `ChangeRequestRow`,
  yalnızca `request.targetId`'yi `font-mono text-xs` ham metin olarak
  gösteriyor.

Kapsam:
- **`PolicyChangeRequestResponse`'a alan ekleme**: `RuleToggle` için
  `ProposedIsEnabled: bool?` + `RuleTitle: string?` (aktif pack'ten
  `TargetId`/RuleId ile çözülür); `PackActivation` için
  `TargetPackName: string?`/`TargetPackVersion: string?` (o pack'ten
  çözülür, silinmiş/bulunamayan bir pack için `null`).
- **`GET /api/policies/packs/{id}/diff`** (mevcut `GET .../packs` ile
  aynı RBAC — Admin-only): hedef pack'in kurallarını, tenant'ın aktif
  pack'inin kurallarıyla karşılaştırıp bir `PolicyRuleDiffEntry(string
  RuleId, string ChangeType, string? CurrentSeverity, string?
  ProposedSeverity, bool? CurrentEnabled, bool? ProposedEnabled,
  string Title)` listesi döner. `ChangeType` ∈ `Added` (yalnızca
  hedefte var), `Removed` (yalnızca aktifte var), `Changed` (her
  ikisinde de var ama severity/enabled farklı), `Unchanged`.
- **`POST /api/policies/packs/preview-diff`** (Admin-only, YAML gövdesi
  alır): mevcut `PolicyPackYamlSerializer.Parse` ile parse eder (parse
  hatası → `400`, mevcut import endpoint'iyle aynı hata deseni),
  **hiçbir şey persist etmez**, parse edilen kuralları tenant'ın aktif
  pack'iyle karşılaştırıp yukarıdakiyle aynı `PolicyRuleDiffEntry`
  listesini döner — YAML import öncesi önizleme için.
- **Ortak diff hesaplama yardımcı metodu** (`PolicyEndpoints.cs`
  içinde private static, iki yeni endpoint tarafından paylaşılır —
  kod tekrarı yok).
- **Web**: `ChangeRequestRow`, artık `RuleToggle` için "Kural: {title}
  — {currentState} → {proposedState}" biçiminde okunabilir bir özet
  gösterir; `PackActivation` için hedef pack adı/versiyonu + yeni bir
  `PolicyRuleDiffTable` bileşeni (Added=yeşil/Removed=kırmızı/
  Changed=sarı/Unchanged=nötr satırlar) ile kural-seviyesi diff'i
  inline gösterir (`GET .../packs/{id}/diff` çağrılarak).
- **Web**: `PackManagementSection`'daki YAML import formuna, "İçe
  Aktar"a basmadan önce bir "Önizle" adımı eklenir — `preview-diff`
  çağrılır, aynı `PolicyRuleDiffTable` bileşeniyle sonuç gösterilir.

Kapsam dışı:
- Ham YAML metninin satır-satır (line-level) diff'i / syntax
  highlighting / Monaco editör — yalnızca yapılandırılmış kural-seviyesi
  diff (QODR-0076'nın "gelişmiş kod editörü kapsam dışı" kararıyla
  tutarlı).
- `RuleToggle` önerileri için diff endpoint'i kullanma — bu görevde
  yalnızca `PolicyChangeRequestResponse`'a eklenen alanlarla (basit
  before/after) çözülür, tam diff tablosuna gerek yok (tek kural
  değişiyor zaten).
- Pack silme UI'ı (QODR-0074'ün kendi kapsam dışı kararı, ayrı kalır).

Kabul kriterleri:
1. `GET /api/policies/packs/{id}/diff`, aktif pack ile hedef pack
   arasındaki eklenen/kaldırılan/değişen/değişmeyen kuralları doğru
   sınıflandırır (4 kural setiyle fixture testi: 1 added, 1 removed,
   1 severity-changed, 1 unchanged).
2. `POST /api/policies/packs/preview-diff`, geçerli bir YAML için aynı
   diff şeklini üretir, **hiçbir `PolicyPack`/`PolicyRule` satırı
   oluşturmaz** (regresyon: DB'de yeni kayıt olmadığı doğrulanır);
   geçersiz YAML için `400`.
3. `PolicyChangeRequestResponse`, `RuleToggle` önerileri için
   `ProposedIsEnabled`+`RuleTitle`, `PackActivation` önerileri için
   `TargetPackName`+`TargetPackVersion` döner.
4. Web Console'da bir `RuleToggle` önerisi artık ham GUID değil,
   okunabilir bir "kural X: enable→disable" özeti gösterir.
5. Web Console'da bir `PackActivation` önerisi, hedef pack adı +
   kural-seviyesi diff tablosunu inline gösterir.
6. Admin olmayan roller yeni endpoint'lerde `403`/mevcut RBAC'la
   tutarlı davranış alır.

Doğrulama:
- `dotnet test` — `PolicyEndpointsTests.cs`'e yeni senaryolar (diff
  sınıflandırması, preview-diff'in persist etmediğinin doğrulanması);
  mevcut testler regresyonsuz geçer.
- `podman compose build web` — 0 hata.
- Gerçek Podman stack: `curl` ile bir pack import edilir, aktif pack'e
  karşı diff'i çekilir, sonuçlar doğrulanır; Web Console'da (mümkünse
  gerçek tarayıcı, değilse en azından build/type-check doğrulaması)
  görsel kontrol yapılır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

Uygulanan:
- `PolicyLite/Dtos.cs`: `PolicyChangeRequestResponse`'a `ProposedIsEnabled`/
  `RuleTitle` (RuleToggle) ve `TargetPackName`/`TargetPackVersion`
  (PackActivation) eklendi; yeni `PolicyRuleDiffEntry(RuleId, ChangeType,
  Title, CurrentSeverity, ProposedSeverity, CurrentEnabled, ProposedEnabled)`.
- `PolicyEndpoints.cs`:
  - `GET /api/policies/packs/{id}/diff` (`AdminOrReviewerOrApprover` —
    mevcut `GET .../packs` ile aynı, görev dosyasındaki "Admin-only"
    notu düzeltildi: gerçek precedent `AdminOrReviewerOrApprover`).
    Hedef pack'in kurallarını tenant'ın aktif pack'iyle karşılaştırır.
  - `POST /api/policies/packs/preview-diff` (`AdminOnly` — import
    akışıyla tutarlı): YAML gövdesini `PolicyPackYamlSerializer.Parse`
    ile ayrıştırır, **hiçbir şey persist etmeden** aynı diff şeklini
    döner; parse hatası → `400`.
  - Ortak `RuleSnapshot`/`ToSnapshots`/`ComputeDiff` yardımcıları
    (private static) — hem DB'deki bir pack'i hem henüz persist
    edilmemiş bir YAML önizlemesini normalize edip tek bir diff
    algoritmasından geçirir.
  - `ToChangeRequestResponsesAsync` (yeni, eski `ToChangeRequestResponse`'ın
    yerine): tüm change-request'leri tek bir aktif-pack sorgusu + tek bir
    toplu hedef-pack sorgusuyla (N+1'den kaçınarak) zenginleştirilmiş
    response'a çevirir. 4 çağrı yeri (create/list/approve/reject)
    güncellendi.
- Web: `lib/api.ts`'e `PolicyRuleDiffEntry` tipi + `getPolicyPackDiff`/
  `previewPolicyPackDiff`; `lib/queries/use-policy.ts`'e
  `usePolicyPackDiff`/`usePreviewPolicyPackDiff`; yeni paylaşılan
  `components/settings/policy-rule-diff-table.tsx` (Added=yeşil/
  Removed=kırmızı/Changed=sarı/Unchanged=nötr satırlar).
- `policy-tab.tsx`: `ChangeRequestRow` artık `RuleToggle` için okunabilir
  bir "kural — enable/disable öneriliyor" özeti, `PackActivation` için
  hedef pack adı/versiyonu + aç/kapa "Diff'i Göster" bağlantılı inline
  diff tablosu gösteriyor. `PackManagementSection`'ın import formuna,
  "İçe Aktar"tan önce bir "Önizle" butonu eklendi (aktif pack'e karşı
  diff'i gösterir, hiçbir şey persist etmez).
- Test: `PolicyChangeRequestTests.cs`'e 6 yeni senaryo (proposed alanlarının
  doğru döndüğü, diff sınıflandırması — 1 Added/1 Removed/1 Changed/1
  Unchanged, preview-diff'in persist etmediği, geçersiz YAML → 400,
  Reviewer için preview-diff → 403); mevcut testler regresyonsuz geçti.

Doğrulama:
- `dotnet build` / `dotnet test`: 0 hata, **345 toplam** test (255 Api +
  88 Worker + 2 WindowsAgent) — hepsi geçti (yeni 6 test dahil).
- `podman compose build --no-cache web`: Next.js build + type-check
  başarılı (`/settings` route 11.1 kB → 12 kB, yeni diff tablosu dahil).
- `podman compose build api` + container restart (api, web): temiz
  başlangıç, log'larda hata yok.
- `curl` ile canlı api container'a karşı: token'sız `GET .../diff` ve
  `POST .../preview-diff` → 401 (routing'in doğru mount edildiği
  doğrulandı).
- Not: Gerçek tarayıcıda görsel doğrulama (Diff'i Göster butonuna
  tıklama, Önizle akışının UI'da gerçekten göründüğünü teyit etme) bu
  oturumda yapılamadı — QODR-0081/0082/0083/0085 ile aynı sınırlama
  (tarayıcı otomasyonu yok, kalıcı dev DB'nin admin oturum bilgisi
  bilinmiyor). Backend davranışı `curl`+otomatik testlerle, frontend
  derlemesi/type-check'i gerçek Next.js build'iyle doğrulandı.

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | `GET .../diff` Added/Removed/Changed/Unchanged doğru sınıflandırır | ✅ `GetPackDiff_ClassifiesAddedRemovedChangedAndUnchangedRules` |
| 2 | `preview-diff` aynı şekli üretir, persist etmez; geçersiz YAML → 400 | ✅ `PreviewDiff_ReturnsSameDiffShape_WithoutPersistingAnything` + `PreviewDiff_WithInvalidYaml_ReturnsBadRequest` |
| 3 | `PolicyChangeRequestResponse` yeni alanları doğru döner | ✅ `ProposeRuleToggle_...` + `ProposePackActivation_...` |
| 4 | Web'de RuleToggle önerisi okunabilir özet gösterir | ✅ `ChangeRequestRow` (kod incelemesi + type-check; gerçek tarayıcı yok) |
| 5 | Web'de PackActivation önerisi hedef pack adı + diff tablosu gösterir | ✅ `ChangeRequestRow` + `PolicyRuleDiffTable` (kod incelemesi + type-check; gerçek tarayıcı yok) |
| 6 | Admin olmayan roller RBAC'a uygun davranış alır | ✅ `PreviewDiff_ReviewerRole_ReturnsForbidden` |
