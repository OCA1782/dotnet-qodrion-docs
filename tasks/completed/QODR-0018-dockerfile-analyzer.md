## QODR-0018 — DockerfileAnalyzer

Tür: Feature
Öncelik: P1
Tahmini efor: 0.5 gün
Parent: QODR-0011 (Sprint 2 planı)
Bağımlılık: QODR-0012 (Analyzer contract)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Worker`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (kurallar `QD-DOCKER-SEC-001..003`):
- 001: Dockerfile root user kullanıyor (`USER` direktifi yok/root).
- 002: Healthcheck tanımlı değil (`HEALTHCHECK` direktifi yok).
- 003: Güvensiz/etiketsiz (`:latest`) base image kullanılıyor.

Kapsam:
- `Analyzers/DockerfileAnalyzer.cs`: satır bazlı basit Dockerfile parser
  (tam bir Dockerfile dilbilgisi gerekmez; `FROM`, `USER`, `HEALTHCHECK`
  direktiflerini satır bazlı tanır).

Kapsam dışı:
- Multi-stage build'lerin her aşamasını ayrı ayrı değerlendirme (MVP'de
  yalnızca son/runtime stage'e bakılır).

Kabul kriterleri:
1. `USER` direktifi olmayan Dockerfile'da `QD-DOCKER-SEC-001` üretilir.
2. `HEALTHCHECK` olmayan Dockerfile'da `QD-DOCKER-SEC-002` üretilir.
3. `FROM image:latest` içeren Dockerfile'da `QD-DOCKER-SEC-003` üretilir.
4. Bu 3 riski de gidermiş "temiz" fixture Dockerfile'da hiçbir finding
   üretilmez.

Doğrulama:
- `dotnet test` — fixture Dockerfile içerikleriyle.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

---

## Sonuç (2026-09-11)

Durum: **VERIFIED**

### Oluşturulanlar
- `Analyzers/DockerfileAnalyzer.cs`: satır bazlı basit parser; yalnızca
  son `FROM` stage'i (runtime) değerlendirir.

### Doğrulama sonuçları
| Kriter | Durum | Kanıt |
|---|---|---|
| 1. `USER` yok → SEC-001 | ✅ VERIFIED | `MissingUser_ProducesRootUserFinding` |
| 2. `HEALTHCHECK` yok → SEC-002 | ✅ VERIFIED | `MissingHealthcheck_ProducesFinding` |
| 3. `:latest` → SEC-003 | ✅ VERIFIED | `LatestTag_ProducesFinding` |
| 4. Temiz (USER+HEALTHCHECK+sabit tag) çok-aşamalı Dockerfile → finding yok | ✅ VERIFIED | `WellFormedDockerfile_ProducesNoFindings` |

### Test özeti (kümülatif)
`dotnet test` (tüm solution) → **61 Passed**, 0 Failed (15 Api + 46 Worker).

### Sonraki görev
QODR-0019 (TestDiscoveryAnalyzer) — Sprint 2'nin son alt görevi.
