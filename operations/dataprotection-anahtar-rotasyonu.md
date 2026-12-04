# DataProtection anahtar şifreleme ve rotasyon runbook'u (QODR-0165)

Qodrion; Git PAT'lerini, AI API anahtarlarını ve outbox payload'larını ASP.NET Core DataProtection ile şifreler. Bu verileri çözen **anahtar halkası** diskte (`DataProtection:KeysPath`, compose'ta `qodrion_api_dp_keys` volume'u) XML dosyalarıdır.

## Neden sertifika ile şifreleme?
Varsayılan halka dosyalarında master key **düz metindir**: volume'a erişen biri DB'deki tüm şifreli sırları çözebilir. `DataProtection:CertificatePath` verilirse anahtar dosyaları X509 sertifikasıyla şifrelenir (`EncryptedData`); sertifika olmadan çözülemez.

## Yapılandırma (ortam değişkeni karşılıkları `__` ile)
| Anahtar | Anlam |
|---|---|
| `DataProtection:KeysPath` | Anahtar halkası klasörü (Development dışında zorunlu) |
| `DataProtection:CertificatePath` | Güncel PFX dosyası (varsa anahtarlar şifrelenir) |
| `DataProtection:CertificatePassword` | PFX parolası (secret store / env; repoya konmaz) |
| `DataProtection:PreviousCertificatePaths:0..n` | Rotasyonda eski PFX'ler (eski anahtarlar çözülmeye devam eder) |
| `DataProtection:PreviousCertificatePassword` | Eski PFX parolası (yoksa güncel parola denenir) |

Açılış doğrulaması: dosya yolları yoksa API **başlamaz** (`StartupConfigValidator`).

## İlk kez etkinleştirme (mevcut düz metin halka varsa)
1. PFX üret (örn. `openssl req -x509 -newkey rsa:3072 -nodes -keyout k.pem -out c.pem -days 730 -subj "/CN=qodrion-dp"` ardından `openssl pkcs12 -export ...`).
2. PFX'i API konteynerine **salt-okunur** bağla (örn. `/run/secrets/dp.pfx`), parolayı secret olarak ver.
3. `DataProtection__CertificatePath` / `__CertificatePassword` ayarla ve API'yi yeniden başlat. Mevcut düz metin anahtarlar okunmaya devam eder; **yeni** anahtarlar şifreli yazılır. (Tam şifreleme için ASP.NET Core varsayılan anahtar ömrü 90 gündür; eski düz anahtarlar süresi dolunca yerini şifreli olanlar alır. Hızlandırmak için yeni anahtar oluşturulur — bkz. "Zorunlu yenileme".)

## Sertifika rotasyonu (yılda bir veya sızıntı şüphesinde)
1. Yeni PFX üret.
2. `CertificatePath` = **yeni**, `PreviousCertificatePaths:0` = **eski**; API'yi yeniden başlat.
3. Yeni anahtarlar yeni sertifikayla şifrelenir; eski sertifikayla şifreli anahtarlar eski sertifikayla çözülür. **Doğrulama:** Settings → Git credentials/AI ekranlarında kayıtlı sırların hâlâ çalıştığını kontrol et.
4. Tüm eski anahtarlar süresi dolup yeniden şifrelenene kadar (en az 90 gün + güvenlik payı) eski sertifikayı listede tut; sonra kaldır.
5. **Eski sertifikayı listeden çıkarırsan** onunla şifrelenmiş anahtarlar çözülemez → DB'deki şifreli sırlar kullanılamaz olur (testle doğrulanmıştır). Bu durumda sırlar (Git PAT, AI anahtarı) yeniden girilmelidir.

## Zorunlu yenileme / sızıntı
Anahtar dosyası veya parola sızdıysa: yeni PFX'e geç (yukarıdaki rotasyon) **ve** Git PAT'leri ile AI anahtarlarını kaynağında yenile (eski sırlar ele geçmiş sayılır).

## Yedekleme
Volume yedeği **PFX olmadan** işe yaramaz; PFX ve parolasını ayrı, güvenli bir yerde sakla. Yedekten dönüşte aynı PFX ile başlat.
