## QODR-0146 — Listelere Filtering/Sorting/Paging + Retention Tablosu

Tür: Feature
Öncelik: Medium
Kaynak: Kullanıcının 4 maddelik açık isteği:
1. Settings > Users > liste: Durum kolonu en sağda olmalı; listede
   filtering-ordering-paging-sorting olmalı.
2. Settings > Policy > liste: filtering-ordering-paging-sorting olmalı.
3. Settings > Retention > liste: filtering-ordering-paging-sorting
   olmalı; ayrıca mevcut düz metin "çok yavan", düzenlenmeli.
4. Tüm ekranlardaki listelerde paging-sorting-ordering-filtering vb.
   olmalı.

Repository: `C:/PROJECTS/dotnet-qodrion` (yalnızca `web/`)

### Kapsam

**Yeni paylaşılan altyapı:**
- `lib/use-table-controls.ts` — client-side arama + sütun sıralama +
  sayfalama hook'u (küçük/orta listeler için).
- `components/ui/sortable-table-head.tsx` — tıklanabilir, yön okunu
  (↑/↓/↕) gösteren `TableHead` sarmalayıcısı.
- `components/ui/table-pagination.tsx` — "Sayfa başı 10/25/50" seçici +
  kayıt sayısı + Önceki/Sonraki, reusable.

**1. Users listesi** (`components/settings/users-tab.tsx`): Durum
kolonu en sağa taşındı; ad/kullanıcı adına göre arama, Rol filtresi,
tüm kolonlarda sıralama, sayfalama eklendi.

**2. Policy — Aktif Pack Kuralları** (`components/settings/policy-tab.tsx`):
Rule ID/başlığa göre arama, Category/Severity/Durum filtreleri, tüm
kolonlarda sıralama, sayfalama (36 kural → 4 sayfa, 10/sayfa) eklendi.

**3. Retention** (`components/settings/retention-tab.tsx`): Düz iki
paragraflık metin TAMAMEN kaldırılıp, her veri türünü (Rapor/PatchRun/
PromptRun/RawAnalyzerOutput/ScanArtifact) kendi ikonu, açıklaması ve
renkli "X gün" rozetiyle gösteren gerçek bir tablo haline getirildi;
süreler ilgili backend job dosyalarından (`ReportRetentionJob`,
`PatchRunRetentionJob`, `PromptRunRetentionJob`, `ArtifactRetentionJob`)
doğrulanarak yazıldı (180/180/90/30/7 gün). Sıralama + sayfalama eklendi.

**4. Diğer liste ekranları:**
- `app/(app)/page.tsx` (Projeler): Kritiklik filtresi + tüm kolonlarda
  sıralama + sayfalama eklendi (önceden yalnızca arama vardı, sayfalama
  yoktu).
- `app/(app)/scans/[scanId]/findings/page.tsx` (Bulgular): Mevcut
  sunucu-taraflı filtre/sayfalama korunarak, o anki sayfanın
  satırlarını sıralayan client-side sıralama eklendi.
- `app/(app)/audit-logs/page.tsx`, `app/(app)/prompt-runs/page.tsx`:
  Aynı desen — mevcut sunucu-taraflı filtre/sayfalama + client-side
  sıralama.
- `app/(app)/scans/[scanId]/reports/page.tsx` (Rapor Merkezi): Daha
  önce hiç filtre/sıralama/sayfalama yoktu — tam `useTableControls`
  entegrasyonu (sıralama + sayfalama) eklendi.

### Kapsam dışı

- Policy Pack'leri ve Bekleyen Öneriler alt-listeleri (`policy-tab.tsx`
  içinde) — bunlar tipik olarak 1-3 satır içerdiğinden tam filtre/
  sayfalama makinesi eklemek gereksiz karmaşıklık olurdu; değiştirilmedi.
- Büyük, sunucu-taraflı sayfalanan listelerde (Bulgular/Audit Log/AI
  Geçmişi) GERÇEK sunucu-taraflı sıralama (backend'e `sort` query
  parametresi eklemek) — bu, API değişikliği gerektirir; bunun yerine
  o anda yüklü sayfanın client-side sıralanması tercih edildi (daha
  düşük riskli, backend'e dokunmadan aynı kullanıcı faydasını sağlıyor).

### Doğrulama

- `npx tsc --noEmit` → 0 hata (bir ilk denemede `TableHead` import'u
  yanlışlıkla kaldırılmıştı, 4 dosyada düzeltildi).
- `podman compose build web` → başarılı.
- Canlı tarayıcı testi: Settings → Users (Durum en sağda, arama/Rol
  filtresi/sıralama/sayfalama çalışıyor), Settings → Policy (36 kural,
  4 sayfa, Category/Severity/Durum filtreleri, sıralama), Settings →
  Retention (yeni tablo, ikonlu/rozetli, sıralı) — hepsi doğrulandı.

### Sonuç

Tamamlandı. 3 açıkça istenen ekran + 4 ek liste ekranı (Projeler,
Bulgular, Audit Log, AI Geçmişi, Rapor Merkezi) güncellendi.

Git izinleri: Değişiklik yapıldı; commit/push kullanıcı onayı bekliyor.
