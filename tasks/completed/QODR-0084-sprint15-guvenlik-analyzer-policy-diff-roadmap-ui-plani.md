## QODR-0084 — Sprint 15: Security Analyzer Boşluğu + Policy Diff + Roadmap UI (Plan / İndeks)

Tür: Feature/Bugfix (çok parçalı)
Öncelik: Medium
Tahmini efor: ~0.5-1 sprint (3 alt görev)
Kaynak: Kullanıcıyla yapılan Sprint 15 kapsam belirleme görüşmesi
(2026-09-17). Sprint 8'in MVP çıkış kriterleri kontrol listesi
(`architecture/qodr-0059-mvp-cikis-kriterleri-kontrol-listesi.md`) ve
Sprint 12/13'ün kendi "kapsam dışı" notları taranarak bir aday liste
çıkarıldı; kullanıcı üç kalemi seçti.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Worker/Analyzers/`, `src/Qodrion.Api/PolicyLite/`, `web/components/settings/`, `src/Qodrion.Api/Ai/`, `web/app/(app)/scans/[scanId]/`)
- Docs: `C:/PROJECTS/docs/qodrion`

### Araştırmadan netleşen durum

Sprint 0-14 tamamlandı (Sprint 0-8 = v6.1 orijinal MVP roadmap'i;
Sprint 9-14 = Faz 3 ekleri: Web Console, gerçek AI sağlayıcı, custom
policy governance, legacy modernization roadmap, tamamlama kalemleri).
Araştırma sırasında proje genelinde biriken "kapsam dışı" notları
tarandı; üç bağımsız kalem seçildi:

1. **Security analyzer boşluğu** (`architecture/qodr-0059-...md`'de
   Faz 2 için işaretlenmiş): `BuiltInRuleCatalog`'da 5 Security kuralı
   tanımlı ama yalnızca `QD-DOTNET-SEC-001` (`GitleaksSecretScanner`)
   fiilen bir analyzer tarafından üretiliyor. `SEC-002..005` katalogda
   var ama hiçbir analyzer bunları üretmiyor — Sprint 2'den (QODR-0011)
   beri fark edilmemiş bir boşluk, QODR-0055'in gerçek repo
   doğrulamasında ampirik olarak ortaya çıktı.
2. **PolicyPack rule-level diff** (QODR-0075/QODR-0076'nın ikisinin de
   ayrı ayrı ertelediği): değişiklik önerileri (`PolicyChangeRequest`)
   ve YAML import akışı, ham JSON/YAML gösteriyor — kural bazlı
   (added/removed/changed) bir diff yok.
3. **Modernization Roadmap UI ekranı** (QODR-0078'in kendi kapsam dışı
   notu): `POST /api/ai/generate-modernization-roadmap` yalnızca API
   üzerinden çağrılabiliyor.

**Önemli düzeltme (planlama sırasında ortaya çıktı)**: araştırma
raporu "roadmap UI'ı, diğer 3 AI endpoint'i gibi UI'a sahip olacak"
şeklinde çerçevelemişti — bu **yanlıştı**. Doğrudan kod taramasıyla
doğrulandı: `web/`'de `explain-finding`/`suggest-remediation`/
`generate-report-narrative`/`generate-modernization-roadmap`
endpoint'lerinin **hiçbirine** ait tek bir satır frontend kodu yok.
Roadmap ekranı, Web Console'daki **ilk** AI-tetiklemeli ekran olacak.
Kullanıcıya bu düzeltme sunuldu; kapsamı **dar tutma** kararı verildi
(yalnızca Roadmap ekranı — diğer 3 AI endpoint'i UI'sız kalmaya devam
eder, paylaşılan bir "AI Assist" deseni kurma gibi daha büyük bir işe
girilmez).

### Alt görevler

| # | Task ID | Başlık | Bağımlılık | Durum |
|---|---|---|---|---|
| 1 | QODR-0085 | Security Analyzer Boşluğu (`QD-DOTNET-SEC-002..005`) | Sprint 2 (QODR-0011/0017) | completed |
| 2 | QODR-0086 | PolicyPack Rule-Level Diff (Change Request + Import Preview) | Sprint 12 (QODR-0074/0075/0076) | completed |
| 3 | QODR-0087 | Modernization Roadmap UI Ekranı (dar kapsam) | Sprint 13 (QODR-0078/0079) | completed |

Bu üç alt görev birbirinden bağımsızdır (paralel de yapılabilir);
önerilen sıra risk/etki büyüklüğüne göre (analyzer doğruluğu →
governance UX → yeni bir UI yüzeyi).

### Kapsam dışı bırakılan (araştırmada bulunan ama bu sprintin
### kapsamına alınmayan) diğer kalemler

- **Proje genelinde multi-tenant `TenantId` düzeltmesi** — bilinen,
  kabul edilmiş MVP sınırlaması (QODR-0070/0074'te de not edildi),
  gerçek JWT-claim bazlı tenant çözümlemesi gerektiren büyük bir
  mimari değişiklik.
- **Scan Setup formundaki gizli alanlar** (analyzer seçimi, build-test
  seçeneği, timeout) — yeni bir Worker yeteneği gerektiriyor.
- **`LegacyObsolescenceIndexCalculator`/`RiskScoreCalculator` ağırlık
  yapılandırması** — hiçbir sprint planında "yapılandırılabilir olmalı"
  diye işaretlenmemiş (gate eşiklerinin aksine, QODR-0082).
- **Çoklu AI sağlayıcı desteği** (OpenAI/self-hosted) — kullanıcı
  kararı gerektirir, yalnızca mühendislik işi değil.
- **AI hallucination/sayısal-iddia çapraz doğrulaması, yanıt uzunluğu
  sınırlaması** — QODR-0072'nin "ayrı, daha büyük bir özellik" notu.
- **Daha derin Windows Agent** (semantic analiz, installer/auto-update,
  Agent'ın kendi auth/RBAC'ı) — QODR-0057'nin bilinçli MVP daraltması,
  büyük/çok-sprintlik bir iş.
- **Golden Repo / precision-recall genişletmesi** — QODR-0059'un
  kapanış notunda adı geçen ama henüz görev haline getirilmemiş bir
  kalem.
- **Gerçek `dotnet build` dry-run, gerçek git branch/PR, rollback API'si**
  (Remediation) — QODR-0047'nin bilinçli mimari kararı, kalıcı kapsam
  dışı (backlog boşluğu değil).
- **Cross-tenant PolicyPack registry/marketplace** — hiçbir yol
  haritasında planlı değil, yalnızca not edilip bir kenara bırakılmış
  bir fikir.

### Doğrulama stratejisi (sprint genelinde)

- `dotnet test` — mevcut testler regresyonsuz geçmeli; her alt görev
  kendi yeni testlerini ekler.
- Gerçek Podman stack ile uçtan uca doğrulama — önceki sprintlerle
  tutarlı (bu oturumda tarayıcı otomasyonu yoksa, `curl` ile).

### Git izinleri

- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Not

Bu plan dosyası bir indekstir; her alt görev kendi `QODR-00XX`
dosyasında detaylandırılmıştır (`tasks/completed/`).

## Sonuç — Sprint 15 kapandı

Üç alt görev de tamamlandı (2026-09-17): QODR-0085 (4 eksik Security
kuralı için yeni `SecurityAnalyzer`, 22→26 fiilen üretilen benzersiz
`RuleId`), QODR-0086 (PolicyPack kural-seviyesi diff — hem change
request review hem YAML import önizlemesi için; ayrıca daha önce hiç
açığa çıkmayan önerinin gerçek içeriğini gösterme boşluğu da kapatıldı),
QODR-0087 (Modernization Roadmap UI ekranı — Web Console'daki ilk
AI-tetiklemeli ekran, dar kapsamda). Toplam test sayısı Sprint 15
başlangıcındaki 330'dan **345**'e çıktı (255 Api + 88 Worker + 2
WindowsAgent — QODR-0087 saf frontend olduğu için test eklemedi).
Her görevde gerçek Podman stack (build+restart, temiz log doğrulaması,
`curl` ile RBAC smoke-test) yapıldı; tam tarayıcı E2E'si bu oturumda
mevcut olmayan tarayıcı otomasyonu ve kalıcı dev DB'nin bilinmeyen
admin oturum bilgisi nedeniyle hiçbirinde yapılamadı — her görevin
kendi Sonuç bölümünde ayrıca not edildi (Sprint 14 ile aynı sınırlama).
