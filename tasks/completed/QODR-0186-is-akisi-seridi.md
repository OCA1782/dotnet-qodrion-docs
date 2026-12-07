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

## Sonraki güncelleme (2026-12-08) — ortak başlık, tamamlanma kuralları, kilit, renkler
- **Ortak başlık:** `WorkflowPageHeader` (geri bağlantı + başlık + rozetler + eylemler + şerit); tüm akış ekranlarında. "Buradasınız" / "Sıradaki" iki panelli alt bölüm.
- **Tamamlanma kuralları** (sayfayı ziyaret etmek adımı tamamlamaz): 1 = proje var; 2 = tarama başarıyla bitti; 3 = "Risk skorunu okudum" onay düğmesi; 4 = "Bulguları inceledim" onay düğmesi (geri alınabilir); 5 = düzeltme planı oluşturuldu; 6 = bu kullanıcı rapor üretti (eski raporlar sayılmaz). Sıradaki adım ilk tamamlanmamış zorunlu adımdır (5 opsiyonel).
- **Sıralı kilit:** önceki adımlar bitmeden sonrakiler tıklanamaz; `WorkflowGate` Bulgular (3 gerekir) ve Rapor (3,4 gerekir) sayfalarını doğrudan URL ile de engeller (`findings/layout.tsx`, `reports/layout.tsx`).
- **Renkler:** tamamlandı = yeşil + tik; sıradaki = mavi; başlanmadı = sarı (opsiyonel kesikli); iptal/başarısız tarama = kırmızı + X; reddedilen düzeltme planı = gri + yasak simgesi.
- **İlerleme deposu:** `web/lib/workflow-progress.ts`, tarayıcıda (localStorage `qodrion_workflow_v2:<scanId>`); 3/4/5 ve "reddedildi" durumu **tarayıcıya özeldir** (sunucuda tutulmaz) — sunucuya taşımak açık karar.

## Kalanlar
Düzeltme planı sayfası ve proje listesinde şerit yok. Adım 4 ölçütü onay düğmesidir (daha sıkı ölçüt mümkün). İlerleme sunucu tarafında saklanmıyor.
