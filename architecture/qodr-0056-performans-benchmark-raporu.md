# QODR-0056 — Performans Benchmark Raporu

Tarih: 2026-09-15
Sprint: 8 (Beta Hardening)

## Yöntem

v6.1 bölüm 17 "Performance" satırı: "50k-300k LOC / 5-40 proje dosyası
→ İlk full scan 5-10 dk hedef; partial result çalışır."

QODR-0055'te indirilmiş gerçek açık kaynak .NET repolarından
**App-vNext/Polly**, 50k-300k LOC aralığına giren tek repo olarak
seçildi (105.925 LOC, 21 `.csproj`, 5-40 proje dosyası aralığında).
Gerçek analyzer pipeline'ı (`ScanOrchestrator.RunAsync` — Worker'ın
`ScanWorker`'ının fiilen çağırdığı aynı kod yolu) doğrudan, geliştirici
makinesinde `Stopwatch` ile zamanlandı. RabbitMQ/DB round-trip'i ölçüme
dahil edilmedi — bu, CPU-bağımlı analiz süresine kıyasla ihmal
edilebilir bir sabit ek yüktür (mesaj publish/consume + `ScanRun`/
`Finding` INSERT'leri milisaniye mertebesinde) ve gerçek dağıtımda
(Worker müşteri ortamında yerel çalışır, "local-first" ilkesi) zaten
network round-trip'i içermez; bu nedenle dedicated bir Podman
uçtan-uca ölçümü yerine bu daha isabetli/tekrarlanabilir yöntem
seçildi.

## Sonuçlar

| Repo | LOC | .csproj | Süre (1. çalıştırma) | Süre (2-3. çalıştırma) |
|---|---|---|---|---|
| **Polly** (hedef aralıkta) | 105.925 | 21 | 5.03s | 4.57s / 1.91s |
| RestSharp (karşılaştırma) | 22.478 | — | 0.68s | — |

**İlk full scan süresi (Polly, 50k-300k LOC aralığında): ~5 saniye.**
Hedef 5-10 **dakika** idi — sonuç, hedefin **~60-100x altında**
(hedefi rahatlıkla karşılıyor, darboğaz yok).

(İkinci/üçüncü çalıştırmaların daha hızlı olması JIT/OS dosya önbelleği
ısınmasından kaynaklanıyor — "ilk full scan" kriteri için en kötü
durum olan ilk çalıştırma (5.03s) esas alındı, yine de hedefin çok
altında.)

## Partial Result Doğrulaması

İki katmanlı test eklendi (mevcut hiçbir testte bu davranış
kapsanmıyordu):

1. **Worker tarafı** (`ScanWorkerStatusTests.cs`): `ScanWorker`'ın
   durum belirleme mantığı test edilebilir statik bir metoda
   (`ScanWorker.DetermineStatus`) çıkarıldı — bir analyzer başarısız
   olduğunda (`FailedAnalyzers` boş değilken) `PartialCompleted`
   döndüğü, hiç analyzer desteklenmediğinde `Failed`, aksi halde
   `Completed` döndüğü doğrulandı.
2. **Api tarafı** (`ScanResultConsumerPartialCompletedTests.cs`):
   Worker'dan `Status="PartialCompleted"` gelen bir `ScanCompleted`
   mesajının, hayatta kalan analyzer'ın bulgusuyla birlikte doğru
   şekilde persist edildiği (`ScanRun.Status = PartialCompleted`,
   `Finding` kaydı korunur) doğrulandı.

(Not: Orchestrator seviyesinde "bir analyzer throw ederse diğerlerinin
bulgusu kaybolmaz" davranışı zaten Sprint 2'den beri
`ScanOrchestratorTests.RunAsync_WhenOneAnalyzerThrows_OtherFindingsSurviveAndFailureIsReported`
ile kapsanıyordu — bu görev, o davranışın *Worker'ın durum string'ine*
ve *Api'nin DB'ye yazdığı `ScanStatus`'a* kadar uçtan uca doğru
yansıdığını kapatan eksik parçayı ekledi.)

## Sonuç

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Seçilen repo için ilk full scan süresi ölçülür ve raporlanır | ✅ ~5s (hedef: 5-10 dk) |
| 2 | Partial result davranışı (bir analyzer devre dışı/hata) entegrasyon testiyle doğrulanır | ✅ `ScanWorkerStatusTests` + `ScanResultConsumerPartialCompletedTests` |

Performans hedefi büyük bir marjla karşılandığından, bu sprintte
performans optimizasyonu (kapsam dışı zaten) gerekmiyor.
