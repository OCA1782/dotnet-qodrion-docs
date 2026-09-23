## QODR-0119 — Retention: Raw Analyzer Output + Temporary Scan Artifact Job'ları

Tür: Feature (net-new, küçük boy)
Öncelik: Medium
Tahmini efor: ~0.5 gün
Kaynak: QODR-0118 planının 1. (en küçük) alt görevi — v6.1 PRD kapsam
boşluğu araştırmasında tespit edildi (2026-09-23).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Data/`,
  `src/Qodrion.Api/Messaging/ScanResultConsumer.cs`, `src/Qodrion.Api/Program.cs`)
- Docs: `C:/PROJECTS/docs/qodrion`

### Araştırmadan netleşen tasarım kararları

Bir alt-araştırma ("PRD retention section + mevcut retention job
deseni") şunu ortaya çıkardı: v6.1 §13'teki bu iki satır ("Raw analyzer
output: 30 gün", "Temporary scan artifact: 7 gün") için sistemde
GERÇEKTEN silinecek hiçbir veri yoktu — analyzer'lar in-process çalışıp
doğrudan yapılandırılmış `Finding` üretiyor (harici bir CLI'ye
shell-out yok, ham/unparsed bir çıktı dosyası hiç yazılmıyor); Worker
de kullanıcının verdiği path'i doğrudan tarıyor (git clone/kopyalama/
geçici çalışma dizini hiç oluşturmuyor — QODR-0007 "path hiç dışarı
çıkmaz" ilkesiyle tutarlı). Kullanıcı, bu boşluğu "kapsam dışı" bırakmak
yerine GERÇEK bir persistence + cleanup mekanizması kurulmasını istedi.

Bu görev, PRD'nin niyetine en sadık, mevcut mimariye en az invaziv
şekilde uyan iki gerçek veri kaynağı belirleyip onları temizliyor:

1. **"Raw analyzer output" (30 gün) → yeni `RawAnalyzerOutput` tablosu.**
   `ScanResultConsumer.HandleMessageAsync`, `message.Findings`'i (Worker'ın
   gönderdiği, Policy Lite filtrelemesinden VE DB'ye `Finding` olarak
   yazılmadan önceki HAM liste) `ScanFindingMessage[]` JSON'u olarak
   yeni bir `RawAnalyzerOutput` satırına yazar. Bu, PRD'nin "Debug ve
   doğrulama için" amacına tam karşılık gelir — şu an bir kural devre
   dışı bırakıldığında o bulgunun hiç tespit edilmediği mi yoksa
   tespit edilip filtrelendiği mi ayırt edilemiyor; bu tablo bunu
   30 gün boyunca doğrulanabilir kılar. Not: Gitleaks zaten secret
   DEĞERİNİ hiçbir zaman `Finding`'e yazmıyor (yalnızca `EvidenceHash`)
   — bu yüzden "ham" veri bile zaten redakte edilmiş durumda, "code
   no-storage" ilkesiyle çelişmiyor.
   Neden dosya değil DB satırı: Worker ve Api ayrı container'larda
   çalışıyor, aralarında paylaşılan bir volume yok (docker-compose.yml
   kontrol edildi) — Worker'ın yazacağı bir dosyayı Api'nin retention
   job'ı asla göremez. DB satırı bu sorunu tamamen ortadan kaldırıyor.
2. **"Temporary scan artifact" (7 gün) → `ScanRun.FileHashesJson`'ın
   temizlenmesi.** QODR-0117'de eklenen bu alan (incremental scan için
   dosya hash haritası) tam olarak PRD'nin tarif ettiği şeydir: kullanıcıya
   hiç gösterilmeyen, yalnızca bir SONRAKİ taramanın referans noktası
   olarak kullanılan, "geçici çalışma verisi" (local artifact). 7 günden
   eski bir ScanRun'ın bu alanı `null`'a çekilir — ScanRun kaydının
   kendisi (kullanıcı-görünür scan geçmişi) SİLİNMEZ, yalnızca bu iç
   bookkeeping alanı temizlenir (7 günden uzun süre sonra zaten hiçbir
   incremental scan bu veriyi referans almayacaktır).

İki sweep de PRD'nin §14 job tablosundaki kendi isimlendirmesiyle
(`ArtifactRetentionJob`, tekil) TEK bir `BackgroundService` içinde
toplanır (iki farklı retention süresiyle iki ayrı statik `RunOnceAsync`
metodu).

Kapsam:
- `Data/Entities/RawAnalyzerOutput.cs` (yeni) — `Id`, `ScanRunId`,
  `TenantId`, `RawFindingsJson`, `CreatedAtUtc`.
- `QodrionDbContext`e yeni `DbSet` + `OnModelCreating` config + migration.
- `ScanResultConsumer.HandleMessageAsync` — `message.Findings.Count > 0`
  ise bir `RawAnalyzerOutput` satırı yazar.
- `Reports/ArtifactRetentionJob.cs` (yeni, isim PRD §14 ile birebir) —
  `RunRawAnalyzerOutputSweepAsync` (30g) + `RunScanArtifactSweepAsync`
  (7g), her ikisi de test edilebilir statik metotlar; `ExecuteAsync`
  günlük her ikisini de çalıştırır.
- `Program.cs`e `AddHostedService<ArtifactRetentionJob>()`.

Kapsam dışı:
- Bir görüntüleme/indirme endpoint'i (bu tablo salt-debug amaçlı, DB'ye
  doğrudan erişimle incelenir — UI/API yüzeyi yok).
- Retention sürelerinin config'den okunabilir olması (mevcut 4 job da
  hardcoded — bu görev o deseni bozmuyor).

Kabul kriterleri:
1. Bir scan tamamlandığında (`message.Findings.Count > 0`), bir
   `RawAnalyzerOutput` satırı oluşur ve `RawFindingsJson`, Policy Lite
   tarafından filtrelenmiş olsun olmasın TÜM bulguları içerir.
2. 30 günden eski `RawAnalyzerOutput` satırları silinir, daha yeniler
   dokunulmaz.
3. 7 günden eski bir ScanRun'ın `FileHashesJson`'ı `null`'a çekilir;
   ScanRun'ın kendisi ve diğer alanları (Status, ScoreSummaryJson vb.)
   değişmez; 7 günden yeni bir ScanRun'a dokunulmaz.

Doğrulama:
- `dotnet test` — yeni testler + mevcut testler regresyonsuz.
- EF Core migration gerçek dev Postgres'e uygulanır.
- Gerçek Podman stack: bir scan tetiklenip `RawAnalyzerOutput` tablosunda
  gerçek bir satırın oluştuğu doğrudan DB sorgusuyla doğrulanır (30/7
  günlük sweep'in kendisi zaman aşımı nedeniyle canlı gözlemlenemez —
  bu, unit test seviyesinde kısa bir retention değeriyle deterministik
  olarak doğrulanır, mevcut 4 job'un test deseniyle aynı).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Sonuç

Kapsamdaki tüm maddeler uygulandı:

- `Data/Entities/RawAnalyzerOutput.cs` (yeni) — `ScanRunId`, `TenantId`,
  `RawFindingsJson`, `CreatedAtUtc`.
- `QodrionDbContext` — yeni `DbSet` + config; migration
  `AddRawAnalyzerOutput` gerçek dev Postgres'e uygulandı.
- `ScanResultConsumer.HandleMessageAsync` — `message.Findings.Count > 0`
  ise Policy Lite filtresinden ÖNCE tam listeyi `RawAnalyzerOutput`
  olarak yazıyor.
- `Reports/ArtifactRetentionJob.cs` (yeni, PRD §14'ün kendi ismiyle) —
  `RunRawAnalyzerOutputSweepAsync` (30g, DB satırı siler) +
  `RunScanArtifactSweepAsync` (7g, `ScanRun.FileHashesJson`'ı `null`'a
  çeker, `ScanRun`'ın kendisine dokunmaz); `Program.cs`e kaydedildi.

Kabul kriterleri doğrulaması:
1. ✅ Bir scan tamamlandığında `RawAnalyzerOutput` satırı oluşuyor ve
   Policy Lite tarafından filtrelenen bulguyu da içeriyor — canlı
   Podman'da doğrulandı: `QD-DOTNET-SEC-001` (devre dışı kural) raw
   JSON'da mevcut, ama persist edilen `Finding` tablosunda yok.
2. ✅ 30 günden eski `RawAnalyzerOutput` satırları silinir, yeniler
   dokunulmaz — unit testle (kısa retention enjekte edilerek, diğer 4
   job'un test deseniyle aynı) doğrulandı.
3. ✅ 7 günden eski bir ScanRun'ın `FileHashesJson`'ı `null`'a çekilir;
   ScanRun'ın kendisi/diğer alanları değişmez — unit testle doğrulandı.

Not: Gitleaks bulgusunun `RawFindingsJson`'da bile secret DEĞERİNİ
DEĞİL, yalnızca `EvidenceHash`'i içerdiği canlı olarak teyit edildi —
"code no-storage"/redaction ilkesi bu yeni tabloda da korunuyor.

Testler:
- `dotnet test tests/Qodrion.Api.Tests` → 335/335 geçti (7 yeni test:
  `ArtifactRetentionJobTests` (5) + `ScanResultConsumerPolicyFilteringTests`e
  2 yeni).
- Canlı Podman: bir scan tetiklenip `RawAnalyzerOutputs` tablosunda
  gerçek bir satırın oluştuğu ve içeriğinin (devre dışı kuralın
  bulgusu dahil, secret değeri hariç) doğru olduğu doğrudan DB
  sorgusuyla doğrulandı; `ScanRun.FileHashesJson`'ın da dolu olduğu
  (7 günlük sweep'in üzerinde çalışacağı gerçek veri) teyit edildi.

Durum: Tamamlandı (2026-09-23).
