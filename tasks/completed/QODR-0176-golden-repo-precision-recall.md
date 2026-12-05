# QODR-0176 — Golden Repo: gerçek precision/recall testi (etiketli korpus, eşikli CI, performans bütçesi)

Durum: **uygulandı ve doğrulandı** (2026-12-05; backend 1091/1091; **GitHub CI ve E2E koşulmadı**). Kaynak: `architecture/qodr-0166-v61-izlenebilirlik-matrisi.md`, `architecture/qodr-0155-v6-1-uyum-denetimi.md`.

## Sorun
Eski `GoldenRepoPrecisionTests` totolojikti (TP = "manifestte var"; manifest analizör çıktısından yazılmıştı) ve gerçek/ölçek/performans testi yoktu.

## Uygulama
- **Etiketli korpus repoda:** `tests/Qodrion.Worker.Tests/Corpus/for-qodrion.zip` (FOR_QODRION, 29 proje, 679 dosya, ~290 KB, **deterministik zip**) + `for-qodrion.zip.sha256`. Zip'in nedeni: korpus gerçek biçimli sahte sırlar içerir (GitHub push protection / repo sır tarayıcılarını tetikler); zip içi ham metin taranmaz. Test, zip'i geçici klasöre açar (P29'un iç `.git`'i dahil); zip değişir de SHA256 güncellenmezse test KIRILIR (etiket-korpus tutarlılığı).
- **Bağımsız doğruluk kümesi** (`Corpus/labels.json`, okunabilir, gözden geçirilebilir): `truePositives` = golden çıktısının **elle triyajı** (her bulgu doğru/yanlış pozitif ayrıldı), `knownFalsePositives` = triyajda yanlış çıkanlar (gerekçeli), `missed` = **fixture tasarım niyeti** (kasıtlı gömülü ama yakalanmayan sorunlar; mevcut kuralla eşlenebiliyorsa `rule`+`file`, değilse `rule: null`; ağ gerektirenler `network:true`). Doğruluk kümesi = `truePositives ∪ missed(eşlenebilir)`. **Etiketlenmemiş her bulgu yanlış pozitiftir** (katı). Eşleşme (kural, göreli dosya) çoklu kümesi; ARCH-005 (döngü) çıpa dosyası herhangi bir proje kabul.
- **Ölçüm (`CorpusMetrics`, saf, birim testli):** precision, Critical/High precision, **recall (eşlenebilir)** ve **recall (tümü: kuralı olmayan sorunlar dahil)**, proje ve kural bazında TP/FP/FN, tarama süresi. `CorpusPrecisionRecallTests`: korpusu açar, taratır (sabit saat; `GitleaksSecretScanner(useGitleaksCli:false)` → makinede gitleaks olması ölçümü değiştirmez), `thresholds.json` eşiklerini uygular, **raporu `corpus-report.md`'ye yazar**.
- **Eşikli CI:** eşik altı precision/recall ya da bütçe aşımı testi **kırar** (kanıt: gerçek korpusa imkânsız eşik verilince ihlal listesi dolu — `ImpossibleThresholds…`). `ci.yml`: rapor her durumda `GITHUB_STEP_SUMMARY`'ye eklenir ve `corpus-precision-recall-report` artifact'ı olarak yüklenir.
- **Performans bütçesi:** toplam tarama ≤ 15 000 ms (ölçülen ~2 100 ms), proje başına ≤ 10 000 ms (ölçülen en yavaş ~930 ms); soğuk-başlangıç (JIT) için ısınma taraması.
- **Keşfedilen gerçek hata (düzeltildi):** `FileSystemWalker` dosya sistemi sırasında gezindiği için "ilk test projesi" gibi çıpa dosyaları (TEST-003/005…) **makineden makineye değişiyordu** (zip çıkarımı ↔ bağlı klasör farkı sahte FP/FN üretti). Gezinme artık **ordinal sıralı**; `GitleaksSecretScanner` için `useGitleaksCli` parametresi eklendi.

## Ölçülen sonuç (2026-12-05, referans tarihi 2026-12-04, yerleşik kural seti)
| Ölçü | Değer | Eşik (CI) |
|---|---:|---:|
| Precision | **%98,3** (TP 172 · FP 3) | ≥ %96 |
| Critical/High precision | **%98,1** | ≥ %95 |
| Recall (eşlenebilir: mevcut kurallarla yakalanabilir sorunlar) | **%92,5** (FN 14) | ≥ %90 |
| Recall (tümü, kuralı olmayan sorunlar dahil) | **%64,7** (FN 80 kuralsız + 14) | ≥ %62 |
| Proje başına en düşük eşlenebilir recall | %43 (P22) | ≥ %40 |
**Bilinen yanlış pozitifler (3):** P17 `Traps.cs` QUAL-005 (Task olmayan `.Result`), P17 `Traps.cs` SEC-001 (yorum satırında örnek parola — bilinçli: yorumlanmış sırlar aranır), P24 `Partial/Orders.Api.cs` SEC-002 (partial sınıf yarıları ayrı analiz). **Eşlenebilir kaçırılanlar (14):** P03 değişkenden SQLi (data-flow), P10 klasik csproj xmlns (EOL-001, PATTERN-001), P19 gizlenmiş/ps1/k8s sırları (5), P22 adı `Controller`/`Application`/`Domain` içermeyen katman ihlalleri (4), P24 `app.config` xmlns + `Şifre` anahtarı. **Kuralı olmayanlar (80):** taint/SSRF/XXE, yetki mantığı, eşzamanlılık, tedarik zinciri, performans, gizlilik/TLS, build uyarı bastırma, git geçmişi sırları… (kural-geliştirme adayları; QODR-0177/0179).
Etiketlerin yorumu: **precision yüksek, recall düşük** — analizörler az ve doğru buluyor, ama fixture setinin "zor" yarısı (P18–P29) çoğunlukla kural kapsamı dışında.

## Dürüst sınırlar
- **Korpus kendi yazdığımız sentetik fixture'lardır** (29 proje, 175 bulgu); gerçek açık kaynak repolarda precision/recall ÖLÇÜLMEDİ (etiketleme gerçek repo başına gün ister; ağ/klonlama CI'ı kararsızlaştırır). Eşikler **gerileme koruması** (mevcut ölçümün küçük payla altı), "yeterli kalite" iddiası değildir. Sentetik korpustan genelleme yapmayın.
- Etiketleyen (ben) fixture'ı yazan ile aynı kişi: "bağımsızlık", analizör çıktısından bağımsızlıktır, insan-üçüncü-taraf bağımsızlığı değildir. Etiketler `labels.json`'da açıktır; gözden geçirme/itiraz için tasarlandı.
- Performans bütçesi tek bir runner sınıfına göre ayarlandı (geniş pay); P28 (150+ dosya) en büyük proje. Çok büyük gerçek depolarda ölçeklenme ayrıca ölçülmeli.
- OSV (ağ) ve gerçek gitleaks ölçüme dahil değil (`network:true` etiketler recall'a girmez).
- Eski `GoldenRepoPrecisionTests` (tautolojik) yerinde bırakıldı (hızlı duman testi); asıl ölçüt artık `CorpusPrecisionRecallTests`.

## Etiketleri/eşikleri güncelleme (analizör değiştiğinde)
1. Korpus ya da kural değişince `Corpus_PrecisionRecall…` kırılırsa raporu (artifact) okuyun: yeni bulgu **doğru** ise `labels.json` `truePositives`'e ekleyin, **yanlış** ise `knownFalsePositives`'e gerekçeyle; kaçırma kapandıysa `missed` satırı otomatik TP olur (silmek gerekmez ama sayıyı düşürün).
2. Kalite ARTTIYSA eşikleri `thresholds.json`'da YUKARI çekin (cırcır); düşürmek bilinçli karar + gerekçe ister.
3. Zip değiştiyse `for-qodrion.zip.sha256`'yı güncelleyin. `tools/golden-scan/expected.json` ayrıca güncellenir (`--update`; 29 proje / 175 bulgu, TEST-003/005 çıpaları sıralı gezinmeyle değişti).

## Testler / doğrulama (Docker)
`CorpusMetricsTests` (12, sentetik: kesin precision/recall, çoklu küme, kritik/yüksek, eşlenebilir/kuralsız/ağ ayrımı, kaçırılanın TP'ye dönmesi, eşik ihlalleri, süre bütçesi, proje tabanı, rapor), `CorpusPrecisionRecallTests` (bütünlük/SHA256, etiket-proje-dosya tutarlılığı, analizör hatası yok, eşikler+rapor, imkânsız eşik, determinizm). **Backend 1091/1091** (Api 717, Worker 366, WindowsAgent 8; PostgreSQL+RabbitMQ), satır kapsamı Api %94,20 · Worker %92,78 · WindowsAgent %82,49. Koşulmadı: GitHub CI (rapor adımı), E2E, mutasyon.
