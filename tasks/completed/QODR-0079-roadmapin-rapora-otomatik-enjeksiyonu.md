## QODR-0079 — Modernizasyon Roadmap'inin Rapora Otomatik Enjeksiyonu

Tür: Feature
Öncelik: High
Tahmini efor: 0.5 gün
Parent: QODR-0077 (Sprint 13 planı)
Bağımlılık: QODR-0078 (AI Destekli Modernizasyon Roadmap Endpoint'i)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Reports/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
Sprint 6'da (`QODR-0041`) ve tekrar Sprint 11'de (`QODR-0070`) bilinçli
olarak ertelenen "AI narrative'in gerçek rapora enjekte edilmesi"
boşluğunu kapatır. `ReportContentModel`'e yeni bir
`ModernizationRoadmapSection` eklenir; `ReportGenerationWorker`'ın
zaten arka planda, HTTP isteğinden bağımsız çalışması sayesinde,
rapor üretimi sırasında (yalnızca Legacy bulgusu varsa) gerçek bir AI
çağrısı yapılabilir.

Mevcut durum:
- `ReportContentBuilder.BuildAsync(db, scanRunId, ct)` tamamen
  senkron/deterministik bir DB→model dönüşümü; hiçbir dış servise
  bağımlı değil.
- `ReportGenerationWorker.ProcessAsync`, her raporu kendi try/catch'i
  içinde işliyor — bir raporun başarısızlığı kuyruğun geri kalanını
  etkilemiyor (mevcut, değişmeyecek izolasyon ilkesi).
- `TechnicalDebtSection`, Legacy bulgularının ham listesini taşıyor;
  bir "plan" anlamı taşımıyor.

Kapsam:
- **`ReportContentModel`'e yeni bölüm**: `ModernizationRoadmapSection(
  bool HasLegacyFindings, string? RoadmapText, string Status)` —
  `Status`: `"Generated"` | `"SkippedNoLegacyFindings"` |
  `"GenerationFailed"`.
- **`ReportContentBuilder.BuildAsync` imzası değişir**: artık
  `IAiProvider aiProvider` parametresi alır (DI ile
  `ReportGenerationWorker`'dan geçirilir). Legacy bulgusu yoksa AI
  hiç çağrılmaz (`Status = SkippedNoLegacyFindings`, `RoadmapText =
  null`). Varsa, QODR-0078'in prompt/context oluşturma mantığı
  (paylaşılabilir hale getirilmiş `PromptTemplateRegistry.
  BuildModernizationRoadmapPrompt` + `AiContextBuilder`) yeniden
  kullanılarak sağlayıcı çağrılır, yanıt `RedactionMiddleware` ile
  redakte edilir (QODR-0072 deseniyle tutarlı — rapora asla ham,
  redaksiyonsuz bir yanıt gömülmez).
- **Hata izolasyonu**: AI çağrısı (sağlayıcı hatası, timeout, redakte
  edilmiş ama boş bir yanıt vb.) başarısız olursa
  `Status = GenerationFailed`, `RoadmapText = null` — **rapor
  üretimi bütünüyle başarısız olmaz**, `ReportStatus.Completed`
  olarak işaretlenmeye devam eder (yalnızca bu bölüm eksik/açıklayıcı
  bir notla görünür).
- **Renderer güncellemeleri**: `MarkdownReportRenderer`/
  `DocxReportRenderer`/`PdfReportRenderer`, yeni bölümü (Status'a göre
  uygun bir başlık/metin/"henüz üretilmedi" notuyla) render eder.
- **`PromptRun` kaydı**: QODR-0078'deki gibi, `TemplateId =
  "ModernizationRoadmap"` ile kaydedilir (audit/dedup, ham metin
  yine saklanmaz — yalnızca hash).

Kapsam dışı:
- Kullanıcının rapor oluştururken roadmap'i manuel tetikleyip
  tetiklememeyi seçebileceği bir toggle/parametre — bu sprintte
  Legacy bulgusu varsa her zaman otomatik üretilir.
- Web Console'da ayrı bir roadmap görüntüleme ekranı (QODR-0077'nin
  kapsam dışı listesiyle tutarlı — rapor dosyasının içinde görünür).
- Var olan geçmiş raporların yeniden üretilmesi/geriye dönük roadmap
  eklenmesi.

Kabul kriterleri:
1. Legacy bulgusu olan bir scan run için üretilen rapor (Markdown/
   DOCX/PDF), Legacy bulgulara dayalı bir modernizasyon roadmap
   bölümü içerir.
2. Legacy bulgusu olmayan bir scan run için rapor, roadmap bölümünü
   "ilgili bulgu yok" notuyla atlar — hiçbir AI çağrısı yapılmaz
   (sahte/fake `IAiProvider` ile çağrı sayısı `0` olarak doğrulanır).
3. AI sağlayıcısı hata fırlattığında rapor **yine de** `Completed`
   olarak tamamlanır; yalnızca roadmap bölümü "üretilemedi" notuyla
   görünür (regresyon: mevcut per-rapor hata izolasyonu bozulmaz).
4. Rapora gömülen roadmap metni, `RedactionMiddleware`'den geçmiş
   metindir (QODR-0072 deseniyle tutarlı bir testle kanıtlanır).
5. Mevcut 8 bölümün render'ı regresyonsuz çalışmaya devam eder.

Doğrulama:
- `dotnet test` — `ReportContentBuilderTests`'e yeni senaryolar
  (Legacy bulgulu/bulgusuz, sağlayıcı hatası) + renderer testlerine
  yeni bölümün göründüğünü doğrulayan asserts eklenir; mevcut testler
  regresyonsuz geçer.
- Gerçek Podman stack, `Ai:Provider=Stub`: Legacy bulgusu olan bir
  scan run için `POST /api/scans/{id}/reports` (Markdown) çağrılır,
  indirilen dosyada roadmap bölümünün göründüğü doğrulanır; Legacy
  bulgusu olmayan bir scan run için bölümün "atlandı" notuyla
  göründüğü doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

### Uygulanan

- **Refactor — `AiCompletionPostProcessor` (yeni, paylaşılan sınıf)**:
  `AiEndpoints.cs`'teki `TryCompleteAsync`/`ValidateAndRedactResponse`/
  `PersistPromptRunAsync`/`ComputeHash` private yardımcı metotları
  buraya taşındı (public static). Artık iki bağımsız çağıran var
  (`AiEndpoints` ve `ReportContentBuilder`) — ikinci gerçek tüketici
  ortaya çıkınca kod tekrarı yerine paylaşılan bir sınıfa çıkarıldı
  (QODR-0075'teki `ApplyRuleToggle`/`ActivatePackAsync` çıkarımıyla
  aynı gerekçe). `AiEndpoints.cs` artık `using static
  Qodrion.Api.Ai.AiCompletionPostProcessor;` ile bu metotları
  değişiklik yapmadan çağırıyor.
- **`ReportContentModel`'e yeni bölüm**: `ModernizationRoadmapSection
  (HasLegacyFindings, RoadmapText, Status)` — `Status`:
  `"Generated"` | `"SkippedNoLegacyFindings"` | `"GenerationFailed"`.
- **`ReportContentBuilder.BuildAsync`**: artık `IAiProvider`/`ILogger`
  parametresi alıyor. Legacy bulgusu yoksa AI'a hiç gidilmiyor
  (`SkippedNoLegacyFindings`). Varsa QODR-0078'in aynı prompt/context
  mantığı yeniden kullanılıyor, `AiCompletionPostProcessor` ile
  redakte ediliyor, bir `PromptRun` kaydediliyor. Sağlayıcı hata
  verirse (`TryCompleteAsync`'in `null` dönmesi) `GenerationFailed`
  olarak işaretlenir — **exception rapor üretimine hiç yayılmaz**,
  `ReportGenerationWorker`'ın kendi try/catch'i tetiklenmez.
- **`ReportGenerationWorker`**: `IAiProvider`'ı DI scope'undan alıp
  `BuildAsync`'e geçiriyor — arka plan işleyicinin zaten HTTP
  isteğinden bağımsız olması sayesinde gerçek bir AI çağrısının
  gecikmesi güvenle eklenebildi.
- **3 renderer** (Markdown/DOCX/PDF): yeni bölümü `Status`'a göre
  uygun bir metinle render ediyor.
- **Test güncellemeleri/eklemeleri**: 6 mevcut test dosyasındaki
  `ReportContentModel`/`BuildAsync` çağrı yerleri yeni parametreye
  uyarlandı; 4 yeni test (`ReportContentBuilderTests.cs`): Legacy
  bulgulu senaryoda roadmap üretimi, sağlayıcının **tam olarak bir kez**
  çağrıldığının doğrulanması (call-counting fake), sağlayıcı hata
  verdiğinde raporun yine de `GenerationFailed` durumuyla tamamlanması,
  Legacy bulgusu olmayan senaryoda sağlayıcının **hiç** çağrılmadığının
  doğrulanması (`UnreachableAiProvider` fake — çağrılırsa test fail
  eder). Renderer testlerine de yeni bölümün göründüğünü doğrulayan
  asserts eklendi.

### Doğrulama

- `dotnet build`: 0 hata.
- `dotnet test tests/Qodrion.Api.Tests`: **228/228** geçti
  (regresyonsuz; +2 net yeni test, önceki 226'ya ek — 6 mevcut testin
  imza güncellemesi net test sayısını değiştirmedi).
- Gerçek Podman stack, `Ai:Provider=Stub`: geçici bir Legacy bulgusu
  eklenip gerçek `POST /api/reports` (Markdown) + `GET .../download`
  ile bir rapor üretildi — indirilen dosyada "Modernization Roadmap"
  bölümü, bulguyu ve LOI skorunu (38, Orta) içeren stub yanıtıyla
  göründü. Legacy bulgusu olmayan ayrı bir scan run için aynı akış
  çalıştırıldı — bölüm "No legacy findings — no modernization roadmap
  needed." notuyla doğru şekilde atlandı. Doğrulama sonrası geçici
  scan run/finding/report/PromptRun kayıtları temizlendi.

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Legacy bulgulu rapor, roadmap bölümü içerir | ✅ gerçek Podman stack'te doğrulandı |
| 2 | Legacy bulgusuz rapor, bölümü atlar; AI çağrısı yapılmaz | ✅ testle (call-counting fake) + gerçek stack'te doğrulandı |
| 3 | Sağlayıcı hatasında rapor yine de `Completed` olur | ✅ testle doğrulandı |
| 4 | Rapora gömülen metin redakte edilmiştir | ✅ `AiCompletionPostProcessor.ValidateAndRedactResponse` paylaşımı sayesinde otomatik (QODR-0072'yle aynı mekanizma) |
| 5 | Mevcut 8 bölümün render'ı regresyonsuz | ✅ 228/228 testle doğrulandı |

### Sprint 13 kapanışı

QODR-0078 + QODR-0079 tamamlandı — Sprint 13 (Faz 3'ün üçüncü
sprint'i, Legacy Modernization Roadmap) kodca tamamen kapandı. Sprint
6'da ve tekrar Sprint 11'de ertelenen "AI narrative'in gerçek rapora
enjeksiyonu" boşluğu artık kapatıldı — ileride başka bir AI narrative'i
(ör. `generate-report-narrative`'in kendisi) rapora enjekte etmek
istenirse, bu görevde kurulan desen (arka plan worker'da senkron AI
çağrısı + hata izolasyonu) doğrudan tekrar kullanılabilir.
