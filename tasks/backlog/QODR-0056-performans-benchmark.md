## QODR-0056 — Performans Benchmark (50k-300k LOC)

Tür: Task
Öncelik: Medium
Tahmini efor: 0.5 gün
Parent: QODR-0053 (Sprint 8 planı)
Bağımlılık: QODR-0054, QODR-0055 (ölçüm için kullanılacak repolar)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 17, satır 6 — "Performance"):
"50k-300k LOC / 5-40 proje dosyası → İlk full scan 5-10 dk hedef;
partial result çalışır."

Kapsam:
- QODR-0055'te klonlanan gerçek repolardan 50k-300k LOC aralığına giren
  bir tanesi (veya birkaçı) seçilir.
- Bu repo(lar) üzerinde uçtan uca bir scan tetiklenir (Api → RabbitMQ →
  Worker → analyzer'lar → sonuç); toplam süre ölçülür (`Stopwatch` veya
  eşdeğeri, geliştirici makinesinde — dedicated benchmark altyapısı
  kapsam dışı).
- Partial result davranışı doğrulanır: bir analyzer'ın kasıtlı olarak
  hata verdiği/atlandığı bir senaryoda, diğer analyzer'ların sonucunun
  kaybolmadığı ve `ScanRun.Status`'un `PartialCompleted` olarak
  işaretlendiği doğrulanır (mevcut `ScanStatus` enum'u ve
  `ScanResultConsumer` davranışı üzerinden).

Kapsam dışı:
- Gerçek prod-ölçek benchmark altyapısı (dedicated sunucu, tekrarlı
  istatistiksel ölçüm) — tek seferlik geliştirici-makinesi ölçümü
  yeterlidir.
- Performans optimizasyonu (bu görev yalnızca ölçüm/doğrulamadır; hedef
  aşılırsa darboğaz belgelenir ama bu MVP'de "sert blocker" değildir —
  v6.1 bölüm 19'da performans hedefi bir "documentation" kriteri olarak
  değil ayrı bir hedef olarak listelenir, ancak MVP çıkış kriterleri
  arasında zorunlu sayısal bir eşik olarak yer almaz).

Kabul kriterleri:
1. Seçilen repo(lar) için ilk full scan süresi ölçülür ve
   `docs/qodrion/` altında bir performans raporunda belgelenir (LOC,
   dosya sayısı, süre, hedefe göre değerlendirme).
2. Bir analyzer'ın kasıtlı olarak devre dışı bırakıldığı/hata verdiği
   bir senaryoda scan'in `PartialCompleted` durumuna geçtiği ve diğer
   analyzer sonuçlarının korunduğu bir entegrasyon testiyle doğrulanır.

Doğrulama:
- Manuel zamanlama + doğrulama raporu (performans ölçümü için).
- `dotnet test` — partial-result senaryosu için entegrasyon testi.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
