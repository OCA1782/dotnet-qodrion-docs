## QODR-0109 — Backend: Tenant-Bazlı AI Sağlayıcı Yapılandırması

Tür: Feature (büyük/stratejik, backend)
Öncelik: Medium
Tahmini efor: ~0.5 gün
Kaynak: QODR-0108 planının 1. alt görevi.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Ai/`, `src/Qodrion.Api/Data/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
`IAiProvider` şu an tek bir global singleton (appsettings/env'den
`AiOptions.Provider`/`AnthropicApiKey`'e göre startup'ta seçiliyor).
Her tenant kendi sağlayıcısını (Anthropic veya OpenAI) ve kendi API
key'ini girebilmeli.

Kapsam:
- Yeni `TenantAiConfig` entity'si (`Id`, `TenantId` (unique index),
  `Provider`, `EncryptedApiKey`, `Model`, `CreatedAtUtc`, `UpdatedAtUtc`)
  + EF Core migration.
- API key'ler DB'de düz metin saklanmaz — ASP.NET Core'un yerleşik
  `IDataProtectionProvider`/`IDataProtector`'ı ile şifrelenir (yeni bir
  bağımlılık gerekmez, ASP.NET Core'un parçası).
- `AnthropicAiProvider`'ın constructor'ı `IOptions<AiOptions>` yerine
  doğrudan `(apiKey, model, timeoutSeconds)` alacak şekilde değiştirilir
  (DI kaydı bu değerleri `AiOptions`'tan çıkarıp geçirir — global
  varsayılan sağlayıcı davranışı değişmez).
- Yeni `OpenAiAiProvider : IAiProvider` (`OpenAI` NuGet paketi).
- Yeni `IAiProviderResolver` servisi: `ResolveAsync(tenantId)` —
  `TenantAiConfig` varsa şifrelenmiş key'i çözüp o sağlayıcının bir
  örneğini oluşturur; yoksa mevcut global varsayılan `IAiProvider`'a
  (singleton) düşer (geriye dönük uyumluluk).
- `AiEndpoints.cs`'in 4 endpoint'i + `ReportGenerationWorker.cs`
  artık `IAiProvider` yerine `IAiProviderResolver` alır, tenant'ı
  çözüp `ResolveAsync` çağırır.
- `PUT /api/settings/ai-provider` (Admin-only): `{ provider, apiKey,
  model }` — upsert. `DELETE /api/settings/ai-provider` (Admin-only):
  tenant config'i kaldırır (global varsayılana döner). `GET
  /api/settings/ai-provider` (Admin-only): `{ provider, model,
  hasApiKey }` — key'in kendisi ASLA geri döndürülmez.

Kapsam dışı:
- Herhangi bir OpenAI-uyumlu custom endpoint (kullanıcı bunu istemedi
  — yalnızca Anthropic + OpenAI, sabit sağlayıcı listesi).
- Var olan `AiOptions` appsettings/env konfigürasyonunun kaldırılması
  — global varsayılan olarak kalır (bir tenant kendi key'ini
  girmediyse).

Kabul kriterleri:
1. Bir tenant kendi Anthropic/OpenAI key'ini girip kaydedebilir; AI
   endpoint'leri o key'i kullanır.
2. Key hiçbir zaman düz metin olarak DB'ye yazılmaz veya API
   yanıtlarında geri dönmez.
3. Tenant kendi key'ini girmediyse mevcut global varsayılan davranış
   (env'den Anthropic veya Stub) değişmeden çalışır.
4. Başka bir tenant'ın AI config'i görülemez/değiştirilemez.

Doğrulama:
- `dotnet test` — yeni testler + mevcut testler regresyonsuz.
- Gerçek Podman stack: `curl` ile bir tenant kendi (geçersiz/test)
  key'ini kaydeder, `GET` ile `hasApiKey: true` görülür, key asla
  düz metin dönmez.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

Planlanan tüm parçalar uygulandı:
- `TenantAiConfig` entity'si (`GateThresholdConfig` ile aynı desen) +
  migration (`20260922122245_AddTenantAiConfig`), dev Postgres'e
  uygulandı.
- API key'ler ASP.NET Core'un yerleşik `IDataProtector`'ıyla
  şifreleniyor (`builder.Services.AddDataProtection()` eklendi) — yeni
  bir bağımlılık gerekmedi.
- `AnthropicAiProvider`'ın constructor'ı `IOptions<AiOptions>` yerine
  doğrudan `(apiKey, model, timeoutSeconds)` alacak şekilde değiştirildi.
- Yeni `OpenAiAiProvider` (`OpenAI` NuGet paketi, v2.14.0).
- Yeni `IAiProviderResolver`/`AiProviderResolver`: tenant config'i
  varsa onu kullanır, yoksa DI'daki global varsayılan `IAiProvider`'a
  düşer.
- `AiEndpoints.cs`'in 4 endpoint'i + `ReportContentBuilder.BuildAsync`/
  `ReportGenerationWorker` artık `IAiProvider` yerine
  `IAiProviderResolver` alıp tenant'ı çözdükten sonra sağlayıcıyı
  resolve ediyor.
- `GET`/`PUT`/`DELETE /api/settings/ai-provider` (Admin-only, upsert
  deseni `RiskEndpoints`'teki gate-thresholds ile aynı).

**Bilinçli bir kısıt (belgelenip kabul edildi, çözülmedi)**: Data
Protection key'leri için kalıcı bir depolama volume'ü eklenmedi —
`Reports:StorageRoot`/patch diff depolamasının zaten izlediği aynı
mevcut kısıtla tutarlı (API container'ı içinde ephemeral). Bu, API
container'ı yeniden oluşturulursa (image rebuild + recreate, sadece
restart değil) önceden şifrelenmiş tenant API key'lerinin **kalıcı
olarak çözülemez** hale geleceği anlamına gelir — kullanıcılar
key'lerini yeniden girmek zorunda kalır. Bu, güvenlik açısından zararlı
değil (veri sızıntısı yok, sadece kullanılabilirlik kaybı), ama gerçek
bir üretim ortamı için bir kalıcı volume eklenmesi önerilir (ayrı bir
görev — bu görevin onayladığı kapsam dışında).

Doğrulama:
- `dotnet test`: **397 toplam** (307 Api + 88 Worker + 2 WindowsAgent),
  hepsi geçti (yeni 11 test dahil: `AiSettingsEndpointsTests` x7,
  `AiProviderResolverTests` x4, 0 regresyon — `IAiProvider` →
  `IAiProviderResolver` refactoring'i mevcut testlerin hiçbirini
  bozmadı).
- `podman compose build api` + `build web`: ikisi de temiz.
- Migration gerçek dev Postgres'e uygulandı.
- **Gerçek Podman stack + `curl` ile canlı doğrulama**: bir tenant
  gerçek bir (sahte) Anthropic key'i kaydetti; DB'de saklanan
  `EncryptedApiKey`'in opak bir Data Protection ciphertext'i olduğu
  (`CfDJ...`, düz metin key'i İÇERMEDİĞİ) doğrulandı; `GET` yanıtı hiç
  key içermedi; `DELETE` `204` döndü. Test verisi temizlendi.

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Tenant kendi key'ini girip AI endpoint'leri onu kullanır | ✅ `AiProviderResolverTests` (provider tipi doğru resolve ediliyor) |
| 2 | Key düz metin olarak asla DB'ye yazılmaz/dönmez | ✅ canlı doğrulama + test |
| 3 | Key girilmediyse global varsayılan davranış değişmez | ✅ `ResolveAsync_TenantWithNoConfig_ReturnsDefaultProvider` |
| 4 | Başka tenant'ın AI config'i görülemez/değiştirilemez | ✅ `GetAiProvider_DoesNotReturnAnotherTenantsConfig` |
