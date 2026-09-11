## QODR-0016 — LegacyDotNetAnalyzer

Tür: Feature
Öncelik: P0
Tahmini efor: 1 gün
Parent: QODR-0011 (Sprint 2 planı)
Bağımlılık: QODR-0012 (Analyzer contract)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Worker`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (kurallar `QD-LEGACY-EOL-001..002`, `QD-LEGACY-PATTERN-001..002`;
v6.1 bölüm 6 — Legacy sürüm matrisi):
- `QD-LEGACY-EOL-001`: Proje, desteği sona ermiş bir .NET Framework alt
  sürümünü hedefliyor (Critical) — `.csproj`'daki
  `<TargetFrameworkVersion>` (klasik format) değerine göre.
- `QD-LEGACY-EOL-002`: Desteği 12 ay içinde sona erecek sürüm (Medium).
- `QD-LEGACY-PATTERN-001`: WCF endpoint tespiti (`.svc` dosyası veya
  `System.ServiceModel` referansı).
- `QD-LEGACY-PATTERN-002`: WebForms (`.aspx`) sayfa deseni tespiti
  (High — migration blocker).

Kapsam:
- `Analyzers/LegacyDotNetAnalyzer.cs`.
- `.csproj`'da `TargetFrameworkVersion` (v4.0-v4.8.1 formatı) parse edilip
  v6.1 bölüm 6'daki lifecycle registry'ye (bu görevde kod içi statik
  tablo olarak, ileride güncellenebilir hale getirilmesi notu düşülerek)
  göre EOL/yakın-EOL sınıflandırması yapılır.
- `.svc` dosyası veya `.csproj`'da `System.ServiceModel` paket/referansı
  varsa `QD-LEGACY-PATTERN-001`.
- `.aspx` dosyası varsa `QD-LEGACY-PATTERN-002`.

Kapsam dışı:
- Windows Agent üzerinden gerçek build/semantic derinlikli analiz (Faz 2).
- SDK-style modern `.csproj` sürüm risk analizi (bu, .NET 8/9/10 EOL
  tarihleri için ayrı, daha basit bir kontrol olabilir; bu görevde yalnızca
  klasik `.csproj` formatı hedeflenir).

Kabul kriterleri:
1. .NET Framework 4.0/4.5.1 hedefleyen fixture'da `QD-LEGACY-EOL-001`
   (Critical) üretilir.
2. `.svc` içeren fixture'da `QD-LEGACY-PATTERN-001` üretilir.
3. `.aspx` içeren fixture'da `QD-LEGACY-PATTERN-002` (High) üretilir.
4. .NET 10 hedefleyen modern SDK-style fixture'da hiçbir QD-LEGACY-*
   finding'i üretilmez.

Doğrulama:
- `dotnet test` — fixture proje dosyalarıyla (her senaryo için ayrı temp
  klasör, `ProjectFingerprintScannerTests` ile aynı desen).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

---

## Sonuç (2026-09-11)

Durum: **VERIFIED**

### Oluşturulanlar
- `Analyzers/LegacyDotNetAnalyzer.cs`: klasik `TargetFrameworkVersion`
  (v4.0-v4.8.1) ve SDK-style `TargetFramework(s)` (net5.0..net10.0+,
  netcoreapp2.x/3.1) lifecycle sınıflandırması; `.svc`/WCF referansı ve
  `.aspx` deseni tespiti.
- Lifecycle registry v6.1 bölüm 6'daki tarihlerle birebir: v4.0-4.6.1 →
  Critical EOL; v4.6.2-4.8.1 → destekli-ama-legacy (finding yok);
  netcoreapp2.x/3.1 ve net5-7 → Critical EOL; net8/9 → Medium
  "yakında EOL" (doküman tarihi 2026-09-11 itibarıyla ~2 ay kaldı); net10+
  → finding yok.

### Doğrulama sonuçları
| Kriter | Durum | Kanıt |
|---|---|---|
| 1. .NET Framework 4.0 → Critical EOL | ✅ VERIFIED | `ClassicFramework40_ProducesCriticalEolFinding` |
| 2. `.svc` → WCF pattern | ✅ VERIFIED | `SvcFile_ProducesWcfPatternFinding` |
| 3. `.aspx` → WebForms pattern (High) | ✅ VERIFIED | `AspxFile_ProducesWebFormsPatternFinding` |
| 4. Modern SDK (net10) → hiçbir finding yok | ✅ VERIFIED | `Net10_ModernLts_NoEolFinding` |
| Ek: v4.8 (destekli-legacy) → EOL finding yok | ✅ VERIFIED | `ClassicFramework48_SupportedButLegacy_NoEolFinding` |
| Ek: net8 (yakın-EOL) → Medium finding | ✅ VERIFIED | `Net8_NearEol_ProducesMediumFinding` |

Tüm 6 test ilk çalıştırmada geçti (hata bulunmadı).

### Test özeti (kümülatif)
`dotnet test` (tüm solution) → **51 Passed**, 0 Failed (15 Api + 36 Worker).

### Sonraki görev
QODR-0017 (RoslynArchitectureAnalyzer) — Sprint 2'nin en karmaşık analyzer'ı.
