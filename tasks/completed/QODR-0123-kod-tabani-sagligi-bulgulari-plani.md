## QODR-0123 — Kod Tabanı Sağlığı Bulguları (Plan / İndeks)

Tür: Feature (5 alt görev, küçük-orta boy)
Öncelik: Medium
Tahmini efor: ~1 gün (5 alt görev)
Kaynak: Kullanıcının "devam" isteği üzerine başlatılan bir kod tabanı
sağlığı araştırması (güvenlik sertleştirme + test kapsamı boşlukları +
teknik borç + UX cilası, 4 kategori); 5 gerçek bulgu tespit edildi.
Kullanıcı hepsinin düzeltilmesini istedi (2026-09-25).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

### Araştırmanın bulguları (kayıt için)

Kod tabanı genel olarak olgunluğu için sağlam bulundu (CORS, frontend
XSS riski, empty-state/loading tutarlılığı, Policy endpoint test
kapsamı temiz çıktı) — 5 dar kapsamlı, izole bulgu:

1. **Login'de brute-force koruması yok** — `/api/auth/login`'de rate
   limiting hiç yok (`AddRateLimiter` hiçbir yerde kullanılmıyor).
2. **Güvenlik response header'ları yok** — CSP/X-Frame-Options/HSTS
   middleware'i eklenmemiş.
3. **JWT secret placeholder doğrulanmıyor** — `appsettings.json`'daki
   `"REPLACE_WITH_A_STRONG_SECRET..."` placeholder'ı yalnızca null
   olmadığı kontrol ediliyor, gerçek değeriyle karşılaştırılmıyor.
4. **`RuleCatalog.cs` (Worker) kesin ölü kod** — hiçbir üretim kod yolu
   kullanmıyor, yalnızca kendi testi tarafından hayatta tutuluyor;
   `BuiltInRuleCatalog.cs` (Api) tarafından tamamen yerinden edilmiş.
5. **Login'in inactive-user reddi test edilmemiş** — kod yolu var
   (`AuthEndpoints.cs`) ama hiçbir test kapsamıyor.

### Alt görevler (artan karmaşıklık sırasına göre)

| # | Task ID | Başlık | Boyut | Durum |
|---|---|---|---|---|
| 1 | QODR-0124 | Ölü kod temizliği: `RuleCatalog.cs` (Worker) kaldırma | Çok küçük | tamamlandı |
| 2 | QODR-0125 | Login inactive-user reddi için test ekleme | Çok küçük | tamamlandı |
| 3 | QODR-0126 | JWT secret placeholder doğrulama guard'ı | Küçük | tamamlandı |
| 4 | QODR-0127 | Güvenlik response header'ları middleware'i | Küçük | tamamlandı |
| 5 | QODR-0128 | Login endpoint'ine rate limiting | Orta | tamamlandı |

Bağımsız 5 alt görev; artan karmaşıklık sırasına göre yapılıyor.

### Git izinleri

- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Not

Bu plan dosyası bir indekstir; her alt görev kendi `QODR-01XX`
dosyasında detaylandırılacaktır.
