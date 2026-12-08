# QODR-0192 — AI sağlayıcı "Modelleri Listele" + fiyat/performans önerileri

Durum: **uygulandı ve doğrulandı** (2026-12-08). Kaynak: kullanıcı geri bildirimi — "Bağlantıyı Test Et" `invalid model ID` verdi (Model alanına "GPT-6.1 Sol" yazılmıştı). Manuel giriş + hesaptaki modellerden seçim istendi; modellerin yanında "en uygun fiyatlı / en yüksek performanslı / en pahalı" gibi değerlendirme ve yorum görülsün.

## Değişiklik
- `POST /api/settings/ai-provider/models` (yalnız Admin): anahtarla sağlayıcının model listesini çeker (OpenAI `GET /v1/models`, Anthropic `GET /v1/models`). Anahtar formdan gelir; boşsa **kayıtlı anahtar yalnızca kayıtlı sağlayıcı için** kullanılır (başka sağlayıcı seçiliyken anahtar girilmediyse açıklayıcı hata; yanlış sağlayıcıya yanlış anahtar gitmez). Anahtar yanıta/loga yazılmaz, hata metninden arındırılır. Test ucu da aynı çözümlemeyi kullanır.
- `AiModelAdvisor` (ad-kalıbına dayalı, ağsız): OpenAI için yalnız sohbet modelleri (embedding/whisper/tts/görsel/realtime/audio/search elenir), tarihsiz takma adı olan tarihli kopyalar elenir. Sınıflar: **Economy** (nano → "En uygun fiyatlı", mini/haiku, gpt-3.5), **Balanced** (gpt-4o/4.1/5, sonnet — "Dengeli"), **Performance** (o-serisi akıl yürütme), **Premium** ("En pahalı / en yüksek performans": `-pro`, opus, eski gpt-4), **Unknown**. Her modele Türkçe kısa yorum; en yeni Dengeli model **"Önerilen"**. Liste ucuzdan pahalıya sıralı.
- Arayüz (`ai-provider-section.tsx`, yeni `ai-model-picker.tsx`): manuel giriş korunur; "Modelleri Listele" butonu; satırda model kimliği, renkli sınıf rozeti (Premium bordo), yorum, "Önerilen/Seçili"; satıra tıklamak Model alanını doldurur. Sağlayıcı değişince liste temizlenir. OpenAI/Anthropic resmi fiyat sayfalarına bağlantı.
- Yeni `IAiModelCatalog`/`AiModelCatalog` (HttpClient, 30 sn); `Program.cs`'te typed client.

## Sınırlar (bilinçli)
- Sağlayıcı API'leri **fiyat döndürmez**; etiket/yorumlar model adı ailesine göre GENEL değerlendirmedir ve ekranda böyle belirtilir. Kesin fiyat verilmez (eskir). Yeni bir model ailesi adı tanınmazsa "Değerlendirilemedi" görünür; sınıflandırma kuralları `AiModelAdvisor`'da güncellenir.

## Doğrulama
Backend: `AiModelAdvisorTests` (3) + `AiModelListingEndpointTests` (5: etiketli liste ve anahtarın yankılanmaması, anahtar/kayıt yok, kayıtlı anahtarın yalnız aynı sağlayıcıda kullanılması, sağlayıcı reddi, Admin dışı 403) + mevcut AI ayar/sağlayıcı testleri — hedefli koşu 38/38. Web: `ai-model-picker.test.tsx` (4 test); tsc/eslint temiz.
**Koşulmadı:** gerçek OpenAI/Anthropic model listesi çağrısı (anahtar kullanıcıda), tarayıcıda görsel doğrulama, tam backend/web paketi.
