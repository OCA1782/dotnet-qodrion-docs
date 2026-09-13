## QODR-0026 — Finding Persistence & Listing API

Tür: Feature
Öncelik: High
Tahmini efor: 0.5 gün
Parent: QODR-0023 (Sprint 3 planı)
Bağımlılık: QODR-0025 (Scan Orchestration)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 9):
- `GET /api/scans/{scanId}/findings` — filtre (severity, category,
  status) + sayfalama.
- `GET /api/findings/{findingId}` — tek bulgu detayı (evidence dahil).

Mevcut durum:
- QODR-0025 ile `Finding` kayıtları DB'ye yazılıyor olacak; listeleme/
  detay endpoint'i yok.

Kapsam:
- `Findings/FindingEndpoints.cs`: `GET /api/scans/{scanId}/findings`
  (query: `severity, category, status, skip, take`), `GET
  /api/findings/{findingId}`.
- DTO: `FindingResponse` (canonical alanlar + `lifecycleStatus`).
- Yetki: herhangi bir authenticated kullanıcı (Viewer+) görebilir.

Kapsam dışı:
- Durum değişikliği (`PATCH`) — QODR-0029'un konusu.

Kabul kriterleri:
1. Bir scan'in bulguları `severity=Critical` filtresiyle doğru
   daraltılır.
2. Var olmayan `findingId` için `404`.
3. Yetkisiz (token'sız) istek `401`.

Doğrulama:
- `dotnet test` — `WebApplicationFactory` + InMemory DB ile filtre/404/401
  senaryoları.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç (2026-09-13)

Durum: VERIFIED

Yapılanlar:
- `Findings/Dtos.cs`: `FindingResponse` (canonical alanlar + `lifecycleStatus`,
  tüm enum alanları string olarak serileştirilir).
- `Findings/FindingEndpoints.cs`:
  - `GET /api/scans/{scanId}/findings` — `severity`, `category`, `status`
    query filtreleri (geçersiz enum değeri → `400`), `skip`/`take`
    sayfalama (`take` 1-200 arası clamp'lenir), var olmayan `scanId` → `404`.
  - `GET /api/findings/{findingId}` — tek bulgu detayı, var olmayan id → `404`.
  - Her iki endpoint de `RequireAuthorization()` (herhangi bir authenticated
    kullanıcı — Viewer dahil — görebilir; kapsam dışı bırakılan `PATCH`
    (QODR-0029) için ayrı, daha kısıtlı bir policy düşünülecek).
- `Program.cs`: `app.MapFindingEndpoints()` eklendi.
- Not: EF Core sorgu çeviricisi custom mapping metodunu (`ToResponse`)
  SQL'e çeviremediği için `.ToListAsync()` sonrası in-memory `Select` ile
  DTO'ya dönüştürülüyor (filtre/sayfalama DB tarafında, mapping bellekte).

Kabul kriterleri:

| Kriter | Durum | Kanıt |
|---|---|---|
| `severity=Critical` filtresiyle bulgular doğru daraltılır | ✅ | `FindingEndpointsTests.ListFindings_FiltersBySeverity` |
| Var olmayan `findingId` için `404` | ✅ | `FindingEndpointsTests.GetFinding_ForUnknownId_ReturnsNotFound` |
| Yetkisiz (token'sız) istek `401` | ✅ | `FindingEndpointsTests.ListFindings_WithoutToken_ReturnsUnauthorized` |

Ek testler (kapsam genişletildi): var olmayan `scanId` → `404`, geçersiz
`severity` değeri → `400`, tek bulgu detayının doğru alanları döndürmesi.

Test durumu: Api.Tests 22 → 28 (+6), Worker.Tests 53 (değişmedi). Toplam 81
test, tümü geçti (`dotnet test` — Passed: 81, Failed: 0).

Değişen dosyalar (code repo):
- `src/Qodrion.Api/Findings/Dtos.cs` (yeni)
- `src/Qodrion.Api/Findings/FindingEndpoints.cs` (yeni)
- `src/Qodrion.Api/Program.cs` (değişti)
- `tests/Qodrion.Api.Tests/FindingEndpointsTests.cs` (yeni)

Sonraki görev: QODR-0027 (Static Risk Score + Gate).
