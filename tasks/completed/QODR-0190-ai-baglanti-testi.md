# QODR-0190 — AI sağlayıcı "Bağlantıyı Test Et"

Durum: **uygulandı ve doğrulandı** (2026-12-08). Kaynak: kullanıcı geri bildirimi — Ayarlar > AI Sağlayıcı ekranında bağlantı test butonu olmalı.

## Değişiklik
- `POST /api/settings/ai-provider/test` (yalnız Admin): sağlayıcıya "Yalnızca OK yaz." gibi çok küçük bir istek atar; 30 sn zaman aşımı. Yanıt: `{ ok, message, provider, model, latencyMs }`.
  - Formdaki (henüz kaydedilmemiş) değerlerle test eder; **API key boşsa kayıtlı yapılandırmayı** kullanır; ikisi de yoksa açıklayıcı mesaj döner.
  - Key yanıta ve loga yazılmaz; sağlayıcı hata metni dönmeden önce key'den arındırılır. Test hiçbir şeyi kaydetmez.
- Arayüz (`ai-provider-section.tsx`): "Bağlantıyı Test Et" butonu; sonuç, ekranda başarı/hata kutusu (sağlayıcı/model/gecikme) olarak görünür.
- Model ve API Key alanlarına `autoComplete` verildi: tarayıcı parola yöneticisi Model alanını `admin@ecom.com` ile dolduruyordu (ekran görüntüsünde görülen hata).

## Doğrulama
Backend `AiSettingsEndpointsTests` (3 yeni test: key/kayıt yok, desteklenmeyen sağlayıcı/boş model + key'in yanıtta görünmemesi, Admin dışı 403) — hedefli backend koşusu 30/30. Web: `ai-provider-connection-test.test.tsx` (3 test); tsc/eslint temiz.
**Koşulmadı:** gerçek OpenAI/Anthropic uç noktasına canlı çağrı (anahtar kullanıcıdadır; testler ağa çıkmaz), tarayıcıda görsel doğrulama.
