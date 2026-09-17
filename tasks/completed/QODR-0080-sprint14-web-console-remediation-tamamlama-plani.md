## QODR-0080 — Sprint 14: Web Console / Remediation Tamamlama Kalemleri (Plan / İndeks)

Tür: Feature/Bugfix (çok parçalı)
Öncelik: Medium
Tahmini efor: ~0.5 sprint (3 alt görev)
Kaynak: Faz 3 planlama görüşmesinde son kalan aday alan — Sprint 9/10
(Web Console) ve Sprint 7 (Remediation) planlarında bilinçli olarak
kapsam dışı bırakılan küçük kalemlerin bir araya toplanması. Sprint 11
(Gerçek AI Sağlayıcısı), Sprint 12 (Custom Policy Governance) ve
Sprint 13 (Legacy Modernization Roadmap) tamamen kapandıktan sonra
kullanıcıyla yapılan planlama görüşmesinde seçilen son öncelik alanı.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Risk/`, `src/Qodrion.Api/Findings/`, `src/Qodrion.Api/Remediation/`, `web/`)
- Docs: `C:/PROJECTS/docs/qodrion`

### Araştırmadan netleşen durum

Önceki üç sprintin aksine bu alan **tek bir bütünsel özellik değil,
küçük ve birbirinden bağımsız kalemlerin bir grab-bag'i**. Araştırma
şu kalemleri buldu (öncelik sırasına göre, en somut/dar kapsamlılar
önce):

1. **Risk Dashboard heatmap doğruluğu** (`QODR-0064`'ün kendi notu):
   heatmap, sayfalanmış (`take` en fazla 200) bir finding listesinden
   **client-side** hesaplanıyor; 200+ bulgulu bir scan'de heatmap
   eksik/yanlış oluyor. Kullanıcıya bir uyarı notu gösteriliyor ama
   veri hâlâ yanlış. Gerçek bir sunucu-taraflı aggregate endpoint'i
   gerektiriyor — bu artık küçük, iyi tanımlı bir iş.
2. **Custom gate threshold editor**: `GateEvaluator`'daki Pass/Warn/
   Block eşikleri (`<40`/`40-69`/`>=70`) ve Critical+Security otomatik
   Block kuralı tamamen sabit kod. Bu, **dört farklı sprint planında**
   (`QODR-0036`, `QODR-0073`, `QODR-0074`, `QODR-0076`) tekrar tekrar
   "ayrı bir görev" olarak ertelenen, en ısrarlı kapsam dışı kalem.
   Sprint 12'nin PolicyPack deseniyle (tenant başına bir config
   kaydı, Admin-only düzenleme) tutarlı, dar kapsamlı bir versiyonu
   uygulanabilir.
3. **İki küçük, bağımsız düzeltme**: (a) Settings → Retention
   sekmesindeki metin, `PromptRun` retention süresini yanlış
   söylüyor ("180 gün" diyor, gerçek değer `PromptRunRetentionJob`'da
   90 gün); (b) `RemediationRuleCatalog`/`PatchTemplateRegistry`
   yalnızca 3 kural→şablon eşlemesi destekliyor — mevcut
   `QD-DOCKER-SEC-002` (Dockerfile'da HEALTHCHECK eksikliği) kuralı
   için, mevcut `ApplyDockerfileUser` şablonuna yapısal olarak çok
   benzer bir 4. şablon eklenebilir (herhangi bir frontend değişikliği
   gerektirmeden, mevcut Remediation Plan/Diff Viewer akışından geçer).

### Kapsam dışı bırakılan (araştırmada bulunan ama bu sprintin
### kapsamına alınmayan) daha büyük kalemler

- **Scan Setup formundaki gizli alanlar** (analyzer seçimi, build-test
  seçeneği, timeout) — backend'de bu yeteneklerin **hiçbiri yok**
  (`POST /api/projects/{id}/scans` yalnızca "Full Scan" destekliyor);
  bu, yeni bir Worker yeteneği gerektiren daha büyük bir iş, "tamamlama"
  kapsamına girmiyor.
- **Proje genelinde multi-tenant `TenantId` düzeltmesi**: `db.Tenants.
  FirstAsync()` deseni 5 dosyada (12 çağrı yeri) kullanılıyor — gerçek
  bir düzeltme, her endpoint'te JWT claim'inden tenant çözümleme
  mimarisi kurmayı gerektirir; bu, bir "tamamlama" kaleminden çok daha
  büyük bir mimari değişiklik, kapsam dışı bırakılır (bilinen, kabul
  edilmiş bir MVP sınırlaması olarak kalır).
- **`LegacyObsolescenceIndexCalculator`'ın 5 faktörlü ağırlıklandırması
  ve `RiskScoreCalculator`'ın 5 faktörlü ağırlıkları**: gate eşiklerinin
  aksine, bu ağırlıklar hiçbir sprint planında ayrı ayrı "yapılandırılabilir
  olmalı" diye işaretlenmemiş — yalnızca gate eşikleri (Pass/Warn/Block)
  bu sprintin kapsamında.
- **Gerçek `dotnet build` dry-run, gerçek git branch/PR oluşturma,
  rollback API'si** (Remediation, `QODR-0047`'de bilinçli mimari
  kararlar) — kapsam dışı, değişmiyor.

### Alt görevler

| # | Task ID | Başlık | Bağımlılık | Durum |
|---|---|---|---|---|
| 1 | QODR-0081 | Risk Dashboard Heatmap Doğruluğu (Gerçek Aggregate Endpoint) | Sprint 9 (QODR-0064) | completed |
| 2 | QODR-0082 | Custom Gate Threshold Editor | Sprint 5 (Risk modülü) | completed |
| 3 | QODR-0083 | Küçük Düzeltmeler — Retention Metni + 4. Remediation Şablonu | Sprint 7, Sprint 10 | completed |

Bu üç alt görev birbirinden bağımsızdır (paralel de yapılabilir);
önerilen sıra yalnızca risk/etki büyüklüğüne göre (bug fix → yeni
özellik → küçük düzeltmeler).

### Doğrulama stratejisi (sprint genelinde)

- `dotnet test` — mevcut testler regresyonsuz geçmeli; her alt görev
  kendi yeni testlerini ekler.
- Gerçek Podman stack + (QODR-0081/0083 için) gerçek tarayıcı ile
  uçtan uca doğrulama — önceki sprintlerle tutarlı.

### Git izinleri

- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Not

Bu plan dosyası bir indekstir; her alt görev kendi `QODR-00XX`
dosyasında detaylandırılmıştır (`tasks/completed/`).

## Sonuç — Sprint 14 kapandı

Üç alt görev de tamamlandı (2026-09-16/17): QODR-0081 (server-side
heatmap aggregate endpoint), QODR-0082 (tenant başına gate threshold
editörü), QODR-0083 (retention metni düzeltmesi + 4. remediation
şablonu `QD-DOCKER-SEC-002`→`DockerfileHealthcheck`). Toplam test
sayısı Sprint 14 başlangıcındaki 310'dan **330**'a çıktı (249 Api + 79
Worker + 2 WindowsAgent). Her üç görevde de gerçek Podman stack
(build+restart, temiz log doğrulaması) yapıldı; tam tarayıcı E2E'si
(gerçek scan tetikleme, gerçek remediation dry-run) bu oturumda
mevcut olmayan tarayıcı otomasyonu ve kalıcı dev DB'nin bilinmeyen
admin oturum bilgisi nedeniyle yapılamadı — her görevin kendi Sonuç
bölümünde ayrıca not edildi.
