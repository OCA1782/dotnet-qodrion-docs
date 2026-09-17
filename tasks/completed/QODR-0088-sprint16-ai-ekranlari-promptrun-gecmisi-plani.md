## QODR-0088 — Sprint 16: Kalan AI Ekranları + PromptRun Geçmişi (Plan / İndeks)

Tür: Feature (çok parçalı)
Öncelik: Medium
Tahmini efor: ~0.75 sprint (3 alt görev)
Kaynak: Sprint 15 kapanışında (QODR-0087) not edilen kapsam dışı
kalemler — kullanıcıyla yapılan Sprint 16 kapsam belirleme
görüşmesinde (2026-09-17) seçildi.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Ai/`, `web/components/findings/`, `web/app/(app)/scans/[scanId]/reports/`, `web/app/(app)/`)
- Docs: `C:/PROJECTS/docs/qodrion`

### Araştırmadan netleşen durum

QODR-0087 (Sprint 15), Web Console'daki ilk AI-tetiklemeli ekranı
(Modernization Roadmap) dar kapsamda ekledi ve bilinçli olarak diğer 3
AI endpoint'ini (`explain-finding`/`suggest-remediation`/
`generate-report-narrative`) UI'sız bıraktı. Bu sprint, artık
doğrulanmış olan trigger+sonuç desenini (`GenerateReportControl`/
`ModernizationRoadmapControl` ile aynı) bu 3 endpoint'e ve yeni bir
PromptRun geçmişi ekranına genişletiyor.

**Önemli kısıt (araştırmada netleşen)**: `PromptRun` entity'sinin kendi
doküman yorumu açık: "Tam prompt/response metni bilinçli olarak
SAKLANMAZ (yalnızca hash'ler)" (bkz. v6.1 bölüm 13 "Prompt metadata
log"). Bu yüzden PromptRun geçmişi ekranı bir **audit/metadata trail**'dir
(Audit Log ekranıyla aynı ruh) — geçmiş AI yanıtlarının metnini
**göstermez** (zaten saklanmıyor), yalnızca hangi template'in
ne zaman, hangi context/response hash'iyle, hangi durumda (`Ok`/
`NeedsReview`) çalıştığını gösterir.

### Alt görevler

| # | Task ID | Başlık | Bağımlılık | Durum |
|---|---|---|---|---|
| 1 | QODR-0089 | Explain Finding + Suggest Remediation UI (Finding Detail Dialog) | Sprint 6 (QODR-0041-0046), Sprint 15 (QODR-0087) | completed |
| 2 | QODR-0090 | Generate Report Narrative UI (Report Center) | Sprint 4 (Report Center), Sprint 15 (QODR-0087) | completed |
| 3 | QODR-0091 | PromptRun Geçmişi Ekranı (yeni liste endpoint'i + ekran) | Sprint 6 (QODR-0046), Sprint 15 (QODR-0087) | completed |

Bu üç alt görev birbirinden bağımsızdır (paralel de yapılabilir).

### Kapsam dışı bırakılan diğer kalemler (bu sprint için seçilmedi)

- Proje genelinde multi-tenant `TenantId` düzeltmesi (bilinen, kabul
  edilmiş MVP sınırlaması — büyük mimari değişiklik).
- Scan Setup formundaki gizli alanlar (yeni Worker yeteneği gerektirir).
- `LegacyObsolescenceIndexCalculator`/`RiskScoreCalculator` ağırlık
  yapılandırması.
- Çoklu AI sağlayıcı desteği (OpenAI/self-hosted) — kullanıcı kararı
  gerektirir.
- AI hallucination/sayısal-iddia çapraz doğrulaması, yanıt uzunluğu
  sınırlaması.
- Daha derin Windows Agent, Golden Repo/precision-recall genişletmesi.

### Doğrulama stratejisi (sprint genelinde)

- `dotnet test` — mevcut testler regresyonsuz geçmeli; her alt görev
  kendi yeni testlerini ekler.
- Gerçek Podman stack (`Ai:Provider=Stub`), `curl` ile smoke-test +
  `podman compose build web` (type-check) — önceki sprintlerle tutarlı
  (bu oturumda tarayıcı otomasyonu/kalıcı dev DB admin oturum bilgisi
  yoksa aynı sınırlama notu düşülür).

### Git izinleri

- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Not

Bu plan dosyası bir indekstir; her alt görev kendi `QODR-00XX`
dosyasında detaylandırılmıştır (`tasks/completed/`).

## Sonuç — Sprint 16 kapandı

Üç alt görev de tamamlandı (2026-09-17): QODR-0089 (explain-finding +
suggest-remediation UI, Finding Detail Dialog'a bundled), QODR-0090
(generate-report-narrative UI, Report Center), QODR-0091 (PromptRun
geçmişi ekranı — yeni `GET /api/ai/prompt-runs` liste endpoint'i +
`/prompt-runs` sayfası; implementasyon sırasında `mark-review`
endpoint'inin anlamı yanlış anlaşılmıştı — "incelendi işaretle" değil
"incelemeye al" olduğu keşfedilip UI buna göre düzeltildi). Toplam test
sayısı Sprint 16 başlangıcındaki 345'ten **349**'a çıktı (259 Api + 88
Worker + 2 WindowsAgent — QODR-0089/0090 saf frontend olduğu için test
eklemedi, yalnızca QODR-0091 backend değişikliği içerdi). Her görevde
gerçek Podman stack (build+restart, temiz log doğrulaması, QODR-0091
için ayrıca `curl` ile RBAC smoke-test) yapıldı; tam tarayıcı E2E'si bu
oturumda mevcut olmayan tarayıcı otomasyonu ve kalıcı dev DB'nin
bilinmeyen admin oturum bilgisi nedeniyle hiçbirinde yapılamadı — her
görevin kendi Sonuç bölümünde ayrıca not edildi (Sprint 14/15 ile aynı
sınırlama).
