# QODR-0165 — Faz 5: Gözlemlenebilirlik ve tedarik zinciri

Durum: **tamamlandı** (2026-12-04). Plan: `architecture/qodr-0160-onleme-onerileri-ve-uygulama-plani.md` (Faz 5). Runbook'lar: `operations/gozlemlenebilirlik.md`, `operations/dataprotection-anahtar-rotasyonu.md`.

## Gözlemlenebilirlik
| Madde | Çözüm |
|---|---|
| OpenTelemetry | API'de metrik (ASP.NET Core, HTTP istemci, runtime, Qodrion sayaçları) ve iz; `OTEL_EXPORTER_OTLP_ENDPOINT` verilirse OTLP ile dışa aktarım. |
| Uygulama metrikleri | `qodrion.outbox.{pending,delivered,failed,abandoned,delivery_delay}`, `qodrion.stuckjobs.failed`, `qodrion.messaging.{retried,dead_lettered}` — "sessiz kayıp" sınıfı artık ölçülür. |
| Korelasyon kimliği | `X-Correlation-Id` (middleware) → yanıt başlığı, hata gövdesi (`correlationId`), log scope, `OutboxMessage.CorrelationId` (migration `AddOutboxCorrelationId`), mesaj başlığı `x-correlation-id`, Worker tüketici log scope'u, dead-letter'da korunur. |

## Tedarik zinciri / güvenlik
| Madde | Çözüm |
|---|---|
| **Gerçek açıklar kapatıldı** | `npm audit`: Next.js (1 **critical**: RCE/SSRF/önbellek zehirleme vb.) ve `sharp` (high) → `npm audit fix`: Next 16.5.0, **0 açık**. e2e: Playwright 1.55 → 1.65.2 (SSL doğrulama açığı), 0 açık. NuGet: açık yok. |
| Dependabot | `.github/dependabot.yml`: nuget, npm (web/e2e), docker (api/worker/web), github-actions. |
| CodeQL | `.github/workflows/security.yml`: C# ve JavaScript/TypeScript. |
| Bağımlılık denetimi | `dotnet list package --vulnerable --include-transitive` (açık varsa kırar), `npm audit --audit-level=high` (web üretim + e2e). |
| Konteyner taraması | Trivy: api/worker/web imajları, CRITICAL + düzeltmesi olan açıklar kırar. |
| DataProtection şifreleme | `DataProtection:CertificatePath` ile anahtar halkası X509 ile şifreli (`EncryptedData`, düz `masterKey` yok); `PreviousCertificatePaths` ile rotasyon; eski sertifika listelenmezse eski anahtarlar çözülemez (testli). Açılışta dosya doğrulaması. |

## Doğrulama
Backend: Api 507+ test (Phase5: 16 yeni), Worker 144, Agent 8; satır %92,6 / dal %82,5. Web: Next 16.5.0 ile lint + typecheck + test + build (bkz. DEVIR-NOTU). Mutasyon skoru %61,5 → %79,0.

## Notlar / sınırlar
- Worker→API sonuç mesajları (`*.completed`) korelasyon kimliği taşımaz; Worker ve Agent OpenTelemetry'si eklenmedi (yalnız API) — sonraki iyileştirme.
- Güvenlik iş akışları (CodeQL/Trivy/audit) GitHub'da ilk koşuda doğrulanmalı; Trivy bulguları imaj tabanına bağlı olarak çıkabilir (temel imaj güncellemesi gerekebilir).
