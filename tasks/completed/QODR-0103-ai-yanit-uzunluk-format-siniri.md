## QODR-0103 — AI Yanıt Uzunluk/Format Sınırı

Tür: Bugfix (sağlamlaştırma)
Öncelik: Medium
Tahmini efor: <0.5 gün
Kaynak: QODR-0072/0088'de not edilen kalem; QODR-0100 planının 3. alt
görevi.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Ai/AiResponseValidator.cs`)
- Docs: `C:/PROJECTS/docs/qodrion`

### Araştırmadan netleşen kapsam

`AnthropicAiProvider.CompleteAsync`, isteğe zaten `MaxTokens = 1024`
koyuyor — yani gerçek Anthropic sağlayıcısı tarafında bir uzunluk
sınırı VAR. Ama bu, provider-spesifik bir ayar; `AiResponseValidator`
(provider'dan bağımsız, tek doğrulama noktası) kendi başına HİÇBİR
uzunluk kontrolü yapmıyor. Bu, savunma derinliği (defense-in-depth)
açısından bir boşluk: ileride eklenecek bir sağlayıcı `MaxTokens`
ayarlamayı unutursa, ya da mevcut sağlayıcı bir sebeple bu sınırı
aşan bir yanıt dönerse, sistemde bunu yakalayan ikinci bir katman yok.

Kapsam:
- `AiResponseValidator.Validate`'e, provider'dan bağımsız bir maksimum
  yanıt uzunluğu kontrolü eklenir: yanıt bu sınırı aşarsa `NeedsReview`
  döner (mevcut "kanıt dışına taşma"/"yasak ifade" kontrolleriyle aynı
  düzeyde bir sağlamlaştırma — güvenli varsayılan, sessizce kesme
  değil, insan incelemesine düşürme).

Kapsam dışı:
- Sayısal iddia/halisinasyon çapraz doğrulaması (ör. "47 bulgu"
  ifadesinin gerçek bulgu sayısıyla eşleşip eşleşmediği) — bu, ayrı ve
  daha büyük bir görev; kullanıcının onayladığı kapsam yalnızca
  uzunluk/format, bu değil.
- Provider-spesifik `MaxTokens` ayarlarının değiştirilmesi.

Kabul kriterleri:
1. Tanımlanan sınırı aşan bir yanıt `NeedsReview` döner.
2. Sınır altındaki mevcut geçerli senaryolar (mevcut testler)
   regresyona uğramaz.

Doğrulama:
- `dotnet test` — yeni test + mevcut testler regresyonsuz.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

`AiResponseValidator.Validate`'e `MaxResponseLength = 8000` sabiti ve
buna karşılık gelen bir kontrol eklendi: yanıt bu uzunluğu aşarsa
diğer kontrollerden (kanıt-içi-kalma, yasak ifade) önce `NeedsReview`
döner. Bu, `AnthropicAiProvider`'ın kendi `MaxTokens = 1024` ayarından
bağımsız, ikinci bir savunma katmanı — sağlayıcıya özgü bir ayarın
unutulması/aşılması durumunda da yakalar.

Doğrulama:
- `dotnet test`: **377 toplam** (287 Api + 88 Worker + 2 WindowsAgent),
  hepsi geçti (yeni 2 test dahil — sınırı aşan ve aşmayan senaryolar,
  0 regresyon).

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Sınırı aşan yanıt `NeedsReview` döner | ✅ `Validate_ResponseExceedingMaxLength_ReturnsNeedsReview` |
| 2 | Sınır altındaki mevcut senaryolar regresyona uğramaz | ✅ 377/377 geçti |
