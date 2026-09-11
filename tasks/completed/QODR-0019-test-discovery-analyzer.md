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

---

## Sonuç (2026-09-11)

Durum: **VERIFIED**

### Oluşturulanlar
- `Analyzers/TestDiscoveryAnalyzer.cs`: test projesi tespiti (isim +
  xunit/nunit/mstest paket referansı heuristiği), coverage aracı tespiti
  (coverlet), `*Service.cs` ↔ `*ServiceTests.cs` eşleştirmesi.

### Doğrulama sonuçları
| Kriter | Durum | Kanıt |
|---|---|---|
| 1. Test projesi yok → TEST-001 | ✅ VERIFIED | `NoTestProject_ProducesTest001` |
| 2. Test var + coverlet yok → TEST-005 | ✅ VERIFIED | `TestProjectWithoutCoverage_ProducesTest005` |
| 3. `*Service.cs` ↔ test eşleşmemesi → TEST-002 | ✅ VERIFIED | `ServiceWithoutTest_ProducesTest002` |
| Ek: İyi test edilmiş proje → finding yok | ✅ VERIFIED | `WellTestedProject_ProducesNoFindings` |

### Test özeti (kümülatif — Sprint 2 sonu)
`dotnet test` (tüm solution) → **65 Passed**, 0 Failed (15 Api + 50 Worker).

### Sprint 2 durumu
QODR-0019 ile Sprint 2'nin planlanan 8 alt görevinin (0012-0019) tamamı
tamamlandı. v6.1 Sprint 2 DoD'si ("en az 15 kural fixture testi geçer")
büyük farkla aşıldı: **45 kural tanımlı, 65 test (tamamı geçiyor)**.

### Sonraki adım
Kullanıcının Sprint 1'in açık risklerini (Podman/Node.js) doğrulaması,
ardından Sprint 3 (Finding & Risk Engine) planlaması.
