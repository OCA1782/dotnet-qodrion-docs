## QODR-0155 — v6.1 analiz dokümanı ↔ kod uyum denetimi + güvenlik düzeltmeleri

Tür: Analysis + Bug (security)
Öncelik: Critical (güvenlik bulguları için)
Tahmini efor: 1 session

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
- `DEVIR-NOTU.md`, analiz dokümanları (v6.1 — yetkin referans) ve proje
  kodunun detaylı incelenmesi; analiz dokümanındaki talep/hedef/beklentiler
  ile gelinen noktanın uyuşup uyuşmadığının kontrol edilip doğrulanması.
- Denetim sırasında bulunan gerçek güvenlik açıklarının (kullanıcı onayıyla)
  düzeltilmesi.

Mevcut durum (denetim öncesi):
- `DEVIR-NOTU.md` ve `QODR-0059` MVP kontrol listesi "7/7 kategori tam
  karşılandı" diyordu, ama bu hiç v6.1'in madde madde metniyle
  karşılaştırılmamıştı.
- 5 tenant-izolasyonu/path-traversal/credential-host-binding açığı kodda
  mevcuttu, fark edilmemişti (bkz. kabul kriterleri).

Kapsam:
- v6.1 PDF'inin tam okunması ve kod tabanıyla (API/RBAC/veri modeli,
  Worker/analyzer/kural kataloğu/risk modeli, AI/remediation/rapor/policy,
  Web UI) 4 paralel ajanla karşılaştırılması; her bulgunun bizzat kod
  okunarak teyit edilmesi.
- v5.2.6.2 ile v6.1 arasındaki kapsam farkının çıkarılması.
- Bulunan 5 güvenlik açığının düzeltilmesi, test edilmesi.

Kapsam dışı:
- DataProtection key persistence (ayrı bir risk olarak kaydedildi).
- Analyzer derinliği, AI guard yapısı, retention yapılandırılabilirliği,
  Differential Scan, analyzer izolasyonu — bunlar sprint ölçeğinde ayrı
  görevler (bkz. doküman etkisi).
- Web UI build/lint doğrulaması (bu ortamda `node`/`npm` kurulu değil).

Kabul kriterleri:
1. v6.1'in her bölümü (ürün özeti, PRD, MVP kapsamı, UI/UX, mimari, .NET
   sürüm matrisi, analyzer/scan mode, rule catalog, risk model, API
   contract, DB tasarımı, worker job'ları, security/privacy, rapor
   üretimi, test stratejisi, sprint backlog, çıkış kriterleri) kod
   okunarak tek tek doğrulandı. ✅
2. Devir notunun (`DEVIR-NOTU.md`) anlattığı iş kalemlerinin kodda
   gerçekten var olduğu doğrulandı. ✅
3. Aşağıdaki 5 güvenlik açığı düzeltildi ve regresyon testiyle kanıtlandı:
   - AI endpoint'lerinde (`explain-finding`/`suggest-remediation`/
     `generate-report-narrative`/`generate-modernization-roadmap`/
     prompt-runs get-mark-review-resolve-review) eksik tenant izolasyonu. ✅
   - `/api/tenants`'ın hız sınırsız + audit'siz olması. ✅
   - `HostPathResolver`'daki path traversal (`..` ve ayraçsız prefix
     eşleşmesi). ✅
   - `TenantGitCredential`'ın hiçbir host'a bağlı olmaması (token
     exfiltration riski). ✅
   - Policy Lite devre-dışı-kural filtresinin tenant'a bakmaması. ✅
4. `dotnet build` ve `dotnet test` (tüm solution) hatasız/başarısız test
   olmadan geçti. ✅ (513/513)
5. Bulgular, nihai bir uyum raporunda (`qodr-0155-v6-1-uyum-denetimi.md`)
   belgelendi. ✅

Doğrulama:
- `dotnet build Qodrion.slnx` — 0 hata.
- `dotnet test Qodrion.slnx` — 513/513 geçti (396 Api + 115 Worker + 2
  WindowsAgent; önceki 492'den +21: 25 yeni test eklendi, 4 mevcut test
  dosyası kendi fixture'larındaki tenant-karıştırma hatası düzeltilerek
  güncellendi).
- Web UI (`web/`): `node`/`npm` bu ortamda kurulu değil — derleme/
  type-check **çalıştırılamadı**; yalnızca manuel kod incelemesiyle
  doğrulandı. Bir sonraki session'da `npm run build` ile teyit edilmeli.
- Yeni test dosyaları: `GitCredentialEndpointsTests.cs` (8 test).
- Güncellenen test dosyaları: `HostPathResolverTests.cs` (+6),
  `AiEndpointsTests.cs` (+9, mevcut fixture'lar düzeltildi),
  `ScanResultConsumerPolicyFilteringTests.cs` (+1),
  `ModernizationRoadmapEndpointTests.cs` (fixture düzeltildi),
  `AiProviderSelectionTests.cs` (fixture düzeltildi),
  `ScanEndpointsTests.cs` (+2).

Git izinleri:
- Değişiklik: Evet
- Commit: Hayır (bu repo için commit/push HER ZAMAN ayrıca ve açıkça
  onaylanır, bkz. `CLAUDE.md`)
- Push: Hayır
- Branch/PR/Merge/Rebase: Hayır

Dokümantasyon etkisi:
- `docs/qodrion/architecture/qodr-0155-v6-1-uyum-denetimi.md` (tam
  karşılaştırma raporu + uygulanan düzeltmelerin detayı).
- `docs/qodrion/architecture/qodr-0059-mvp-cikis-kriterleri-kontrol-listesi.md`
  (bu dosyaya işaret eden kısa bir düzeltme notu eklendi, özgün metin
  korunarak).
- `docs/qodrion/sessions/2026/11/QODR-0155-2026-11-21.md`

Sonuçta raporla:
- **Analiz sonucu**: devir notu güvenilir; QODR-0059'un "7/7 tam
  karşılandı" özeti fazla iyimser — detay için `qodr-0155-v6-1-uyum-
  denetimi.md`.
- **Uygulanan değişiklikler**: 5 güvenlik düzeltmesi (tenant izolasyonu ×2
  alan, path traversal, Git credential host-binding + EF migration,
  policy tenant-scope), 25 yeni/güncellenen test.
- **Değiştirilen dosyalar**: bkz. `git status` (26 dosya: 23 değişiklik +
  3 yeni dosya — 2 migration + 1 test dosyası).
- **Doğrulama statüsü**: Backend VERIFIED (513/513 test), Web UI
  PARTIALLY_VERIFIED (manuel inceleme, build çalıştırılamadı).
- **Açık riskler**: DataProtection key persistence; analyzer derinliği;
  Legacy lifecycle registry'nin tarih duyarsızlığı (.NET 8/9 artık EOL);
  web UI build doğrulaması bir sonraki session'a kaldı.
- **Kapsam dışı bulgular**: v5.2.6.2'de olup v6.1'in sessiz kaldığı
  kalemler (bkz. uyum denetimi raporu §6) — bilinçli kapsam kararı,
  kod eksikliği değil.
- **Önerilen commit mesajı**: `fix: AI/Git-credential/policy tenant
  izolasyonu, HostPathResolver path traversal duzeltmesi (QODR-0155)`
