# QODR-0169 — Gerçek gitleaks entegrasyonu, Roslyn semantic model, OSV varsayılan açık

Durum: **uygulandı ve doğrulandı** (2026-12-05; backend 1046/1046; golden-scan ölçümü aşağıda). **GERÇEK gitleaks ikilisi bu oturumda çalıştırılamadı (aşağıya bakın); CI/E2E koşulmadı.** Kaynak: `architecture/qodr-0166-v61-izlenebilirlik-matrisi.md`, `architecture/qodr-0155-v6-1-uyum-denetimi.md`.

## Sorun
`GitleaksSecretScanner` 3 regex (gerçek gitleaks değil); Roslyn analizi syntax + isim sezgisi; OSV sorgusu varsayılan kapalı.

## Uygulama
### 1) Sır tarayıcı (SEC-001) — yerleşik kural seti + opsiyonel gerçek gitleaks
- **Yerleşik (her zaman, v2.0.0):** sağlayıcıya özgü biçimler (AWS, GitHub PAT/`github_pat_`, Slack token+webhook, Google API, Stripe, SendGrid, npm, Azure AccountKey/SharedAccessKey/SAS, JWT, özel anahtar → **Confidence High**); genel atamalar (tırnaklı; `.env/.ps1/.sh/.properties/.tfvars/.toml/.conf/.cfg` dosyalarında **tırnaksız** `KEY=değer`; XML `<add key="…Password…" value="…"/>`; yeni anahtarlar: passphrase, AccountKey, SharedAccessKey, ClearTextPassword → **Medium**). Parola anahtarlarında 6 karaktere kadar. **Eleme:** ortam/kasa başvuruları (`%VAR%`, `$VAR`, `${…}`, `$(…)`, `{{…}}`, `@Microsoft.KeyVault`), yer tutucular, **düşük entropili dolgu** (Shannon < 1,5: `aaaaaaaa`). Yeni dosya türleri; `.md` bilerek hariç. Bilinçli karar: **yorumlanmış gerçek biçimli sırlar aranır** (repoda hâlâ sızmıştır).
- **Gerçek gitleaks (opsiyonel):** `GitleaksCli` — ikili `QODRION_GITLEAKS_PATH` ya da PATH'te bulunursa `gitleaks dir <kök> --report-format json --redact …` çalıştırılır; yerleşik sonuçla aynı dosya+satır tekrarlanmaz, ignore klasörleri/`ChangedFiles` filtrelenir, bulgu `"gitleaks: <rule-id>"` + High. **Sır değeri bu sürece hiç girmez** (`--redact`; kanıt karması gitleaks parmak izinden). İkili yok / hata / zaman aşımı (120 sn) → **fail-open** (yerleşik sonuçlar); tarama iptali yayılır. Child-process izolasyonunda env izin listesine `QODRION_GITLEAKS_PATH` eklendi.
- **Worker imajı:** `GITLEAKS_VERSION` + `GITLEAKS_SHA256` build-arg'ları (ikisi de verilirse indirir ve **SHA256 doğrulayarak** kurar; yoksa hiçbir şey indirmez). Sürüm/checksum **sizin sorumluluğunuzdadır** (resmî `checksums.txt`); compose: `QODRION_GITLEAKS_VERSION/_SHA256`.
### 2) Roslyn semantic model (ARCH-001..005) — v2.0.0
Tüm `.cs` dosyaları (≤1500; fazlasında eski sezgi) tek `CSharpCompilation`'a (BCL başvurularıyla) alınır; kararlar **çözümlenmiş simgeye** göre: ARCH-003: BCL "…Context" tipleri (örn. `ValidationContext`) artık altyapı sanılmaz, `HttpClient` sanılır; projede tanımlı tipler ad **ya da miras/arayüz zinciri** ile (`AppData : OrderRepository`). ARCH-004: kullanılmayan `using …Infrastructure;` ihlal değil, **using'siz tam nitelikli başvuru** yakalanır. ARCH-002: yapıcı parametreleri (DI) de bakılır; `ItemStore : IUserRepository` zincirle yakalanır. **Fail-safe:** çözümlenemeyen tipler (EF Core, ASP.NET — NuGet başvurusu yok) eski isim sezgisiyle (EvidenceType `syntax`, Medium); semantikle doğrulananlar `semantic`/High. **Bulgulara satır numarası eklendi** (AI kanıt dilimi için). Incremental: derleme tüm dosyalarla, raporlama yalnız değişenler.
### 3) OSV varsayılan AÇIK + çevrimdışı önbellek + opt-out
`CveLookup:Enabled` varsayılan **true** (opt-out: `CveLookup__Enabled=false`, compose `QODRION_CVE_LOOKUP`). `CachingOsvVulnerabilityClient`: diskte kayıt (TTL 24 sa, atomik yazım), yalnız eksik/eski paketler tek toplu sorguda yenilenir, **ağ hatasında eski kayıt (stale-if-error)**, kaydı olmayan paket atlanır, hatalı yanıtlar önbelleğe yazılmaz, iptal yayılır. DI ve izole analyzer çocuğu aynı yoldan (`CveLookupOptions.CreateClient`) kurar. **Gizlilik:** osv.dev'e yalnızca **paket kimliği + sürüm** gider (kod/sır/proje adı yok). **Davranış değişikliği:** Worker artık varsayılan olarak dış ağa (api.osv.dev) çıkar; hava-boşluklu/kapalı ağlarda kapatın ya da yalnızca önbelleğe güvenin.

## Ölçüm — golden-scan (29 fixture, kabul ölçütü "precision/recall artar")
| | Önce | Sonra |
|---|---|---|
| Toplam bulgu | 162 | **175** |
| SEC-001 **yeni doğru bulgu (recall↑)** | — | **+14**: P19 (`.env`×4, `Azure.cs` AccountKey+SAS, `Obf.cs` JWT, `appsettings` Passphrase/AccountKey/6 karakterlik Password, `NuGet.Config` ClearTextPassword), P02/P15 `Web.config` SendGrid/PaymentApiKey, P15 `app.config` ServiceToken |
| SEC-001 **yanlış pozitif (precision↑)** | P17 `appsettings.json` `"Token": "%JWT_TOKEN%"` (FP) | **elendi** |
| Yeni yanlış pozitif | — | **0** (14 yeni bulgunun hepsi elle doğrulandı: gerçek biçimli/canlı görünümlü sır) |
| Roslyn semantic | — | golden'da değişiklik yok (fixture'lar BCL-tipi/kullanılmayan-using tuzağı içermiyor); iyileşme birim testlerle (aşağıda) kanıtlı |
Sahte pozitif oranı: bu fixture setinde SEC-001 FP 1→0 (n küçük; genelleme yapılamaz). `expected.json` güncellendi. **Hâlâ kaçırılan (P19/P29):** parçalı/base64/`char[]` gizlenmiş sırlar, `deploy.ps1`/`k8s/secret.yaml` base64, **git geçmişindeki** sırlar (yalnızca çalışma ağacı taranır; gerçek gitleaks `--log-opts=--all` ile bu mümkün ama klonlama akışı geçmişi getirmez).
> `BEKLENEN_SONUCLAR.md` (FOR_QODRION) 162-bulgu referansıdır; güncel referans `expected.json`. Belge QODR-0176 kapsamında yenilenmeli.

## Testler
Worker: `SecretScannerTests` (13 sağlayıcı biçimi + 9 genel atama pozitif; 20 negatif; sır değeri çıktıda yok; yorum satırı; incremental; entropi; **sahte gitleaks ikilisi**: birleştirme/tekrar elemesi/ignore, argümanlar (`--redact`), bozuk rapor, hata/eksik ikili/zaman aşımı fail-open, iptal yayılımı, ayrıştırma, ikili çözümleme), `CachingOsvClientTests` (taze önbellek, yalnız eksikler, TTL, çevrimdışı eski kayıt, hata yazılmaz, bozuk dosya, iptal, anahtar harf duyarsızlığı, varsayılan açık + opt-out bağlama), `RoslynSemanticTests` (ARCH-003 BCL vs HttpClient/miras zinciri/çözümlenemeyen→syntax; ARCH-004 kullanılmayan/kullanılan using, tam nitelikli, EF Core; ARCH-002 DI parametresi/zincir; ARCH-001 satır; incremental; ARCH-005; >1500 dosya geri dönüşü; bozuk sözdizimi).
Doğrulama (Docker): **backend 1046/1046** (Api 714, Worker 324, WindowsAgent 8; PostgreSQL+RabbitMQ), satır kapsamı Api %94,19 · Worker %92,36 · WindowsAgent %82,49. Yolda yakalananlar: python heredoc `\b`→backspace (regex sessizce çalışmıyordu; NuGet.Config testi yakaladı), fake-gitleaks betiğinin taranan klasörde durup yerleşik tarayıcıya sahte bulgu vermesi, `WorkerServiceRegistrationTests` OSV tipi beklentisi.

## ÖNEMLİ — doğrulanamayanlar
- **Gerçek gitleaks ikilisi çalıştırılmadı.** Bu oturumda ikiliyi indirip kapsayıcıda çalıştırma izni otomatik sınıflandırıcı tarafından reddedildi; denemeyi başka yoldan aşmadım. Entegrasyon **sahte ikiliyle** (aynı komut satırı sözleşmesi, JSON şeması: `RuleID/File/StartLine/Fingerprint`) test edildi. Gerçek çıktı biçimi (v8.30.1 `dir` komutu, `--redact`, `--exit-code`, `--log-level`) ve parmak izi alanı **gerçek ikiliyle bir kez doğrulanmalı**; farklı çıkarsa yalnız `GitleaksCli.Parse` etkilenir (fail-open: bulgu eklenmez).
- Gerçek `api.osv.dev` çağrısı bu oturumda yapılmadı (önbellek mantığı sahte istemciyle test edildi; HTTP istemcisi QODR-0112'den değişmedi).

## Kalanlar / sınırlar
- Roslyn compilation **NuGet başvurusuz**: EF Core/ASP.NET tipleri çözümlenmez (sezgiye düşer). Gerçek bağımlılık çözümü için `MSBuildWorkspace`/restore gerekir (build/test motoru QODR-0173 ile birlikte düşünülebilir).
- Büyük depolarda (>1500 `.cs`) semantic kapalı (bellek/süre koruması).
- gitleaks yalnız linux/amd64 Docker adımı; ARM/Windows için ikili elle sağlanmalı (`QODRION_GITLEAKS_PATH`).
- OSV önbellek klasörü varsayılan sistem temp'i: konteyner yeniden başlayınca kaybolur → kalıcı birim bağlayın (`CveLookup__CacheDirectory`).
