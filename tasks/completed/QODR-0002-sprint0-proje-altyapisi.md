## QODR-0002 — Sprint 0: Proje Altyapısı

Tür: Task
Öncelik: High
Tahmini efor: 1 sprint (v6.1 Sprint 0 tanımına göre)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 doküman, bölüm 18, Sprint 0):
- Repo yapısı (solution, Backend API, Worker), Docker Compose (PostgreSQL,
  RabbitMQ), UI shell, CI kurulması.
- Definition of Done (v6.1): "Local stack tek komutla kalkar; health
  endpoint çalışır."

Mevcut durum:
- `dotnet-qodrion` reposu yalnızca README + .gitignore içeriyordu (QODR-0001).
- Ortam: `.NET SDK 10.0.302` mevcut ve doğrulandı. **Node.js/npm ve Docker bu
  ortamda mevcut değil** — bu nedenle Next.js UI shell elle (hand-written)
  yazılacak ve docker-compose stack'i bu ortamda çalıştırılıp
  doğrulanamayacak; yalnızca `dotnet` tarafı (Api + Worker, health endpoint)
  yerel olarak çalıştırılıp doğrulanabilir.

Kapsam:
- `Qodrion.sln`, `src/Qodrion.Api` (ASP.NET Core, health endpoint),
  `src/Qodrion.Worker` (.NET Worker Service skeleton).
- `web/` — Next.js + TypeScript UI shell (elle yazılmış dosyalar, bu ortamda
  çalıştırılıp doğrulanmadı).
- `docker-compose.yml` (postgres, rabbitmq, api, worker, web) + `.env.example`.
- `.github/workflows/ci.yml` — build (dotnet + node) pipeline.

Kapsam dışı:
- Gerçek analyzer/business logic (Sprint 2+).
- Auth/RBAC (Sprint 1).
- Docker/Node ortamında fiili "stack up" doğrulaması (bu ortamda mümkün
  değil; kullanıcı kendi Docker/Node kurulu makinesinde doğrulamalı).

Kabul kriterleri:
1. `dotnet build` tüm solution için başarılı.
2. `Qodrion.Api` yerel çalıştırıldığında `/health` endpoint'i 200 döner
   (bu ortamda `dotnet run` ile doğrulanacak).
3. `docker-compose.yml` sözdizimsel olarak geçerli ve v6.1 mimarisindeki
   bileşenleri (Web Console, Backend API, Worker, PostgreSQL, RabbitMQ)
   içerir.
4. CI workflow dosyası GitHub Actions'ta push sonrası tetiklenebilir
   biçimde tanımlı.

Doğrulama:
- `dotnet build` (bu ortamda çalıştırılacak).
- `dotnet run --project src/Qodrion.Api` + health endpoint'e istek (bu
  ortamda çalıştırılacak).
- `docker compose config` ile sözdizim doğrulaması (Docker yoksa **NOT
  VERIFIED** olarak işaretlenecek).
- Next.js tarafı `npm install && npm run build` (Node yoksa **NOT
  VERIFIED** olarak işaretlenecek).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (görev sonunda kullanıcı onayı ayrıca alınacak)
- Push: Evet (görev sonunda kullanıcı onayı ayrıca alınacak)
- Branch/PR/Merge/Rebase: Hayır

Sonuçta raporla:
- Oluşturulan dosyalar/proje yapısı.
- Doğrulanan ve **doğrulanamayan** (Docker/Node eksikliği nedeniyle) kontroller.
- Açık riskler ve kullanıcının kendi ortamında yapması gereken doğrulamalar.

---

## Sonuç (2026-09-11)

Durum: **PARTIALLY_VERIFIED** (.NET tarafı doğrulandı; Docker/Node tarafı
bu ortamda doğrulanamadı — bkz. gerekçe).

### Oluşturulan yapı
```
Qodrion.slnx
src/Qodrion.Api/        (ASP.NET Core, .NET 10, GET /health)
src/Qodrion.Worker/     (.NET Worker Service iskeleti)
web/                    (Next.js 15 + React 19 + TypeScript, App Router — elle yazıldı)
docker-compose.yml      (postgres, rabbitmq, api, worker, web)
.env.example
.dockerignore
.github/workflows/ci.yml  (dotnet-build + web-build job'ları)
src/Qodrion.Api/Dockerfile
src/Qodrion.Worker/Dockerfile
web/Dockerfile
```

### Doğrulama sonuçları
| Kriter | Durum | Kanıt |
|---|---|---|
| 1. `dotnet build` tüm solution | ✅ VERIFIED | `dotnet build` → "Build succeeded, 0 Warning(s), 0 Error(s)" |
| 2. `/health` endpoint 200 döner | ✅ VERIFIED | `dotnet run --project src/Qodrion.Api` sonrası `curl http://localhost:5013/health` → `HTTP_STATUS:200`, `{"status":"healthy","service":"Qodrion.Api",...}` |
| 3. `docker-compose.yml` geçerli ve v6.1 bileşenlerini içeriyor | ⚠️ NOT_VERIFIED | Bu ortamda Docker kurulu değil (`docker --version` bulunamadı); `docker compose config` çalıştırılamadı. Dosya elle, standart syntax ile yazıldı ancak sözdizim doğrulaması yapılamadı. |
| 4. CI workflow tanımlı | ✅ VERIFIED (yapısal) | `.github/workflows/ci.yml` push/PR tetikleyicili, `dotnet-build` ve `web-build` job'ları tanımlı. GitHub Actions runner'da fiilen çalışıp çalışmadığı ilk push sonrası GitHub Actions sekmesinden kontrol edilmeli. |
| Next.js `npm install && npm run build` | ⚠️ NOT_VERIFIED | Bu ortamda Node.js/npm kurulu değil. `web/` dosyaları standart Next.js App Router konvansiyonuna göre elle yazıldı, syntax gözle kontrol edildi, ancak gerçek build denenmedi. |

### Ek düzeltme
- `Microsoft.AspNetCore.OpenApi` paketi 10.0.10 → 10.0.12 yükseltildi (10.0.10,
  bilinen yüksek önem dereceli bir güvenlik açığına sahip `Microsoft.OpenApi
  2.0.0` sürümünü transitive olarak getiriyordu — `NU1903` uyarısı). 10.0.12
  sonrası uyarı kayboldu.
- `dotnet new sln` bu ortamdaki SDK (10.0.302) ile varsayılan olarak yeni
  `.slnx` formatını üretti (`Qodrion.slnx`); klasik `.sln` değil.

### Açık riskler / kullanıcının kendi ortamında yapması gerekenler
1. Docker kurulu bir makinede `docker compose config` ve `docker compose up
   --build` ile stack'in gerçekten ayağa kalktığının doğrulanması.
2. Node.js kurulu bir makinede `cd web && npm install && npm run build`
   ile Next.js iskeletinin derlendiğinin doğrulanması.
3. İlk push sonrası GitHub Actions sekmesinden CI'ın gerçekten yeşil
   döndüğünün kontrolü.

### Sonraki görev önerisi
Sprint 1 (Auth/RBAC + Import) veya önce yukarıdaki 3 doğrulamanın kullanıcı
tarafından yapılması.

### Güncelleme (2026-09-11, sonradan) — Docker/Podman doğrulaması tamamlandı
Podman TLS sertifika sorunu (`QODR-0020`) ve ardından çıkan container-içi
TLS/RabbitMQ healthcheck sorunları (`QODR-0022`) çözüldü. `podman compose
up -d` ile tüm stack (postgres, rabbitmq, api, worker, web) başarıyla
ayağa kalktı ve uçtan uca test edildi. Bu görevdeki "Docker/Podman
ortamında Sprint 0 stack doğrulaması" açık riski **kapatılmıştır**.
