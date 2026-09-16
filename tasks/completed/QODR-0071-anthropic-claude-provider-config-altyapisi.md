## QODR-0071 — Anthropic Claude Provider + Config Altyapısı

Tür: Feature
Öncelik: High
Tahmini efor: 0.5 gün
Parent: QODR-0070 (Sprint 11 planı)
Bağımlılık: Sprint 6 (AI Reasoning & Redaction — `IAiProvider`,
`AiContextBuilder`, `PromptTemplateRegistry`, `PromptRun` zaten hazır)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Ai/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
`IAiProvider`'ın gerçek bir Anthropic (Claude) implementasyonunu
ekle; hangi sağlayıcının (Stub/Anthropic) kayıtlı olacağı config'ten
seçilebilir olsun (API anahtarı olmadan da Stub ile çalışmaya devam
edilebilmesi için — kullanıcının şu an bir Anthropic API anahtarı yok).

Mevcut durum (Sprint 6'dan, değişmeyecek):
- `IAiProvider.CompleteAsync(string prompt, CancellationToken)` →
  `AiCompletionResult(Text, Model, TokenCount)` — tek metotluk arayüz.
- `StubAiProvider` tek kayıtlı implementasyon (`Program.cs`:
  `AddSingleton<IAiProvider, StubAiProvider>()`).
- Hiçbir "Ai" config section'ı yok (`appsettings.json`/
  `appsettings.Development.json`'da).
- `Qodrion.Api.csproj`'da Anthropic/OpenAI NuGet paketi referansı yok.

Kapsam:
- **`AiOptions`** (yeni, `RabbitMqOptions`/`ReportsOptions` deseniyle
  tutarlı): `Provider` (`"Stub"` | `"Anthropic"`, varsayılan `"Stub"` —
  API anahtarı olmadan uygulamanın çalışmaya devam etmesi için),
  `AnthropicApiKey` (nullable), `AnthropicModel` (varsayılan güncel
  bir Claude model adı — implementasyon sırasında netleştirilir),
  `TimeoutSeconds` (varsayılan makul bir değer, ör. 30).
  `appsettings.json`'a `"Ai": { "Provider": "Stub" }` eklenir;
  `AnthropicApiKey` **appsettings dosyalarına asla yazılmaz** —
  yalnızca ortam değişkeni/user-secrets üzerinden sağlanır (Jwt:Secret
  için zaten uygulanan "REPLACE_WITH_A_STRONG_SECRET_VIA_ENV_VAR_OR_
  USER_SECRETS" deseniyle tutarlı).
- **Anthropic .NET SDK** NuGet paketi eklenir (implementasyon
  sırasında güncel/stabil paket ve sürüm seçilir).
- **`AnthropicAiProvider`** (yeni, `IAiProvider` implementasyonu):
  `CompleteAsync` içinde promptu tek bir user-message olarak Claude'a
  gönderir, yanıtı `AiCompletionResult`'a çevirir (SDK'nın döndürdüğü
  gerçek token sayımı varsa kullanılır, yoksa mevcut stub'daki gibi
  kaba bir tahmin). Hata durumları (API anahtarı eksik/geçersiz, rate
  limit, timeout, ağ hatası) yakalanıp anlamlı bir `AiCompletionResult`
  veya (endpoint katmanında ele alınacak) bir exception'a çevrilir —
  **hiçbir hata kullanıcıya ham stack trace olarak sızmaz**.
- **DI kayıt değişikliği** (`Program.cs`): `AiOptions`'a göre koşullu
  kayıt — `Provider == "Anthropic"` ise `AnthropicAiProvider`,
  aksi halde (varsayılan) `StubAiProvider`.
- **`StubAiProvider` korunur** — silinmez; config'te açıkça seçilen
  bir seçenek olarak kalır (testler/CI/API-anahtarsız local dev için).

Kapsam dışı:
- Gerçek bir canlı Anthropic API çağrısıyla uçtan uca doğrulama —
  kullanıcının API anahtarı yok; bu, anahtar sağlandığında ayrı bir
  kısa doğrulama adımı olacak (bkz. Doğrulama).
- OpenAI/yerel model desteği (yalnızca Anthropic onaylandı).
- `AiResponseValidator` değişiklikleri (QODR-0072'nin kapsamı).

Kabul kriterleri:
1. `Ai:Provider` config değeri `"Stub"` iken uygulama davranışı
   Sprint 6'daki gibi kalır (regresyon yok, mevcut testler geçer).
2. `Ai:Provider` config değeri `"Anthropic"` iken `AnthropicAiProvider`
   DI'da kayıtlı olur (birim/entegrasyon testiyle doğrulanır — gerçek
   bir API çağrısı gerekmez, yalnızca doğru tipin çözüldüğü kontrol
   edilir).
3. `AnthropicApiKey` hiçbir committed dosyada (appsettings.json/
   appsettings.Development.json) açık metin olarak yer almaz.
4. `AnthropicAiProvider`, API anahtarı eksik/geçersiz olduğunda
   anlamlı bir hata verir (ham exception/stack trace sızdırmaz).

Doğrulama:
- `dotnet test` — mevcut Ai* testleri regresyonsuz geçmeli; yeni
  `AnthropicAiProvider`/`AiOptions`/DI seçim mantığı için yeni testler
  (gerçek API çağrısı yapmayan, mock/stub HTTP client tabanlı).
- `podman compose build web` etkilenmez (bu görev yalnızca backend).
- Gerçek Podman stack'te `Ai:Provider=Stub` ile mevcut 3 AI
  endpoint'inin (explain-finding/suggest-remediation/
  generate-report-narrative) hâlâ çalıştığı doğrulanır (regresyon
  kontrolü).
- **Kullanıcı API anahtarı sağladığında** (bu görevin tamamlanmasından
  sonraki bir adımda): `Ai:Provider=Anthropic` + gerçek anahtarla
  gerçek bir `POST /api/ai/explain-finding` çağrısı yapılıp gerçek bir
  Claude yanıtının döndüğü doğrulanır — bu adım bu görev dosyasının
  "Sonuç" bölümüne ayrıca not düşülür.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

### Uygulanan

- **`AiOptions`** (yeni): `Provider` (varsayılan `"Stub"`), `AnthropicApiKey`
  (nullable, appsettings'e asla yazılmaz), `AnthropicModel` (nullable —
  bilinçli olarak sabit bir varsayılanı yok, hangi Claude modelinin
  kullanılabileceği kullanıcının hesabına bağlı), `TimeoutSeconds`
  (varsayılan 30). `appsettings.json`'a yalnızca `"Ai": { "Provider":
  "Stub" }` eklendi.
- **NuGet paketi**: `Anthropic` (resmi Anthropic .NET SDK'sı, Anthropic
  org'u tarafından yayınlanıyor — community `Anthropic.SDK`/`tryAGI.
  Anthropic` ile karıştırılmamalı), sürüm `12.48.0`.
- **`AnthropicAiProvider`** (yeni, `IAiProvider` implementasyonu):
  `AnthropicClient { ApiKey, Timeout }` ile `Messages.Create(...)`
  çağrısı yapar, `message.Content`'teki text block'ları birleştirir,
  gerçek `Usage.OutputTokens`'ı kullanır (yoksa stub'daki gibi kaba bir
  tahmine düşer). Constructor, `AnthropicApiKey`/`AnthropicModel`
  eksikse **eagerly** (ilk HTTP çağrısını beklemeden) açık bir
  `InvalidOperationException` fırlatır.
- **DI kayıt deseni değişti (önemli düzeltme)**: İlk yaklaşım —
  `Program.cs`'te `builder.Configuration`'ı senkron okuyup hangi tipin
  kaydedileceğine karar vermek — `WebApplicationFactory` tabanlı
  testlerin `ConfigureAppConfiguration` override'larının henüz görünür
  olmadığı bir zamanlama sorunu yarattı (bir testte somut olarak
  yakalandı, bkz. Doğrulama). Düzeltme: hem `StubAiProvider` hem
  `AnthropicAiProvider` kendi somut tipleriyle singleton olarak
  kaydedilir; `IAiProvider`, `IOptions<AiOptions>`'ı **ilk çözümlendiğinde**
  (host tamamen kurulduktan sonra) okuyan tembel bir factory delege'i
  ile kaydedilir. Bu ayrıca `AnthropicAiProvider`'ın yalnızca gerçekten
  seçildiğinde inşa edilmesini garanti eder (Stub varsayılanken API
  anahtarı zorunluluğu hiç tetiklenmez).
- **`AiEndpoints.cs`'e sağlayıcıdan bağımsız bir hata sınırı eklendi**
  (kabul kriteri 4 için gerekli, kapsam QODR-0071'e ait — QODR-0072'nin
  "giden yanıt redaksiyonu" kapsamıyla karıştırılmamalı): yeni
  `TryCompleteAsync` yardımcı metodu, `aiProvider.CompleteAsync(...)`
  çağrısındaki HERHANGİ bir exception'ı yakalayıp loglar ve `null`
  döner; üç completion endpoint'i de `null` durumunda ham exception
  yerine `502 Bad Gateway` + güvenli bir başlık döner.

### Doğrulama

- `dotnet build` (Api): 0 hata.
- `dotnet test tests/Qodrion.Api.Tests`: **198/198 geçti** (6 yeni
  test: `AnthropicAiProviderTests` — eksik ApiKey/Model'de
  `InvalidOperationException`, ikisi de varken constructor başarılı;
  `AiProviderSelectionTests` — varsayılan config'te `StubAiProvider`
  çözülür, `Ai:Provider=Anthropic` config override'ında
  `AnthropicAiProvider` çözülür (DI zamanlama düzeltmesinin kanıtı),
  sağlayıcı fırlattığında `502` + ham exception mesajının/tipinin HTTP
  gövdesine hiç sızmadığı).
- `podman compose build api` + gerçek Podman stack: `Ai:Provider=Stub`
  (appsettings.json varsayılanı, değiştirilmedi) ile gerçek bir
  `POST /api/ai/explain-finding` çağrısı yapıldı — Sprint 6'daki
  davranışla birebir aynı, regresyonsuz (`"[stub-ai] Deterministic
  summary..."` yanıtı, gerçek `RuleId` içeriyor).
- **Kullanıcı API anahtarı henüz yok** — gerçek bir Anthropic API
  çağrısıyla uçtan uca doğrulama (kod/config hazır, yalnızca
  `Ai:Provider=Anthropic` + gerçek `Ai:AnthropicApiKey`/`AnthropicModel`
  ortam değişkenleriyle çalıştırılması gerekiyor) **bekliyor** —
  anahtar sağlandığında ayrı, kısa bir doğrulama adımı olarak
  yapılacak ve bu bölüme eklenecektir.

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | `Ai:Provider=Stub` iken davranış Sprint 6 ile aynı kalır | ✅ gerçek Podman stack'te doğrulandı |
| 2 | `Ai:Provider=Anthropic` iken `AnthropicAiProvider` DI'da çözülür | ✅ testle doğrulandı (gerçek API çağrısı gerekmez) |
| 3 | `AnthropicApiKey` hiçbir committed dosyada açık metin yer almaz | ✅ yalnızca `Provider: "Stub"` eklendi appsettings'e |
| 4 | Eksik/geçersiz anahtarda anlamlı hata, ham exception sızmaz | ✅ constructor + `AiEndpoints` hata sınırı, ikisi de testle doğrulandı |

### Ortam notu — DI zamanlama dersi

Minimal API (`WebApplication.CreateBuilder` + top-level statements)
kullanan bir `Program.cs`'te, `builder.Configuration`'ı senkron okuyup
BUNA GÖRE hangi implementasyonun kaydedileceğine karar vermek,
`WebApplicationFactory<TEntryPoint>` tabanlı testlerin
`ConfigureAppConfiguration`/`WithWebHostBuilder` override'larıyla
uyumsuzdur — bu override'lar, top-level kodun `builder.Configuration`'ı
okuduğu andan SONRA etkili olabiliyor. Doğru desen: karar verme mantığını
`IOptions<T>`'i ilk çözümlendiğinde okuyan bir DI factory delege'ine
taşımak (yukarıdaki gibi) — bu, hem test override'larıyla hem gerçek
çalışma zamanıyla tutarlı çalışır. Bu ders, ileride config'e bağlı benzer
bir koşullu DI kaydı gerektiğinde (`RabbitMqOptions`/`ReportsOptions`
gibi diğer `*Options` sınıfları için de) hatırlanmalı.
