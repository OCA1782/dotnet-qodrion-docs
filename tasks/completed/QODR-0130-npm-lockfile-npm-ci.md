## QODR-0130 — Lockfile Oluşturma + Dockerfile'ı `npm ci`'ye Geçirme

Tür: Bakım (küçük)
Öncelik: Medium
Tahmini efor: <0.2 gün
Kaynak: QODR-0129 planının 1. alt görevi — bağımlılık tazeliği
denetiminde tespit edildi (2026-09-28).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`web/package-lock.json` (yeni),
  `web/Dockerfile`)

### Bağlam

`web/package-lock.json` repoda hiç yoktu; `Dockerfile` `npm install`
kullanıyordu (`npm ci` değil) — her build, `package.json`'daki semver
aralıkları içinde paketleri YENİDEN çözüyordu, pinlenmiş/tekrarlanabilir
bir bağımlılık ağacı yoktu. Bu, hem build-tekrarlanabilirlik hem
tedarik-zinciri riski (bir upstream paketin yeni bir patch sürümünün
sessizce çekilmesi) taşıyor. Ayrıca `npm audit` lockfile şart
koştuğundan hiç çalıştırılamıyordu.

Kapsam:
- `web/package-lock.json` üretilir (mevcut `package.json`'daki semver
  aralıklarıyla uyumlu, ŞU ANKİ çözülmüş sürümlerle — bu görev
  KENDİSİ herhangi bir paket sürümünü DEĞİŞTİRMEZ, yalnızca mevcut
  durumu kilitler).
- `web/Dockerfile`'daki `npm install`, `npm ci`'ye çevrilir (lockfile
  artık var olduğundan mümkün).

Kabul kriterleri:
1. `npm ci` (container içinde), lockfile'la birebir eşleşen bir
   `node_modules` üretir.
2. `podman compose build web` — hiçbir davranış değişikliği olmadan
   başarıyla tamamlanır.
3. `npm audit` artık çalışabilir hale gelir (sonucu ayrı bir konu —
   bu görev yalnızca ÇALIŞTIRILABİLİR hale getiriyor).

Doğrulama:
- `podman compose build web` — başarılı.
- Gerçek Podman stack: web console normal çalışıyor (login sayfası
  200 dönüyor).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Sonuç

`web/package-lock.json` üretildi (çalışan container'ın mevcut çözülmüş
bağımlılık ağacından, `npm install --package-lock-only` ile — hiçbir
sürüm DEĞİŞTİRİLMEDEN). `Dockerfile`'daki `npm install` → `npm ci`'ye
çevrildi.

**Önemli yan bulgu**: Lockfile üretilir üretilmez `npm audit`
ÇALIŞABİLİR hale geldi ve 2 gerçek zafiyet ortaya çıktı — `postcss`
(next'in bağımlılığı) üzerinden: 1 High (XSS via unescaped `</style>`
in CSS stringify output) + 1 Moderate (arbitrary file read via
sourceMappingURL). **Düzeltme yalnızca `next`'in 16.3.6'ya
yükseltilmesiyle mümkün** (`npm audit fix --force` bunu doğruluyor) —
yani QODR-0134 (zaten planlanmış Next.js major güncellemesi) artık
salt bir "tazelik" işi değil, gerçek bir GÜVENLİK düzeltmesi. QODR-0134
task dosyasında bu vurgulandı.

`podman compose build web --no-cache` (npm ci ile) başarılı; container
yeniden başlatıldı, login sayfası 200 dönüyor.

Durum: Tamamlandı (2026-09-28).
