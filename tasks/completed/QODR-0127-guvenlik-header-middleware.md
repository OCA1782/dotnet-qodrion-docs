## QODR-0127 — Güvenlik Response Header'ları Middleware'i

Tür: Güvenlik sertleştirme (küçük)
Öncelik: Medium
Tahmini efor: <0.2 gün
Kaynak: QODR-0123 planının 4. alt görevi — kod tabanı sağlığı
araştırmasında tespit edildi (2026-09-25).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Program.cs`,
  `web/next.config.mjs`)

### Bağlam ve kapsam kararı

Araştırma bulgusu `Program.cs`'e (Api) odaklanmıştı, ama clickjacking/
MIME-sniffing gibi risklerin gerçek yüzeyi HTML render eden taraftır —
yani `web/` (Next.js). Bu görev ikisini de kapsıyor, ama farklı
derinlikte:

- **Api** (`Program.cs`): saf bir JSON API — `Content-Security-Policy:
  default-src 'none'` güvenle eklenebilir (hiçbir gömülü içerik yok).
- **Web** (`next.config.mjs`): API'ye farklı origin'den (port 8080)
  çapraz-origin çağrı yaptığından, `connect-src`'i API URL'sine göre
  ayarlamayan bir CSP eklemek gerçek işlevselliği kırma riski taşır —
  bu yüzden CSP bu görevde web'e eklenmedi (bilinçli kapsam sınırı,
  ayrı bir takip görevi olabilir). Yalnızca URL-bağımsız, güvenle
  eklenebilecek header'lar eklendi.

Kapsam:
- `Program.cs`: `X-Content-Type-Options: nosniff`,
  `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`,
  `Content-Security-Policy: default-src 'none'` — küçük bir middleware.
- `next.config.mjs`: `headers()` ile aynı 3 header (CSP hariç) tüm
  route'lara eklenir.

Kapsam dışı:
- Web için CSP (yukarıda gerekçelendirildi).
- HSTS (`UseHsts()`) — yalnızca gerçek HTTPS arkasında (bu geliştirme
  ortamında `UseHttpsRedirection()` var ama gerçek TLS termination
  altyapısı bu repoda yönetilmiyor) anlamlı; production deployment'ının
  kendi reverse-proxy/ingress katmanında ele alınması daha doğru —
  yanlış yapılandırılmış bir HSTS, geri alınamaz şekilde tarayıcıyı
  kilitleyebilir (bilinçli olarak dışarıda bırakıldı).

Kabul kriterleri:
1. Api'nin herhangi bir yanıtı (`/health` dahil) yukarıdaki 4 header'ı
   içerir.
2. Web'in herhangi bir sayfa yanıtı 3 header'ı içerir.
3. Mevcut fonksiyonellik (API çağrıları, sayfa render'ları) etkilenmez.

Doğrulama:
- `dotnet test` — regresyonsuz.
- `podman compose build web` — type-check temiz.
- Gerçek Podman stack: `curl -I` ile hem Api hem Web'in yanıt
  header'ları canlı doğrulanır; Web Console'un normal çalıştığı
  (login, dashboard) manuel/API üzerinden teyit edilir.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Sonuç

`Program.cs`e 4 header'ı ekleyen bir middleware, `next.config.mjs`'e
3 header'ı (`headers()` fonksiyonu) ekleyen bir konfigürasyon eklendi.

Canlı doğrulama (gerçek Podman stack):
- `curl -I http://localhost:8080/health` → `X-Content-Type-Options: nosniff`,
  `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`,
  `Content-Security-Policy: default-src 'none'` hepsi mevcut.
- `curl -I http://localhost:3000/login` → 3 header mevcut.
- Login akışı (`POST /api/auth/login`) normal çalıştığı doğrulandı
  (200 OK) — middleware fonksiyonelliği bozmadı.

`dotnet test` → 345/345 geçti; `podman compose build web` → type-check
temiz.

Durum: Tamamlandı (2026-09-25).
