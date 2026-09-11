## QODR-0019 — TestDiscoveryAnalyzer

Tür: Feature
Öncelik: P1
Tahmini efor: 0.5 gün
Parent: QODR-0011 (Sprint 2 planı)
Bağımlılık: QODR-0012 (Analyzer contract)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Worker`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (kurallar `QD-DOTNET-TEST-001, 002, 005`; 003/004 Sprint 3'e
bırakılabilir — CI/runtime sinyali gerektirir, bu sprintte yok):
- 001: Test projesi yok.
- 002: Public service için test yok (heuristik: `*Service.cs` sınıfına
  karşılık gelen `*ServiceTests.cs` yoksa).
- 005: Test coverage aracı yapılandırılmamış (`.csproj`'da coverlet vb.
  paket referansı yoksa).

Kapsam:
- `Analyzers/TestDiscoveryAnalyzer.cs`: proje kökünde `*.Tests.csproj`
  veya `xunit`/`nunit`/`MSTest` paket referansı arar; yoksa
  `QD-DOTNET-TEST-001`.
- Basit isim eşleştirmesiyle `*Service.cs` ↔ `*ServiceTests.cs`
  kontrolü (002).
- Coverlet/coverage paket referansı kontrolü (005).

Kapsam dışı:
- CI pipeline'da test'in son 90 günde çalışıp çalışmadığı (`QD-DOTNET-TEST-004`
  — runtime/CI sinyali gerektirir, Sprint 3+).
- Kritik iş akışı entegrasyon testi tespiti (`QD-DOTNET-TEST-003` —
  "kritiklik" iş bağlamı gerektirir, risk modeliyle birlikte Sprint 3'te).

Kabul kriterleri:
1. Test projesi olmayan fixture'da `QD-DOTNET-TEST-001` üretilir.
2. Test projesi + coverlet referansı olan "iyi" fixture'da hiçbir
   TEST-* finding'i üretilmez.
3. `*Service.cs` olup karşılık gelen test dosyası olmayan fixture'da
   `QD-DOTNET-TEST-002` üretilir.

Doğrulama:
- `dotnet test` — fixture proje yapılarıyla.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
