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

## Sonuç (2026-09-14)

Durum: VERIFIED

Yapılanlar:
- `ScanResultConsumer.HandleAsync`: `Finding` entity'leri oluşturulmadan
  önce, aktif `PolicyPack`'teki `IsEnabled=false` olan tüm `RuleId`'ler
  tek bir sorguyla (`db.PolicyRules.Where(r => r.PolicyPack!.IsActive
  && !r.IsEnabled)`) çekilir; `message.Findings` bu kümeye göre
  filtrelenir — disabled kurala ait mesaj bulguları `Finding` olarak
  eklenmez, `RiskScoreCalculator`/`GateEvaluator`/
  `LegacyObsolescenceIndexCalculator`'a hiç geçirilmez.
- `ScanRun.ScoreSummaryJson`'a `filteredByPolicyCount` eklendi;
  `findingCount`/`bySeverity` artık post-filter (`newFindings`) veriye
  dayanıyor.
- **Test edilebilirlik refactor'u**: `HandleAsync`'ın asıl mantığı
  `public static Task HandleMessageAsync(QodrionDbContext db, IAuditLogger
  audit, ILogger logger, ScanCompleted message, CancellationToken)`
  olarak çıkarıldı (`SuppressionExpiryJob.RunOnceAsync`/
  `ReportRetentionJob.RunOnceAsync` ile aynı desen) — RabbitMQ/DI
  olmadan, fixture `ScanCompleted` mesajlarıyla doğrudan test edilebilir
  hâle geldi. Bu, Sprint 3-4'te "RabbitMQ gerektirdiği için otomatik
  testle doğrulanmadı" notu düşülen ilk boşluğu kapatıyor.
- Worker'da hiçbir değişiklik yok (DB'siz kalma ilkesi korunuyor).
- Testler: `ScanResultConsumerPolicyFilteringTests.cs` (4 test — disabled
  kuralın bulgusu DB'ye yazılmaz + `filteredByPolicyCount` doğru,
  disabled kuralın risk skorunu etkilemediği (tek disabled Critical+
  Security bulgu → skor 0, Gate=Pass), önceki scan'lerin bulgularının
  geriye dönük etkilenmediği, re-enable sonrası bulgunun tekrar
  yazıldığı).

Kabul kriterleri:

| Kriter | Durum | Kanıt |
|---|---|---|
| Disable sonrası bulgular `Finding`'e yazılmaz | ✅ | `HandleMessageAsync_FiltersOutFindingsForDisabledRules` |
| Risk skoru disabled bulguyu hesaba katmaz | ✅ | `HandleMessageAsync_RiskScoreExcludesDisabledRuleFindings` (skor=0, Gate=Pass) |
| Disable öncesi scan'ler geriye dönük etkilenmez | ✅ | `HandleMessageAsync_DoesNotAffectFindingsFromEarlierScans` |
| Re-enable sonrası bulgular tekrar üretilir | ✅ | `HandleMessageAsync_WhenRuleIsReEnabled_FindingsArePersistedAgain` |

Test durumu: Api.Tests 93 → 97 (+4), Worker.Tests 53 (değişmedi). Toplam 150
test, tümü geçti (`dotnet test` — Passed: 150, Failed: 0).

Değişen dosyalar (code repo):
- `src/Qodrion.Api/Messaging/ScanResultConsumer.cs` (değişti — filtreleme
  mantığı + testable static refactor)
- `tests/Qodrion.Api.Tests/ScanResultConsumerPolicyFilteringTests.cs` (yeni)

Sonraki görev: QODR-0040 (Suppression Expiry + Audit Log Regresyon
Kontrolü) — Sprint 5'in son alt görevi.
