# QODR-0169 — Yapılan testlerin listesi

Tarih: 2026-12-05 · Docker `dotnet/sdk:10.0` (+PostgreSQL, RabbitMQ).

| Test | Neden | İşe yaradığı | Sonuç / bulgu | Öneri |
|---|---|---|---|---|
| **Backend tam takım** | Regresyon | 1046 test | **1046/1046** (Api 714, Worker 324, WindowsAgent 8); kapsam Api %94,19 · Worker %92,36 | — |
| **Golden-scan (29 fixture)** | "precision/recall artar" kabul ölçütünü ÖLÇMEK | Önce/sonra karşılaştırma | 162→175; +14 doğru SEC-001 (P19 kaçırılanlar, Web/app.config), P17 FP elendi, yeni FP yok (14'ü elle doğrulandı) | n=29 küçük; QODR-0176 gerçek-repo ölçümü ile genişletin |
| `SecretScannerTests` pozitif (13 sağlayıcı biçimi + 9 genel) | Yeni kural kapsamı | Her biçim tek bulgu + doğru güven düzeyi | Geçti | Yeni sır biçimi geldikçe satır ekleyin |
| `SecretScannerTests` negatif (20) | FP koruması | `%VAR%`, `${}`, `$()`, `{{}}`, KeyVault, `aaaaaaaa`, `secretName:`, `.md`, GUID/URL | Geçti | — |
| Sır değeri çıktıda yok; yorum satırı; incremental; entropi kesin değerleri | Sızıntı/davranış kilidi | Yalnız SHA256; yorum bilinçli aranır | Geçti | — |
| **Sahte gitleaks ikilisi** (7 test) | Gerçek ikili indirilemedi (izin reddi) | Komut sözleşmesi, birleştirme/tekrar/ignore, `--redact`, bozuk rapor, hata/zaman aşımı fail-open, iptal | Geçti. **Bulgu:** betik taranan klasörde durunca yerleşik tarayıcıya sahte bulgu verdi → klasör dışına alındı | **GERÇEK ikiliyle doğrulama şart** (çıktı biçimi varsayımı) |
| `CachingOsvClientTests` (10) | OSV varsayılan açık → ağsız dayanıklılık | TTL, yalnız eksikler, stale-if-error, hata yazılmaz, bozuk dosya, iptal, varsayılan açık + opt-out | Geçti | Gerçek api.osv.dev denenmedi |
| `RoslynSemanticTests` (14) | Semantic iyileşmenin kanıtı (golden değişmedi) | BCL `ValidationContext` ≠ altyapı; kullanılmayan using ≠ ihlal; tam nitelikli başvuru; miras zinciri; DI parametresi; satır; >1500 dosya geri dönüşü | Geçti (ilk koşuda) | NuGet başvurulu gerçek çözümleme ayrı iş |
| NuGet.Config testi | Yeni XML kuralı | **Bulgu:** python heredoc `\b` → backspace; regex sessizce hiç eşleşmiyordu | Düzeltildi | Regex'i her zaman fsi/birim testle doğrulayın |
| `WorkerServiceRegistrationTests` | DI değişti (OSV önbellekli) | Beklenti `CachingOsvVulnerabilityClient` | Güncellendi | — |
| **Koşulmadı** | — | — | Gerçek gitleaks, gerçek api.osv.dev, E2E, GitHub CI, mutasyon | — |
