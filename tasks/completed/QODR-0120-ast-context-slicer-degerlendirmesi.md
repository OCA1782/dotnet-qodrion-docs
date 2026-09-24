## QODR-0120 — AST Context Slicer Değerlendirmesi

Tür: Analiz (kod değişikliği gerektirmedi)
Öncelik: Medium
Kaynak: QODR-0118 planının 2. alt görevi — v6.1 PRD kapsam boşluğu
araştırmasında tespit edildi (2026-09-23).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Ai/`)
- Docs: `C:/PROJECTS/docs/qodrion`

### Talep

v6.1 §1.1.1, AI'a gönderilen bağlamı Roslyn/AST üzerinden ilgili
class/method seviyesinde kesen ayrı bir "AST Context Slicer" bileşeni
tanımlıyor. Mevcut `AiContextBuilder.cs` bunun yerine düz bir DTO
kuruyor (RuleId, Category, Severity, Confidence, `FilePath` — dosya
İÇERİĞİ değil, yalnızca path string'i, redakte edilmiş Title/Hint,
risk skoru). `PromptTemplateRegistry.cs`'teki 4 prompt şablonu da
teyit edildi: hiçbiri gerçek kaynak kod içeriği içermiyor.

### Bulgu ve karar

Bu bileşeni harfiyen kurmak (Finding'in `FilePath`+`LineStart`/`LineEnd`'ine
göre ilgili class/method'u Roslyn ile kesip prompt'a eklemek), projenin
baştan beri tutarlı şekilde koruduğu bir mimari sınırı GERİYE ADIM
olarak değiştirir: şu an gerçek kaynak kod HİÇBİR ZAMAN üçüncü taraf AI
sağlayıcısına (Anthropic/OpenAI, QODR-0071) gitmiyor — yalnızca
metadata gidiyor. AST slicer kurulursa, tenant kendi API key'ini
girdiğinde gerçek kod snippet'leri dışarı çıkacak; bu ayrıca kod
snippet'i için de yeni bir redaction katmanı gerektirecek (mevcut
`RedactionMiddleware`, yalnızca Title/RemediationHint gibi kısa metin
alanlarını redakte ediyor, keyfi kod bloklarını değil).

PRD'nin bu bileşenle hedeflediği GÜVENLİK sonucu ("minimal ve redakte
edilmiş bağlam") mevcut tasarımla ZATEN, daha KATI bir yöntemle
(hiç kod göndermeyerek) sağlanıyor. Kullanıcıya bu değiş tokuş
sunuldu (kapsam dışı bırak vs. gerçekten kur — bilerek kod dışarı
çıkarak); kullanıcı kapsam dışı bırakılmasını, gerekçeli olarak
belgelenmesini tercih etti (2026-09-23).

### Sonuç

Kod değişikliği yapılmadı. Bu, bilinçli bir mimari tercih olarak kalıyor:
AI context builder, "AST Context Slicer" yerine "hiç kod gönderme,
yalnızca metadata" stratejisini sürdürüyor — PRD'nin güvenlik hedefini
daha güvenli bir yöntemle karşılıyor. İleride gerçek kod-tabanlı AI
açıklamaları istenirse, bu görev dosyası başlangıç noktası olarak
kullanılabilir (gerekli: Roslyn tabanlı class/method extraction +
kod-bloğu redaction katmanı + tenant'a açık "kodumu AI'a gönder" onay
mekanizması).

Git izinleri: Değişiklik yok (yalnızca dokümantasyon).
