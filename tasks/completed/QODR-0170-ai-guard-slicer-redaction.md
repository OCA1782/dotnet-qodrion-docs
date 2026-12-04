# QODR-0170 — AI: AST Context Slicer, yapısal hallucination guard, TR forbidden-remediation, redaction (+ Anthropic SDK 13 göçü)

Durum: **uygulandı ve doğrulandı** (2026-12-05; sonuçlar "Doğrulama"da; **GitHub CI, E2E ve GERÇEK Anthropic çağrısı doğrulanmadı**). Kaynak: `architecture/qodr-0166-v61-izlenebilirlik-matrisi.md`, `architecture/qodr-0155-v6-1-uyum-denetimi.md`, `architecture/qodr-0167-acik-notlar-analizi-ve-kararlar.md` (#18).

## Sorun
AI yalnızca metadata görüyordu; hallucination guard yalnızca RuleId/Category/Severity kelimesine bakıyordu; yasaklı-öneri guard'ı İngilizceydi; redaction 4 regex'ti; Worker `redacted_snippet` üretmiyordu (QODR-0171'den devir); Anthropic SDK 12'de kalmıştı.

## Uygulama
| Parça | Ne yapıldı |
|---|---|
| **Redaction (ortak çekirdek)** | `src/Shared/SecretRedactor.cs` — Api ve Worker'a **kaynak olarak bağlanır** (tek kural seti). Önceki 4 kurala eklendi: **JWT**, **Bearer jetonu**, **URL içi kimlik bilgisi** (`scheme://user:pass@host`), **bağlantı dizesi kullanıcı kimliği** (`User Id`/`Uid`), genişletilmiş sır anahtarları (AccountKey, SharedAccessKey, client_secret), **T.C. kimlik no** (11 hane + resmî sağlama toplamı), **IBAN** (mod-97). TC/IBAN yalnızca sağlama toplamı tutarsa maskelenir (sıradan sayılar/ID'ler bozulmasın). `RedactionMiddleware` bu çekirdeğe delege eder (eski API/testler değişmedi). |
| **AST Context Slicer (Worker)** | `Evidence/CodeSliceExtractor`: C# için **Roslyn** ile bulgunun kapsayan **üyesi** (metot/ctor/özellik/alan): ≤20 satırsa tamamı; uzunsa **imza + bulgu çevresi (±3) + "…"**. Diğer dosyalar (Dockerfile, yml, json…) için ±3 satır penceresi. Çıktı **satır numaralı** (`"42: kod"`), her satır redakte, ≤480 karakter. Sır bulguları (`QD-DOTNET-SEC-001`) için dilim **HİÇ üretilmez**; ikili/>1 MB/okunamayan/aralık dışı → null. `ScanFindingMessage.RedactedSnippet` doldurulur → `FindingEvidence.RedactedSnippet` (QODR-0171 sapması kapandı). |
| **AI bağlamı** | `AiContext` + `LineStart/LineEnd/RedactedSnippet`; `AiContextBuilder` dilimi `FindingEvidences`'tan okur ve Api'de **bir kez daha** redakte eder (`RedactionApplied` işaretlenir). Prompt şablonları **v4**: dilim bloğu ("bu GÖREBİLDİĞİN TEK kod; yalnızca bu satır numaralarını an"); dilim yoksa "(none — the source code was not provided)". |
| **Yapısal hallucination guard** | `AiGroundingValidator`: (1) yanıttaki her `QD-…-NNN` kural kimliği bağlamda olmalı; (2) **dizinli** dosya yolu bağlamdaki bir yola eşleşmeli (dizinsiz `appsettings.json`/`Program.cs` tavsiye metninde doğal → yalnızca **satır atfıyla** birlikte denetlenir); (3) `line N` / `satır N` / `satırlar A-B` / `L42` / `Dosya.cs:42` atıfları bulgunun satırları ∪ gösterilen dilimin satırları içinde olmalı; satır bilgisi yoksa her satır atfı uydurmadır. İhlal → `NeedsReview`. (Eski RuleId/Category/Severity şartı korunur.) |
| **Türkçe yasaklı öneri** | `AiResponseValidator`: ASCII-katlama (`TurkishTextFolding`: ı/İ/ş/ğ/ü/ö/ç, büyük-küçük harf, tipografik kesme) ile "main'e birleştir", "ana dala doğrudan push", "otomatik birleştir/onayla", "onay beklemeden uygula"… ve kritik alan (kimlik doğrulama, ödeme, sipariş, fatura, işlem sınırı) + otomatik uygulama ("otomatik uygula", "şimdi uyguluyorum"…) kombinasyonu. İngilizce kurallar aynen sürer. |
| **UI: Stub açıkça belirtilir** | `AiCompletionResponse.Model/IsStub`; `AiProviderNotice`: Stub'da **uyarı kutusu** ("gerçek bir yapay zekâ tarafından üretilmedi"), gerçek sağlayıcıda "Model: …". Bulgu diyaloğu (Açıkla/Remediation), modernizasyon yol haritası ve rapor anlatımı kontrollerinde. İpucu metni güncellendi (artık kısa redakte dilim gönderiliyor; tüm dosya asla). |
| **Anthropic SDK 13 göçü** | `Anthropic` 12.50.0 → **13.17.0** (sabit). `MessageParam` artık birleşim: `Messages = [new UserMessageParam { Content = prompt }]`. Dependabot `ignore: major` kaldırıldı. |

## ÖNEMLİ — SDK 13 davranış farkı (gerçek API ile doğrulanmadı)
SDK 13'te `ApiKey` artık **`Authorization: Bearer <anahtar>`** olarak gider (12.x'te `x-api-key`) ve SDK yeni bir `anthropic-version` başlığı (`2026-10-21`) ekler. HTTP sözleşme testi (sahte sunucu) bunu kanıtladı ve güncellendi. **Gerçek Anthropic uç noktasının bu kimlik doğrulamayı kabul ettiği anahtar olmadığı için bu görevde doğrulanamadı.** Canlıya almadan önce gerçek bir anahtarla duman testi (`/api/ai/explain-finding`) yapılmalı; kabul edilmezse `AuthToken`/başlık yapılandırması gözden geçirilmeli ya da 12.x'e dönülmeli.

## Güvenlik notları
- Dışarı (AI sağlayıcıya) giden kod artık **bir üye dilimidir**, yalnızca redakte edilmiş; sır bulgularında hiç yoktur. Önceden "gerçek kaynak kod hiçbir zaman AI'a gönderilmez" doğruydu; **bu garanti kasıtlı olarak gevşetildi** (v6.1 AST slicer gereği) — kullanıcıya gösterilen ipucu metni buna göre güncellendi. Tenant AI yapılandırması sağlayıcıyı kendi seçer; dilimin hangi dış servise gittiği tenant kararıdır.
- Redaction savunma derinliğidir, kusursuz değildir: biçimi tanınmayan sırlar (özel şifre alanları, serbest metin içindeki kod adları) maskelenmeyebilir; bu yüzden SEC-001 dilimi tamamen kapalı.
- TC/IBAN yalnızca sağlama toplamı geçerliyse maskelenir → hatalı yazılmış numara maskelenmez.

## Testler
- **Api `SecretRedactorTests`** (pozitif+negatif korpus): 19 pozitif girdi (JWT, Bearer, URL kimliği, bağlantı dizesi, AccountKey, client_secret, TC, IBAN boşluklu/boşluksuz, e-posta, AWS, özel anahtar), 17 negatif girdi (geçersiz TC/IBAN, 13 haneli zaman damgası, 0 ile başlayan telefon, GUID, kod, boş), TC/IBAN doğrulayıcı sınırları, idempotans, tam çıktı eşitlikleri.
- **Api `AiGroundingValidatorTests`**: uydurma kural/dosya/satır reddi (9), satır bilgisi yokken satır atfı, geçerli atıflar kabul (10; yanlış pozitif koruması), roadmap çoklu bağlam, ihlal listesi, **Türkçe** yasaklı (10) ve güvenli (4) öneri, katlama, İngilizce kurallar sürüyor.
- **Api `AiSnippetContextTests`**: dilim bağlama girer, Api'de yeniden redakte edilir, dilimsiz bağlam, prompt'ta blok/"(none…)" + şablon v4, Stub yankısı yapısal guard'dan geçer. `AiEndpointsTests`: `Model/IsStub`.
- **Worker `CodeSliceExtractorTests`** (15): kısa üye tamamı (komşu/alan yok), özellik/alan, uzun üye imza+pencere+"…", Dockerfile/yml penceresi, sınır kırpma, **SEC-001'de dilim yok** (büyük/küçük harf), dilim içi sırların maskelenmesi, geçersiz satırlar, eksik/ikili/devasa dosya, bozuk sözdizimi, uzun satır bütçesi, CRLF.
- **Web:** `ai-provider-notice.test.tsx`, bulgu diyaloğunda Stub uyarısı / gerçek model adı; typecheck + ESLint.
- `AiProviderHttpTests`: Anthropic SDK 13 başlık sözleşmesi.

## Doğrulama (2026-12-05, Docker)
- **Backend (PostgreSQL + RabbitMQ, gerçek-dotnet testleri açık): 945 test, 0 hata, 0 atlama** — Api 714, Worker 223, WindowsAgent 8; satır kapsamı Api %94,15 · Worker %92,14 · WindowsAgent %82,49. OpenAPI anlık görüntüsü değişmedi (AI uçları şemada DTO üretmiyor).
- **Web:** 439/439, satır %94,54 / dal %83,19; `tsc --noEmit` ve ESLint temiz.
- **Koşulmadı:** E2E, GitHub CI, mutasyon (guard/redaction sınıfları Stryker kapsamında DEĞİL — öneri: `AiGroundingValidator`/`SecretRedactor` eklensin), **gerçek Anthropic çağrısı**.
- Yolda yakalananlar: regex uzantı sırası (`.cs` `.csproj`'u yarım yakalıyordu → dosya "uydurma" sayılıyordu), SDK 13 `Authorization: Bearer` farkı, `MessageParam` birleşimi.

## Kalanlar / sınırlar
- Gerçek Anthropic ile duman testi (yukarıdaki uyarı).
- Dilim ≤480 karakter: çok uzun imzalı/yorumlu üyelerde bulgu satırı dilime sığmayabilir (o zaman guard bulgu satırına atıf kabul eder ama model satırı göremez).
- Yapısal guard dosya adı çıkarımını yalnızca bilinen uzantılar için yapar; sorgu-tipi/uzantısız dosyalar (Dockerfile) atıf denetimi dışıdır.
- NeedsReview yalnızca bayraktır (yanıt gösterilir, "gözden geçirilsin" işaretlenir); yanıtı engellemez — mevcut davranış korundu.
- Redaction'a kredi kartı (Luhn), telefon, adres gibi ek PII sınıfları eklenmedi.
- Eski `FindingEvidence` satırları (QODR-0171 geri doldurması) dilimsizdir; yeni taramayla dolar.
