# QODR-0170 — Yapılan testlerin listesi (ne, neden, işe yaradığı, beklenti, sonuç/bulgu, öneri)

Tarih: 2026-12-05 · Ortam: Docker `dotnet/sdk:10.0` (+ `postgres:17`, `rabbitmq:4-alpine`), web host Node.

## A. Özet
| Test | Sonuç |
|---|---|
| Backend tam takım | **945/945** (Api 714, Worker 223, WindowsAgent 8); satır kapsamı Api %94,15 · Worker %92,14 · WindowsAgent %82,49 |
| Web tam takım + kapsam | **439/439**, satır %94,54 |
| Typecheck + ESLint | temiz |
| Anthropic SDK 13 HTTP sözleşmesi (sahte sunucu) | geçti (başlık beklentisi değişti — aşağıda) |
| **Koşulmadı** | E2E, GitHub CI, mutasyon (yeni sınıflar Stryker dışı), **gerçek Anthropic çağrısı** |

## B. Ayrıntı
| Test | Neden | İşe yaradığı | Beklenti | Sonuç / bulgu | Öneri |
|---|---|---|---|---|---|
| `SecretRedactorTests` — 19 pozitif girdi (JWT, Bearer, URL kimliği, bağlantı dizesi, AccountKey, client_secret, TC, IBAN, e-posta, AWS, özel anahtar) | AI'a/DB'ye sır sızmasın; yeni PII sınıfları | Her sınıf için "değer çıktıda yok, [REDACTED] var" | Hepsi maskelenir | Geçti | Yeni sır biçimi görüldükçe korpusa satır ekleyin |
| `SecretRedactorTests` — 17 negatif girdi (geçersiz TC/IBAN, 13 haneli zaman damgası, 0'lı telefon, GUID, kod, "bearer of bad news"…) | Aşırı maskeleme kodu/ID'leri bozar, AI'ı işe yaramaz yapar | Yanlış pozitifleri sınırlar | Çıktı girdiyle birebir aynı | Geçti | — |
| TC/IBAN sağlama toplamı sınırları (Python ile bağımsız doğrulandı) | Rastgele 11 haneli sayıyı TC sanma | Gerçek sağlama toplamı | Geçerli: maske; geçersiz: dokunma | Geçti | Hatalı yazılmış (typo) gerçek numara maskelenmez — kabul edilen takas |
| Tam çıktı eşitlikleri, idempotans, Api delegasyonu | Savunma derinliği: iki kez redakte edilince bozulmasın; eski API aynı kalsın | `Server=db;User Id=[REDACTED];Password=[REDACTED];` | Eşit | Geçti | — |
| `CodeSliceExtractorTests` (15) | AST dilimi doğru ve güvenli mi | Üye tamamı/uzun üye imza+pencere, Dockerfile penceresi, **SEC-001'de dilim yok**, dilimde sır maskesi, ikili/büyük/eksik dosya, bozuk C#, CRLF, karakter bütçesi | Satır numaralı, ≤480 karakter | Geçti (ilk koşuda yalnız kendi beklenti yazım hatam kırıldı) | Çok uzun imzalı üyelerde bulgu satırı dilime sığmayabilir → bütçe/öncelik iyileştirmesi |
| `AiGroundingValidatorTests` — 9 reddedilecek (uydurma kural/dosya/satır, TR "satır 7", aralık ucu) | Model var olmayan konumu gerçek sunarsa kullanıcı yanlış koda gider | Yapısal atıf doğrulaması | `NeedsReview` | Geçti | — |
| …10 kabul edilecek (dizinsiz `appsettings.json`, `Program.cs`, `Newtonsoft.Json`, kısmi dizin, ters eğik çizgi, dilim satırları) | Yanlış pozitif = doğru yanıtı gereksiz işaretlemek | Doğal tavsiye metni geçer | `Ok` | **Gerçek bulgu:** `\.(cs\|csproj…)` alternasyonunda `cs` önce eşleşip `App.csproj`'u "App.cs" yapıyordu → roadmap testi kırıldı; uzantılar uzundan kısaya sıralandı + `(?!\w)` | Regex tabanlı atıf çıkarımı kırılgan; Faz 2'de yanıtı yapılandırılmış (JSON) istemek daha sağlam |
| TR yasaklı öneri (10 reddet + 4 kabul) + `Fold` | Türkçe yanıt İngilizce listeyi atlatıyordu | ı/İ/ş/ğ/ü/ö/ç ve tipografik kesme katlama | "main'e birleştir"/"MAIN’E BİRLEŞTİR" aynı eşleşir | Geçti | Liste elle derlendi; gerçek model çıktılarıyla zamanla genişletin |
| `AiSnippetContextTests` | Dilimin Worker→DB→AI zinciri | Bağlamda satırlar+dilim, Api'de yeniden redaksiyon, prompt bloğu/“(none…)”, şablon v4, Stub yankısı guard'dan geçer | Bkz. test adları | Geçti | — |
| `AiEndpointsTests` (`Model/IsStub`) + web `AiProviderNotice` + diyalog testleri | Stub'ın gerçek AI sanılması riski | Stub'da uyarı kutusu, gerçek sağlayıcıda yalnız model adı | Uyarı yalnız Stub'da | Geçti | Rapor/PDF çıktısında da AI metninin kaynağı belirtilsin (şimdilik yalnız UI) |
| `AiProviderHttpTests.Anthropic_…` (SDK 13) | Büyük sürüm göçü kırıcı | Gerçek HTTP gövdesi/başlıkları | `x-api-key: sk-test` (eski) | **Gerçek bulgu:** SDK 13 `Authorization: Bearer sk-test` + `anthropic-version: 2026-10-21` gönderiyor; test buna göre güncellendi | **Gerçek anahtarla duman testi şart**; reddedilirse `AuthToken` ayarı ya da 12.x'e dönüş |
| Mevcut takım (regresyon) | Prompt v4, Stub, AiContext imzası değişti | Eski testler hâlâ geçiyor | Hepsi yeşil | `PromptTemplateRegistryTests` sürüm beklentisi "3"→"4" güncellendi | — |

## C. Yapılamayanlar / riskler
1. Gerçek Anthropic uç noktası (SDK 13 kimlik doğrulama biçimi) — **doğrulanmadı**.
2. E2E ve CI koşulmadı; Stryker kapsamına `AiGroundingValidator`/`SecretRedactor` eklenmedi.
3. Redaction kusursuz değil (tanınmayan biçimler); "kaynak kod AI'a gitmez" garantisi **bilerek** "redakte üye dilimi gider (SEC-001 hariç)" olarak değişti — gizlilik politikasında/tenant bilgilendirmesinde belirtilmeli.
