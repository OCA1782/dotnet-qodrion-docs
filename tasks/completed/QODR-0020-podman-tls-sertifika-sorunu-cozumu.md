## QODR-0020 — Podman TLS Sertifika Sorununun Çözülmesi

Tür: Task (altyapı/ortam)
Öncelik: High (Sprint 1/2'den kalan açık riski kapatıyor)
Tahmini efor: 0.5 gün

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

## Arka plan

QODR-0002 (Sprint 0) ve sonraki birçok session'da açık risk olarak
kayıtlı: `podman compose build` şu hatayla başarısız oluyordu:
```
tls: failed to verify certificate: x509: certificate signed by unknown authority
```

## Kök neden analizi

1. Bu ağ, **Netskope Secure Web Gateway (SWG)** üzerinden TLS inceleme
   (MITM) yapıyor — tüm giden HTTPS trafiği şeffaf biçimde araya giriyor.
2. `openssl s_client -connect mcr.microsoft.com:443 -showcerts` ile
   sunucunun gönderdiği tam sertifika zinciri incelendi:
   - `mcr.microsoft.com` (leaf) ← `ns-swg.ca.teamsystemmikrogrup.goskope.com`
   - ← `ca.teamsystemmikrogrup.goskope.com`
   - ← **`*.fra2.goskope.com` (Netskope Inc.) — bu sertifika kendi
     kendine imzalı (self-signed), yani gerçek "root"**.
3. Windows'un kendi sertifika deposunda (`LocalMachine\Root`) **iki farklı
   kök sertifika** bulundu:
   - `teamsystem-root-ca-2016` — **yanlış** aday; ilk denemede bu
     yüklendi ve **işe yaramadı** (bu zincire ait değilmiş).
   - `*.fra2.goskope.com` (Netskope Inc., self-signed) — **doğru** kök;
     gerçek zincirin sonlandığı sertifika bu.
4. Podman VM'i (Fedora 44 tabanlı `podman-machine-default`, WSL2 üzerinde)
   bu kök sertifikayı güvenilir depoda bulundurmadığı için zinciri
   doğrulayamıyordu.

## Uygulanan çözüm

1. Windows sertifika deposundan (`LocalMachine\Root`, thumbprint
   `F8DE93297A37D1D1109B7393602D9356C24358B3`) doğru kök sertifika
   (`*.fra2.goskope.com`, Netskope Inc.) `.cer` (DER) olarak dışa aktarıldı.
2. `openssl x509 -inform der ... -out ...pem` ile PEM formatına
   dönüştürüldü.
3. `podman machine ssh podman-machine-default` ile VM'e bağlanılıp:
   ```
   sudo tee /etc/pki/ca-trust/source/anchors/netskope-fra2-root.pem
   sudo update-ca-trust extract
   ```
   komutlarıyla Fedora'nın güven deposuna eklendi (`trust list` ile
   `category: authority` olarak doğrulandı).
4. Doğrulama: `curl https://mcr.microsoft.com/v2/` (VM içinden) → `200`.
   Ayrıca `api.nuget.org`, `registry-1.docker.io`, `nodejs.org`,
   `registry.npmjs.org` için de TLS handshake başarılı (HTTP seviyesinde
   normal yanıt kodları alındı, TLS hatası yok).

## Önemli not / öğrenilen ders

**İlk denemede yanlış kök sertifika yüklendi** (`teamsystem-root-ca-2016`)
ve bu işe yaramadı — sertifika adının "TeamSystem" içermesi onun bu
zincirin kökü olduğu anlamına gelmiyordu. Doğru kökü bulmak için
zincirin **sunucu tarafından fiilen gönderilen** hâlinin (`openssl
s_client -showcerts`) incelenmesi ve her sertifikanın `subject`/`issuer`
alanlarının tek tek karşılaştırılması gerekti. Bu, benzer bir sorunla
karşılaşılırsa izlenmesi gereken doğru yöntemdir — Windows deposunda
"muhtemelen ilgili" görünen ilk sertifikayı denemek yeterli olmayabilir.

## Kabul kriterleri

1. ✅ `podman machine ssh` içinden `curl https://mcr.microsoft.com/v2/` →
   `200`.
2. ✅ Diğer kritik registry/host'lar (nuget, docker hub, npm) için TLS
   handshake başarılı.
3. ✅ `podman compose build` (tüm Qodrion stack: postgres, rabbitmq, api,
   worker, web) — **başarılı**. Detaylar ve karşılaşılan 2. sorun (container
   İÇİ TLS güveni) için aşağıdaki "Ek Bölüm" ve `QODR-0022`'ye bakınız.

## Ek Bölüm — Container İçi TLS Güveni (host seviyesinden ayrı bir sorun)

VM/host seviyesinde TLS güveni sağlandıktan sonra `podman compose build`
yine de başarısız oldu: bu sefer **container İÇİNDE** çalışan
`dotnet restore`/`npm install` süreçleri kendi ayrı sertifika depolarını
kullandığı için aynı hatayı verdi (`UntrustedRoot`). Bu, host'un trust
store'unu düzeltmenin container image'larının kendi iç trust store'unu
otomatik düzeltmediğini gösteren önemli bir ayrımdır. Çözüm ve detaylar:
`QODR-0022` (RabbitMQ healthcheck sorunuyla birlikte ele alındı).

Git izinleri:
- Değişiklik: Evet (yalnızca dokümantasyon; Podman VM'i bir "kod
  değişikliği" değil, kullanıcının kendi makine ortamıdır)
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Not — kalıcılık

Bu değişiklik **yalnızca Podman VM'inin içine** yapıldı (Windows
sertifika deposuna dokunulmadı). VM'in `podman machine rm` ile silinip
yeniden oluşturulması durumunda bu adımların tekrarlanması gerekir. Bu
riski azaltmak için, sertifika dosyası proje deposuna da (`infra/certs/`
gibi) referans amaçlı eklenmesi ve bir kurulum betiği yazılması ileride
değerlendirilebilir (şimdilik kapsam dışı bırakıldı — YAGNI, tek
seferlik bir ortam kurulumu ihtiyacı).
