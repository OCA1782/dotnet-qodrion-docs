## QODR-0105 — Scan Cancel Endpoint'i + Retry UI Kısayolu

Tür: Feature (orta boy)
Öncelik: Medium
Tahmini efor: <0.5 gün
Kaynak: QODR-0063'te not edilen kalem; QODR-0104 planının 1. alt görevi.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Scans/ScanEndpoints.cs`,
  `src/Qodrion.Api/Messaging/ScanResultConsumer.cs`, `web/app/(app)/scans/[scanId]/page.tsx`)
- Docs: `C:/PROJECTS/docs/qodrion`

### Araştırmadan netleşen kapsam düzeltmesi

Görev başlığı orijinalde "Scan Retry/Cancel Endpoint'i" idi, ama
araştırma gerçek bir kısıtı ortaya çıkardı: gerçek dosya sistemi
`Path`'i **hiçbir zaman DB'ye yazılmıyor** (bilinçli bir gizlilik
kararı — `scan/new` sayfasındaki metin: "path yalnızca bu istekte
kullanılır, hiçbir yerde saklanmaz"). Bu yüzden "retry" (aynı path'i
hatırlayıp yeniden taramak) sunucu tarafında imkansız — `Report`
retry'ından (path gerektirmez, zaten persist edilmiş Finding'ler
üzerinde çalışır) farklı bir durum. Gerçekçi ve dürüst çözüm: "Retry"
bir backend endpoint'i değil, kullanıcıyı doğrudan mevcut "Yeni Scan"
formuna (`/projects/{projectId}/scan/new`) götüren bir UI kısayolu.

"Cancel" için de gerçek bir kısıt var: Worker'ın DB erişimi yok
(QODR-0008 mimari sınırı) ve bir RabbitMQ mesajı zaten teslim
edildikten sonra "geri çekilemez" — yani Worker'ı gerçekten ortasında
durdurmak bu mimaride yok. Ama pratik değeri olan bir versiyon
mümkün: API, ScanRun'ı `Cancelled` işaretler; Worker'dan geç gelen
sonuç (`ScanCompleted`) `ScanResultConsumer` tarafında görmezden
gelinir (kullanıcının "bu sonucu istemiyorum" niyeti korunur, geç
gelen bulgular persist edilmez).

Kapsam:
- **Backend**: `POST /api/scans/{id}/cancel` — yalnızca `Status`
  `Queued`/`DiscoveryRunning`/`AnalyzerRunning`/`RiskScoring`
  (devam eden) durumundaysa izin verilir; `Cancelled` + `FinishedAtUtc`
  set eder, audit log yazar. Terminal bir durumdaysa `409 Conflict`.
- **`ScanResultConsumer.HandleMessageAsync`**: `scanRun.Status ==
  Cancelled` ise erken çıkış (geç gelen `ScanCompleted`'ı işlemez,
  bulgu/risk skoru persist etmez, loglar).
- **Web Console**: `scans/[scanId]/page.tsx`'e devam eden scan'ler için
  "İptal Et" butonu; `Failed` scan'ler için proje'nin yeni-scan
  sayfasına giden "Yeniden Dene" linki eklenir.

Kapsam dışı:
- Worker'ı gerçekten ortasında durdurma (analyzer'ları interrupt etme)
  — mimari bir değişiklik gerektirir, bu görevin kapsamı dışında.
- Sunucu tarafında path saklama/hatırlama — bilinçli gizlilik kararına
  aykırı olur.

Kabul kriterleri:
1. Devam eden bir scan iptal edilebilir; terminal bir scan için
   `409` döner.
2. İptal edilen bir scan için geç gelen `ScanCompleted` mesajı durumu
   değiştirmez, bulgu eklemez.
3. Web Console'da iptal butonu ve "yeniden dene" linki çalışır.

Doğrulama:
- `dotnet test` — yeni testler + mevcut testler regresyonsuz.
- `podman compose build web` — type-check temiz.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

`POST /api/scans/{id}/cancel` eklendi: yalnızca `Queued`/
`DiscoveryRunning`/`AnalyzerRunning`/`RiskScoring` durumundayken izin
verilir, `Cancelled`+`FinishedAtUtc` set eder, audit log yazar; terminal
bir durumda `409`. `ScanResultConsumer.HandleMessageAsync`, en başta
`scanRun.Status == Cancelled` kontrolü ekledi — Worker'dan geç gelen
`ScanCompleted` sessizce yok sayılır (durum/bulgu/risk skoru
değişmez).

"Retry" araştırma sonucu backend endpoint'i OLMADAN çözüldü: gerçek
path hiçbir zaman DB'ye yazılmadığı için (bilinçli gizlilik kararı),
`Failed` bir scan için Web Console artık projenin "Yeni Scan"
formuna (`/projects/{projectId}/scan/new`) giden bir "Yeniden Dene"
linki gösteriyor — kullanıcı path'i yeniden girer, tam bir "hatırlanan
retry" değil ama mimariyle tutarlı, dürüst bir kısayol.

Web Console: devam eden scan'ler için "İptal Et" butonu (`useCancelScan`),
`Failed` scan'ler için "Yeniden Dene" linki eklendi.

Doğrulama:
- `dotnet test`: yeni 5 test (4 HTTP-seviyeli cancel testi +
  `ScanResultConsumerCancelledTests`), 0 regresyon.
- `podman compose build web`: `Compiled successfully`, type-check temiz.
- **Gerçek Podman stack + `curl` ile canlı doğrulama**: gerçek bir
  Worker çalışırken (`/app` path'i ile) scan başlatıldı; Worker
  beklenenden hızlı tamamlandığı için "devam ederken iptal" senaryosu
  canlıda yakalanamadı (bu davranış zaten `CancelScan_WhileQueued_...`
  testinde deterministik olarak kanıtlanmış), ama terminal bir scan
  için `cancel` çağrısının doğru şekilde `409` döndüğü ve `assignee`
  endpoint'inin (QODR-0106) bilinmeyen bir finding için `404` döndüğü
  canlı olarak doğrulandı. Test verisi temizlendi.

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Devam eden scan iptal edilebilir; terminal scan `409` döner | ✅ test + canlı doğrulama (409 kolu) |
| 2 | İptal edilen scan için geç gelen sonuç durumu değiştirmez | ✅ `ScanResultConsumerCancelledTests` |
| 3 | Web Console'da iptal butonu ve yeniden dene linki çalışır | ✅ kod incelemesi + type-check |
