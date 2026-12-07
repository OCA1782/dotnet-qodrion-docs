# QODR-0186 — İş akışı şeridi (kılavuzdaki 6 adım ekranlarda)

Durum: **uygulandı ve doğrulandı** (2026-12-07). Kaynak: kullanıcı geri bildirimi — uygulama akışı kılavuzdaki (/guide#nedir) sırayla uyuşmuyor, karışık ve belirsiz; şeritte aynı numara farklı sayfalara gidiyor; proje detayında "buradasınız: Proje ekle" yanlış.

## Model
- `WorkflowStepper` (`web/components/workflow-stepper.tsx`): `here` (açık sayfanın adımı), `hereSub` (adımın alt ekranı, ör. "Proje detayı"), `next` (önerilen sıradaki adım; null = akış tamam).
- **1 adım = 1 sayfa:** 1 proje · 2 yeni tarama formu · 3 tarama sonucu · 4 ve 5 bulgular (düzeltme planı buradan) · 6 rapor merkezi. Tamamlanan adımlar yeşil ve numaralı, sıradaki mavi (nabız), geçmiş adımlar tıklanır, opsiyonel 5 kesikli.
- Proje detayı Adım 1'in alt ekranı olarak gösterilir: Adım 1 yeşil kalır, altında "↳ Proje detayı" etiketi.
- Sayfa başlıklarında "Adım N · …" etiketi; alt metin "Buradasınız … Sıradaki …" + eylem düğmesi.
- Şerit proje, tarama sonucu, bulgular ve rapor merkezi sayfalarında; kılavuz metni güncellendi (adım konumları, Proje Detayı kartı, 2 SSS).

## Doğrulama
Web vitest **481/481** (`workflow-stepper.test.tsx`), `tsc` + `eslint` temiz, web yığını yeniden derlendi.
**Koşulmadı:** tarayıcıda görsel doğrulama, E2E, GitHub CI (faturalama).

## Kalanlar
Düzeltme planı sayfası ve proje listesinde şerit yok.
