# QODR-0176 — Yapılan testlerin listesi

Tarih: 2026-12-05 · Docker `dotnet/sdk:10.0` (+PostgreSQL, RabbitMQ).

| Test | Neden | İşe yaradığı | Sonuç / bulgu | Öneri |
|---|---|---|---|---|
| **Backend tam takım** | Regresyon (walker sıralaması dahil) | 1091 test | **1091/1091** (Api 717, Worker 366, WindowsAgent 8); kapsam Api %94,20 · Worker %92,78 | — |
| `CorpusPrecisionRecallTests.Precision_Recall…` | Asıl ölçüm + CI kapısı | Gerçek precision/recall, rapor | precision %98,3 · C/H %98,1 · recall eşlenebilir %92,5 · tümü %64,7 · 2,1 sn | Eşikleri kalite arttıkça YUKARI çekin |
| İmkânsız eşik testi | "Eşik altı CI'yı kırar" kanıtı | Kapının gerçekten bağlı olduğu | İhlal listesi dolu | — |
| Zip SHA256, etiket↔proje↔dosya tutarlılığı | Korpus/etiket kayması sessiz olmasın | Zip değişir etiket güncellenmezse kırılır | Geçti | — |
| Analizör hatası yok, determinizm (3 proje iki kez) | Ölçüm tekrarlanabilir olmalı | — | Geçti | — |
| `CorpusMetricsTests` (12, sentetik) | Ölçüm matematiğinin kendisi doğru mu | Çoklu küme, kritik/yüksek, eşlenebilir/kuralsız/ağ, eşikler, süre bütçesi | Geçti (iki derleme hatası: `params`+hedef-türlü `new`) | — |
| **Keşif:** korpus zip'ten açılınca sonuç ≠ bağlı klasör | Taşınabilirlik | **Gerçek hata:** `FileSystemWalker` sırası dosya sistemine bağlıydı (TEST-003/005 çıpaları kaydı → sahte FP/FN) | **Düzeltildi** (ordinal sıralı gezinme); golden yeniden üretildi | Sıraya bağlı diğer çıktıları da gözden geçirin |
| **Koşulmadı** | — | — | GitHub CI rapor adımı, E2E, mutasyon, **gerçek açık kaynak repo ölçümü** | Gerçek repo etiketlemesi ayrı iş |
