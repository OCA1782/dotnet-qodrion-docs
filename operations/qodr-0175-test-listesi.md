# QODR-0175 — Yapılan testlerin listesi

Tarih: 2026-12-05 · Docker `dotnet/sdk:10.0` (+PostgreSQL, RabbitMQ), web host Node.

| Test | Neden | İşe yaradığı | Sonuç / bulgu | Öneri |
|---|---|---|---|---|
| **Backend tam takım** | Regresyon | 1073 test | **1073/1073** (Api 717, Worker 348, WindowsAgent 8); kapsam Api %94,20 · Worker %92,37 | — |
| **Web tam takım** | Regresyon | 443 test | **443/443**, satır %94,55; tsc/ESLint temiz | — |
| Kaynak klasör parmak izi (içerik+liste+mtime) | Kabul ölçütü: kaynak DEĞİŞMEZ | Yeni test dosyası dahil hiçbir şey yazılmıyor | Geçti | — |
| Build hatası → DryRunFailed; TestsFailed; TimedOut; baseline notu | Kabul ölçütü: build hatası dry-run'ı düşürür; hatanın yamadan mı projeden mi geldiği | Sahte doğrulayıcıyla her dal | Geçti | — |
| **Gerçek `dotnet build`**: ImplicitUsings kapalı proje + SecretPlaceholder | Söz dizimi denetiminin göremediği hata | **CS0103 yakalandı**, DryRunFailed, kaynak (bin/obj dahil) dokunulmadı | Geçti — özelliğin asıl değeri | Şablonlara gerekli `using`'i ekleyen akıllılık ayrı iş |
| Gerçek `git apply` ile yığılmış yamalar (2 sır + Dockerfile), CRLF, sonu satır-sonsuz | Diff'in gerçekten uygulanabilirliği | `git apply --check` ve `apply` sonucu beklenen içerik | Geçti | — |
| `UnifiedDiff` birim (hunk başlıkları, birleşme/ayrılma, /dev/null) | Elle diff üretimi hata kaynağı | Hunk sayıları | Geçti (1 test beklentim hatalıydı: ekleme hunk'ı `-4,6 +4,7`) | — |
| `CheckPatchAppliesAsync` doğru/yanlış bağlam | Kaynağa uygulanma denetimi | Yanlış bağlam reddedilir | Geçti | git yoksa denetim atlanır (belgeli) |
| NotRun açık bildirim; şablon hatası build'i çalıştırmaz; iptal | Sessiz geçiş yok, kaynak israfı yok | — | Geçti | — |
| Api consumer (alan saklama, audit, eski mesaj) | Mesaj sözleşmesi geriye dönük uyum | — | Geçti | — |
| Web dry-run sayfası (4 durum) | Kullanıcı build sonucunu/dal önerisini görür | **Bulgu:** sayfa PatchRun'ı `/api/patch-runs/{id}`'den de çekiyor → test iki rotayı taklit etmeli | Geçti | — |
| **Koşulmadı** | — | — | E2E, GitHub CI, mutasyon, SDK'lı imajla canlı yığın | — |
