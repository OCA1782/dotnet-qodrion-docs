## QODR-0092 — Report Narrative'in Rapora Otomatik Enjeksiyonu

Tür: Feature
Öncelik: Medium
Tahmini efor: 0.5 gün
Kaynak: QODR-0090'ın kendi kapsam dışı notu ("Narrative'in gerçek bir
rapora enjekte edilmesi... bu görevde kurulmaz"); kullanıcıyla yapılan
Sprint 17 kapsam belirleme görüşmesinde (2026-09-17) seçildi. Tek,
bağımsız bir kalem olduğu için (Sprint 14-16'nın aksine) ayrı bir
"Sprint N planı" indeks dosyası açılmadı — doğrudan tek görev olarak
ele alınıyor.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Reports/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
QODR-0079, tam olarak aynı boşluğu Legacy-only "Modernization Roadmap"
için kapatmıştı (`ReportContentModel`'e yeni bölüm, `ReportContentBuilder.
BuildAsync`'e `IAiProvider` enjeksiyonu, hata izolasyonu, 3 renderer
güncellemesi). Bu görev **aynı deseni**, `generate-report-narrative`
endpoint'inin kapsadığı **tüm bulgular** (yalnızca Legacy değil) için
uyguluyor — QODR-0079'un doğrudan bir emsali/tekrarı.

Mevcut durum:
- `ReportContentModel`'de 9 bölüm var (8 orijinal + QODR-0079'un
  `ModernizationRoadmapSection`'ı); narrative için hiçbir bölüm yok.
- `ReportContentBuilder.BuildAsync(db, scanRunId, aiProvider, logger, ct)`
  zaten `IAiProvider` alıyor (QODR-0079'dan) — narrative için yeniden
  kablo çekmeye gerek yok, yalnızca yeni bir `BuildNarrativeAsync`
  yardımcı metodu eklenip mevcut akışa bir çağrı daha eklenecek.
- `PromptTemplateRegistry.BuildGenerateReportNarrativePrompt(contexts)`
  zaten var (Sprint 6, `AiEndpoints.cs`'teki bağımsız endpoint
  tarafından kullanılıyor) — aynen yeniden kullanılır.
- 3 renderer'ın (`Markdown`/`Docx`/`Pdf`) her biri, `AppendModernizationRoadmap`
  adında bir private yardımcı metoda sahip — doğrudan uygulanabilir
  emsal.

Kapsam:
- **`ReportContentModel`'e yeni bölüm**: `NarrativeSection(string?
  NarrativeText, string Status)` — `Status`: `"Generated"` |
  `"SkippedNoFindings"` (scan run'da hiç bulgu yoksa — nadir ama
  `generate-report-narrative` endpoint'inin kendisinin de `400`
  döndüğü durum) | `"GenerationFailed"`.
- **`ReportContentBuilder.BuildAsync`**: yeni bir `BuildNarrativeAsync(
  db, findings, aiProvider, logger, ct)` çağrılır (Roadmap'in **Legacy
  bulgularıyla sınırlı** kapsamının aksine, **tüm bulgular** context
  olarak kullanılır — `generate-report-narrative` endpoint'inin kendi
  kapsamıyla birebir aynı). Hata izolasyonu `BuildModernizationRoadmapAsync`
  ile birebir aynı desen: sağlayıcı hatası → `GenerationFailed`, rapor
  yine de `Completed` olarak tamamlanır.
- **`PromptRun` kaydı**: `TemplateId` zaten `PromptTemplateRegistry`'nin
  narrative şablonu tarafından belirleniyor (bağımsız endpoint'le aynı
  `TemplateId`) — audit/dedup için mevcut `PersistPromptRunAsync`
  paylaşılan yardımcı metodu kullanılır.
- **Renderer güncellemeleri**: `MarkdownReportRenderer`/
  `DocxReportRenderer`/`PdfReportRenderer`'a `AppendNarrative` (yeni
  bölüm, `ModernizationRoadmap`'in hemen üstünde/altında — implementasyon
  sırasında en okunabilir sıraya karar verilir) eklenir.

Kapsam dışı:
- Manuel tetikleme toggle'ı (QODR-0079'un kararıyla tutarlı — bulgu
  varsa her zaman otomatik üretilir).
- Web Console'da ayrı bir narrative görüntüleme ekranı (rapor
  dosyasının içinde görünür — QODR-0090'ın bağımsız ekranı zaten var,
  bu ayrı bir kullanım senaryosu).
- Var olan geçmiş raporların yeniden üretilmesi.
- `ModernizationRoadmapSection`'ın kendisinde herhangi bir değişiklik.

Kabul kriterleri:
1. Bulgusu olan bir scan run için üretilen rapor (Markdown/DOCX/PDF),
   tüm bulgulara dayalı bir narrative bölümü içerir.
2. Hiç bulgusu olmayan bir scan run için rapor, narrative bölümünü
   "ilgili bulgu yok" notuyla atlar — hiçbir AI çağrısı yapılmaz.
3. AI sağlayıcısı hata fırlattığında rapor yine de `Completed` olarak
   tamamlanır; yalnızca narrative bölümü "üretilemedi" notuyla görünür
   (regresyon: mevcut per-rapor hata izolasyonu bozulmaz, özellikle
   `ModernizationRoadmapSection`'ın kendi hata izolasyonu etkilenmez).
4. Rapora gömülen narrative metni, `RedactionMiddleware`'den geçmiş
   metindir (QODR-0072/0079 deseniyle tutarlı bir testle kanıtlanır).
5. Mevcut 9 bölümün (8 orijinal + Roadmap) render'ı regresyonsuz
   çalışmaya devam eder.

Doğrulama:
- `dotnet test` — `ReportContentBuilderTests`'e yeni senaryolar (bulgulu/
  bulgusuz, sağlayıcı hatası) + renderer testlerine yeni bölümün
  göründüğünü doğrulayan assert'ler eklenir; mevcut testler regresyonsuz
  geçer.
- Gerçek Podman stack, `Ai:Provider=Stub`: bulgusu olan bir scan run
  için `POST /api/scans/{id}/reports` (Markdown) çağrılır, indirilen
  dosyada narrative bölümünün göründüğü doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

Uygulanan:
- `ReportContentModel.cs`: `NarrativeSection(string? NarrativeText,
  string Status)` — `Status`: `"Generated"` | `"SkippedNoFindings"` |
  `"GenerationFailed"`. `ReportContentModel`'e 10. bölüm olarak eklendi.
- `ReportContentBuilder.cs`: yeni `BuildNarrativeAsync` — `Modernization
  RoadmapAsync` ile birebir aynı hata izolasyonu deseni, ama **tüm
  bulgular** (yalnızca Legacy değil) context olarak kullanılır
  (`PromptTemplateRegistry.BuildGenerateReportNarrativePrompt` — Sprint
  6'daki bağımsız endpoint'le aynı şablon). `BuildAsync` artık her iki
  bölüm için de (Roadmap + Narrative) ayrı ayrı `IAiProvider` çağırır.
- 3 renderer'a (`Markdown`/`Docx`/`Pdf`) `AppendNarrative` eklendi —
  `AppendModernizationRoadmap`'in hemen ardından, `AppendEvidenceAppendix`'ten
  önce.
- Test: `ReportContentBuilderTests.cs`'e 2 yeni test
  (`BuildAsync_WithNonLegacyFindingsOnly_SkipsRoadmapButStillGeneratesNarrative`
  — Narrative'in Roadmap'ten daha geniş kapsamını kanıtlar;
  `BuildAsync_NarrativeWithEmailInFilePath_IsRedactedInEmbeddedText` —
  redaksiyon katmanının rapora gömülen metinde de çalıştığını kanıtlar)
  + mevcut 4 teste yeni `Narrative` assert'leri eklendi (`CallsAiProviderExactlyOnce`
  testi artık `2` bekliyor — Roadmap + Narrative birlikte). Renderer
  testlerinde (`Markdown`/`Docx`/`Pdf`/`EdgeCase`) yeni zorunlu
  `NarrativeSection` argümanı 10 constructor çağrısına eklendi.

Doğrulama:
- `dotnet build` / `dotnet test`: 0 hata, **351 toplam** test (261 Api +
  88 Worker + 2 WindowsAgent) — hepsi geçti (yeni 2 test + güncellenen
  4 test dahil).
- `podman compose build api` + container restart: temiz başlangıç,
  log'larda hata yok.
- Not: Gerçek Podman stack üzerinden `POST /api/scans/{id}/reports`
  çağrısıyla uçtan uca doğrulama (indirilen dosyada narrative bölümünün
  gerçekten göründüğünü teyit etme) bu oturumda yapılamadı — Sprint
  14-16'nın tüm görevleriyle aynı sınırlama (bilinmeyen dev DB admin
  oturum bilgisi). `ReportContentBuilderTests`'in doğrudan `BuildAsync`
  çağrısı + renderer testlerinin dosya içeriği assert'leri, aynı kod
  yolunu (yalnızca gerçek bir HTTP isteği + kuyruk olmadan) uçtan uca
  kapsıyor.

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Bulgulu scan run raporunda narrative bölümü | ✅ `BuildAsync_WithFullData_...` + renderer testleri |
| 2 | Bulgusuz scan run'da "atlandı" notu, AI çağrısı yok | ✅ `BuildAsync_WithNoFindingsOrRiskScore_...` (`UnreachableAiProvider`) |
| 3 | Sağlayıcı hatasında rapor yine Completed, yalnızca bölüm eksik | ✅ `BuildAsync_WhenAiProviderThrows_...` |
| 4 | Rapora gömülen narrative redakte edilmiş | ✅ `BuildAsync_NarrativeWithEmailInFilePath_...` |
| 5 | Mevcut 9 bölümün render'ı regresyonsuz | ✅ Tüm mevcut renderer testleri geçti |
