## QODR-0124 — Ölü Kod Temizliği: `RuleCatalog.cs` (Worker) Kaldırma

Tür: Temizlik (kod silme)
Öncelik: Low
Tahmini efor: <0.1 gün
Kaynak: QODR-0123 planının 1. alt görevi — kod tabanı sağlığı
araştırmasında tespit edildi (2026-09-25).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Worker/RuleCatalog/`)

### Doğrulama

`grep -rn "RuleCatalog\." src/Qodrion.Worker` (kendi dosyası hariç)
SIFIR sonuç döndü — hiçbir analyzer/message handler/orchestrator
`RuleCatalog.All`/`RuleCatalog.Get`'i çağırmıyor. Tek gerçek
kullanıcısı `tests/Qodrion.Worker.Tests/RuleCatalogTests.cs`.
`BuiltInRuleCatalog.cs` (Api) tarafından tamamen yerinden edilmiş
(Docker/Test/Maintainability/CI-CD kuralları dahil tüm 35 kuralı
kapsıyor, `RuleCatalog.cs` yalnızca ilk 20 P0 kuralı içeriyordu).

Kapsam:
- `src/Qodrion.Worker/RuleCatalog/RuleCatalog.cs` silinir.
- `src/Qodrion.Worker/RuleCatalog/RuleDefinition.cs` silinir (yalnızca
  `RuleCatalog.cs` tarafından kullanılıyordu).
- `tests/Qodrion.Worker.Tests/RuleCatalogTests.cs` silinir.
- `tests/Qodrion.Worker.Tests/GoldenRepo/GoldenRepoFixture.cs`'teki
  yorum referansı (varsa) güncellenir/kaldırılır.

Kabul kriterleri:
1. `dotnet build`/`dotnet test` — regresyonsuz (silinen testler hariç,
   toplam test sayısı 5 azalır — `RuleCatalogTests.cs`'in kendi testleri).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Sonuç

`RuleCatalog.cs`, `RuleDefinition.cs`, `RuleCatalogTests.cs` silindi.
`BuiltInRuleCatalog.cs`'in docstring'indeki `RuleCatalog.All`
referansları kaldırıldı; `GoldenRepoFixture.cs`'teki referans, artık var
olmayan bir sınıfa işaret etmesin diye tarihsel bağlam notuna
çevrildi (bu not ayrıca, SEC-002-005 boşluğunun QODR-0085'te
kapatıldığı ama golden repo dosya yapısının o tarihten sonra
güncellenmediğini de belgeliyor — ayrı, kapsam dışı bir bulgu).

`dotnet build` (Worker+Api) ve `dotnet test` (Worker: 113/113, 8 test
azaldı) regresyonsuz geçti.

Durum: Tamamlandı (2026-09-25).
