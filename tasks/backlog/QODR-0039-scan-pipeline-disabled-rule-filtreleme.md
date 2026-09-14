## QODR-0039 — Scan Pipeline'da Disabled-Rule Filtrelemesi

Tür: Feature
Öncelik: High
Tahmini efor: 0.5 gün
Parent: QODR-0036 (Sprint 5 planı)
Bağımlılık: QODR-0038 (Policy view + toggle API)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 10 — "Policy sınırı ... çalışır" DoD'sinin fiilen
karşılanması):
Disable edilen bir kuralın, o andan sonra tamamlanan scan'lerde ürettiği
bulguların DB'ye yazılmaması ve risk skoruna dahil edilmemesi (yalnızca
UI'da görünen bir bayrak değil, gerçek bir davranış farkı).

Mevcut durum:
- `PolicyRule.IsEnabled` toggle edilebiliyor (QODR-0038) ama scan
  sonucu işleme (`ScanResultConsumer`, QODR-0025) bu alanı hiç
  okumuyor; disable edilen bir kural hâlâ normal şekilde bulgu üretip
  DB'ye yazılıyor.

Kapsam:
- `Messaging/ScanResultConsumer.cs`: `HandleAsync` içinde, `Finding`
  entity'leri oluşturulup `RiskScoreCalculator`/`GateEvaluator`/
  `LegacyObsolescenceIndexCalculator`'a geçirilmeden **önce**, aktif
  `PolicyPack`'teki disabled `RuleId`'lere sahip mesaj bulguları
  (`ScanFindingMessage` listesi) filtrelenip çıkarılır.
- Filtrelenen bulgu sayısı `ScanRun.ScoreSummaryJson`'a bilgi amaçlı
  eklenir (ör. `filteredByPolicyCount`).
- Worker tarafında hiçbir değişiklik yok (Worker DB'siz kalma ilkesini
  korur — filtreleme yalnızca Api'de yapılır).

Kapsam dışı:
- Geçmiş (disable öncesi tamamlanmış) scan'lerdeki bulguların geriye
  dönük temizlenmesi/gizlenmesi — kapsam dışı, bilinçli MVP kararı.

Kabul kriterleri:
1. Bir kural disable edildikten sonra tamamlanan bir scan'de, o kurala
   ait bulgular `Finding` tablosuna hiç yazılmaz.
2. Aynı senaryoda risk skoru, disabled kuralın bulgularını hesaba
   katmadan hesaplanır (filtrelemeden önceki/sonraki skor farkı test
   edilir).
3. Disable öncesi tamamlanmış bir scan'in bulguları etkilenmez
   (geriye dönük değişiklik yok).
4. Enable edilen bir kural, sonraki scan'lerde tekrar normal şekilde
   bulgu üretir.

Doğrulama:
- `dotnet test` — fixture `ScanCompleted` mesajlarıyla (bazı bulgular
  disabled rule'a ait), filtreleme öncesi/sonrası `Finding` sayısı ve
  risk skoru karşılaştırması.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
