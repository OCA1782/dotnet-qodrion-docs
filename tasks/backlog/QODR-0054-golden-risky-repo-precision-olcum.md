## QODR-0054 — Golden Risky Repo Fixture + Precision Ölçüm Harness

Tür: Task
Öncelik: High
Tahmini efor: 1 gün
Parent: QODR-0053 (Sprint 8 planı)
Bağımlılık: Sprint 1-6 (mevcut analyzer'lar)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Worker`, yeni fixture repo)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 17, satır 3 — "Golden Risky Repo"):
"30 bilinçli ihlal: 6 kategori x 5 → Critical/High precision %85+."

Mevcut durum:
- `BuiltInRuleCatalog`'da (`src/Qodrion.Api/PolicyLite/BuiltInRuleCatalog.cs`)
  26 kural, 6 aktif kategori: `Architecture` (5), `Security` (5),
  `ConfigDependency` (5), `Legacy` (5), `DockerCi` (3), `Test` (3).
- Analyzer fixture testleri (Sprint 1-6) her kural için izole
  positive/negative örnekler içeriyor — ama bunlar tek dosyalık birim
  testler; gerçekçi, çok dosyalı bir "repo" simülasyonu yok.

Kapsam:
- Yeni bir fixture .NET solution (ör.
  `tests/fixtures/golden-risky-repo/` veya `tests/Qodrion.Worker.Tests`
  altında bir alt klasör — kesin konum bu görevde belirlenir): birkaç
  proje (bir Web API projesi, bir Domain/Infrastructure projesi, 1-2
  Dockerfile, kısmi bir test projesi) — toplam **30 bilinçli ihlal**,
  kategori başına 5 (`DockerCi`/`Test`'te kural tekrarıyla — bkz.
  QODR-0053 mimari kararı).
- Her ihlalin hangi `RuleId`'yi, hangi dosya/satırda tetiklemesi
  gerektiği bir manifest dosyasında (`expected-findings.json` benzeri)
  belgelenir.
- Precision ölçüm harness'i: mevcut analyzer pipeline'ını bu fixture
  repo üzerinde çalıştırıp üretilen bulguları manifest'le karşılaştıran,
  Critical/High precision hesaplayan bir entegrasyon testi/araç.
  Precision = (manifest'teki beklenen bulguyla eşleşen gerçek pozitif
  sayısı) / (üretilen tüm Critical/High bulgu sayısı).

Kapsam dışı:
- Recall ölçümü (bu fixture "temiz" bir repo değil, kasıtlı ihlal
  içerdiği için recall değil yalnızca precision anlamlıdır — recall
  gerçek repolarla ölçülür, bkz. QODR-0055).

Kabul kriterleri:
1. Fixture repo, manifestte belirtilen 30 ihlali içerir (6 kategori x 5,
   `DockerCi`/`Test` hariç diğer 4 kategoride her kural tam olarak 1 kez).
2. Precision harness, fixture üzerinde çalıştırıldığında Critical/High
   precision ≥ %85 raporlar.
3. Harness, gerçek pozitif ve yanlış pozitif sayılarını ayrı ayrı
   raporlar (precision hesabının şeffaf/denetlenebilir olması için).
4. Manifestte olmayan (beklenmeyen) bir bulgu üretilirse harness bunu
   açıkça "unexpected finding" olarak işaretler (sessizce yutulmaz).

Doğrulama:
- `dotnet test` — yeni bir entegrasyon testi, gerçek analyzer'ları
  fixture repo üzerinde çalıştırıp precision hesaplar ve ≥ %85
  assertion'ı yapar.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
