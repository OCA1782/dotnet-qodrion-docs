# QODR-0163 — Faz 3: Sınır doğrulama ve sözleşme

Durum: **tamamlandı** (2026-12-04). Doğrulama: backend 622 test (Api 470 + Worker 144 + Agent 8) geçti, satır %92,8 / dal %83,3; web 411 test, lint + typecheck + build temiz, satır %92,75 / dal %81,2. Plan: `architecture/qodr-0160-onleme-onerileri-ve-uygulama-plani.md` (Faz 3).

## Yapılanlar
| Madde | Çözüm | Konum |
|---|---|---|
| Doğrulanmamış girdi | .NET 10 `AddValidation()` + tüm `*Request` DTO'larındaki string alanlara `[property: StringLength(n)]` üst sınırları (Username 100, Password 200, Name 200, Reason/Note 2000, Token/ApiKey 4000, Path 1000, …). Aşırı uzun parola ile hasher'ı CPU'da yorma (DoS) engellendi. Kestrel gövde sınırı 10 MB. İhlal → 400 problem+json (+ `errors`). | `Program.cs`, `*/Dtos.cs` |
| Tutarlı hata yanıtı | Global `UseExceptionHandler`: bozuk/eksik gövde → 400, diğer istisnalar → 500 + `traceId`, **ayrıntı/stack sızmaz** (yalnızca loglanır). Tüm hata yanıtları web'in okuduğu `message` alanını taşır (`AddProblemDetails` özelleştirmesi). `UseDeveloperExceptionPage` kaldırıldı. | `Program.cs` |
| OpenAPI → TypeScript sözleşmesi | Çekirdek yanıtlara `.Produces<T>()` (Login, Me, Project liste/tekil, ScanRun) eklendi → OpenAPI'de görünür. OpenAPI belgesi `web/lib/generated/openapi.json` olarak **anlık görüntüye kilitli** (backend testi; kayarsa kırılır, `QODRION_UPDATE_OPENAPI=1` ile güncellenir). `npm run gen:api` → `openapi.d.ts`. | `web/lib/generated/`, `Phase3BoundaryTests` |
| Derleme zamanı kilidi | `tests/lib/contract.test.ts`: elle yazılmış `LoginResponse/MeResponse/ProjectResponse/ScanRunResponse` tipleri üretilen şemayla `toEqualTypeOf`; CI'da yeni **`npm run typecheck`** adımı. | `web/tests/lib/contract.test.ts`, `ci.yml` |
| Çalışma zamanı doğrulama | `apiFetch(path, options, schema?)`: 2xx gövde zod şemasıyla doğrulanır; uyuşmazlıkta `ok:false` + "Sunucu yanıtı beklenen biçimde değil." (bileşen çökmez). Şemalar çekirdek 6 uçta uygulanır. | `web/lib/schemas.ts`, `web/lib/api.ts` |
| Render hatası | `app/error.tsx` ve `app/(app)/error.tsx`: anlaşılır mesaj + "Tekrar dene". | `web/app/` |
| Sessiz `catch` yasağı | Test: `src/**/*.cs` içinde gövdesi tamamen boş `catch` bulunamaz (içinde gerekçe yorumu olmalı). | `Phase3BoundaryTests` |

## Önemli notlar
- Yanıt şekli kilidi şimdilik 4 çekirdek tipi + 6 uç kapsar; yeni endpoint eklerken `.Produces<T>()` ve şema/kontrat testi eklemek **kural**dır (PR şablonu Faz 6'da).
- DTO sınırları yalnızca ÜST sınırdır; mevcut "zorunlu alan" kontrolleri (özel mesajlarıyla) endpoint'lerde aynen duruyor.
- OpenAPI belgesini değiştiren her API değişikliğinde: `QODRION_UPDATE_OPENAPI=1 dotnet test --filter OpenApiDocument` → `cd web && npm run gen:api` → commit.
