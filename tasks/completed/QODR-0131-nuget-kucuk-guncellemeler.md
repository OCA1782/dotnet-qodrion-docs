## QODR-0131 — NuGet Küçük Güncellemeleri

Tür: Bakım (küçük)
Öncelik: Low
Tahmini efor: <0.2 gün
Kaynak: QODR-0129 planının 2. alt görevi — bağımlılık tazeliği
denetiminde tespit edildi (2026-09-28).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Qodrion.Api.csproj`,
  `src/Qodrion.Worker/Qodrion.Worker.csproj`)

Kapsam:
- `Anthropic` 12.48.0 → 12.50.0 (Api).
- `QuestPDF` 2026.8.0 → 2026.9.1 (Api).
- `Microsoft.Extensions.Hosting` 10.0.10 → 10.0.12 (Worker).

Kabul kriterleri:
1. `dotnet build` her iki proje için de başarılı.
2. `dotnet test` (Api + Worker) regresyonsuz.

Doğrulama:
- `dotnet build`/`dotnet test`.
- Gerçek Podman stack: bir scan tetiklenip (Worker) ve bir rapor
  oluşturulup (Api, QuestPDF) normal çalıştığı canlı doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Sonuç

3 paket güncellendi. `dotnet test` → Api 347/347, Worker 113/113,
regresyonsuz. Gerçek Podman stack: bir scan tetiklendi (Worker,
Completed) ve bir PDF rapor oluşturuldu (Api, QuestPDF ile,
Completed) — ikisi de canlı doğrulandı.

Durum: Tamamlandı (2026-09-28).
