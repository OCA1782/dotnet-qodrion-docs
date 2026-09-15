## QODR-0053 — Sprint 8: Beta Hardening (Plan / İndeks)

Tür: Feature (çok parçalı / dalga bazlı — tek session'da bitmez)
Öncelik: High
Tahmini efor: 1 sprint (v6.1 Sprint 8 — **MVP'nin son sprint'i**)
Kaynak: v6.1 doküman — bölüm 1.1 (Windows Agent), bölüm 5 (Sistem
Mimarisi), bölüm 6 (.NET Sürüm Matrisi), bölüm 7 (Analyzer tablosu),
bölüm 15 (RBAC/audit/security), bölüm 17 (Test Strategy, Golden Repo,
Acceptance), bölüm 18 (Sprint Backlog — Sprint 8 satırı), bölüm 19
(MVP çıkış kriterleri).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

### v6.1 Sprint 8 tanımı (bölüm 18 Sprint Backlog tablosu)
- **Hedef**: "Beta hardening."
- **Ana işler**: "Golden Repo, real repo validation, performance,
  security, Windows Agent smoke test."
- **Definition of Done**: "MVP çıkış kriterleri geçer."
- Bu, tablodaki **son satır**dır — Sprint 8, MVP'nin son sprint'idir.
  v6.1 dokümanı burada kapanır; sonrası doğrudan task/issue/repository
  yapısı/sınıf implementasyonu ve sprint yürütme çıktılarıdır (yeni bir
  kapsam dokümanı planlanmıyor).

### Bölüm 17 — Test Strategy / Golden Repo / Acceptance (Sprint 8'in somut spesifikasyonu)

| # | Test katmanı | Kapsam | Kabul kriteri |
|---|---|---|---|
| 1 | Unit tests | Risk calculator, rule condition, schema validator, redaction | Critical logic %80+ unit coverage |
| 2 | Analyzer fixture tests | Her rule için positive/negative örnek | Beklenen rule id/severity/evidence üretilir |
| 3 | **Golden Risky Repo** | 30 bilinçli ihlal: 6 kategori x 5 | **Critical/High precision %85+** |
| 4 | **Zero-FP Baseline** | Temiz kod örneği | Critical/High yanlış alarm yok |
| 5 | **Real repo validation** | 5+ anonimleştirilmiş gerçek/açık kaynak .NET repo | **Critical/High recall %75+; FP %15 altında** |
| 6 | **Performance** | 50k-300k LOC / 5-40 proje dosyası | İlk full scan 5-10 dk hedef; partial result çalışır |
| 7 | **Security tests** | Secret redaction, RBAC, prompt minimization, Windows Agent data flow | Kod dışa çıkışı yok; yetkisiz aksiyon engellenir |
| 8 | **Report tests** | DOCX/PDF/Markdown render | Tam, kırpılma/bozuk tablo yok |

Satır 1-2 (unit/analyzer fixture testleri) Sprint 1-7 boyunca zaten
sürekli uygulandı (234 test, `%80+` kritik mantık kapsamı fiilen
karşılanıyor) — bu sprintte yalnızca **3-8. satırlar net-new iş**tir.

### Windows Agent — mimari (bölüm 1.1/5/6/7/15)
- **Ne olduğu** (bölüm 5, Sistem Mimarisi): "Windows local
  service/desktop helper"; sorumluluğu **".NET Framework 4.x
  build/semantic analiz ve MSBuild workspace."**
- **MVP kabulü**: "Müşteri ortamında çalışır; kod dışa çıkmaz."
- **Güvenlik** (bölüm 15): "Kod/veri Qodrion sunucusuna gönderilmez."
- **Ne zaman devreye girer** (bölüm 6, .NET Sürüm Matrisi):
  yalnızca **.NET Framework 4.6.2-4.8.1** ("Supported-but-legacy")
  katmanında — "Build garantisi yok; Windows Agent varsa deep semantic
  denenir." 4.0-4.6.1 katmanında Agent kullanılmaz (yalnızca static +
  modernization roadmap).
- **Derinlik**: "Windows Agent ile build/semantic **Faz 2'de**
  derinleştirilir" — MVP'de yalnızca **smoke test** yeterlidir, tam
  semantic/MSBuildWorkspace derinliği bu sprintin kapsamı dışındadır.
- **API sözleşmesi spec'te yok**: v6.1 bölüm 12 (API tablosu) hiçbir
  `/api/agent/...` endpoint'i tanımlamıyor; Agent↔Worker/Api iletişim
  sözleşmesi bu sprintte sıfırdan tasarlanmalı.

### Kullanıcı kararları (bu planlama session'ında alındı)

1. **Windows Agent kapsamı — minimal gerçek bileşen (seçildi)**: Stub/
   health-only değil; yeni bir proje (`Qodrion.WindowsAgent`) — yerel
   `dotnet build`/`MSBuild` ile gerçek bir build smoke-test'i yapan,
   sonucu Worker'a bildiren minimal bir bileşen. Agent↔Worker iletişim
   sözleşmesi (spec'te tanımlı olmadığından) bu sprintte tasarlanır
   (bkz. QODR-0057).
2. **Real repo validation — gerçek açık kaynak repo klonu (seçildi)**:
   Sentetik/curated fixture değil; 5+ halka açık .NET reposu yerel
   olarak klonlanıp taranacak, bilinen/beklenen bulgular manuel olarak
   işaretlenip recall/false-positive hesaplanacak (bkz. QODR-0055).

### Mimari kararlar (bu planlamada netleşen)

- **Golden Repo kategorileri**: v6.1'in "6 kategori x 5 = 30" ifadesi,
  mevcut `BuiltInRuleCatalog`'daki (`src/Qodrion.Api/PolicyLite/`) 6
  aktif kategoriyle birebir örtüşüyor: `Architecture` (5 kural),
  `Security` (5), `ConfigDependency` (5), `Legacy` (5), `DockerCi` (3),
  `Test` (3) — toplam 26 kural. (`FindingCategory.Maintainability`
  enum'da var ama hiçbir kuralda kullanılmıyor — golden repo kapsamı
  dışında.) `DockerCi`/`Test` kategorilerinde yalnızca 3 benzersiz
  `RuleId` bulunduğundan, kategori başına 5 ihlal örneğine ulaşmak için
  bu iki kategoride bazı kurallar birden fazla dosya/konumda tekrar
  tetiklenecek (ör. 2 ayrı Dockerfile, farklı kural kombinasyonlarıyla
  toplam 5 ihlal — kesin dağılım QODR-0054'te netleşir).
- **Windows Agent iletişimi**: Worker ile aynı yerel RabbitMQ broker'ı
  üzerinden (`windowsagent.build.requested`/`.completed` kuyrukları) —
  ürünün "local-first" ilkesiyle tutarlı (bkz. `docs/qodrion/CLAUDE.md`
  proje notları): Qodrion'un barındırdığı bir buluta değil, müşterinin
  kendi altyapısındaki broker'a bağlanır. QODR-0007 ilkesiyle tutarlı:
  gerçek kaynak kod hiçbir zaman mesaj payload'ında taşınmaz — yalnızca
  yerel path (Agent zaten aynı makinede/ağda) ve yapılandırılmış
  build sonucu (pass/fail + hata özeti) Worker'a döner.

### Alt görevler (bağımlılık sırasına göre)

| # | Task ID | Başlık | Bağımlılık | Durum |
|---|---|---|---|---|
| 1 | QODR-0054 | Golden Risky Repo Fixture + Precision Ölçüm Harness | Sprint 1-6 (analyzer'lar) | completed |
| 2 | QODR-0055 | Zero-FP Baseline + Gerçek Repo Recall Doğrulaması | QODR-0054 | completed |
| 3 | QODR-0056 | Performans Benchmark (50k-300k LOC) | QODR-0054, QODR-0055 | completed |
| 4 | QODR-0057 | Windows Agent: Minimal Bileşen + Worker İletişim Sözleşmesi | Sprint 3 (Worker/RabbitMQ altyapısı) | completed |
| 5 | QODR-0058 | Rapor Render Tamlık Testleri (DOCX/PDF/Markdown edge-case) | Sprint 6 (Report Center) | completed |
| 6 | QODR-0059 | MVP Çıkış Kriterleri Son Doğrulama + Sprint 8/MVP Kapanışı | QODR-0054..0058 | completed |

## Sprint 8 Sonuç (2026-09-15)

Durum: **completed** — 6 alt görevin tamamı tamamlandı. MVP çıkış
kriterleri kontrol listesi: 7 kategoriden 6'sı tam, 1'i (Risk — 22/30
kural fiilen üretiliyor) kısmen karşılandı (gerekçeli, Faz 2 takip
önerili). Detay: `docs/qodrion/architecture/
qodr-0059-mvp-cikis-kriterleri-kontrol-listesi.md` ve
`tasks/completed/QODR-0059-*.md`.

Bu, v6.1 dokümanının kapsadığı MVP'nin (Sprint 0-8) kapanışıdır.

Önerilen çalışma sırası: **0054 → 0055 → 0056** (sıralı — 0055/0056,
0054'ün fixture/ground-truth altyapısını kullanır), **0057** ve **0058**
bunlardan bağımsız (paralel de düşünülebilir, ama tek session akışında
sıralı ilerlenecek), **0059** hepsinin kapanışı.

### Kapsam dışı (bu sprint'te yapılmayacak)
- Windows Agent'ın tam semantic/`MSBuildWorkspace` derinliği (cross-
  project symbol resolution vb.) — Faz 2.
- Windows Agent için kurulum paketi/installer, otomatik güncelleme —
  yalnızca "çalışır" smoke-test seviyesi.
- Gerçek prod-ölçek performans altyapısı (dedicated benchmark server) —
  geliştirici makinesinde ölçüm yeterli.
- Web Console UI — tüm proje boyunca olduğu gibi backend-only kalınır;
  bölüm 4'teki "Windows Agent health" ekranı UI kapsamı dışında,
  yalnızca API/veri modelinde bir health/status alanı olarak temsil
  edilir.

### Ortak kabul kriterleri (sprint genelinde, bölüm 19'dan)
1. Golden Risky Repo: Critical/High precision ≥ %85.
2. Zero-FP baseline: temiz kod örneğinde Critical/High yanlış alarm yok.
3. Gerçek repo doğrulaması (5+ repo): Critical/High recall ≥ %75, false
   positive < %15.
4. Performans: 50k-300k LOC ilk full scan 5-10 dk hedefi; partial
   result çalışır durumda.
5. Güvenlik testleri: secret redaction, RBAC, prompt minimization,
   Windows Agent data-flow izolasyonu doğrulanır — kod dışa çıkmaz.
6. Rapor testleri: DOCX/PDF/Markdown render'da kırpılma/bozuk tablo yok.
7. Windows Agent: müşteri ortamında çalışır, kod/veri Qodrion
   sunucusuna gönderilmez (yalnızca yapılandırılmış sonuç).
8. Bölüm 19'daki tüm MVP çıkış kriterleri karşılanır (bkz. QODR-0059).

### Doğrulama stratejisi
- `dotnet test` (yeni fixture/entegrasyon testleri, QODR-0054/0057/0058).
- Golden Repo + gerçek klonlanmış repolar üzerinde precision-recall
  ölçüm harness'i (QODR-0054/0055'te tasarlanır).
- Performans ölçümü: `Stopwatch`/basit zamanlama, geliştirici makinesi
  üzerinde (QODR-0056).
- Mümkünse Podman stack üzerinde uçtan uca doğrulama (scan tetikle →
  sonuç bekle).

### Git izinleri
- Değişiklik: Evet
- Commit: Evet (her alt görev tamamlandığında, kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Not
Bu plan dosyası bir indekstir; her alt görev kendi `QODR-00XX`
dosyasında detaylandırılmıştır (`tasks/backlog/`).
