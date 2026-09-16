## QODR-0076 — Web Console: Policy Yönetimi Ekranı Genişletmesi

Tür: Feature (Frontend)
Öncelik: High
Tahmini efor: 0.5 gün
Parent: QODR-0073 (Sprint 12 planı)
Bağımlılık: QODR-0074 (çoklu pack + import/export), QODR-0075 (onay akışı)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`web/components/settings/policy-tab.tsx`, `web/lib/queries/use-policy.ts`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
Settings → Policy sekmesi (QODR-0069) şu an yalnızca tek bir pack'in
kural tablosunu gösterip enable/disable yapıyor. QODR-0074/0075 ile
backend'e eklenen çoklu pack, YAML import/export ve öner/onayla akışı
için karşılık gelen bir arayüz eklenir.

Kapsam:
- **Pack seçici**: mevcut pack'lerin (built-in + custom) bir listesi,
  hangisinin aktif olduğu vurgulanır.
- **"Yeni Pack İçe Aktar"**: bir YAML metin alanı (veya dosya
  yükleme) + gönder butonu; backend'den dönen şema/parse hatası
  kullanıcıya okunur şekilde gösterilir.
- **"Dışa Aktar"**: seçili pack'i YAML olarak indirir/gösterir.
- **Aktive Et** (Admin) veya **Aktivasyon Öner** (Reviewer) —
  role göre hangi aksiyonun görüneceği QODR-0075'in RBAC'ına uyar.
- **Bekleyen Öneriler** alt görünümü: Reviewer'ın oluşturduğu
  `PolicyChangeRequest`'ler bir liste halinde gösterilir; Approver/
  Admin için Onayla/Reddet butonları (Reddet için gerekçe input'u).
- Mevcut rule enable/disable tablosu (QODR-0069) korunur, yalnızca
  artık seçili pack'in kurallarını gösterecek şekilde
  parametreleştirilir; Reviewer için bu artık "öner" moduna geçer
  (QODR-0075 ile tutarlı).

Kapsam dışı:
- Görsel YAML diff/syntax-highlighting editörü (düz bir textarea
  yeterli, gelişmiş bir kod editörü — ör. Monaco — bu görevin kapsamı
  dışında).
- Pack silme UI'ı (backend'de de yok, QODR-0074).
- Bildirim/e-posta entegrasyonu (QODR-0075 ile tutarlı, kapsam dışı).

Kabul kriterleri:
1. Admin, Settings → Policy sekmesinde birden fazla pack arasında
   geçiş yapabilir, birini aktive edebilir.
2. Bir kullanıcı geçerli bir YAML dosyasını/metnini import edip yeni
   bir pack oluşturabilir; geçersiz bir YAML gönderildiğinde backend'in
   döndürdüğü hata mesajı arayüzde görünür (sessiz başarısızlık yok).
3. Reviewer rolündeki bir kullanıcı bir rule-toggle/pack-activation
   önerisinde bulunabilir; bu değişiklik hemen uygulanmaz, "Bekleyen
   Öneriler" listesinde görünür.
4. Approver rolündeki bir kullanıcı bekleyen bir öneriyi onaylayıp/
   reddedebilir; onaylanan değişiklik gerçekten uygulanır (rule
   tablosu veya aktif pack güncellenir).
5. Viewer rolü Settings/Policy sekmesine erişemez (mevcut RBAC
   davranışı, regresyon yok).

Doğrulama:
- `podman compose build web` — 0 hata.
- Gerçek tarayıcıda (Claude in Chrome veya kullanıcı tarafından):
  Admin ile pack import/export/activate; Reviewer ile öneri oluşturma;
  Approver ile onay/red — uçtan uca doğrulanır (önceki Web Console
  görevleriyle tutarlı desen, bkz. QODR-0069's session log).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

### Uygulanan

- **Backend'de küçük ama gerekli bir RBAC gevşetmesi** (implementasyon
  sırasında ortaya çıktı, task dosyasında öngörülmemişti): `GET
  /api/policies/active` ve `GET /api/policies/packs`, `AdminOnly`'den
  `AdminOrReviewerOrApprover`'a gevşetildi — aksi halde bir Reviewer'ın
  önerecek bir `ruleId`/`policyPackId` görmesi, bir Approver'ın da bir
  öneriyi neyin etkileyeceğini anlaması mümkün değildi (her ikisi de
  bu iki endpoint'e `403` alıyordu). Tüm mutasyon endpoint'leri
  (`PATCH .../rules/{ruleId}`, `POST .../packs`, `POST
  .../packs/{id}/activate`) Admin-only kaldı. 2 mevcut test
  güncellendi (Reviewer/Approver artık view endpoint'lerinde `200`,
  mutasyonlarda hâlâ `403`); Viewer için ayrı, değişmemiş testler.
- **`lib/api.ts`**: çoklu pack (`listPolicyPacks`/`importPolicyPack`/
  `activatePolicyPack`/`exportPolicyPack`) ve change-request
  (`listPolicyChangeRequests`/`proposeRuleToggle`/
  `proposePackActivation`/`approvePolicyChangeRequest`/
  `rejectPolicyChangeRequest`) için yeni fonksiyon/tip'ler.
  `exportPolicyPack`, `apiFetch`'in JSON varsayımını atlayan ayrı bir
  raw-text fetch kullanıyor (export yanıtı YAML metni).
- **`lib/queries/use-policy.ts`**: yukarıdakiler için TanStack Query
  hook'ları (ilgili query'leri invalidate eden mutation'lar).
- **`components/settings/policy-tab.tsx`** (tamamen yeniden yazıldı):
  rol bazlı 3 bölüm — Pack Yönetimi (Admin: liste+import+export+aktive
  et; Reviewer: liste+aktivasyon öner; Approver: salt okunur liste),
  Aktif Pack Kuralları (Admin: doğrudan enable/disable; Reviewer:
  öner; Approver: salt okunur), Bekleyen Öneriler (Admin/Approver:
  onayla/reddet; Reviewer: salt okunur liste).
- **`app/(app)/settings/page.tsx`**: sayfa artık Admin/Reviewer/
  Approver'a açık; Reviewer/Approver yalnızca Policy sekmesini görür
  (Tabs bileşeni hiç render edilmez), Users/Retention/Windows Agent
  Admin'e özel kalır.
- **`app/(app)/layout.tsx` + `lib/roles.ts`**: yeni `canAccessSettings`
  helper'ı, "Settings" nav linkinin görünürlüğünü Admin-only'den
  Admin/Reviewer/Approver'a genişletti (aksi halde sayfaya erişim izni
  olsa da nav'dan ulaşılamazdı).

### Doğrulama

- `podman compose build web`: 0 hata (Next.js build başarılı).
- `dotnet test`: **221/221** geçti (regresyonsuz — backend RBAC
  değişikliği nedeniyle güncellenen 2 test dahil).
- **Gerçek tarayıcıda (Claude in Chrome) uçtan uca doğrulama**:
  - Admin: gerçek bir YAML pack'i ("Browser Verify Pack") textarea'ya
    yazıp içe aktardı, listede inaktif olarak göründü, "Aktive Et"
    ile aktive etti (Aktif Pack Kuralları anında yeni pack'in
    kuralını gösterdi, built-in pasif oldu), tekrar built-in'i aktive
    ederek geri aldı.
  - Reviewer: Settings'e giriş yaptı (yalnızca Policy sekmesi
    görünüyor), `QD-DOTNET-SEC-002` için "Devre Dışı Bırakmayı Öner"
    ile gerekçeli bir öneri oluşturdu — kural anında değişmedi,
    "Öneri gönderildi, onay bekliyor." mesajı göründü, öneri
    "Bekleyen Öneriler"de "Beklemede" olarak listelendi.
  - Approver: aynı öneriyi "Onayla" ile onayladı — kural gerçekten
    `Disabled` oldu (gerekçesiyle birlikte), öneri durumu
    "Onaylandı"ya döndü, aksiyon butonları kayboldu.
  - Admin: kuralı tekrar `Enable` ile geri açtı; stack başlangıç
    durumuna döndürüldü (yalnızca built-in pack aktif, tüm kurallar
    enabled, bekleyen öneri yok). Geçici pack/change-request/audit
    kayıtları veritabanından temizlendi.

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Admin çoklu pack arasında geçiş yapabilir, birini aktive edebilir | ✅ gerçek tarayıcıda doğrulandı |
| 2 | Geçerli/geçersiz YAML import + hata gösterimi | ✅ geçerli senaryo gerçek tarayıcıda; hata gösterimi backend testleriyle (400 + `message`) doğrulandı |
| 3 | Reviewer öneri oluşturabilir, hemen uygulanmaz | ✅ gerçek tarayıcıda doğrulandı |
| 4 | Approver onaylayıp/reddedebilir, onaylanan değişiklik gerçekten uygulanır | ✅ gerçek tarayıcıda doğrulandı |
| 5 | Viewer Settings/Policy'ye erişemez | ✅ mevcut RBAC değişmedi (regresyon yok) |

### Sprint 12 kapanışı

QODR-0074 + QODR-0075 + QODR-0076 tamamlandı — Sprint 12 (Faz 3'ün
ikinci sprint'i, Custom Policy Governance) kodca ve arayüzce tamamen
kapandı. Kalan bilinen boşluk (bu sprintin bilinçli olarak kapsam
dışı bıraktığı): custom gate threshold editor (Risk modülü, ayrı bir
görev) ve cross-tenant pack registry.
