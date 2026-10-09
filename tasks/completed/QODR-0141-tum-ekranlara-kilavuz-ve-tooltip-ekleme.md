## QODR-0141 — Tüm Ekranlara Kılavuz Metni + Tooltip Ekleme

Tür: Feature
Öncelik: Medium
Kaynak: Kullanıcının açık isteği — "uygulamada tüm ekranlarda, ilgili
ekranın kullanımını gösterecek ve anlatacak kılavuz alanları olmalı.
hangi alan ne için var, ne işe yarar ve nasıl kullanılır gibi
kullanıcıyı bilgilendirecek alanlar olmalı." Kullanıcı netleştirme
sorusunda hem sabit metin hem tooltip istediğini, tüm ekranlarda
(13 sayfa) tek seferde yapılmasını belirtti.

Repository: `C:/PROJECTS/dotnet-qodrion` (yalnızca `web/`)

### Talep

`web/app` altındaki 13 sayfanın (Login, Projeler, Proje yeni/detay,
Scan yeni/sonuç/bulgular/risk-dashboard/raporlar, Remediation plan,
Audit Log, AI Geçmişi, Settings+5 sekme) her birine:
1. Sayfa başında, o ekranın ne işe yaradığını anlatan sabit bir
   kılavuz metni (`GuideBanner`),
2. Karmaşık/teknik alanların (risk skoru faktörleri, Gate eşikleri,
   N-of-M onay, Break-Glass, Policy Lite akışı, rol yetkileri vb.)
   yanına tıklanınca açılan bir tooltip (`InfoHint`)
eklendi.

### Kapsam

- 2 yeni paylaşılan UI bileşeni: `components/ui/tooltip.tsx`
  (`@radix-ui/react-tooltip` sarmalayıcısı, shadcn/ui deseniyle) ve
  `components/ui/info-hint.tsx` (tıklanınca açılan (i) ikonu).
- 1 yeni statik bileşen: `components/ui/guide-banner.tsx`.
- `@radix-ui/react-tooltip` bağımlılığı eklendi (`package.json` +
  lockfile, disposable `node:20-alpine` container'da güncellendi —
  host'ta Node.js yok).
- 13 sayfa dosyası + 6 ayarlar alt-bileşeni (`risk-factor-grid`,
  `users-tab`, `policy-tab`, `retention-tab`, `windows-agent-tab`,
  `ai-provider-section`) güncellendi.
- Her açıklama metni, ilgili backend koduna (RiskScoreCalculator,
  GateEvaluator, GovernanceApprovalHelper, roles.ts vb.) bakılarak
  yazıldı — örn. ilk taslakta "Domain risk skorunu etkiler" denmişti,
  kod kontrolünde yanlış olduğu (asıl etkileyen "Kritiklik") görülüp
  düzeltildi.

### Kapsam dışı

- Çok dilli (i18n) kılavuz metni — tüm metinler mevcut UI diliyle
  (Türkçe) tutarlı tek dilde yazıldı.
- Kılavuz metinlerinin bir CMS/config'ten yönetilebilir olması —
  şimdilik component'lere gömülü statik metin.

### Kabul kriterleri

1. `npx tsc --noEmit` ve `next build` hatasız geçer.
2. `podman compose build web` başarıyla derlenir.
3. Canlı Podman stack'inde, gerçek bir tarayıcı oturumuyla en az 3
   ekranda (Projeler, Scan Sonucu, Settings → Policy) hem
   `GuideBanner`'ın hem `InfoHint` tooltip'inin doğru render olduğu ve
   tıklanınca açılıp doğru metni gösterdiği doğrulanır.

### Doğrulama

- `npx tsc --noEmit` (disposable `node:20-alpine` container) → 0 hata.
- `podman compose build web` → başarılı (tüm 13 route derlendi,
  static/dynamic ayrımı bozulmadı).
- Canlı tarayıcı testi (Claude in Chrome): Projeler, Settings → Policy,
  Scan Sonucu (Risk Skoru faktörleri) ekranlarında `GuideBanner` ve
  `InfoHint` gerçek bir kullanıcı oturumunda doğrulandı — tıklanan
  tooltip doğru metni gösterdi (ör. Severity faktörünün "Critical=100,
  High=70, Medium=40, Low=10" formülü).
- Bulunan küçük bir UX hatası: `InfoHint`'in ilk versiyonu
  tıklama-ile-aç/kapa (toggle) mantığı kullanıyordu; Radix Tooltip'in
  kendi hover/focus mantığıyla çakışıp aynı ikona ikinci tıklamanın
  tooltip'i kapatmaması sorunu bulundu. "Her zaman aç" + "dışarı
  tıklayınca/başka yere gidince kapat" mantığına basitleştirilip
  düzeltildi, yeniden derlenip doğrulandı.

### Sonuç

Tamamlandı. 13 sayfanın tamamında hem sabit kılavuz metni hem
tıklanabilir tooltip mevcut.

Git izinleri: Değişiklik yapıldı; commit/push kullanıcı onayı bekliyor.
