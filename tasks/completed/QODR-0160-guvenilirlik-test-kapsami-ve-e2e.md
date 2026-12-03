# QODR-0160 — Mesaj güvenilirliği (outbox), test kapsamı ≥%90 ve gerçek tarayıcı E2E

Durum: kod tamamlandı, **commit/push bekliyor**. (Önceki iş: QODR-0158/0159 test + güvenlik düzeltmeleri aynı çalışma ağacında.)

## Çözülen boşluklar ve kalıcı çözümler
| Boşluk | Kalıcı çözüm |
|---|---|
| RabbitMQ yayıncıları hatayı yutuyor, mesaj kayboluyordu | **Transactional outbox**: `OutboxMessages` tablosu (migration `AddOutboxMessages`), `OutboxPublisher` (3 arayüzün tek gerçeklemesi), `OutboxDispatcher` (publisher confirm + kalıcı mesaj, üstel geri çekilme, 20 denemede vazgeçme). Payload Git token içerebildiğinden **DataProtection ile şifreli**; teslimde satır silinir, vazgeçilince payload temizlenir. |
| At-least-once teslimde çift sonuç riski | `ScanResultConsumer` ve `RemediationResultConsumer` sonuçlanmış kaydı tekrar işlemez (idempotent). |
| Compose `API_PORT`/`WEB_PORT` değişince arayüz çalışmıyordu | `NEXT_PUBLIC_API_BASE_URL` build arg'ı (Dockerfile + compose); API CORS origin'i `WEB_PORT`'tan türetilir. Gerçek tarayıcı testi yakaladı. |
| AI sağlayıcıları (Anthropic/OpenAI) `CompleteAsync` hiç test edilmemişti | Opsiyonel `baseUrl`; yerel sahte HTTP sunucusuyla testler. |
| Worker/Agent `Program.cs` %0 | DI kayıtları `AddQodrionWorker` / `AddQodrionWindowsAgent` uzantılarına taşındı, testli. |
| Web sayfa testleri duman ağırlıklı | Davranış testleri: yeni proje formu, remediation onay rol ayrımı (yalnız Approver), audit log filtreleri. |
| Gerçek tarayıcı testi yoktu | `e2e/` Playwright paketi + CI `e2e` işi (kurulum → giriş → proje → tarama → bulgu → çıkış). |
| `explain-finding` Viewer'a açık | **Hata değil**: QODR-0041/0045'te "Authenticated (Viewer+)" olarak belgelenmiş karar; mevcut test pinliyor. |
| Açıklanamayan 5 Api test hatası | Paylaşılan RabbitMQ kuyruklarını kullanan iki koşunun eşzamanlı çalışmasıyla tutarlı (bu oturumda aynı belirti, eşzamanlı koşuda üretildi); ayrı koşuda yeniden üretilemedi. CI `-m:1` ile serileştirir. Kanıtlanmış kök neden değil. |

## Ölçümler
Backend 590 test, satır %93,4 / dal %84,5. Web 398 test, satır %92,7 / dal %81,2, lint + build temiz. E2E: API betiği 70/70 (RabbitMQ'yu beklemeden), tarayıcı 5/5.

## Hâlâ açık (öneri)
- Çoklu API kopyasında outbox çift gönderimi: `FOR UPDATE SKIP LOCKED` ile satır talebi (tek kopyada gerekmez).
- Worker → `WindowsAgentBuildRequested` yayını best-effort kaldı (Worker'ın DB'si yok; Agent yoksa mesajın anlamı yok).
- DLQ / poison-message politikası: tüketicilerde N başarısız işlemeden sonra `*.dead` kuyruğuna taşıma.
- v6.1 sapmaları (Differential scan, scanMode, child-process izolasyonu, AST slicer, gelişmiş hallucination guard/redaction, FindingEvidence/RepositorySnapshot, yapılandırılabilir retention, RollbackGuidanceShown, Build/Test→Block, AcceptedRisk azami süre): ayrı görevler olarak planlanmalı.
- Web dal kapsamı %81; CI'daki yeni `e2e` işi ve postgres/rabbitmq service'leri push sonrası yeşil çıktığı doğrulanmalı.
