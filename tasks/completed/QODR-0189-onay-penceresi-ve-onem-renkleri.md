# QODR-0189 — Uygulama onay penceresi ve önem/kritiklik renkleri

Durum: **uygulandı ve doğrulandı** (2026-12-08). Kaynak: kullanıcı geri bildirimi — tüm pop-up/modallar genel tasarıma uygun olmalı; kritiklik seviyeleri birbirine benzer renkte olmamalı (High kırmızıysa Critical bordo).

## Değişiklik
- `web/components/ui/confirm-dialog.tsx`: `ConfirmDialog` + `useConfirm()`; tarayıcının yerel `window.confirm` penceresi kalmadı (rapor ve AI kaydı silme).
- `web/lib/severity-style.ts` (tek kaynak): Critical **bordo** (#6b0f2a), High kırmızı, Medium sarı/amber, Low mavi, Normal/Info gri. Kullanım: `SeverityBadge`, `CriticalityBadge` (proje liste/detay/bilgi kartı), son tarama çipleri, Risk Dashboard ısı haritası.
- AI Geçmişi Detay penceresi genişletildi (5xl, yatay kaydırma yok, uzun yollar sarılır); "Hangi proje/tarama?" alanı simgeli kart + Projeyi aç / Taramayı aç / Rapor Merkezi düğmeleri.

## Doğrulama
Web tam paket **499/499** (`severity-style.test.ts` dahil), `tsc` + `eslint` temiz.
**Koşulmadı:** tarayıcıda görsel/erişilebilirlik (kontrast) doğrulaması, E2E.
