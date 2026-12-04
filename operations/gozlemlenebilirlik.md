# Gözlemlenebilirlik runbook'u (QODR-0165)

## Korelasyon kimliği
Her API isteği `X-Correlation-Id` taşır (istemci verebilir; geçerli: `[A-Za-z0-9._-]{1,64}`; yoksa üretilir). Yanıtta geri döner, hata yanıtlarında (`correlationId`), loglarda (scope `CorrelationId`), outbox satırında ve RabbitMQ mesaj başlığında (`x-correlation-id`) bulunur; Worker tüketicileri (fingerprint, scan, remediation) bunu log scope'una ekler. Dead-letter'a taşınan mesaj da kimliği korur. **Arama:** kullanıcının bildirdiği kimliği hem API hem Worker loglarında ara.
Sınır: Worker → API sonuç mesajları (`*.completed`) henüz kimlik taşımaz (sonraki iyileştirme).

## Metrikler (OpenTelemetry)
`OTEL_EXPORTER_OTLP_ENDPOINT` verilirse OTLP ile gönderilir. Qodrion metrikleri:
| Metrik | Anlam | Alarm önerisi |
|---|---|---|
| `qodrion.outbox.pending` | bekleyen outbox mesajı | > 100 veya 5 dk boyunca azalmıyorsa |
| `qodrion.outbox.failed` | başarısız teslim denemesi | hızlı artış → RabbitMQ sorunu |
| `qodrion.outbox.abandoned` | vazgeçilen mesaj | > 0 → incele (`/api/ops/messaging`) |
| `qodrion.outbox.delivery_delay` (s) | yazılma→teslim süresi | p95 > 60 sn |
| `qodrion.stuckjobs.failed` | bekçinin kapattığı takılı iş | > 0 → Worker sağlığı |
| `qodrion.messaging.retried` / `dead_lettered` | tüketici yeniden deneme / dead-letter | dead_lettered > 0 |
Ayrıca ASP.NET Core, HTTP istemci ve .NET runtime metrikleri/izleri toplanır.

## Sağlık ve operasyon uçları
`/health/live`, `/health/ready` (DB Unhealthy→503; RabbitMQ/outbox Degraded→200), `GET /api/ops/messaging` (Admin).
