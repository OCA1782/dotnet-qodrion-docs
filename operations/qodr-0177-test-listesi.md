# QODR-0177 — Yapılan testlerin listesi

Tarih: 2026-12-05 · Docker `dotnet/sdk:10.0` (+PostgreSQL, RabbitMQ).

| Test | Neden | İşe yaradığı | Sonuç / bulgu | Öneri |
|---|---|---|---|---|
| **Backend tam takım** | Regresyon | 1161 test | **1161/1161** (Api 717, Worker 436, WindowsAgent 8); kapsam Api %94,15 · Worker %92,79 | — |
| `SqlTaintAnalysisTests` — 31 zafiyetli vaka | Taint kapsamı (kabul ölçütü: pozitif korpus) | Doğrudan, değişken, Format/Concat, StringBuilder zinciri, `+=`, CommandText, EF/Dapper, yardımcı zincirleri, Request, Minimal API, DTO, liste/foreach, async, yerel işlev… | **32 TP, 0 FN** (ilk koşuda 1 vaka: aynı satırdaki iki sink dedupe edilmişti → test vakası ayrı satıra alındı) | Yeni zafiyet biçimi bulundukça vaka ekleyin |
| `SqlTaintAnalysisTests` — 26 güvenli vaka | Sahte pozitif oranı (kabul ölçütü) | Sabit, parametreli, int/Guid/enum, parse'lanmış, EF `FromSql*`, yalnız sabitle çağrılan yardımcı… | **0 FP, 26 TN** — FP oranı %0 | **Korpus bizim yazdığımız vakalar**; gerçek repolarda ölçülmedi |
| Ölçüm özeti testi | TP/FN/FP/TN'i raporlar ve 0 FN/0 FP'yi kilitler | `recall %100 · precision %100 · FP %0` | Geçti | — |
| Güven/ciddiyet/iz/satır testleri | Çıktının açıklanabilir ve doğru derecelendirilmesi | action → Critical·High; public parametre → Medium; UNK → High·Low; iz metni; satır | Geçti (1 satır-numarası beklentim yanlıştı: using satırı) | — |
| Dosyalar arası, incremental, özyineleme, bozuk kod | Dayanıklılık | Özet başka dosyadan; yalnız değişen dosya raporlanır ama akış değişmeyenden izlenir; karşılıklı özyineleme sonlanır | Geçti | — |
| **Bilinen sınırlar (4 test)** | Dürüstlük: sınırı kilitle | Alan akışı (düşük güvenle yine raporlanır), beyaz liste FP, akış-duyarsız FP, genel `Execute` adı FP | Geçti — **belgeli sahte pozitifler** | Beyaz liste/alan akışı ayrı iyileştirme |
| **Korpus (golden-scan + `CorpusPrecisionRecallTests`)** | Gerçek ölçüm; başka kuralı bozmadık mı | Fark yalnız P03/P18 SEC-005: **UnsafeViaVariable ve P18 SearchController kapandı**, P03'te sink başına 2'şer bulgu; **diğer 27 projede birebir aynı** | `labels.json` + golden (179) elle güncellendi; eşikler tuttu | — |
| **Koşulmadı** | — | — | GitHub CI, E2E, mutasyon, gerçek açık kaynak repo FP ölçümü | QODR-0176'daki gerçek-repo etiketleme işiyle birleştirin |
