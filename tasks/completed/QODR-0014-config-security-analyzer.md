## QODR-0014 — ConfigSecurityAnalyzer

Tür: Feature
Öncelik: P0
Tahmini efor: 0.5 gün
Parent: QODR-0011 (Sprint 2 planı)
Bağımlılık: QODR-0012 (Analyzer contract)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Worker`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (kurallar `QD-DOTNET-CONFIG-001..003`):
- `QD-DOTNET-CONFIG-001`: Plain text connection string
  (appsettings/web.config içinde).
- `QD-DOTNET-CONFIG-002`: `debug=true` veya `customErrors=Off` gibi
  production'da riskli config bayrakları.
- `QD-DOTNET-CONFIG-003`: Secret olması gereken değerlerin
  appsettings/web.config içine gömülü olması.

Kapsam:
- `Analyzers/ConfigSecurityAnalyzer.cs`: `web.config`, `app.config`,
  `appsettings.json`, `appsettings.*.json` dosyalarını parse eder (XML/JSON).
- Connection string tespiti (XML `<connectionStrings>` / JSON
  `ConnectionStrings` bölümü) — `password=`/`pwd=` içeriyorsa finding.
- `<compilation debug="true">`, `<customErrors mode="Off">` tespiti.
- appsettings içinde "ApiKey"/"Secret"/"Token" gibi anahtar adlarıyla açık
  değer tespiti (basit heuristik, false-positive riski düşük tutulacak).

Kapsam dışı:
- YAML/TOML gibi diğer config formatları.
- Gerçek secret redaction UI'ı (yalnızca finding evidence'ı maskelenir).

Kabul kriterleri:
1. 3 kuralın her biri için en az 1 pozitif fixture testi geçer.
2. Temiz (env variable referansı kullanan) config fixture'ında false
   positive üretilmez.

Doğrulama:
- `dotnet test` — fixture config dosyalarıyla.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

---

## Sonuç (2026-09-11)

Durum: **VERIFIED**

### Oluşturulanlar
- `Analyzers/ConfigSecurityAnalyzer.cs`: `web.config`/`app.config` (XML,
  `XDocument`) ve `appsettings*.json` (JSON, `JsonDocument`) dosyalarını
  parse eder.
- `QD-DOTNET-CONFIG-001`: connection string içinde `password=`/`pwd=`
  (hem XML `connectionStrings`, hem JSON `ConnectionStrings`).
- `QD-DOTNET-CONFIG-002`: `compilation debug="true"` ve/veya
  `customErrors mode="Off"` (her ikisi ayrı finding olarak, XML'e özgü).
- `QD-DOTNET-CONFIG-003`: anahtar adı `apikey/secret/token/clientsecret`
  içeren ve placeholder olmayan (env var referansı `${...}`/`%...%` veya
  bilinen sahte değer değil) düz metin değerler — hem XML `appSettings`
  hem JSON (iç içe objelerde recursive tarama) için.

### Doğrulama sonuçları
| Kriter | Durum | Kanıt |
|---|---|---|
| 3 kural için pozitif fixture testi | ✅ VERIFIED | 4 test (CONFIG-001 ×2 farklı format, CONFIG-002 ×2 aynı testte, CONFIG-003) |
| Temiz (env var referanslı) config'de false positive yok | ✅ VERIFIED | `CleanConfig_WithEnvVarPlaceholders_ProducesNoFindings` |

Ek gözlem: İlk denemede tüm 5 test de ilk seferde geçti (önceki
görevlerin aksine bu kez bir hata bulunmadı).

### Test özeti (kümülatif)
`dotnet test` (tüm solution) → **41 Passed**, 0 Failed (15 Api + 26 Worker).

### Sonraki görev
QODR-0015 (NuGetDependencyAnalyzer).
