## QODR-0147 — Baştan Sona Kullanım Kılavuzu Ekranı

Tür: Feature
Öncelik: Medium
Kaynak: Kullanıcının mid-turn isteği — "tüm uygulamanın baştan sona
kullanımını anlatan, iş akışını süreçlerini tanıtan ve gösteren bir
kılavuz ekranı olmalı. hiç birşey bilmeyen bir son kullanıcı bu ekrana
girerek QODRION uygulamasını nasıl kullanabileceğini anlayabilmeli ve
destek almadan kullanabilecek seviyeye gelebilmeli."

Repository: `C:/PROJECTS/dotnet-qodrion` (yalnızca `web/`)

### Talep

Hiçbir ön bilgisi olmayan bir son kullanıcının, dışarıdan destek
almadan Qodrion'u kullanabilecek seviyeye gelmesini sağlayacak,
uygulamanın tamamını kapsayan bir kılavuz ekranı.

### Kapsam

Yeni rota: `app/(app)/guide/page.tsx`. 5 bölümden oluşan, sticky bir
içindekiler menüsüyle (`#nedir`, `#akis`, `#ekranlar`, `#roller`,
`#sss`) gezilebilen tek sayfalık bir kılavuz:

1. **Qodrion Nedir?** — local-first/evidence-first/human-approved
   remediation ilkeleri.
2. **Temel İş Akışı** — 6 numaralı adım (Proje Ekle → Tarama Başlat →
   Risk Skorunu Oku → Bulguları İncele → Remediation Planı Oluştur →
   Rapor Oluştur), her adımda tam olarak hangi ekranda yapılacağı
   (`Projeler → + Yeni Proje` gibi) belirtilerek.
3. **Ekran Rehberi** — sol menüdeki/uygulamadaki 8 ana ekranın
   (Projeler, Scan Sonucu/Risk Dashboard, Bulgular, Remediation Planı,
   Audit Log, AI Geçmişi, Settings→Users, Settings→Policy) kart
   ızgarası halinde kısa açıklaması.
4. **Roller ve Yetkiler** — Viewer/Reviewer/Approver/Admin tablosu.
5. **Sık Sorulan Sorular** — 4 soru (kod güvenliği, yanlış pozitif,
   remediation'ın kod değiştirip değiştirmediği, rapor formatları).

Referans admin panelindeki (`admin.autoforcepart.com`) "Kılavuz"
header butonu deseni uyarlandı: üst header bar'a (`app/(app)/layout.tsx`)
hafif mor/lavanta renkli, yuvarlak köşeli bir "Kılavuz" pill butonu
eklendi — tüm ekranlardan tek tıkla erişilebilir.

### İçerik doğruluğu

Kılavuzdaki her teknik iddia (10 analyzer, risk skoru formülü,
Gate eşikleri, Critical+Security force-block kuralı, remediation
akışının 4 durumu, dry-run'ın gerçek git işlemi yapmadığı, finding
lifecycle durumları, rol yetkileri) bu oturumda ve önceki
oturumlarda doğrudan kod okunarak zaten doğrulanmış bilgilere
dayanıyor (`RiskScoreCalculator.cs`, `GateEvaluator.cs`, `roles.ts`,
`FindingEndpoints`, `RemediationPlanEndpoints` vb.) — tahmin/uydurma
içerik yok.

### Kapsam dışı

- Arama (full-text search) — tek sayfalık, kısa bir kılavuz olduğundan
  gerek görülmedi.
- Video/animasyon içerik — yalnızca metin + statik ikon/diyagram.
- Rol-bazlı içerik filtreleme (ör. Viewer'a Admin bölümlerini
  gizlemek) — kılavuz herkese aynı, tam içeriği gösteriyor (bir
  kullanıcının gelecekte yükselebileceği rollerin ne yaptığını
  bilmesi de faydalı kabul edildi).

### Doğrulama

- `npx tsc --noEmit` → 0 hata.
- `podman compose build web` → başarılı (14. route: `/guide`).
- Canlı tarayıcı testi (Claude in Chrome): `/guide` sayfası tüm
  bölümleriyle render edildi; header'daki "Kılavuz" butonu çalışıyor;
  içindekiler menüsündeki bir bağlantıya tıklanınca doğru bölüme
  kayıyor (`scroll-mt-10` ile başlık header'ın altında kalmıyor).

### Sonuç

Tamamlandı. Uygulamanın her ekranından tek tıkla erişilebilen, baştan
sona iş akışını ve tüm ekranları anlatan bir kılavuz artık mevcut.

Git izinleri: Değişiklik yapıldı; commit/push kullanıcı onayı bekliyor.
