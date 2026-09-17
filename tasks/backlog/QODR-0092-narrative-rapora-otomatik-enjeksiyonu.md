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
