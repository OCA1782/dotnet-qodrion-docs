## QODR-0135 — Golden Repo Fixture'ını 9 Yeni Kuralı Kapsayacak Şekilde Genişletme

Tür: Test altyapısı (orta boy)
Öncelik: Medium
Tahmini efor: ~0.3 gün
Kaynak: Kullanıcının "devam" isteği üzerine Golden Repo precision/recall
ölçümünün yeniden doğrulanması istendi (2026-10-02). Doğrulama, QODR-0121'in
eklediği 9 kuralın (`QD-DOTNET-QUAL-001..005`, `QD-CICD-001/002`,
`QD-DOTNET-TEST-003/004`) fixture'da HİÇ tetiklenmediğini ortaya
çıkardı — mevcut 2 test hâlâ geçiyor (yeni analyzer'lar yanlış
pozitif üretmiyor) ama bu 9 kural için hiçbir precision/recall sinyali
yok. Kullanıcı fixture'ın genişletilmesini istedi.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`tests/Qodrion.Worker.Tests/GoldenRepo/GoldenRepoFixture.cs`,
  `tests/Qodrion.Worker.Tests/GoldenRepoPrecisionTests.cs`)

### Tasarım kararları

- **QUAL-001..005**: 4 yeni, ayrı dosya (`Maintainability/` altında) —
  her biri yalnızca HEDEFLENEN kuralı tetikleyecek şekilde minimal
  tutuldu (ör. complexity dosyası bir Controller DEĞİL, SQL/crypto/CORS
  deseni İÇERMİYOR — `RoslynArchitectureAnalyzer`/`SecurityAnalyzer`
  ile çapraz-kirlenme olmasın diye).
- **CICD-001/002 + TEST-004**: TEK bir yeni CI workflow dosyası
  (`.github/workflows/build.yml`, yalnızca `dotnet build` adımı) —
  secret-scan/dependency-scan/test-run anahtar kelimelerinin HİÇBİRİNİ
  içermiyor, bu yüzden 3 kuralı da (CICD-001, CICD-002, TEST-004) TEK
  dosyadan tetikliyor.
- **TEST-003**: Bunu tetiklemek YAPISAL olarak "en az bir test projesi
  var" durumunu gerektiriyor (bkz. `TestDiscoveryAnalyzer`'ın kendi
  mantığı) — bu da mevcut `QD-DOTNET-TEST-001` ("test projesi yok")
  bulgusunu DOĞAL olarak ortadan kaldırıyor (ikisi karşılıklı dışlayıcı
  durumlar). Yeni test projesi `coverlet.collector` İÇERİYOR ki
  `QD-DOTNET-TEST-005` (coverage aracı yok) da yanlışlıkla
  tetiklenmesin — yalnızca TEST-003 hedeflendi.
- **Manifest ve toplam sayı güncellendi**: 30 → 38 (TEST-001'in 1
  örneği kaldırıldı, 9 yeni kural eklendi: 30 - 1 + 9 = 38).

Kapsam dışı (bilinçli, önceden dokümante edilmiş, bugünün konusu değil):
- `QD-DOTNET-SEC-002..005` — bu fixture'da hiçbir zaman kapsanmadı
  (QODR-0054/0059/0085'ten beri bilinen bir sınırlama; gerçek
  tetikleyici desenler diğer kategorilerin dosyalarıyla çapraz
  kirlenme riski taşıdığından bu görevin kapsamına alınmadı).
- `QD-DOTNET-DEP-003` — `BuiltInRuleCatalog`'da bile yok (opt-in canlı
  OSV.dev sorgusuna bağlı, statik bir fixture ile ölçülemez, bilinçli
  olarak hiç kataloglanmadı).

Kabul kriterleri:
1. `GoldenRepo_ProducesExactlyExpectedFindings_NoUnexpectedRuleIds` —
   yeni manifest + 38 toplam ile geçer.
2. `GoldenRepo_CriticalHighPrecision_IsAtLeast85Percent` — GERÇEK (9
   yeni kuralı da içeren) bir precision sayısıyla geçer.
3. Hiçbir analyzer, hedeflenmeyen bir dosyada beklenmedik bir bulgu
   üretmez (mevcut test zaten bunu genel olarak doğruluyor).

Doğrulama:
- `dotnet test tests/Qodrion.Worker.Tests --filter GoldenRepoPrecisionTests`.
- Tam Worker test suite'i regresyonsuz.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Sonuç

Fixture, 9 yeni kuralı kapsayacak şekilde genişletildi (4 yeni
Maintainability dosyası + 1 CI workflow dosyası + 1 test projesi);
manifest 30→38 güncellendi. İlk denemede, hiçbir ek düzeltme
gerekmeden, her iki test de geçti — tasarımın (her dosyanın yalnızca
hedeflenen kuralı tetikleyecek şekilde minimal tutulması) çapraz
kirlenme olmadan doğru çalıştığını kanıtlıyor.

**Gerçek ölçülen sayılar** (geçici bir diagnostic ile elde edilip
hemen geri alındı): Critical/High alt kümesinde TP=16, FP=0, toplam=16
→ **precision %100** (35 kuralın 29'unu artık kapsayan GERÇEK bir
fixture üzerinden — önceki %85 iddiası yalnızca 20 kuralı kapsıyordu).
Toplam 38 bulgu, manifestle birebir eşleşti.

Kapsanmayan 6 kural (bilinçli, bu görevin kapsamı dışı):
`QD-DOTNET-SEC-002..005` (QODR-0054'ten beri bilinen sınırlama) +
`QD-DOTNET-TEST-001`/`005` (TEST-003 ile yapısal olarak karşılıklı
dışlayıcı, bu fixture'ın tasarımı gereği).

`dotnet test tests/Qodrion.Worker.Tests` → 113/113 geçti, regresyon yok.

Durum: Tamamlandı (2026-10-02).
