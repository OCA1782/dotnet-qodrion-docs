# QODR-0175 — Remediation dry-run: geçici sandbox + build, yerel dal önerisi

Durum: **uygulandı ve doğrulandı** (2026-12-05; backend 1073/1073, web 443/443; **GitHub CI ve E2E koşulmadı**). Kaynak: `architecture/qodr-0166-v61-izlenebilirlik-matrisi.md`, `architecture/qodr-0155-v6-1-uyum-denetimi.md`.

## Sorun
Dry-run yerinde (bellekte) şablon uygulayıp yalnızca söz dizimi parse ediyordu; build yoktu; her bulgunun diff'i bağımsızdı (aynı dosyada birden çok yamada satır ofsetleri yanlış); yerel dal önerisi yoktu.

## Uygulama
`RemediationProcessor.ProcessAsync` (Worker):
1. **Geçici kopya** (`RemediationSandbox`): kaynak klasör kopyalanır (bin/obj/.git/node_modules hariç); yamalar ve build **yalnızca kopyada**. **Kaynak klasöre hiçbir şey yazılmaz** (bin/obj dahil) — testle kanıtlı (içerik + dosya listesi + değişiklik zamanı parmak izi).
2. **Yığılmış yamalar:** bulgular dosya başına **alttan üste** uygulanır (üstteki satır numaraları kaymaz); şablon içeriği özgün dosyanın **satır sonu (CRLF/LF) ve son-satır-sonu** biçemine getirilir (aksi hâlde diff tüm dosyayı değişmiş gösterir).
3. **Gerçek birleşik diff** (`UnifiedDiff`, LCS + 3 satır bağlam, hunk birleştirme, "\ No newline" işareti): özgün ↔ yamalı dosya başına **tek** diff. **Gerçek `git apply` ile doğrulandı** (yığılmış 2 sır + Dockerfile, CRLF, sonu satır-sonsuz).
4. **Yama kaynağa uygulanıyor mu:** `git apply --check` (yazmaz; `GIT_CEILING_DIRECTORIES` ile üst depo keşfi kapalı → monorepo alt klasöründe de yollar bu klasöre göre). Uygulanmıyorsa `DryRunFailed`. git yoksa denetim atlanır.
5. **Build/test doğrulaması** (yamalı kopyada, QODR-0173 motoru): `Passed` → başarı; `BuildFailed`/`TestsFailed`/`TimedOut` → **`DryRunFailed`** + çıktı kuyruğu; ek olarak **baseline notu** (yalnızca arızada, ek bir build): "proje yama olmadan da derlenmiyor" ↔ "yama olmadan derleniyor — hata yamadan". `NotRun` (BuildTest kapalı/SDK yok) → söz dizimi doğrulamasıyla başarılı olabilir ama `BuildOutcome=NotRun` ve "Build doğrulanamadı" notu AÇIKÇA bildirilir (sessiz geçiş yok).
6. **Yerel dal önerisi** (başarıda): `git checkout -b qodrion/fix-<id8>` · `git apply qodrion-<id8>.patch` · `git add -A` · `git commit …` + "ana dala doğrudan itmeyin" uyarısı. Qodrion kaynağa yazmaz; komutları kullanıcı çalıştırır.
Mesaj/veri: `RemediationDryRunCompleted` + `BuildOutcome`, `BranchSuggestion` (opsiyonel → eski Worker/API uyumlu); `PatchRun.BuildOutcome/BranchSuggestion` (migration `20261205001233_AddPatchRunBuildOutcomeAndBranchSuggestion`); `PatchRunResponse` alanları; `DryRunFailed` audit'ine `BuildOutcome`. UI: plan sayfasında build sonucu satırı + "Yerel dal önerisi" kutusu. Worker DI: `IRemediationBuildVerifier` = `BuildTestRemediationVerifier`; eski sync `Process(...)` yalnızca söz dizimi (NoBuildVerifier) olarak korunur.

## Testler
- Worker `RemediationDryRunSandboxTests` (26): **kaynak klasör parmak izi değişmez** (yeni test dosyası dahil); sandbox silinir; build hatası → DryRunFailed (çıktı + baseline notu, dal önerisi yok) / yama öncesi de hatalı / TestsFailed / TimedOut; başarı → dal önerisi + yamalı kopyada build; NotRun açık bildirim; şablon hatası build'i çalıştırmaz; söz dizimi hatası build öncesi; **yığılmış yamalar + gerçek git apply**; CRLF; sonu satır-sonsuz; `git apply --check` doğru/yanlış bağlam; `MatchOriginalStyle`; `UnifiedDiff` birim (başlık, yeni dosya, hunk başlıkları, birleşme/ayrılma, tamamen değişen); **GERÇEK `dotnet build`**: ImplicitUsings kapalı projede yamanın eklediği `Environment.…` **CS0103 ile yakalanır** (söz dizimi denetimi yakalayamazdı) ve kaynak klasör dokunulmadan kalır; geçerli yama Passed; BuildTest kapalıyken NotRun; iptal.
- Api: `BuildOutcome/BranchSuggestion` saklama + yanıt, build hatası audit'i, eski mesajlar.
- Web: build sonucu/dal önerisi gösterimi (4 durum), `tsc`, ESLint.
Doğrulama (Docker): **backend 1073/1073** (Api 717, Worker 348, WindowsAgent 8; PostgreSQL+RabbitMQ; gerçek-dotnet testleri açık); satır kapsamı Api %94,20 · Worker %92,37 · WindowsAgent %82,49. **Web 443/443**, satır %94,55. OpenAPI anlık görüntüsü değişmedi (PatchRun DTO şemada yok).
Yolda yakalananlar: araç katmanı python içinde `\n` kaçışlarını bozdu (test dosyası yeniden düzeltildi); sayfa PatchRun'ı `/api/patch-runs/{id}`'den de çektiği için web testi iki rotayı birden taklit etmeli; eski test, yalnızca-söz-dizimi modunda "Build doğrulanamadı" notu istemediği için `NoBuildVerifier` notsuz.

## Kalanlar / sınırlar
- **Build, QODR-0173'ün operatör opt-in'ine bağlıdır** (`BuildTest:Enabled` + SDK'lı imaj; taranan kodu çalıştırır). Varsayılan imajda dry-run `NotRun` döner (yalnızca söz dizimi).
- Süreç düzeyi izolasyon: build kötü niyetli kod için kapsayıcı izolasyonu değildir (QODR-0173 güvenlik notları aynen geçerli).
- Dry-run süresi artar (kopya + restore/build/test; arızada ek baseline build). Büyük depolarda `BuildTest` zaman aşımları geçerli; sonuç UI'da 2 sn'de bir yenilenir.
- Kopya yalnızca ignore edilmeyen dosyaları alır; `.git` kopyalanmaz → `git apply --check` özgün klasörde (yazmadan) çalışır, dal oluşturma kullanıcıdadır.
- Şablonlar aynı dosyada çakışan yamalar için akıllı birleştirme yapmaz (ör. iki `DockerfileUser`); sıralı uygulanırlar.
