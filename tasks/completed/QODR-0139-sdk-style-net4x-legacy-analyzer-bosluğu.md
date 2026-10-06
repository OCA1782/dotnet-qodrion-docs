## QODR-0139 — SDK-Style net4x Hedeflerinin LegacyDotNetAnalyzer'da Görünmez Olması

Tür: Bug
Öncelik: High
Kaynak: Kullanıcının "geldiğimiz noktada kod/analiz/dokümanlar hizalı
mı, eksiksiz-doğru çalışıyor mu, kontrol-teyit et" isteği üzerine
yapılan canlı (Podman stack üzerinde gerçek bir fixture ile) uçtan uca
doğrulama sırasında keşfedildi — Golden Repo fixture'ı veya önceki
real-repo validasyonunun hiçbiri bu durumu kapsamıyordu.

Repository: `C:/PROJECTS/dotnet-qodrion`

### Talep

Canlı Podman stack'inde (`podman compose up`), worker ve api
container'larının her ikisine de `/tmp/smoke-repo` adında, SDK-style
bir `.csproj` (`<Project Sdk="Microsoft.NET.Sdk"><TargetFramework>
net48</TargetFramework></Project>`) ve bir `web.config` (plaintext
connection string) içeren minimal bir fixture yerleştirildi; gerçek
API üzerinden proje import edildi, scan tetiklendi, bulgular ve risk
skoru kontrol edildi.

### Bulgu

`QD-DOTNET-CONFIG-001` (plaintext connection string) ve
`QD-DOTNET-TEST-001` (test projesi yok) doğru üretildi, ama **net48
hedefi için HİÇBİR Legacy/EOL bulgusu üretilmedi** — beklenen davranış
(v6.1 bölüm 6'ya göre net48 "supported-but-legacy", finding üretmemesi
doğru ama Windows Agent build-smoke-test tetikleyicisi olarak
işaretlenmesi gerekiyordu) gerçekleşmedi.

Kök neden (`src/Qodrion.Worker/Analyzers/LegacyDotNetAnalyzer.cs`
incelenerek doğrulandı): analyzer yalnızca KLASİK `.csproj` sözdizimini
(`<TargetFrameworkVersion>v4.8</TargetFrameworkVersion>`) tanıyordu.
SDK-style `.csproj`'ların `<TargetFramework>net48</TargetFramework>`
(nokta YOK) sözdizimi, `EvaluateSdkStyleTarget`'taki regex'lerle
(`^net(?<major>\d+)\.\d+$` — nokta ZORUNLU) hiç eşleşmiyordu; sessizce
hiçbir bulgu üretmeden geçiliyordu. Aynı kör nokta
`HasSupportedButLegacyFramework`'te de vardı (yalnızca
`TargetFrameworkVersion` elementini kontrol ediyordu).

Bu, **test kapsamı boşluğuyla birleşen gerçek bir fonksiyonel hata**:
`LegacyDotNetAnalyzerTests.cs`'te SDK-style net4x hedefleri için hiç
test yoktu (yalnızca klasik `ToolsVersion` stili + modern `netX.Y`
stili test ediliyordu). SDK-style .NET Framework projeleri (giderek
yaygınlaşan bir pattern) bu analyzer için tamamen görünmezdi — ne EOL
bulgusu, ne Windows Agent tetikleyicisi.

### Kapsam

- `src/Qodrion.Worker/Analyzers/LegacyDotNetAnalyzer.cs` —
  `SdkStyleClassicFrameworkMonikers` eşleme tablosu eklendi (net40..
  net481 → klasik versiyon string'leri); `EvaluateSdkStyleTarget` ve
  `HasSupportedButLegacyFramework` bu tabloyu kullanacak şekilde
  genişletildi.
- `tests/Qodrion.Worker.Tests/LegacyDotNetAnalyzerTests.cs` — 2 yeni
  test: `SdkStyleNet48_SupportedButLegacy_NoEolFinding`,
  `SdkStyleNet45_ProducesCriticalEolFinding`.

### Kabul kriterleri

1. SDK-style `net48`/`net462`/vb. hedefleyen bir `.csproj`,
   `HasSupportedButLegacyFramework` tarafından doğru tespit edilir (no
   EOL finding, ama Windows Agent tetikleyicisi true döner).
2. SDK-style EOL bir hedef (`net45` gibi) `QD-LEGACY-EOL-001` (Critical)
   üretir.
3. Mevcut tüm testler (klasik stil, modern stil) değişmeden geçer.
4. Golden Repo fixture'ı regresyonsuz geçer (fixture'da SDK-style net4x
   hedefi yok, bu yüzden etkilenmedi).

### Doğrulama

- `dotnet test tests/Qodrion.Worker.Tests` → 115/115 geçti (113 + 2
  yeni).
- `dotnet build --configuration Release` + `dotnet test --no-build
  --configuration Release` (tüm proje) → 464/464 geçti.
- Canlı doğrulama: Podman stack'inde gerçek bir fixture ile uçtan uca
  test edildi (bu görevi tetikleyen keşif).

### Sonuç

Tamamlandı. Gerçek bir fonksiyonel boşluk bulunup düzeltildi; ayrıca
test kapsamı genişletildi ki aynı sınıf bir hata gelecekte sessizce
tekrar oluşmasın.

Git izinleri: Değişiklik yapıldı; commit/push kullanıcı onayı bekliyor.
