## QODR-0077 — Sprint 13: Legacy Modernization Roadmap (Plan / İndeks)

Tür: Feature (çok parçalı)
Öncelik: High
Tahmini efor: ~0.5 sprint (2 alt görev)
Kaynak: v6.1 bölüm 1.1'de "Legacy modernization roadmap" — Sprint 6
(`QODR-0041`) planlamasında AI Reasoning modülünün 6 kullanım
alanından biri olarak listelenmiş ama "Faz 2+ (bu sprintte ele
alınmayacak kadar geniş)" denilerek kapsam dışı bırakılmıştı (bkz.
`docs/qodrion/tasks/completed/QODR-0041-sprint6-ai-reasoning-redaction-plani.md`
satır 34, 122, 218). Ayrıca bölüm 6 (.NET Sürüm Matrisi, `QODR-0053`)
en eski Framework kademesi (4.0-4.6.1) için tool'un yalnızca "static +
modernization roadmap" sunacağını belirtiyor. Bu, **Faz 3**'ün üçüncü
sprint'idir — Sprint 11 (Gerçek AI Sağlayıcısı) ve Sprint 12 (Custom
Policy Governance) tamamen kapandıktan sonra kullanıcıyla yapılan
planlama görüşmesinde seçilen öncelik alanı.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Ai/`, `src/Qodrion.Api/Reports/`)
- Docs: `C:/PROJECTS/docs/qodrion`

### Neden şimdi Legacy Modernization Roadmap?

Worker'ın `LegacyDotNetAnalyzer`'ı zaten 4 kural üretiyor
(`QD-LEGACY-EOL-001/002`, `QD-LEGACY-PATTERN-001/002` — WCF/WebForms),
`NuGetDependencyAnalyzer` beşincisini (`QD-LEGACY-DEP-001`,
packages.config) üretiyor, `LegacyObsolescenceIndexCalculator`
(bölüm 8.3) bunları 5 faktörlü ağırlıklı bir skora (Framework EOL
%30, dependency lock %20, WCF/WebForms yoğunluğu %20, build-ortamı
bağımlılığı %15, migration-blocker sayısı %15) dönüştürüyor ve
raporlarda `TechnicalHealthSection.LegacyObsolescenceIndex` olarak
görünüyor. Her Legacy bulgusunun `RemediationHint`'i bile **kelimesi
kelimesine** "Legacy Obsolescence Index ve modernizasyon roadmap'ine
dahil edin." diyor — yani kod zaten bu özelliği bekliyor, ama hiç
inşa edilmedi. Sprint 11'de (`QODR-0071/0072`) gerçek bir Anthropic
sağlayıcısı ve response-safety katmanları kurulduğuna göre, bu artık
inşa edilebilir bir özellik.

### Mimari karar — rapor üretimi neden AI çağrısına bağlanabilir

`ReportGenerationWorker` zaten `ReportGenerationQueue`'yu tüketen
**arka plan, senkron HTTP isteğinden bağımsız** bir `BackgroundService`
(her rapor kendi try/catch'i içinde, bir raporun başarısızlığı
kuyruğun geri kalanını etkilemiyor). Bu, gerçek bir Anthropic API
çağrısının (saniyeler sürebilecek gecikmesiyle) rapor üretimine
eklenmesi için **doğru** yer — Sprint 6/11'de "AI narrative → gerçek
rapora enjeksiyon" iki kez bilinçli olarak ertelenmişti (bkz.
QODR-0041 satır 122, QODR-0070 kapsam dışı listesi); bu sprint o
boşluğu kapatıyor.

### Bilinen kısıtlar/tasarım notları

- `PromptRun`, ham prompt/response metnini **asla** saklamaz (yalnızca
  SHA256 hash — Sprint 6 mimari kararı). Bu, rapora gömülen roadmap
  metniyle çelişmiyor: metin, HTTP yanıtında (veya rapor dosyasında)
  kullanıcıya gösterilen tarafta zaten mevcuttu — `PromptRun` yalnızca
  audit/dedup amaçlı bağımsız bir hash tutuyor, bu değişmiyor.
- Legacy bulgusu olmayan bir scan run için hiçbir AI çağrısı
  yapılmaz (maliyet/gecikme yalnızca gerçekten ilgili olduğunda).
- AI çağrısı başarısız olursa (sağlayıcı erişilemez, rate limit vb.)
  **rapor bütünüyle başarısız olmaz** — yalnızca roadmap bölümü
  "üretilemedi" durumunda kalır, raporun geri kalanı normal şekilde
  üretilir (mevcut per-rapor hata izolasyonu ilkesiyle tutarlı).

### Alt görevler

| # | Task ID | Başlık | Bağımlılık | Durum |
|---|---|---|---|---|
| 1 | QODR-0078 | AI Destekli Modernizasyon Roadmap Endpoint'i | Sprint 6 (AI Reasoning), Sprint 11 (Anthropic Provider) | completed |
| 2 | QODR-0079 | Roadmap'in Rapora Otomatik Enjeksiyonu | QODR-0078 | completed |

Önerilen çalışma sırası: sıralı (0078 → 0079) — 0079, 0078'in
prompt/context oluşturma mantığını rapor üretim akışında yeniden
kullanır.

### Kapsam dışı (bu sprintte yapılmayacak)

- Yapılandırılmış (JSON) migration adımları/efor tahmini/zamanlama —
  yalnızca serbest metin AI narrative (mevcut
  `generate-report-narrative` deseniyle tutarlı), ayrı bir
  structured-authoring şeması bu sprintin kapsamı dışında.
- Yeni bir Web Console ekranı — v6.1'in 12 ekranlık MVP haritasında
  roadmap için ayrı bir ekran hiç planlanmamıştı; roadmap, mevcut
  Report Center'ın ürettiği rapor dosyasının (Markdown/DOCX/PDF)
  içinde görünür, ayrı bir görüntüleme ekranı eklenmez.
  `generate-modernization-roadmap` endpoint'i doğrudan `curl`/API
  ile de çağrılabilir durumda kalır (Sprint 6'daki diğer AI
  endpoint'leri gibi, bunlar için de ayrı bir UI hiç yapılmamıştı).
- Roadmap adımlarının otomatik olarak remediation plan'a veya bir
  ticket sistemine dönüştürülmesi.
- `LegacyObsolescenceIndexCalculator`'ın ağırlıklandırma mantığında
  değişiklik.

### Doğrulama stratejisi (sprint genelinde)

- `dotnet test` — mevcut `ReportContentBuilderTests`/
  `AiEndpointsTests`/`ReportRenderingEdgeCaseTests` regresyonsuz
  geçmeli; yeni davranış için yeni testler eklenir (sahte/fake
  `IAiProvider` ile rapor üretim akışının AI'ı doğru çağırıp
  çağırmadığı test edilir).
- `StubAiProvider` ile (API anahtarı gerekmeden) uçtan uca manuel
  doğrulama: Legacy bulgusu olan bir scan run için rapor üretilir,
  Markdown çıktısında roadmap bölümünün göründüğü doğrulanır; Legacy
  bulgusu olmayan bir scan run için bölümün atlandığı doğrulanır.

### Git izinleri

- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Not

Bu plan dosyası bir indekstir; her alt görev kendi `QODR-00XX`
dosyasında detaylandırılmıştır (`tasks/backlog/`).
