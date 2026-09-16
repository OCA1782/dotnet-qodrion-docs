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
