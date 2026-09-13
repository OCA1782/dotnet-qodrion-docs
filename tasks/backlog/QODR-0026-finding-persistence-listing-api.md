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
