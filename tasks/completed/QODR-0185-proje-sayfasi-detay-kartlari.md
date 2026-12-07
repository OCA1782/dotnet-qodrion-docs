# QODR-0185 — Proje sayfasında tarama sonucu ve proje bilgileri

Durum: **uygulandı ve doğrulandı** (2026-12-07). Kaynak: kullanıcı geri bildirimi — ilk taramadan sonra (Block 68) proje sayfasında "hiçbir detay gözükmüyor"; sayfada yalnızca Scan Geçmişi tablosu vardı.

## Değişiklikler
| Parça | İçerik |
|---|---|
| `LatestScanCard` (yeni) | Son tarama: tarih/tür/süre/branch, `GateBadge` + büyük risk skoru, gate'lerin tek tek kararı ve nedeni (`risk.gates`), önem dağılımı (heatmap'ten toplam: Kritik/Yüksek/Orta/Düşük/Bilgi), en ağır önemdeki ilk 5 bulgu (başlık, kural, dosya:satır), gate sonucuna göre sıradaki adım metni (Block/Warn/Pass), düğmeler: Tarama sonucunu aç / Tüm bulgular / Risk dashboard / Raporlar; devam eden ve başarısız taramalar için bilgi |
| `ProjectInfoCard` (yeni) | Kaynak (yerel/Git), domain, kritiklik, durum, oluşturulma, **teknoloji analizi okunur** (`summarizeTechStack`: proje türü + bulunan/bulunmayan işaretler), ignore kuralları |
| Proje sayfası | Sıra: sıradaki adım (taranmamışsa) → son tarama kartı → proje bilgileri → rehber → Scan Geçmişi; geçmişe **Süre** sütunu ve satır başına **Detay** düğmesi |
| `useProjectScans` | Son tarama terminal olana kadar 3 sn'de bir yenileme (`refetchInterval`) |

## Ek (aynı gün): sıralama ve iyileştirmeler
Kullanıcı sırayı belirledi: **1) Proje Bilgileri → 2) Son Tarama Sonucu → 3) Scan Geçmişi** (taranmamışsa 2. sırada "Sıradaki adım" kartı). Eklemeler: bulgu yollarında ortak klasör önekinin atılması (`relativizePaths`, tam yol `title`'da; konteyner yolu gürültüsü azaldı), önceki taramaya göre skor değişimi ("90 → 75 (-15, iyileşti)", kötüleşme kırmızı), kategori dağılımı satırı, gösterilenden fazla bulgu notu. Bulgu başına doğrudan detay bağlantısı yapılmadı (bulgular sayfasının id ile açılması gerekir; ayrı iş). Testler: web **471/471**.

## Doğrulama
- Web vitest **468/468** (yeni `project-detail-cards.test.tsx` 5 test); `tsc` + `eslint` temiz; web yığını yeniden derlendi.
- **Koşulmadı:** tarayıcıda görsel doğrulama, E2E, GitHub CI (faturalama).

## Sınırlar
- Gerçek klasör yolu gösterilemez (sunucu yalnızca hash tutar, QODR-0151/0184).
- "Sıradaki adım" yönlendirmesi yalnızca proje sayfasında; bulgular/rapor ekranları ayrıca ele alınmadı.
