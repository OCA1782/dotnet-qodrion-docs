## QODR-0110 — Web Console: AI Sağlayıcı Ayarları Ekranı

Tür: Feature (büyük/stratejik, frontend)
Öncelik: Medium
Tahmini efor: ~0.25 gün
Kaynak: QODR-0108 planının 2. alt görevi (QODR-0109'a bağımlı).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`web/components/settings/`,
  `web/app/(app)/settings/page.tsx`, `web/lib/api.ts`)
- Docs: `C:/PROJECTS/docs/qodrion`

Kapsam:
- Yeni `AiProviderSection` bileşeni (`GateThresholdSection` ile aynı
  desen — Admin-only düzenleme, form + kaydet): sağlayıcı seçici
  (Anthropic/OpenAI), model input, API key input (`type="password"`,
  her zaman boş başlar — mevcut key asla geri dönmediği için önceden
  doldurulamaz; "Bir key kayıtlı" durumu ayrı bir bilgi metniyle
  gösterilir), Kaydet + Kaldır butonları.
- Settings sayfasına yeni "AI Sağlayıcı" tab'ı (Admin-only, Users/
  Retention/Windows Agent ile aynı görünürlük kuralı).
- `api.ts`: `getAiProviderConfig`/`updateAiProviderConfig`/
  `removeAiProviderConfig` + `use-ai-provider-config.ts` hook'ları.

Kapsam dışı: Yok (QODR-0109 backend'i zaten tam kapsamlı).

Kabul kriterleri:
1. Admin, tenant'ının AI sağlayıcısını/key'ini/modelini
   kaydedebilir/kaldırabilir.
2. API key hiçbir zaman formda önceden doldurulmuş görünmez.
3. Admin olmayan roller bu tab'ı görmez.

Doğrulama:
- `podman compose build web` — type-check temiz.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

Yeni `AiProviderSection` bileşeni (`GateThresholdSection` ile aynı
desen) + `use-ai-provider-config.ts` hook'ları + `api.ts`'e
`getAiProviderConfig`/`updateAiProviderConfig`/`removeAiProviderConfig`
eklendi. Settings sayfasına Admin-only "AI Sağlayıcı" tab'ı eklendi.
API key input her zaman boş başlar (`type="password"`); kayıtlı bir
key varsa yalnızca "Şu an kayıtlı: Anthropic (model-adı)" bilgi metni
gösterilir, key'in kendisi hiçbir zaman forma yansımaz.

Doğrulama:
- `podman compose build web`: `Compiled successfully`, `/settings`
  route'u temiz derlendi.
- Gerçek tarayıcı ile görsel doğrulama yapılamadı (tekrarlanan
  sınırlama); backend (QODR-0109) canlı Podman stack + `curl` ile
  doğrulandı, bu UI o endpoint'leri doğrudan kullanıyor.

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Admin sağlayıcı/key/modeli kaydedebilir/kaldırabilir | ✅ kod incelemesi + type-check + backend canlı doğrulaması |
| 2 | API key formda önceden doldurulmuş görünmez | ✅ kod incelemesi (state her kaydetmede sıfırlanıyor) |
| 3 | Admin olmayan roller tab'ı görmez | ✅ kod incelemesi (`isAdmin` kontrolü mevcut Settings deseniyle tutarlı) |
