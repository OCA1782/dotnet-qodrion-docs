# QODR-0167 öncesi: "Dürüst notlar ve sizden beklenenler" — analiz ve kararlar

Tarih: 2026-12-04 · Kaynak: Faz 0–6 kapanış raporundaki açık maddeler. Her madde sistem yapısı (v6.1, tek sahipli repo, .NET 10 LTS hedefi, mevcut CI) ve ihtiyaçlar açısından incelendi; karar + yapılan iş aşağıda.

## 1. Tekil flake'ler → **kök neden bulundu ve giderildi**
**Bulgu:** Dependabot PR'larındaki `dotnet-build` kırılması (17 PR'da aynı test) gerçek bir kök neden verdi: `GitCloneExecutorTests.CloneAsync_UnknownRepo_…` **sistem temp klasöründeki `qodrion-scan-*` dizinlerini önce/sonra sayıyordu**; aynı süreçte paralel koşan başka testler (ve test sırası) aynı kalıpla dizin oluşturunca sayı kayıyordu (`Expected 0, Actual 1`).
**Sınıf:** testlerin *süreç-genel paylaşılan durumu* (temp klasörü, ortam değişkenleri) değiştirmesi/saymasi. Taramada iki benzer risk daha bulundu: `PATH`'i değiştiren sahte-git testleri ve `ConnectionStrings__Postgres` ortam değişkenini değiştiren migration testi (paralel çalışan testleri rastgele bozabilir).
**Çözüm (kalıcı):**
- `GitCloneExecutor` temp kökü enjekte edilebilir (`tempRoot`); test kendi yalıtılmış kökünü sayar.
- `GitCloneExecutor` ve `PostgresMigration` koleksiyonları `DisableParallelization = true`.
- **Koruma testi** `TestHygieneTests`: süreç-genel ortam değişkeni değiştiren test dosyaları yalnızca paralel dışı koleksiyonda (veya modül başlatıcıda) olabilir; sistem temp'ini toptan listeleyen test yasak.
**Kalan belirsizlik (dürüstçe):** daha önce görülen 3 farklı tekil test düşmesinin (Viewer_CannotArchiveProject, PromptRunRetention…, Admin_CanCreateAndListProject) bu mekanizmayla ilişkisi kanıtlanamaz; ancak aynı sınıfın (paylaşılan süreç durumu) tüm bilinen örnekleri kapatıldı ve CI'da TRX artifact kanıtı toplanıyor.

## 2. Dependabot PR'ları (#1–#21) → **kontrollü toplu karar**
Hepsinin kırmızı olma nedeni: (a) `Security` işleri PR dallarının *eski* iş akışı kopyasını çalıştırıyordu (düzeltmeden önce), (b) yukarıdaki flake. Körlemesine birleştirmek yerine tek tek değerlendirildi:
| PR | Karar | Gerekçe |
|---|---|---|
| #21 QuestPDF 2026.9.2, #20 OpenAI 2.15.0 | **Uygulandı** | Yama/minor; ilgili testler geçti |
| #17 Microsoft.* "ve 10 diğeri" | **Kısmen**: ASP.NET/EF/Npgsql 10.0.15, Test.Sdk 18 alındı; `Microsoft.Extensions.*` **11.0 reddedildi** (10.0.15'te tutuldu) | Hedef çatı .NET 10 LTS; 11.x bir sonraki hat. Ayrıca PR, Api'ye gereksiz bir `Microsoft.CodeAnalysis.CSharp` ekliyordu (EF tool/Roslyn uyuşmazlığı) → çıkarıldı; Worker'daki Roslyn 5.9.0 bilinçli korundu (analiz motoru sessizce değişmesin) |
| #19 coverlet.collector 10.1.1 | **Uygulandı** | Derlendi; kapsam toplama tam koşuda doğrulandı |
| #18 Anthropic 13 | **Reddedildi (ertelendi)** | Kırıcı API (`MessageParam` yeniden tasarımı); derleme kırılıyor → AI görevi QODR-0170 içinde göç ettirilecek; Dependabot `ignore: major` |
| #14/#12 Radix checkbox/tabs, #13 tailwind-merge, #11 react 19.3.1 | **Uygulandı** | Yama/minor; web testleri |
| #16 @radix-ui/react-select 2.4.1 | **Reddedildi (2.3.7'de sabit)** | jsdom'da sonsuz odak döngüsü (`Maximum call stack`, 738 bin hata, bellek taşması); PR'ın `web-build`'i de bu yüzden kırmızıydı. Dependabot `ignore >=2.4.0` |
| #15 @types/node 26 | **Reddedildi → ^24** | Tür sürümü çalışma zamanı Node ile aynı hatta olmalı |
| #8 node 26-alpine | **Reddedildi → Node 24** | Aşağıda (Node 20 EOL) |
| #1, #2, #4, #6 `dotnet/*` 11.0 imajları | **Reddedildi** | Hedef `net10.0`; 11.x runtime imajı net10 uygulamasını çalıştırmaz |
| #3, #5, #7, #10 GitHub Actions majörleri | **Uygulandı** (codeql@4, setup-node@6, checkout@7, setup-dotnet@6) | CI üzerinde doğrulanır |
`dependabot.yml`'e bilinçli `ignore` kuralları eklendi (Microsoft.* major, Anthropic major, @types/node major, dotnet/node imaj majörleri) → aynı PR'lar tekrar açılmaz.

## 3. Node 20 **EOL** (yeni bulgu)
Node 20 desteği Nisan 2026'da bitti; web imajı ve CI hâlâ Node 20 idi. **Node 24 LTS'e geçildi** (Dockerfile, CI, e2e). Geçişte "heap out of memory" görüldü; kök neden Node değil, `react-select 2.4.1` sonsuz odak döngüsüydü (yukarıda) — sürüm sabitlenince sorun bitti (bellek ayarıyla uğraşmaya gerek kalmadı).

## 4. Branch protection → **karar: koruyucu (gevşek) ayar**
Tek sahipli repo; zorunlu inceleme koymak kendi PR'ını onaylayamayacağı için işi kilitler, Dependabot akışını da bozar. Karar: `main` için **zorunlu durum denetimleri** (dotnet-build, web-build, e2e, compose-lint) + **force-push ve silme yasağı**; zorunlu inceleme yok; `enforce_admins=false` (sahip doğrudan push edebilir — mevcut çalışma biçimi bozulmaz). PR'lar (Dependabot dahil) yeşil olmadan birleştirilemez. (Uygulama: `gh api …/branches/main/protection`.)

## 5. Tokenlı git remote'ları
- `CatalogIQ`: remote URL'sindeki düz metin token **kaldırıldı**; kimlik bilgisi yöneticisiyle (GCM) erişim doğrulandı (`git ls-remote`).
- Tarama başka iki repoda daha gömülü token buldu: `CalorieTracker`, `EcomLicence` (uzaktaki URL'lerde). **Dokunulmadı** (bu iş kapsamı dışı; proje kapsam kuralları). Önerilen düzeltme: `git remote set-url origin https://github.com/OCA1782/<repo>.git`. **Ayrıca**: token bir kez düz metin diskte durduğu için ilgili GitHub token'ları **yenilenmeli (rotate)** — remote URL'yi temizlemek mevcut token'ı geçersiz kılmaz.

## 6. v6.1 sapmaları → **QODR-0167'den devam**
Sıra, bağımlılık ve değer esas alınarak: 0167 (scanMode — scan sözleşmesini tamamlar, 0173'ün build/test alanını hazırlar) → 0172/0174 (yaşam döngüsü kuralları) → 0171 (veri modeli) → diğerleri. İlerleme: `DEVIR-NOTU.md` ve `qodr-0166-v61-izlenebilirlik-matrisi.md`.
