## QODR-0059 — MVP Çıkış Kriterleri Son Doğrulama + Sprint 8/MVP Kapanışı

Tür: Analiz (kod değişikliği gerektirmeyebilir — bkz. aşağıdaki not)
Öncelik: High
Tahmini efor: 0.5 gün
Parent: QODR-0053 (Sprint 8 planı)
Bağımlılık: QODR-0054, QODR-0055, QODR-0056, QODR-0057, QODR-0058
(hepsinin sonuçları burada birleştirilir)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 19 — MVP Çıkış Kriterleri):
Sprint 8'in Definition of Done'ı ("MVP çıkış kriterleri geçer") bu
görevle somut olarak doğrulanır ve belgelenir. Bölüm 19, kategori
başına çıkış kriterlerini tanımlar:

| Kategori | Çıkış kriteri |
|---|---|
| Product | Kullanıcı .NET Framework 4.0+ veya modern .NET projeyi import edip scan başlatabilir |
| Risk | 30 MVP kuralı çalışır; canonical finding schema ile bulgu üretir |
| Security | Static risk score, category score, Legacy Obsolescence Index ve Pass/Warn/Block gate çalışır |
| Report | Code no-storage, redaction, RBAC, audit log, retention policy ve Windows Agent local-first ilkesi uygulanır |
| Remediation | DOCX/PDF/Markdown rapor üretimi, history, status, download ve retry akışı çalışır |
| Quality | Approve/reject/dry-run/validation/patch-runs akışı çalışır; ana branch etkilenmez |
| Documentation | Golden Repo precision %85+, real repo Critical/High recall %75+, false positive %15 altında hedeflenir |

(Not: v6.1'deki "Remediation" ve "Quality" satırlarının içerikleri,
dokümanın kendi tablo yapısında bu şekilde eşleşiyor — "Report" satırı
aslında redaction/RBAC/audit gibi güvenlik-bitişik konuları, "Remediation"
satırı ise rapor üretim akışını kapsıyor; bu görev, mevcut sistemin
gerçek modülleriyle (Report Center = Sprint 4-5, Remediation = Sprint 7)
doğru eşleştirme yapıp karışıklığı task dosyasında netleştirir.)

Ayrıca: "Terimler, kullanıcı akışı, API/UI/DB/sprint kararları tek
anlamlıdır" ve v6.1'in kendisi burada kapanır — bundan sonrası doğrudan
task/issue/repository yapısı ve sprint yürütme çıktılarıdır.

Kapsam:
- QODR-0054 (Golden Repo precision), QODR-0055 (zero-FP + gerçek repo
  recall/FP), QODR-0056 (performans), QODR-0057 (Windows Agent),
  QODR-0058 (rapor render) sonuçlarının her biri, yukarıdaki tablodaki
  ilgili kategoriye eşlenir.
- Ayrıca Sprint 0-6'da zaten tamamlanmış olan kriterler (RBAC, audit
  log, retention policy, code no-storage, risk/gate motoru, approve/
  reject/dry-run/patch-runs akışı) için mevcut test kanıtları
  (ilgili `QODR-00XX` completed task dosyaları) referans gösterilir —
  yeniden test edilmez, yalnızca doğrulanmış olduğu teyit edilir.
- Bir "MVP Çıkış Kriterleri Kontrol Listesi" dokümanı
  (`docs/qodrion/architecture/` veya `decisions/` altında, kesin konum
  bu görevde belirlenir) oluşturulur: her kategori için
  Karşılandı/Kısmen Karşılandı/Karşılanmadı durumu + gerekçe/kanıt
  referansı (ilgili task ID'si).
- Karşılanmayan veya kısmen karşılanan kriterler (ör. Windows Agent'ın
  yalnızca smoke-test seviyesinde olması, Faz 2'ye bırakılan derinlik)
  açıkça ve gerekçeli olarak not edilir — bu durum otomatik olarak
  görevi/sprinti "tamamlanmadı" yapmaz (bkz. `task-execution` SKILL.md
  bölüm "PARTIALLY_VERIFIED" notu), ancak karar task dosyasında
  gerekçelendirilir.

Kabul kriterleri:
1. Bölüm 19'daki her kategori için bir durum (Karşılandı/Kısmen/
   Karşılanmadı + gerekçe/kanıt referansı) belgelenir.
2. Sprint 8 kapanış session kaydı (`sessions/2026/.../QODR-0059-...md`)
   oluşturulur; Sprint 0-8 boyunca tamamlanan tüm iş için özet bir MVP
   kapanış notu (kısa) eklenir.
3. Karşılanmayan/kısmen karşılanan her kriter için ya bir takip görevi
   (yeni `QODR-00XX`, Faz 2 kapsamında) önerilir ya da bilinçli kapsam
   dışı bırakma gerekçesi yazılır.

Doğrulama:
- Bu bir dokümantasyon/analiz görevidir — kod değişikliği
  gerektirmeyebilir (yalnızca QODR-0054-0058'in ürettiği kanıtların
  toplanması ve değerlendirilmesi). Eğer değerlendirme sırasında bir
  boşluk (ör. eksik bir audit event'i) tespit edilirse, bu görev
  kapsamında küçük bir düzeltme yapılabilir veya ayrı bir takip görevi
  açılır (karar bu görev sırasında verilir).

Git izinleri:
- Değişiklik: Evet (yalnızca docs; kod değişikliği gerekirse ayrıca
  değerlendirilir)
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
