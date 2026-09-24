## QODR-0118 — v6.1 PRD Kapsam Boşlukları (Plan / İndeks)

Tür: Feature (4 alt görev, karma boyut)
Öncelik: Medium
Tahmini efor: ~2-2.5 gün (4 alt görev)
Kaynak: Kullanıcının "ekran test edilebilir mi, PRD'ye göre eklenmesi
gereken bir şey var mı" sorusu üzerine yapılan kapsamlı bir araştırma
(v6.1 PDF'in tamamı okunup, 117 tamamlanmış görev ve mevcut kodla
çapraz kontrol edilerek) 4 gerçek boşluk tespit etti; kullanıcı
hepsinin plana alınıp tamamlanmasını istedi (2026-09-23).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

### Araştırmanın bulguları (kayıt için)

v6.1 PRD'nin geri kalanı (AI orchestration katmanı — PromptTemplateRegistry,
AiContextBuilder, RedactionMiddleware, AiResponseValidator, gerçek
OpenAI/Anthropic sağlayıcıları; Windows Agent; RBAC; Report/PatchRun/
PromptRun/Suppression retention job'ları; Report Center; remediation
approve/reject/dry-run akışı; 12 ekranlık web console) kod seviyesinde
doğrulandı — yalnızca görev başlığı değil, gerçek kaynak kodu okunarak
teyit edildi.

4 gerçek boşluk:

1. **Break-Glass override** — Approver'ın gerekçe + süre sınırlı bir
   şekilde Block gate'i aşabilmesi + zorunlu `SecurityGateBypassed`
   audit event'i (v6.1 §4/§9/§15). `QODR-0027` bunu Sprint 5'e
   ertelemişti, hiçbir sonraki görev gerçekleştirmedi. `GateEvaluator.cs`'de
   hiçbir override yolu yok.
2. **9 eksik kural** — 30 kurallık katalogdan `QD-DOTNET-QUAL-001..005`
   (Maintainability — cyclomatic complexity, long method, empty catch,
   improper logging, blocking async), `QD-CICD-001/002` (secret-scan/
   dependency-scan CI adımı eksikliği), `QD-DOTNET-TEST-003/004`
   (integration test / CI test eksikliği) hiçbir analyzer'a bağlı değil.
   SEC-002-005'in aksine bu daha önce hiçbir görevde takip edilen bir
   boşluk olarak işaretlenmemişti.
3. **AST Context Slicer** — v6.1 §1.1.1, AI'a gönderilen bağlamı
   Roslyn/AST ile class/method seviyesinde kesen ayrı bir bileşen
   tanımlıyor; gerçekte `AiContextBuilder.cs` düz bir DTO kuruyor.
   Güvenlik hedefi (minimal/redakte context) zaten başka bir yolla
   sağlanıyor — bu bir tasarım-mekanizması boşluğu, güvenlik boşluğu
   değil.
4. **Retention job'ları eksik** — "Raw analyzer output" (30g) ve
   "Temporary scan artifact" (7g) için (v6.1 §13) hiç job yok; diğer
   4 entity (Report/PatchRun/PromptRun/Suppression) için var.

### Alt görevler (artan karmaşıklık sırasına göre)

| # | Task ID | Başlık | Boyut | Durum |
|---|---|---|---|---|
| 1 | QODR-0119 | Retention: Raw Analyzer Output + Temp Scan Artifact Job'ları | Küçük | tamamlandı |
| 2 | QODR-0120 | AST Context Slicer (Roslyn tabanlı AI context kesme) | Küçük-Orta | kapsam dışı (gerekçeli) |
| 3 | QODR-0121 | Eksik 9 Kural: Maintainability + CI/CD + Test Analyzer Genişletmesi | Orta | tamamlandı |
| 4 | QODR-0122 | Break-Glass Override (Blocked Gate Aşma) | Orta | tamamlandı |

Bağımsız 4 alt görev; artan karmaşıklık sırasına göre yapılıyor.

### Git izinleri

- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Not

Bu plan dosyası bir indekstir; her alt görev kendi `QODR-01XX`
dosyasında detaylandırılacaktır.
