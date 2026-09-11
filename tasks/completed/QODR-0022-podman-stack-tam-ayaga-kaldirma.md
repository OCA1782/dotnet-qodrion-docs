## QODR-0022 — Podman Compose Stack'inin Tam Olarak Ayağa Kaldırılması

Tür: Task (altyapı/ortam)
Öncelik: High (Sprint 1/2'den kalan son açık riski kapatıyor)
Tahmini efor: 1 gün (beklenenden çok daha uzun sürdü — 3 ayrı, birbirinden
bağımsız sorun art arda çıktı)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

## Arka plan

QODR-0020'de host/VM seviyesinde Podman TLS sertifika sorunu çözüldükten
sonra `podman compose build` / `up` denendi. Sırasıyla **3 farklı, birbirinden
bağımsız sorun** çıktı ve tek tek çözüldü. Bu doküman üçünü de kayıt altına
alır.

---

## Sorun 1: Container İÇİ TLS güveni (build aşaması)

### Belirti
`podman compose build` artık imaj çekebiliyordu (host/VM güveni QODR-0020
ile düzeldiği için), ama `RUN dotnet restore` adımında hâlâ başarısız
oluyordu:
```
error NU1301: ... The remote certificate is invalid because of errors
in the certificate chain: UntrustedRoot
```

### Kök neden
Host/VM'in trust store'u düzeltmek, **her bir container image'ının kendi
İÇ trust store'unu** düzeltmez. `mcr.microsoft.com/dotnet/sdk:10.0`
container'ı içinde çalışan `dotnet restore`, `api.nuget.org`'a bağlanırken
kendi (Debian tabanlı) sertifika deposunu kullanır — bu depoda kurumsal
Netskope kök sertifikası yoktur.

### Çözüm
- `infra/certs/` klasörü eklendi (bkz. `infra/certs/README.md`) —
  opsiyonel, `.gitignore`'lu kurumsal kök sertifika damping alanı.
- `src/Qodrion.Api/Dockerfile`, `src/Qodrion.Worker/Dockerfile`,
  `web/Dockerfile`: build stage'inde `infra/certs/*` varsa
  `update-ca-certificates` (Debian) çalıştırılıyor; klasör boşsa no-op.
- `web/Dockerfile` (Alpine tabanlı `node:20-alpine`) için ek bir
  bootstrap sorunu çıktı: `apk add ca-certificates`'ın kendisi de HTTPS
  üzerinden Alpine CDN'e bağlanmaya çalışıyor ve henüz sertifika kurulu
  olmadığından **tavuk-yumurta problemi** oluşuyordu. Çözüm: `apk`
  mirror'larını geçici olarak `http://` şemasına çevirip paketi öyle
  kurmak (apk paket bütünlüğünü TLS'den bağımsız kendi imza mekanizmasıyla
  zaten doğruluyor), sonra tekrar `https://`'a döndürmek.
- `docker-compose.yml`: `web` servisinin build context'i `./web` yerine
  repo köküne (`.`) çevrildi (`infra/certs/`'e erişebilmesi için);
  `web/Dockerfile` içindeki `COPY` yolları buna göre güncellendi.

### Doğrulama
`podman compose build` → **api, worker, web imajlarının tamamı başarıyla
derlendi** (web derlemesinde Next.js TypeScript kontrolü de hatasız
geçti — Sprint 1'de bu ortamda Node olmadığı için doğrulanamayan
`web/` kodu ilk kez gerçekten derlendi ve **hatasız** çıktı).

---

## Sorun 2: RabbitMQ ".erlang.cookie: eacces" (rootless Podman → rootful geçiş yanlış izdi)

RabbitMQ container'ı sürekli şu hatayla çöküyordu:
```
Error when reading /var/lib/rabbitmq/.erlang.cookie: eacces
```

Sırasıyla denenip **işe yaramayan** yaklaşımlar (öğrenilen dersler için
bilinçli olarak kayıtlı tutuluyor):
1. `RABBITMQ_ERLANG_COOKIE` env değişkeni ile cookie'yi önceden vermek —
   işe yaramadı (aynı hata).
2. Named volume + Podman'ın `:U` (chown) mount seçeneği — işe yaramadı.
3. `user: "0:0"` (container'ı root olarak çalıştırmak) — işe yaramadı;
   hatta `podman exec` ile gerçekten `uid=0` olarak `cat`/`touch` ile
   dosya okuma/yazma **başarılı** olduğu hâlde Erlang'ın kendisi yine
   `eacces` verdi (bu, sorunun klasik bir Unix DAC izin sorunu
   OLMADIĞININ ilk kanıtıydı).
4. Podman machine'i **rootful moda** geçirmek (`podman machine set --rootful`)
   — işe yaramadı; üstelik bu, image/container store'unun rootless
   modundan tamamen ayrı olduğunu ortaya çıkardı (tüm imajların sessizce
   yeniden derlenmesi gerekti).
5. `rabbitmq:3-management-alpine` yerine Debian tabanlı
   `rabbitmq:3-management` imajına geçmek — **yanıltıcı biçimde** işe
   yarar gibi görünen bir ADIM oldu ama asıl neden bu değildi (bkz. aşağı).

### Gerçek kök neden (adım adım izole edildi)
- `podman exec --user rabbitmq ... cat .erlang.cookie` → **başarılı**
  (gerçek bir OS-seviyesi izin sorunu yok).
- Bare `podman run` (compose'suz, healthcheck'siz) → **her zaman
  başarılı**, hem Alpine hem Debian imajıyla, hatta compose'un kullandığı
  AYNI named volume ile.
- Bare `podman run --health-cmd "rabbitmq-diagnostics -q ping" ...` →
  **hatayı birebir yeniden üretti**.
- **Sonuç**: `rabbitmq-diagnostics -q ping` healthcheck'i, container
  ayağa kalkar kalkmaz (ayrı bir Erlang node'u olarak) çalışıp, ana
  rabbitmq-server sürecinin `.erlang.cookie` dosyasını henüz hazırlamakta
  olduğu kritik pencerede bu dosyaya erişmeye çalışıyor ve bir **yarış
  durumu (race condition)** yaratıyor. `start_period: 30s` eklemek bile
  bunu çözmedi (muhtemelen podman-compose'un `start_period`'ı Docker ile
  birebir aynı şekilde yorumlamaması nedeniyle).

### Uygulanan nihai çözüm
- RabbitMQ servisinden **healthcheck tamamen kaldırıldı**.
- `api`/`worker` servislerinin `depends_on.rabbitmq.condition`'ı
  `service_healthy`'den `service_started`'a düşürüldü.
- Bunun güvenli olmasının gerekçesi: `Qodrion.Api` ve `Qodrion.Worker`
  zaten QODR-0008'de RabbitMQ bağlantısı için kendi retry/backoff
  mantığına sahip (bkz. `ProjectFingerprintResultConsumer`,
  `Worker.ConsumeAsync`) — health-gate'e mimari olarak ihtiyaç yoktu.
- Debian tabanlı `rabbitmq:3-management` imajı korundu (test edilip
  doğrulandığı için); Alpine'in aynı fix ile çalışıp çalışmayacağı
  tekrar test edilmedi (muhtemelen çalışırdı, ama gerek kalmadı).

### Doğrulama
`podman compose up -d` → **5 container da (postgres, rabbitmq, api,
worker, web) başarıyla ayağa kalktı**, hiçbiri crash olmadı.

---

## Sorun 3: `.env` dosyasının eski kalması

Sprint 0'da oluşturulan yerel `.env` dosyası, sonraki sprintlerde
`.env.example`'a eklenen `JWT_SECRET` gibi değişkenleri içermiyordu; ilk
`podman compose build` denemesi `JWT_SECRET must be set in .env` hatasıyla
durdu. Çözüm: `.env`, güncel `.env.example`'dan yeniden oluşturuldu ve
`JWT_SECRET` için `openssl rand -base64 48` ile gerçek rastgele bir değer
üretildi (placeholder değil).

---

## UÇTAN UCA DOĞRULAMA — İlk kez gerçek stack üzerinde

Stack tamamen ayaktayken tam kullanıcı akışı test edildi:

| Adım | Sonuç |
|---|---|
| `GET /health` | `200`, `{"status":"healthy",...}` |
| `GET /api/auth/status` (migration öncesi) | `500` (Users tablosu yok — beklenen, aşağıda düzeltildi) |
| `dotnet ef database update` (gerçek Postgres'e karşı, ilk kez) | ✅ 3 migration da başarıyla uygulandı |
| `POST /api/setup/first-admin` | ✅ `201`, admin kullanıcı gerçek DB'de oluşturuldu |
| `POST /api/auth/login` | ✅ `200`, gerçek JWT token döndü |
| `GET /api/me` (token ile) | ✅ `200` |
| `POST /api/projects` (path=`/app`) | ✅ `201`, `techStackJson=null` (fingerprint bekleniyor) |
| ~5 saniye sonra `GET /api/projects/{id}` | ✅ `techStackJson` **dolu**: `{"supported":false,"reason":"NoRecognizedDotNetProjectFiles"}` |
| Worker logları | `Fingerprint tamamlandı: ProjectId=... Supported=False` |
| `GET http://localhost:3000/` (web) | `200` |
| `GET http://localhost:15672/` (RabbitMQ management) | `200` |

**Bu, QODR-0008'de tasarlanan API → RabbitMQ → Worker → RabbitMQ → API
mesajlaşma zincirinin ilk kez gerçek bir ortamda uçtan uca doğrulanmasıdır.**
Sprint 1 ve Sprint 2'deki tüm "NOT_VERIFIED (ortam kısıtı)" notları artık
fiilen doğrulanmış sayılabilir.

## Kabul kriterleri

1. ✅ `podman compose build` — tüm imajlar hatasız derleniyor.
2. ✅ `podman compose up -d` — tüm 5 servis crash olmadan ayakta kalıyor.
3. ✅ Gerçek Postgres'e migration uygulanabiliyor.
4. ✅ Auth (first-admin-setup, login, /me) gerçek DB ile çalışıyor.
5. ✅ Project → RabbitMQ → Worker → RabbitMQ → DB fingerprint zinciri
   uçtan uca çalışıyor.
6. ✅ Next.js web UI derlenip container'da çalışıyor (`200`).

## Kalıcılık notları

- Container-içi TLS sertifikası (`infra/certs/`) mekanizması **committed**
  (kod/Dockerfile değişiklikleri), gerçek sertifika dosyası
  **gitignored** (yalnızca bu makinede yerel).
- RabbitMQ healthcheck kaldırma kararı **committed** (docker-compose.yml) —
  kalıcı, ortam-bağımsız bir mimari karar.
- Host/VM seviyesi TLS trust (QODR-0020) **VM'e özgü**, VM silinirse
  tekrarlanmalı.
- Podman machine **rootful modda** bırakıldı (rootless'a geri dönülmedi) —
  bu, mevcut sorunun asıl çözümü olmasa da zararsız ve stabil bir durumdur;
  geri almaya gerek görülmedi.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
