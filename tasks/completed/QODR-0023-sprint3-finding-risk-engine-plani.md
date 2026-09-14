## QODR-0023 — Sprint 3: Finding & Risk Engine (Sprint Planı / İndeks)

Tür: Feature (çok parçalı / dalga bazlı — tek session'da bitmez)
Öncelik: High
Tahmini efor: 1 sprint (v6.1 Sprint 3)
Kaynak: v6.1 doküman — bölüm 8 (Risk Scoring, Gate, Finding Lifecycle),
bölüm 9 (API), bölüm 11.3-11.4 (DB entity'leri, Canonical Finding Schema),
bölüm 14 (Worker/Job Orchestration), bölüm 18 (Sprint 3 DoD).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

### Amaç
Sprint 2'de yazılan 7 analyzer'ı (şu ana kadar yalnızca fixture'larla
test edilen, DB'ye bağlı olmayan saf mantık) gerçek bir **scan
pipeline**'ına bağlamak: DB'ye yazılan `Finding`/`ScanRun` kayıtları,
statik risk skoru, Legacy Obsolescence Index, sayısal gate kararları ve
finding lifecycle (durum geçişleri).

### v6.1 Sprint 3 Definition of Done
"Normalized finding store, Static Risk Score, Legacy Obsolescence Index
hesaplayıcı, sayısal gate eşikleri, finding lifecycle."

### Alt görevler (bağımlılık sırasına göre)

| # | Task ID | Başlık | Bağımlılık | Durum |
|---|---|---|---|---|
| 1 | QODR-0024 | Scan & Finding DB şeması (ScanRun, Finding, RiskScore + migration) | Sprint 2 | ✅ completed |
| 2 | QODR-0025 | Scan Orchestration (POST scans, Worker ScanRunJob, tüm analyzer'ları çalıştırma) | QODR-0024 | ✅ completed |
| 3 | QODR-0026 | Finding Persistence & Listing API (GET scans/{id}/findings, GET findings/{id}) | QODR-0025 | ✅ completed |
| 4 | QODR-0027 | Static Risk Score + Gate Kararları (Pass/Warn/Block) | QODR-0026 | ✅ completed |
| 5 | QODR-0028 | Legacy Obsolescence Index | QODR-0026 | ✅ completed |
| 6 | QODR-0029 | Finding Lifecycle (durum geçişleri + Suppression + expiry job) | QODR-0026 | ✅ completed |

Önerilen çalışma sırası: **0024 → 0025 → 0026 → (0027, 0028 paralel
düşünülebilir, sırayla) → 0029**. Risk skoru ve Legacy Index, ikisi de
Finding listesine bağımlı ama birbirinden bağımsızdır; Finding Lifecycle
(0029) ise API üzerinden herhangi bir zamanda eklenebilir, en sona
bırakılması riski azaltır (üstüne inşa edilen bir şey yok).

### Kararlaştırılması gereken teknik notlar (QODR-0024'te netleşecek)
- **Analyzer'ların çalıştığı yer**: Sprint 2'deki 7 analyzer
  (`Qodrion.Worker/Analyzers/*`) zaten Worker projesinde. Scan sırasında
  Worker, `ProjectTechStack`'e göre `CanAnalyze()` true dönen analyzer'ları
  sırayla/paralel çalıştırıp `Finding` listesi üretecek — bu kısım zaten
  hazır, yalnızca bir orkestrasyon katmanı (ScanRunJob) eklenecek.
- **Mesajlaşma deseni**: QODR-0008'deki `project.fingerprint` /
  `project.fingerprint.completed` deseniyle simetrik olarak
  `project.scan.requested` / `project.scan.completed` kuyrukları
  kullanılacak (aynı best-effort publish + resilient consumer deseni).
- **Canonical Finding DB şeması**: Worker'ın in-memory `Finding` record'u
  (QODR-0012) ile Api'nin DB `Finding` entity'si arasında bir mapping
  katmanı gerekecek (mesaj gövdesinde JSON olarak taşınacak).
- **Partial result / analyzer timeout**: v6.1'in "AnalyzerTimeoutFailed"
  kavramı bu sprintte en azından temel seviyede (bir analyzer exception
  fırlatırsa scan'in geri kalanını engellememesi) ele alınacak; tam
  timeout/iptal mekanizması Faz 2'ye bırakılabilir (YAGNI — MVP'de scan
  süreleri kısa, gerçek timeout riski düşük).

### Kapsam dışı (bu sprint'te yapılmayacak)
- Golden Repo doğrulaması, precision/recall ölçümü (Sprint 8).
- Runtime Signal / Change Frequency gibi Faz 2 risk faktörleri (bkz. v6.1
  bölüm 8.2 — 8 faktörlü model Faz 2'dedir, bu sprint yalnızca Faz 1
  statik 5 faktörlü modeli kapsar).
- Policy Lite / Break-Glass (Sprint 5).
- Report generation (Sprint 4).
- Scan cancel/partial-result UI'ı (backend'de temel destek olabilir,
  UI Sprint 4+'a bırakılabilir).

### Ortak kabul kriterleri (sprint genelinde)
1. Bir proje üzerinde scan başlatıldığında, ilgili tüm analyzer'lar
   çalışır ve bulgular DB'ye `Finding` olarak yazılır.
2. `GET /api/scans/{scanId}/risk-score` v6.1 bölüm 8.1'deki 5 faktörlü
   ağırlıklı formülle hesaplanmış, doğrulanabilir bir skor döner.
3. Legacy proje fixture'ında Legacy Obsolescence Index doğru
   kategoriye (Düşük/Orta/Yüksek/Kritik) düşer.
4. Gate kararı (Pass <40, Warn 40-69, Block ≥70; herhangi bir Critical
   Security finding'i otomatik Block) doğru üretilir.
5. Finding durumu (`PATCH /api/findings/{id}/status`) v6.1'deki geçiş
   kurallarına uyar (ör. Suppressed max 90 gün, Accepted Risk gerekçe
   zorunlu).
6. Bu sprint'te de fixture/entegrasyon testleriyle doğrulama yapılır
   (Sprint 1/2'deki test deseniyle tutarlı — `WebApplicationFactory` +
   InMemory DB, Worker tarafı için de fixture proje klasörleri).

### Doğrulama stratejisi
- `dotnet test` — hem Api hem Worker projelerinde yeni testler.
- Mümkünse gerçek Podman stack üzerinde (`QODR-0022` ile artık çalışır
  durumda) uçtan uca deneme: proje oluştur → scan başlat → bulguları ve
  risk skorunu gerçek RabbitMQ/Postgres ile gözlemle.

### Git izinleri
- Değişiklik: Evet
- Commit: Evet (her alt görev tamamlandığında, kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Not
Bu plan dosyası bir indekstir; her alt görev kendi `QODR-00XX` dosyasında
detaylandırılmıştır (`tasks/backlog/`).

## Sonuç (2026-09-13) — Sprint 3 Kapanışı

Durum: VERIFIED

Sprint 3'ün 6 alt görevinin tamamı tamamlandı:

| Görev | Konu | Kümülatif test sayısı |
|---|---|---|
| QODR-0024 | Scan & Finding DB Şeması | 67 (17 Api + 50 Worker) |
| QODR-0025 | Scan Orchestration | 75 (22 Api + 53 Worker) |
| QODR-0026 | Finding Persistence & Listing API | 81 (28 Api + 53 Worker) |
| QODR-0027 | Static Risk Score + Gate | 88 (35 Api + 53 Worker) |
| QODR-0028 | Legacy Obsolescence Index | 99 (46 Api + 53 Worker) |
| QODR-0029 | Finding Lifecycle + Suppression | **108** (55 Api + 53 Worker) |

**Toplam: 108 otomatik test, hepsi geçiyor (Sprint 2 kapanışındaki 65'ten
+43 test).**

Ortak kabul kriterlerinin durumu:
1. ✅ Scan başlatıldığında tüm analyzer'lar çalışır, bulgular `Finding`
   olarak DB'ye yazılır (QODR-0025/0026).
2. ✅ `GET /api/scans/{scanId}/risk-score` 5 faktörlü ağırlıklı skor döner
   (QODR-0027).
3. ✅ Legacy Obsolescence Index doğru kategoriye düşer (QODR-0028).
4. ✅ Gate kararı (Pass/Warn/Block + Critical-Security auto-override)
   doğru üretilir (QODR-0027).
5. ✅ Finding durum geçişleri v6.1 kurallarına uyar — gerekçe zorunluluğu,
   90 gün sınırı, rol kontrolü, expiry job (QODR-0029).
6. ✅ Fixture/entegrasyon testleriyle doğrulama yapıldı; ayrıca canlı
   Podman stack'te her alt görev sonrası `podman compose build/up` ile
   container'ların temiz başladığı doğrulandı.

Açık kalan tek nokta: RabbitMQ gerektiren uçtan uca HTTP akışları
(gerçek scan tetikleme → sonuç DB'ye yazma) bu sprintte, canlı stack'teki
admin şifresinin bilinmemesi nedeniyle tam olarak yeniden doğrulanmadı
(bkz. QODR-0025 sonuç notu); bunun yerine otomatik testler ve
container'ların temiz başlaması ile dolaylı doğrulama yapıldı. Kullanıcı
isterse admin şifresini paylaşıp tam HTTP akışını doğrulatabilir.

Sonraki adım: v6.1 yol haritasındaki Sprint 4 (Report Engine, Policy
Lite) — kullanıcı onayıyla planlanacak.
