# Rapor Üretimi Mimarisi (QODR-0031)

## Karar

Rapor üretimi (Markdown/DOCX/PDF), Sprint 3'teki scan mesajlaşma
deseninin (`Qodrion.Api` ↔ RabbitMQ ↔ `Qodrion.Worker`) **aksine**,
tamamen `Qodrion.Api` içinde, **in-process bir arka plan kuyruğu**
(`System.Threading.Channels` + `BackgroundService`) ile işlenir.
RabbitMQ/Worker'a ihtiyaç yoktur.

## Gerekçe

Sprint 3'teki scan/fingerprint akışının Worker'a ihtiyaç duymasının
nedeni, **gerçek dosya sistemine (proje klasörüne) erişim** gerektirmesiydi
— Api container'ı bu erişime sahip değildi, yalnızca Worker'ın (kullanıcının
yerel makinesinde/monte edilmiş bir konumda) buna erişimi vardı.

Rapor üretimi bambaşka bir veri kaynağından besleniyor: yalnızca **zaten
DB'de duran** `ScanRun`, `Finding`, `RiskScore` kayıtlarını okuyup bir
belgeye dönüştürüyor. Dosya sistemi taraması, harici bir servise erişim
veya Worker'ın sahip olduğu herhangi bir özel yetenek gerekmiyor. Bu
nedenle:

1. RabbitMQ üzerinden Worker'a mesaj göndermenin **hiçbir mimari faydası
   yok** — yalnızca gereksiz bir ağ atlaması ve iki proje arasında (yine)
   DTO ikilemesi eklerdi.
2. Rapor üretimi (özellikle DOCX/PDF render'ı) HTTP isteğini bloklamayacak
   kadar sürebilir (birkaç yüz milisaniye - birkaç saniye), bu yüzden
   `POST /api/reports` senkron değil, **kuyruğa alıp hemen `202 Queued`
   dönmeli**.
3. Api zaten `ProjectFingerprintResultConsumer`, `ScanResultConsumer`,
   `SuppressionExpiryJob` gibi birden fazla `BackgroundService` çalıştırıyor;
   bir tane daha (`ReportGenerationWorker`) eklemek, kurulmuş desenle
   tutarlı ve düşük risklidir.

Bu nedenle `ReportGenerationQueue` (bir `Channel<Guid>` sarmalayıcısı,
kuyruğa yalnızca üretilecek `Report.Id` eklenir) + `ReportGenerationWorker`
(bu kanalı tüketen `BackgroundService`) yaklaşımı seçildi.

## Sonuçlar

- **Artı**: Daha basit, daha az hareketli parça, daha az test yüzeyi
  (RabbitMQ bağlantı/retry mantığı gerekmiyor). Rapor üretimi, uygulama
  yeniden başlatıldığında kuyruktaki bekleyen işler kaybolur — bu, MVP
  için kabul edilebilir bir risktir (kullanıcı `retry` endpoint'i ile
  yeniden tetikleyebilir; ölçek büyürse kalıcı bir kuyruğa (ör. DB
  tabanlı polling) geçiş değerlendirilebilir).
- **Eksi**: Api ve Worker arasında iş yükü dengesi kurulamaz (rapor
  üretimi her zaman Api process'inde CPU tüketir). MVP ölçeğinde (tek
  kullanıcı/tek tenant, düşük hacim) bu önemsizdir.

## Kütüphane seçimi

- **Markdown**: Ek paket yok — düz `StringBuilder` ile üretiliyor.
- **DOCX**: `DocumentFormat.OpenXml` (Microsoft resmi, MIT, sürüm 3.5.1).
  Word yüklü olmadan `.docx` üretimi/okunması için endüstri standardı.
- **PDF**: `QuestPDF` (sürüm 2026.9.1, QODR-0131'de güncellendi). Kod-öncelikli, strong-typed API;
  Community lisansı (yıllık geliri belirli bir eşiğin altındaki
  kullanıcılar/şirketler için ücretsiz — bu proje kişisel/deneysel
  olduğundan uygundur). Kod içinde `QuestPDF.Settings.License =
  LicenseType.Community;` ayarının `Program.cs`'te yapılması zorunludur
  (QODR-0034'te eklenecek).

## İlgili görevler
- QODR-0031 (bu karar, DB şeması)
- QODR-0032 (içerik modeli)
- QODR-0033 (Markdown/DOCX renderer'ları)
- QODR-0034 (PDF renderer + `ReportGenerationWorker` + endpoint'ler)
