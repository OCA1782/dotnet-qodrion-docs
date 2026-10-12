## QODR-0149/0150 — AI Prompt Yeniden Tasarımı + Rule Knowledge Base Genişletmesi

Tür: Feature
Öncelik: High
Kaynak: Kullanıcının art arda gelen iki geri bildirimi:
1. "heatmap > kural bilgisi > alanına bakıldığında tespit edilen
   sorun/risk vs ile ilgili çok kapsamlı - çok detaylı bilgilere ve
   çözüm önerilerine ulaşılmalı... görsel akışlar, akış diyagramlar
   vs de eklenmeli."
2. "heatmap > kural bilgisi > alanı ekledin, bu varken açıkla ve
   remediation Öner neden var? bunlar farklı şeyler ise farklarını -
   fonksiyonlarını - faydalarını anlayabileceğimiz şekilde göster ve
   bu şekilde kullanalım."

Repository: `C:/PROJECTS/dotnet-qodrion` (backend + frontend)

### Sorun

Statik "Kural Bilgisi" paneli (rule-level, AI'sız, her zaman
gösterilebilen açıklama) ile "Açıkla (AI)"/"Remediation Öner (AI)"
butonları (bulgu-özel, AI çağrısı gerektiren) arasında kullanıcı için
görünür bir fark yoktu — ikisi de benzer genel içerik üretiyormuş gibi
algılanıyordu. Ayrıca Kural Bilgisi paneli başlangıçta yalnızca kısa
bir açıklama + kod örneğinden ibaretti; kullanıcı çok daha kapsamlı,
görsel akış diyagramlı bir içerik istedi.

### Çözüm — iki parçalı

**1. Rule Knowledge Base genişletmesi (statik, AI'sız katman)**

- `web/lib/rule-knowledge-base.ts` — `RuleKnowledge` tipi
  genişletildi: `howDetected`, `realWorldImpact`, `references:
  string[]`, `riskFlow: {rootCause, vulnerability,
  potentialConsequence, recommendedAction}`, `solutionSteps:
  string[]`, `verification` (önceki `whatItMeans/whyItMatters/
  badExample/goodExample/impact/rollback`'e ek olarak).
  `BuiltInRuleCatalog.cs`'teki **36 kuralın tamamı** dolduruldu —
  PowerShell regex diff ile kuralların tam eşleştiği doğrulandı
  (eksik/fazla/duplicate yok).
- `web/components/findings/rule-knowledge-panel.tsx` (yeni) —
  `RuleKnowledgePanel({ruleId})`: giriş Markdown'ı, yeni
  `RiskFlowDiagram` (4 renk kodlu kutu — slate/amber/red/green —
  aralarında `FlowArrow` SVG oku, mobilde 90° dönüyor), kod örneği,
  numaralı `SolutionSteps` adım listesi, kapanış Markdown'ı
  (Doğrulama + Etki/Geri Alma), referans `Badge` satırı.
- `web/components/ui/simple-markdown.tsx` (yeni) — bağımlılıksız
  Markdown renderer (başlık/bold/inline-kod/fenced-kod-bloğu/liste),
  AI yanıtlarını artık ham `whitespace-pre-wrap` yerine bununla
  render ediyor.

**2. AI prompt'larının yeniden tasarımı (dinamik katman)**

- `src/Qodrion.Api/Ai/AiContext.cs`/`AiContextBuilder.cs` —
  `LifecycleStatus` alanı eklendi (bulgunun `finding.LifecycleStatus`
  değeri).
- `src/Qodrion.Api/Ai/PromptTemplateRegistry.cs` — `ExplainFinding`/
  `SuggestRemediation` prompt'ları v3'e yükseltildi: context alanları
  prompt'un EN BAŞINA taşındı (stub-AI'nin ilk 6 satırı echo etme
  davranışı nedeniyle RuleId'nin erken görünmesi gerekiyordu — bu
  aynı zamanda daha iyi bir prompt tasarımı: talimatlardan önce
  zemin/bağlam verisi), statik Kural Bilgisi'nin genel
  açıklamasını/kod örneğini TEKRARLAMAMASI için açık talimat eklendi;
  bunun yerine "Bu Bulgunun Güncel Durumu" (lifecycle + risk/gate
  katkısı) ve "Şimdi Ne Yapmalı" (Explain), "Bu Bulguya Özel Öneri" +
  "Qodrion İçinde Sıradaki Adım" (gerçek remediation-plan/onay/dry-run
  akışına referansla) + "Etki ve Geri Alma" (Suggest) istendi.
- `web/components/findings/finding-detail-dialog.tsx` — "Bu Bulguya
  Özel Analiz (AI)" bölüm başlığı (statik Kural Bilgisi'nden farkını
  açıklayan bir `InfoHint` ile), butonlar "Açıkla (AI)"/"Remediation
  Öner (AI)" + `Sparkles` ikonuyla yeniden etiketlendi, `<
  RuleKnowledgePanel ruleId={finding.ruleId} />` eklendi (önceki
  inline `RuleKnowledgeSection` buraya taşındı), dialog
  `sm:max-w-2xl`'e genişletildi.

### Karşılaşılan ve çözülen hatalar

- **Stub-AI grounding regresyonu**: prompt'ların context'i başa
  taşınması öncesi sırada, `StubAiProvider`'ın deterministik echo'su
  (ilk 6 boş-olmayan satır) RuleId'yi artık içermiyordu —
  `AiEndpointsTests.ExplainFinding_ReturnsGroundedTextAndCreatesOkPromptRun`
  kırıldı. Context alanlarının prompt'un en başına taşınmasıyla hem
  bu test hem de genel prompt tasarımı düzeldi.
- **Object-literal'ın erken kapanması**: `rule-knowledge-base.ts`'in
  36 kuralının tamamı tek seferde yazılamadığından (output token
  limiti), çoklu `Edit` çağrısına bölündü; bu sırada erken bir `};`
  dosyanın yaklaşık 20 girdisini obje literalinin DIŞINDA bıraktı —
  `tsc` parse hatalarıyla fark edildi, fazladan `};` kaldırılarak
  düzeltildi.

### Doğrulama

- `dotnet test` → ilgili testler (AiResponseValidatorTests,
  PromptTemplateRegistryTests) yeşil.
- `npx tsc --noEmit` → 0 hata.
- Canlı tarayıcı testi: bir bulgu üzerinde Kural Bilgisi paneli
  (RiskFlowDiagram + SolutionSteps) ve "Açıkla (AI)"/"Remediation
  Öner (AI)" butonlarının ürettiği (stub) yanıtın gerçekten farklı,
  bulguya özel içerik ürettiği doğrulandı.

### Sonuç

Tamamlandı. Kural Bilgisi (statik, kapsamlı, görsel) ve AI
Açıkla/Remediation Öner (dinamik, bulguya özel) artık hem içerik hem
de UI olarak net şekilde ayrışıyor.

Git izinleri: Değişiklik yapıldı; commit
`dotnet-qodrion@3a07aa6` içinde.
