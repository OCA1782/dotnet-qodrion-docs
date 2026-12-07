# Qodrion — Devir Notu

**Yeni bir session'ın kaldığı yerden devam edebilmesi için periyodik güncellenen aktarım notu.** Önce bu dosya, sonra `architecture/qodr-0160-onleme-onerileri-ve-uygulama-plani.md` ve ilgili `tasks/` dosyaları okunmalı.
Önceki sürüm (2026-11-29, QODR-0155/0156/0157 dönemi) tarihi kayıttır: docs repo git geçmişinde `d12c5ce`.

**Son güncelleme: 2026-12-07 (QODR-0182: çok tarama kökü `QODRION_SCAN_ROOT_2..4` + Gözat taşma düzeltmesi — `tasks/completed/QODR-0182-coklu-tarama-koku-ve-secici-duzeltmesi.md`; önceki: QODR-0181: oturum süresi uyarısı + `/api/auth/refresh` ile uzatma — `tasks/completed/QODR-0181-oturum-suresi-uyarisi-ve-uzatma.md`; önceki: QODR-0180: Local Klasör "Gözat" seçicisi eklendi — `tasks/completed/QODR-0180-klasor-secici-gozat.md`; GitHub CI faturalama nedeniyle başlamıyor, kodla ilgisiz). Önceki: 2026-12-05 (QODR-0179 uygulandı; QODR-0167..0179 backlog bitti) — durum: Faz 0–6 (QODR-0158..0166) ve final kapsamlı test tamamlandı (bkz. `architecture/qodr-0160-final-test-raporu.md`); kalan iş yok (backlog boş; yeni adaylar QODR-0179 sonundaki "Kalanlar").**

## 0. Kimlik ve konum
- Code repo: `D:\OCA-TAXTEN\GIT-PROJECTS\DOTNET\dotnet-qodrion` (GitHub `OCA1782/dotnet-qodrion`, private)
- Docs repo: `D:\OCA-TAXTEN\GIT-PROJECTS\DOTNET\dotnet-qodrion-docs` (GitHub `OCA1782/dotnet-qodrion-docs`, private)
- Kalıcı kurallar: docs repo `CLAUDE.md`. Commit/push varsayılanı "hayır"; bu turda kullanıcı **açıkça** commit+push verdi. Commit mesajlarında Claude/Co-Authored-By izi yok.
- Stack: .NET 10 (`Qodrion.Api` + `Worker` + `WindowsAgent`), Next.js 16 + React 19 (`web/`), PostgreSQL, RabbitMQ. Otorite: v6.1 analiz dokümanı (`analysis/`).
- Ana makinede yalnız .NET SDK 8/9 var → backend derleme/test **Docker** ile (`mcr.microsoft.com/dotnet/sdk:10.0`); web testi host Node veya `node:20` ile.

## 1. Şu ana kadar yapılanlar (özet)
| Görev | İçerik | Belge |
|---|---|---|
| QODR-0155/0156/0157 | v6.1 uyum denetimi + 5 güvenlik düzeltmesi, web lockfile/lint | `architecture/qodr-0155-…`, `tasks/completed/` |
| QODR-0158 | Approver-only yetki, DataProtection kalıcılığı, web lockfile | `tasks/completed/QODR-0158-…` |
| QODR-0159 | Kapsamlı test, ≥%90 kapsam, 6 gerçek hata düzeltmesi (çapraz-tenant dahil) | `tasks/completed/QODR-0159-…` |
| QODR-0160 | Outbox, idempotent tüketiciler, AI sağlayıcı baseUrl, Program.cs DI çıkarımı, Playwright E2E, compose port/CORS düzeltmesi, plan dokümanı | `tasks/completed/QODR-0160-…`, `architecture/qodr-0160-…` |

Ölçümler (FİNAL): backend 685 test, satır %92,9 / dal %83,3; web 411 test, satır %92,75; API E2E 70/70; Playwright 12/12; mutasyon %77,7 (eski ölçümler: QODR-0161 sonu 598 test / %92,8); web 398 test, satır %92,7 / dal %81,2; canlı API E2E 70/70; Playwright 5/5.

## 2. Fazlı plan durumu
Plan: `architecture/qodr-0160-onleme-onerileri-ve-uygulama-plani.md`. Faz bitince bu tablo ve o dokümanın §5'i güncellenir, commit+push yapılır.

| Faz | Görev | Durum |
|---|---|---|
| 1 Veri kaybı + güvenlik | QODR-0161 | **tamamlandı** |
| 2 Yapılandırma + operasyon | QODR-0162 | **tamamlandı** |
| 3 Sınır doğrulama + sözleşme | QODR-0163 | **tamamlandı** |
| 4 Test kalitesi | QODR-0164 | **tamamlandı** |
| 5 Gözlemlenebilirlik + tedarik zinciri | QODR-0165 | **tamamlandı** |
| 6 Spec uyumu | QODR-0166 | **tamamlandı** (kalan sapmalar QODR-0167..0178 backlog) |

Kullanıcının talimatı: fazları sırayla uygula; her faz sonunda docs + DEVIR-NOTU güncelle, commit+push; hepsi bitince kapsamlı test koş.

## 3. Test / doğrulama nasıl çalıştırılır
- **Backend (Docker, RabbitMQ + PostgreSQL ile):** ağ `qtest`; `rabbitmq:4-alpine` (`qrabbit`), `postgres:17` (`qpg`, `POSTGRES_PASSWORD=pw`). Ortam: `QODRION_TEST_RABBITMQ_HOST=qrabbit`, `QODRION_TEST_POSTGRES="Host=qpg;Username=postgres;Password=pw;Database=postgres"`. Komut: `dotnet test Qodrion.slnx -m:1 --settings tests/coverlet.runsettings --collect:"XPlat Code Coverage"`. **Aynı anda iki koşu başlatma** (paylaşılan kuyruklar; flake nedeni).
- **Web:** `cd web && npx vitest run` (host) veya `npm run test:coverage` (eşikler `vitest.config.mts`); lint `npm run lint`; build `npm run build`.
- **E2E (gerçek tarayıcı):** `e2e/README.md`. Temiz compose yığını + `npx playwright test`. Yığın portları özelleştirilebilir (`API_PORT`/`WEB_PORT`).
- **CI:** `.github/workflows/ci.yml` — dotnet-build (kapsam kapısı %90), web-build (kapsam eşiği), e2e (Playwright). Yeni işler push sonrası doğrulanmalıdır.

## 4. Bilinen açık konular
- Worker→Agent build yayını best-effort (bilinçli; Worker'ın DB'si yok).
- Faz 1'de eklenenler: outbox kira talebi, StuckJobReconciler, DeadLetter (`*.dead`), `/api/ops/messaging`, EF tenant global filtresi, endpoint sözleşme testi. Dead-letter'daki mesajları yeniden işleme aracı henüz yok (elle inceleme).
- v6.1 sapmaları (Differential scan, scanMode, child-process izolasyonu, AST slicer, redaction/hallucination guard, FindingEvidence/RepositorySnapshot, yapılandırılabilir retention, RollbackGuidanceShown, Build/Test→Block, AcceptedRisk azami süre) → Faz 6.
- SecurityAnalyzer SEC-005 data-flow izlemiyor (eski QODR-0157 notu); decrypt edilmiş Git PAT kısa süre RabbitMQ'da düz metin (kabul edilmiş trade-off; outbox'ta DataProtection ile şifreli saklanır).
- `npm audit` bağımlılık uyarıları (Faz 5).

- Faz 2 eklenenler: StartupConfigValidator (Development dışında DataProtection:KeysPath zorunlu), `/health/live|ready`, compose api healthcheck, web `/config.js` runtime config (`QODRION_API_BASE_URL`), `MigrationRunner` (pg_advisory_lock), CI `compose-lint` işi.
- **İki açıklanamayan tekil flake** (Viewer_CannotArchiveProject, PromptRunRetention…WithinRetention) — izole koşuda geçiyor; kök neden araştırması Faz 4'te.
- CI `e2e` işi `ubuntu-24.04`'e sabitlendi (Playwright ubuntu 26.04 desteklemiyor); push sonrası yeşil olduğu doğrulanmalı.

- Faz 3 eklenenler: DTO uzunluk sınırları + `AddValidation`, global exception handler (problem+json, stack sızmaz), OpenAPI anlık görüntüsü (`web/lib/generated/openapi.json`, `npm run gen:api`), derleme zamanı kontrat kilidi (`npm run typecheck`), zod çalışma zamanı doğrulaması (`web/lib/schemas.ts`), `error.tsx` sınırları, boş-catch yasağı testi. **API değişince:** `QODRION_UPDATE_OPENAPI=1 dotnet test --filter OpenApiDocument` + `cd web && npm run gen:api`.
- **Flake kök neden ipucu:** 3 tekil test flake'i (Viewer_CannotArchiveProject, PromptRunRetention…, Admin_CanCreateAndListProject) HEP başka bir ağır işlemle (web testleri, derleme, e2e) eşzamanlı koşuda görüldü; tek başına koşulan tam backend takımı 622/622 geçti. Yani CPU çekişmesinde zamana duyarlı testler. Faz 4: bu testleri bulup zaman bağımlılığını gider (`TimeProvider`, bekleme/timeout payı). Backend tam koşusunu ayrı, başka yük yokken yapın.

- Faz 4 eklenenler: `QODRION_QUEUE_PREFIX` kuyruk yalıtımı, `TimeProvider`, Stryker.NET (`mutation.yml`, ilk skor %61,5 → öldürücü testler eklendi, yeniden ölçüm sonucu aşağıda), diff-cover PR kapısı, E2E rol matrisi, CI'da TRX artifact. Flake'ler yük altında yeniden üretilemedi (kanıtlı kök neden yok).
- **Mutasyon yerel koşusu:** Docker'da `dotnet tool install -g dotnet-stryker` + `cd tests/Qodrion.Api.Tests && dotnet stryker` (~40 dk).

- Faz 5 eklenenler: OpenTelemetry + `QodrionMetrics`, korelasyon kimliği (`X-Correlation-Id`, `x-correlation-id`), Dependabot/CodeQL/Trivy/audit (`security.yml`), DataProtection sertifika şifreleme + rotasyon (`operations/dataprotection-anahtar-rotasyonu.md`), `operations/gozlemlenebilirlik.md`. **Next.js 16.5.0'a yükseltildi (critical açıklar kapandı)**, Playwright 1.65.2. Mutasyon skoru ölçümü: %61,5 → %79,0.
- **Push sonrası doğrulanacak (henüz GitHub'da koşmadı):** `security.yml` (CodeQL, Trivy, audit), `mutation.yml` (elle tetikle), `ci.yml` değişen-satır kapısı (yalnız PR).

- Faz 6 eklenenler: `DotNetLifecycleRegistry` (tarih duyarlı; .NET 8/9 artık EOL-001), `RetentionOptions` (`Retention:*`), audit DB trigger (`AuditLogAppendOnlyTrigger`), `architecture/qodr-0166-v61-izlenebilirlik-matrisi.md`, backlog QODR-0167..0178 (kalan v6.1 sapmaları), `.github/pull_request_template.md`, `.github/CODEOWNERS`.
- GitHub branch protection: denendi, **Free plan + özel repo nedeniyle 403** (bkz. aşağıdaki not); karar bekleyen bir şey yok.
- **Kalan iş = backlog QODR-0167..0178** (büyük v6.1 sapmaları). Her biri başlarken matristeki satırı ve PR şablonunu kullan.

- **Final test sonrası eklenenler:** Golden Repo testi sabit referans tarihe bağlandı (tarih duyarlı lifecycle ile takvim kırılması); `security.yml` düzeltmeleri (Trivy resmi imaj, CodeQL `actions: read` + artifact); web imajından npm kaldırıldı (Trivy CRITICAL), Next `node` ile başlar. **Push sonrası GitHub'da `Security` iş akışının yeşil olduğu doğrulanmalı.**
- Komutlar: backend `docker run ... bash cov.sh` benzeri (bkz. §3); mutasyon `dotnet stryker` (~35 dk); web `npm run test:coverage`; E2E `e2e/README.md`.

- **QODR-0167 tamamlandı** (Differential Scan Lite + scanMode; bkz. `tasks/completed/QODR-0167-…`). Açık notların analizi/kararları: `architecture/qodr-0167-acik-notlar-analizi-ve-kararlar.md` (flake kök nedeni bulundu, Dependabot toplu karar, Node 24, branch protection).
- **QODR-0174 tamamlandı (2026-12-04):** kabul ölçütleri denetlendi; eksikler giderildi (HTTP sınır testleri, audit `ExpiresAt`, UI testi). Backend 732/732 (Docker). Karar: tenant ayarı yerine global `Governance:SuppressionMaxDays` (bkz. `tasks/completed/QODR-0174-…`).
- **QODR-0171 uygulandı (2026-12-04, COMMIT'SİZ — kullanıcı onayı bekliyor):** `FindingEvidences`, `RepositorySnapshots`, `RiskScore.ScopeType/ScopeId/ThresholdsJson` + migration `20261204165440_AddFindingEvidenceRepositorySnapshotRiskScope` (geri doldurmalı), Worker `GitRepositoryInfo` (commit/dal), API/OpenAPI/UI (bulgu detayında kanıt, scan'de commit/dal), raporlar kanıtı yeni modelden okur. Sapmalar: dosya dizini özeti (FileCount+SHA256; tam dizin `ScanRun.FileHashesJson`'da), `redacted_snippet` Worker'da boş (QODR-0170). Doğrulama: backend **749/749** (Docker + PostgreSQL, migration testi dahil), web **422/422** (satır %93,98), lint+typecheck temiz; E2E koşulmadı. Ayrıntı: `tasks/completed/QODR-0171-…`.
- **QODR-0173 uygulandı (2026-12-05, COMMIT'SİZ — kullanıcı onayı bekliyor):** gerçek Blast Radius (`ProjectReference` grafı) + ölçülen Test Coverage Risk, kategori skoru, beş gate (`GateMatrix`; Policy bilgi amaçlı), Build/Test→Block, Worker `BuildTestRunner` (operatör opt-in'li `BuildTest:Enabled`, SDK'lı imaj gerekir, ortam temizlenir, kopya+zaman aşımı+süreç ağacı), migration `20261204212628_AddBuildTestGatesAndCategoryScores`, API/OpenAPI/UI. Doğrulama: backend **830/830**, web **434/434**, mutasyon **%83,81**; E2E/CI koşulmadı. **UYARI:** build/test taranan kodu çalıştırır; güvenilmeyen kod için ayrı sandbox gerekir (görev adayı). Ayrıntı: `tasks/completed/QODR-0173-…`, `operations/qodr-0173-test-listesi.md`.
- **QODR-0170 uygulandı (2026-12-05, COMMIT'SİZ — kullanıcı onayı bekliyor):** ortak `SecretRedactor` (JWT/Bearer/URL kimliği/bağlantı dizesi/TC/IBAN…), Worker AST dilimleyici (`CodeSliceExtractor` → `FindingEvidence.RedactedSnippet`; SEC-001'de dilim yok), AI bağlamı+prompt v4, yapısal hallucination guard (`AiGroundingValidator`), Türkçe yasaklı öneri, UI Stub uyarısı (`AiCompletionResponse.model/isStub`), **Anthropic SDK 12.50.0→13.17.0** (Dependabot ignore kaldırıldı). **UYARI:** SDK 13 API anahtarını `Authorization: Bearer` ile gönderiyor — gerçek Anthropic ile doğrulanmadı, canlıdan önce duman testi şart. Doğrulama: backend **945/945**, web **439/439**; E2E/CI/mutasyon koşulmadı. Ayrıntı: `tasks/completed/QODR-0170-…`, `operations/qodr-0170-test-listesi.md`.
- **QODR-0168 uygulandı (2026-12-05, COMMIT'SİZ — kullanıcı onayı bekliyor):** analyzer'lar varsayılan olarak ayrı child process'te (`AnalyzerIsolation:Enabled`, zaman aşımı 300 sn, bellek 1024 MB, çıktı 64 MB, ortam temiz); çökme/zaman aşımı → o analyzer Failed, scan PartialCompleted + Reason. Doğrulama: backend **965/965** (gerçek StackOverflow/sonsuz döngü/bellek testleri dahil); E2E/CI/süre ölçümü yok. Ayrıntı: `tasks/completed/QODR-0168-…`.
- **QODR-0169 uygulandı (2026-12-05, COMMIT'SİZ — kullanıcı onayı bekliyor):** genişletilmiş yerleşik sır kuralları (+opsiyonel gerçek gitleaks, `--redact`, fail-open; Dockerfile'da checksum'lı opsiyonel kurulum), Roslyn semantic compilation (ARCH-00x; satır numaraları), **OSV varsayılan AÇIK** (önbellekli, fail-open; opt-out `CveLookup__Enabled=false`; dış ağa paket kimliği+sürüm gider). Golden: 162→175 bulgu (+14 doğru SEC-001, P17 FP elendi). Doğrulama: backend **1046/1046**. **GERÇEK gitleaks ikilisi çalıştırılamadı** (indirme/çalıştırma izni reddedildi) — sahte ikiliyle test edildi; gerçekle bir kez doğrulanmalı. Ayrıntı: `tasks/completed/QODR-0169-…`, `operations/qodr-0169-test-listesi.md`.
- **QODR-0175 uygulandı (2026-12-05, COMMIT'SİZ — kullanıcı onayı bekliyor):** remediation dry-run artık geçici kopyada (kaynak klasör DEĞİŞMEZ — testli), yığılmış yamalar alttan üste, gerçek birleşik diff (`git apply --check`), yamalı kopyada `dotnet build/test` (BuildFailed/TestsFailed/TimedOut→DryRunFailed; BuildTest kapalı/SDK yoksa `NotRun` açıkça bildirilir), başarıda yerel dal önerisi. Migration `…AddPatchRunBuildOutcomeAndBranchSuggestion`, UI build sonucu + dal önerisi. Doğrulama: backend **1073/1073**, web **443/443**; E2E/CI koşulmadı. Ayrıntı: `tasks/completed/QODR-0175-…`, `operations/qodr-0175-test-listesi.md`.
- **QODR-0176 uygulandı (2026-12-05, COMMIT'SİZ — kullanıcı onayı bekliyor):** etiketli korpus repoda (zip + `labels.json` elle triyajlı doğruluk kümesi + `thresholds.json`), `CorpusPrecisionRecallTests` gerçek precision/recall (precision %98,3, Critical/High %98,1, recall eşlenebilir %92,5, tümü %64,7), eşik altı CI kırar, rapor step summary/artifact, performans bütçesi (toplam ≤15 sn; ölçülen ~2 sn). **Gerçek hata düzeltildi:** `FileSystemWalker` artık ordinal sıralı (çıpa dosyalar makineden makineye değişiyordu). Doğrulama: backend **1091/1091**; CI/E2E koşulmadı; **korpus sentetik — gerçek repolarda ölçülmedi**. Ayrıntı: `tasks/completed/QODR-0176-…`, `operations/qodr-0176-test-listesi.md`.
- **QODR-0177 uygulandı (2026-12-05, COMMIT'SİZ — kullanıcı onayı bekliyor):** SEC-005 artık veri akışı (taint) analizi: etiketler REQ/P{i}/UNK, yayılım (değişken, StringBuilder, Format/Join, yardımcı metotlar dosyalar arası, Minimal API), tür bilgisiyle int/Guid/enum temiz, EF `FromSql*` sink değil; sink başına bulgu + satır + iz. Etiketli birim korpusu 31 zafiyetli/26 güvenli: recall %100, FP %0 (kendi vakalarımız). Korpus: P03/P18 kaçırılanlar kapandı, yeni FP yok, golden 179. Belgeli sınırlar: alan akışı, beyaz liste, akış-duyarsızlık. Doğrulama: backend **1161/1161**; CI/E2E koşulmadı. Ayrıntı: `tasks/completed/QODR-0177-…`, `operations/qodr-0177-test-listesi.md`.
- **QODR-0178 uygulandı (2026-12-05, COMMIT'SİZ — kullanıcı onayı bekliyor):** korelasyon kimliği artık ortam (AsyncLocal) değer: işlenen mesajdan yayınlanan her mesaj `x-correlation-id` + W3C `traceparent` taşır (Worker/Agent sonuçları, outbox); API sonuç tüketicileri scope+span açar; Worker/Agent OpenTelemetry (metrik+iz; OTLP `OTEL_EXPORTER_OTLP_ENDPOINT`). Yeni `tests/Qodrion.Integration.Tests` (extern alias ApiAsm/WorkerAsm): gerçek RabbitMQ'da API→Worker→API zincirinde tek kimlik, loglarda izlenebilir. Doğrulama: backend **1180/1180**; CI/OTLP toplayıcı/E2E koşulmadı. Ayrıntı: `tasks/completed/QODR-0178-…`, `operations/qodr-0178-test-listesi.md`.
- **QODR-0179 uygulandı (2026-12-05, COMMIT'SİZ — kullanıcı onayı bekliyor):** golden-scan'in bulduğu 11 kural hatası + seçili yeni kurallar. Xmlns'den bağımsız XML sorguları (EOL-001/PATTERN-001 klasik csproj), CI yorum süzgeci + Jenkins/CircleCI/Bitbucket, semantic `.Result` (QUAL-005), Tarjan SCC ARCH-005 + `Directory.Build.props/targets`, controller benzeri/segment tabanlı katman tespiti, SEC-002 partial+kalıtım+minimal API, tolerant JSON + CONFIG-004, Dockerfile.*/container-only, Password/AccountKey/Türkçe anahtarlar, SEC-001↔CONFIG-001/003 dedupe. Yeni kurallar: SEC-006 (TLS), SEC-007 (güvensiz Random), SEC-008 (Html.Raw/MarkupString), SEC-004 uzatma (ECB, HashAlgorithmName), CONFIG-004/005, DEP-004 (kayan sürüm + Central Package Management), CICD-003. golden 162→211 bulgu (triyajlı), korpus precision %99,5 / eşlenebilir recall %96,8 (eşikler sıkılaştı), **performans bütçesi 15 s/10 s → 30 s/20 s gevşetildi** (paralel tam çözüm koşusunda 23 s ölçülüyordu; tekil koşu ≈6 s, taban 5,9 s). Doğrulama: backend **1199/1199**, web 443/443; GitHub CI/gerçek gitleaks/E2E koşulmadı. Ayrıntı: `tasks/completed/QODR-0179-…`, `operations/qodr-0179-test-listesi.md`.
- **Sıradaki backlog:** boş (QODR-0167..0179 bitti). Yeni adaylar: taint tabanlı komut/path/SSRF/XXE (P18), gizlenmiş sırlar (P19), performans/güvenilirlik (P25), gizlilik/PII (P26), NoWarn/NuGetAudit gizleme (P27), git geçmişi (P29), `.csx/.vb/.fs`, typosquat/http NuGet kaynağı, docker-compose taraması. Her görev: PR şablonu + matris + DEVIR güncellemesi + commit/push.
- Docker Desktop bellek baskısı altında takılabiliyor (WSL ~4 GB): ağır koşuları (web coverage + backend + E2E) **sıralı** çalıştırın.
- **Kapsam kuralı (kullanıcı talimatı, kalıcı):** yalnız `dotnet-qodrion` ve `dotnet-qodrion-docs`. `OCA1782` altındaki diğer repo/projelere (ve makinedeki diğer projelerin konteynerlerine) **müdahale edilmez, taranmaz**; başka bir yerde bir sorun fark edilse bile eylem yapılmaz.
- GitHub branch protection bu repoda **kullanılamıyor** (özel repo + Free plan, API 403); `main` koruması yok. Koruma yerine CI + PR şablonu + CODEOWNERS (Free planda CODEOWNERS zorunlu kılınamaz) kullanılıyor.

- **Fixture seti + golden-scan (2026-12-04, bu oturum):** 29 kasıtlı kusurlu test projesi (`D:\OCA-TAXTEN\GIT-PROJECTS\DOTNET\TEST_PROJECTS\FOR_QODRION`, git dışı; sırlar uydurma ama GitHub secret-scanning'i tetikler) ve bunlara karşı **gerçek analizör çıktısı** referansı: `operations/for-qodrion-beklenen-sonuclar.md` (162 bulgu). Kalıcı araç: code repo `tools/golden-scan/` (`--check/--update`, sabit saat; host SDK 9 ise `-p:GOLDEN_TFM=net9.0`). Açıklama: `operations/test-fixture-seti-for-qodrion.md`. Koşuda bulunan kural hataları/boşlukları: `tasks/backlog/QODR-0179-golden-scan-ile-bulunan-kural-bosluklari.md` (en kritik: klasik csproj xmlns → EOL-001/WCF kaçıyor; CICD marker yorum yanlış negatifi; SEC-001/QUAL-005 yanlış pozitifleri).
- **QODR-0172 tamamlandı (2026-12-04, Docker doğrulaması):** RollbackGuidance + `RollbackGuidanceShown` audit, `SuppressionExpiring` ön bildirimi, Suppression 365 gün temizliği (bkz. `tasks/completed/QODR-0172-…`). Backend **728/728** (Api 548 + Worker 172 + Agent 8), web **418/418**, web satır %94,08; doğrulamada OpenAPI anlık görüntüsü eksik çıktı, güncellendi. E2E koşulmadı; push sonrası GitHub CI doğrulanmalı. QODR-0174'ün çekirdeği (`GovernanceOptions`) bu çalışmayla gelmişti; 0174 sonradan denetlenip kapatıldı (aşağıya bakın).

## 5. Yeni session için başlangıç mesajı
```
Qodrion'a devam: D:\OCA-TAXTEN\GIT-PROJECTS\DOTNET\dotnet-qodrion-docs\DEVIR-NOTU.md ve
architecture\qodr-0160-onleme-onerileri-ve-uygulama-plani.md dosyalarını oku, DEVIR-NOTU §2'deki
"sırada" fazdan devam et. Kod: ...\dotnet-qodrion, Docs: ...\dotnet-qodrion-docs.
```
