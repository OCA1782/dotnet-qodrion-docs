# QODR-0178 — Worker/Agent OpenTelemetry + `*.completed` mesajlarında korelasyon

Durum: **uygulandı ve doğrulandı** (2026-12-05; backend 1180/1180, gerçek RabbitMQ'ya karşı uçtan uca zincir testi dahil; **GitHub CI ve gerçek OTLP toplayıcıya aktarım doğrulanmadı**). Kaynak: `architecture/qodr-0166-v61-izlenebilirlik-matrisi.md`, `architecture/qodr-0155-v6-1-uyum-denetimi.md`.

## Sorun
Yalnız API OpenTelemetry'liydi; Worker→API sonuç mesajları korelasyon kimliği taşımıyordu: bir isteğin API→Worker→API yolculuğu loglarda tek kimlikle izlenemiyordu (Worker logları kimlikliydi ama sonuç mesajı ve API tüketicisi değil).

## Uygulama
- **Korelasyon yayılımı (`src/Shared/Correlation.cs`, Api+Worker+Agent'a ortak):** tüketici `BeginScope` artık kimliği hem log scope'una hem **ortam (AsyncLocal) değer**e koyar; o işlemeden yayınlanan HER mesaj `Correlation.PublishProperties()` ile `x-correlation-id` **başlığını otomatik taşır** (eşzamanlı işleyiciler birbirinin kimliğini görmez — testli). Yayıncılar güncellendi: Worker (fingerprint/scan/remediation sonuçları, Windows Agent isteği), Agent (build sonucu), API outbox dispatcher. (Mesajlar artık **kalıcı (persistent)** yayınlanır — kuyruklar zaten durable; önceki varsayılan kalıcı değildi.) Heartbeat istek kapsamlı olmadığından kimliksizdir.
- **API tüketicileri:** `ScanResultConsumer`, `ProjectFingerprintResultConsumer`, `RemediationResultConsumer`, `WindowsAgentHeartbeatConsumer` kimliği log scope'una alır ve tüketici span'ı başlatır; `ScanResultConsumer` zincirin son halkası olarak "Scan sonucu işlendi" logu yazar.
- **İz yayılımı (W3C):** yayıncı geçerli `Activity` varsa `traceparent`/`tracestate` başlığı ekler; tüketici span'ı (`Correlation.StartConsume`) onun **çocuğu** olur (aynı trace id), `qodrion.correlation_id` etiketi taşır. API outbox dispatcher yayını bir `outbox.publish` span'ıdır → Worker izi ona bağlanır. **Sınır:** HTTP isteği span'ı ile dispatcher span'ı arasında outbox kuyruğu vardır; iz bağı yerine **korelasyon etiketi** ile birleştirilir (outbox'a traceparent saklamak migration ister; kapsam dışı).
- **OpenTelemetry (Worker + Agent):** `TelemetryExtensions.AddQodrionTelemetry` — OTLP (`OTEL_EXPORTER_OTLP_ENDPOINT` verilirse; boşsa yalnızca toplanır), HttpClient + runtime enstrümantasyonu, iz kaynakları ve metre'ler. Worker metrikleri (`WorkerTelemetry`): tarama sayısı/süresi/bulgu sayısı, analyzer arızaları (analyzer, tür), build/test sonucu, dry-run (durum, build sonucu), parmak izi, Agent sonuçları. Agent (`AgentTelemetry`): build sayısı/süresi, heartbeat. API'ye `Qodrion.Api` iz kaynağı eklendi. Etiketler düşük kardinalitelidir (kimlik etiket DEĞİL — testli). compose: `OTEL_EXPORTER_OTLP_ENDPOINT` Worker'a geçer.

## Kabul ölçütü — E2E testi
Yeni `tests/Qodrion.Integration.Tests` (API ve Worker aynı süreçte; ortak Shared kaynakları aynı tip adlarını taşıdığından **extern alias** ile): GERÇEK RabbitMQ + üretim sınıfları — API `OutboxPublisher` (isteğin kimliği satıra) → `OutboxDispatcher` (başlığa) → Worker `ScanWorker` (scope + sonuç başlığı) → API `ScanResultConsumer` (scope). **Sonuç:** tek kimlik, Worker logunda ve API tüketici logunda bulundu; ScanRun `Completed`, bulgu yazıldı, outbox temizlendi. İkinci test: iki eşzamanlı istek kimliklerini karıştırmaz.

## Testler / doğrulama (Docker)
- `CorrelationAndTelemetryTests` (12): ambient kimlik/restore/iç içe/çift dispose, eşzamanlılıkta karışmama, yayın başlıkları (açık kimlik önceliği, başlıksız=null), `traceparent` enjeksiyonu, tüketici span'ı yayıncıyla aynı trace + ebeveyn span + etiketler, bozuk/eksik traceparent → kök, dinleyicisiz no-op, OTel kaydı (OTLP uç noktası olmadan), metre/etiket kardinalitesi.
- Worker RabbitMQ hop testleri: scan/fingerprint/remediation sonuç mesajı kimliği taşır, traceparent aynı trace; başlıksız (eski) mesaj sorunsuz; Worker logu kimlik scope'unda. Agent: build sonucu kimliği taşır.
- `CapturingLogger` artık log scope'larını yakalar (`HasCorrelationScope`).
- **Backend 1180/1180** (Api 717, Worker 452, WindowsAgent 9, Integration 2; PostgreSQL+RabbitMQ), satır kapsamı Api %93,9 · Worker %92,8 · WindowsAgent %83,3. Yolda: python heredoc `\n` kaçışı (test dosyası elle düzeltildi), `StartActivity` varsayılan ActivityContext'te `Activity.Current`'i ebeveyn alır (test düzeltildi).
- Koşulmadı: GitHub CI (yeni proje slnx'te; CI RabbitMQ service'i hazır), gerçek OTLP toplayıcı, E2E (Playwright).

## Kalanlar / sınırlar
- Outbox satırı `traceparent` saklamaz (HTTP isteği span'ı ↔ Worker izi korelasyon etiketiyle bağlanır, ebeveyn-çocuk değil).
- Worker/Agent `ILogger` çıktısı OTel logs olarak aktarılmıyor (yalnızca metrik + iz); loglar kimlikli scope ile aranır.
- Dead-letter yeniden yayını (QODR-0161) kimliği zaten korur; yeniden işlemede Activity ebeveyni yoktur.
- Metrik/iz için örnek dashboard/uyarı tanımı yok (kapsam dışı).
