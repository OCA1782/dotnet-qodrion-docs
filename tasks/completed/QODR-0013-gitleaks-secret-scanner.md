## QODR-0013 — GitleaksSecretScanner Analyzer

Tür: Feature
Öncelik: P0
Tahmini efor: 0.5 gün
Parent: QODR-0011 (Sprint 2 planı)
Bağımlılık: QODR-0012 (Analyzer contract)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Worker`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1/v5.2.6.2 P0 analyzer seti; kural `QD-DOTNET-SEC-001`):
- Hardcoded secret/token/password/private key taraması. Gerçek `gitleaks`
  CLI'sine bağımlı olunmaz (bkz. QODR-0011'deki teknik not); regex tabanlı
  dahili desen seti kullanılır.

Kapsam:
- `Analyzers/GitleaksSecretScanner.cs`: dosya bazlı tarama, bilinen
  pattern'ler (AWS Access Key, generic API key/token ataması, private key
  header `-----BEGIN ... PRIVATE KEY-----`, connection string içinde açık
  şifre).
- Her eşleşme için `Finding` üretimi: `rule_id=QD-DOTNET-SEC-001`,
  `severity=Critical`, `evidence_type=redacted_snippet` (bulunan değerin
  kendisi **asla** finding içine açık yazılmaz — yalnızca maskelenmiş
  gösterim, örn. `AKIA****`).
- Binary dosyalar ve QODR-0008'deki ignore rules (bin/obj/.git/node_modules
  vb.) taramaya dahil edilmez.

Kapsam dışı:
- Git history taraması (yalnızca working copy dosyaları).
- Harici gitleaks binary/process çağrısı.

Kabul kriterleri:
1. Bilinen 3+ secret pattern'i doğru tespit edilir (fixture dosyalarla).
2. Temiz (secret içermeyen) fixture'da false positive üretilmez.
3. Bulunan secret değeri finding çıktısında **asla açık** görünmez
   (yalnızca maskelenmiş/redacted).

Doğrulama:
- `dotnet test` — fixture dosyalarla pozitif/negatif senaryo testleri.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

---

## Sonuç (2026-09-11)

Durum: **VERIFIED**

### Oluşturulanlar
- `Common/FileSystemWalker.cs`: `ProjectFingerprintScanner` (QODR-0008)
  ile paylaşılan dosya gezinme mantığı buraya çıkarıldı (kod tekrarını
  önlemek için — iki analyzer aynı ignore-rule farkındalıklı gezinmeye
  ihtiyaç duyunca bu refactor gerekçelendi).
- `Analyzers/GitleaksSecretScanner.cs`: AWS Access Key, private key
  header, generic secret/token/password ataması pattern'leri
  (`[GeneratedRegex]` ile derleme zamanı regex). Placeholder değer
  filtresi (`changeme`, `REPLACE_WITH...` vb.) false-positive'i azaltır.
- **Evidence_type = "redacted"**, yalnızca SHA256 `EvidenceHash` tutulur;
  gerçek secret değeri `Title`/`RemediationHint` içinde **hiç** yer almaz.

### Doğrulama sonuçları
| Kriter | Durum | Kanıt |
|---|---|---|
| 1. 3+ pattern doğru tespit edilir | ✅ VERIFIED | `DetectsAwsAccessKey`, `DetectsPrivateKeyHeader`, `DetectsGenericHardcodedPassword` |
| 2. Temiz fixture'da false positive yok | ✅ VERIFIED | `PlaceholderValues_DoNotProduceFalsePositives` |
| 3. Secret değeri finding'de açık görünmez | ✅ VERIFIED | Testte `Assert.DoesNotContain(secret, finding.Title/RemediationHint)` |
| Ek: ignore rules taramayı doğru daraltıyor | ✅ VERIFIED | `IgnoredDirectories_AreNotScanned` |

### Karşılaşılan ve çözülen hata
İlk regex (`password\s*[:=]...`) JSON'daki `"AdminPassword": "..."`
biçimini yakalayamadı çünkü anahtar adından hemen sonra kapanış tırnağı
(`"`) geliyordu, ardından `:`. Pattern
`password["']?\s*[:=]\s*["']?...` olarak düzeltildi (anahtar kelimeden
sonra opsiyonel tırnak eklendi).

### Test özeti (kümülatif)
`dotnet test` (tüm solution) → **36 Passed**, 0 Failed (15 Api + 21 Worker).

### Sonraki görev
QODR-0014 (ConfigSecurityAnalyzer).
