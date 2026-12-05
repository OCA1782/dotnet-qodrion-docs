# QODR-0178 — Yapılan testlerin listesi

Tarih: 2026-12-05 · Docker `dotnet/sdk:10.0` (+PostgreSQL, **RabbitMQ gerçek broker**).

| Test | Neden | İşe yaradığı | Sonuç / bulgu | Öneri |
|---|---|---|---|---|
| **Backend tam takım** | Regresyon | 1180 test (yeni proje dahil) | **1180/1180** (Api 717, Worker 452, WindowsAgent 9, Integration 2); kapsam Api %93,9 · Worker %92,8 · Agent %83,3 | — |
| **`CorrelationChainTests.OneRequest_IsTraceable…`** (Integration) | **Kabul ölçütü: API→Worker→API tek kimlik** | Üretim sınıflarıyla gerçek zincir: outbox publisher → dispatcher → ScanWorker → ScanResultConsumer | **Geçti:** kimlik Worker logunda ve API tüketici logunda; ScanRun Completed; bulgu yazıldı; outbox boş | CI'da RabbitMQ service'iyle koşar |
| `…TwoConcurrentRequests_KeepTheirOwnCorrelationIds` | Ambient (AsyncLocal) kimlik karışmasın | A ve B sonuç mesajları kendi kimliklerini taşır | Geçti | — |
| `CorrelationAndTelemetryTests` (12) | Korelasyon/iz/metrik birimleri | Restore, iç içe, eşzamanlılık, başlıklar, W3C ebeveyn bağlama, dinleyicisiz no-op, OTel kaydı, metrik etiketleri (kimlik etiketi yok) | Geçti — **bulgu:** `StartActivity(default)` `Activity.Current`'i ebeveyn alır (test düzeltildi) | — |
| Worker hop testleri (scan/fingerprint/remediation + başlıksız eski mesaj) | Sonuç mesajı kimliği ve traceparent taşır; eski mesajlar bozulmaz | Gerçek broker başlık okuma | Geçti — traceparent için testte `ActivityListener` şart (üretimde OTel ekler) | — |
| Agent hop testi | Agent sonucu kimlikli | — | Geçti | — |
| **Koşulmadı** | — | — | GitHub CI, gerçek OTLP toplayıcıya aktarım, Playwright E2E | Bir OTel Collector ile uçtan uca iz görünümü doğrulayın |
