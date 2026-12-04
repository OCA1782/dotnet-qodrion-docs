# Final kapsamlı test raporu (QODR-0158..0166 sonrası)

Tarih: 2026-12-04 · Kapsam: Faz 0–6 tamamlandıktan sonra, kullanıcı talimatı madde 4 ("çalışmalar bittiğinde kapsamlı ve detaylı test").

## 1. Sonuç özeti
| Katman | Sonuç |
|---|---|
| Backend birim + entegrasyon (gerçek RabbitMQ + PostgreSQL) | **685 test** (Api 516, Worker 161, Agent 8), hepsi geçti. Satır kapsamı **%92,9**, dal **%83,3** |
| Web (Linux Node 20 CI eşdeğeri) | **411 test** geçti; lint + `tsc` (API sözleşme kilidi) + build temiz. Satır **%92,75**, dal %81,06 |
| Canlı API uçtan uca (özel portlarla izole compose yığını) | **70/70** kontrol |
| Gerçek tarayıcı (Playwright 1.65.2) | **12/12** (5 UI akışı + 7 rol matrisi) |
| Mutasyon testi (Stryker.NET, kritik modüller) | **%77,7** (başlangıç %61,5; eşik `break` %70) |
| Tedarik zinciri | NuGet açık yok; `npm audit` web/e2e **0 açık**; Trivy api/worker/web imajları **CRITICAL yok** |
| GitHub CI | `CI` (dotnet-build, web-build, e2e, compose-lint) yeşil |

## 2. Final koşunun yakaladığı gerçek hata
**Golden Repo testi takvime bağlıydı.** Faz 6'da Legacy yaşam döngüsü tarih duyarlı yapıldı (.NET 8/9 EOL-001); Golden Repo manifesti ise `net8`'in "EOL-002" üretmesini bekliyordu ve sistem saatiyle çalışıyordu → test düştü (`QD-LEGACY-EOL-001: expected 1, got 2`). Kalıcı çözüm: analyzer saati enjekte edilebilir ve golden test sabit referans tarihte (2026-06-01) çalışır; böylece takvim ilerledikçe testler kendiliğinden kırılmaz.

## 3. Güvenlik iş akışlarının ilk koşusunun yakaladıkları
| Bulgu | Çözüm |
|---|---|
| Trivy action sürüm etiketi çözülemedi | Trivy resmi imajla (`aquasec/trivy`) çalıştırılır |
| CodeQL `Resource not accessible by integration` | `actions: read` izni; özel repoda SARIF yüklemesi yerine sonuçlar artifact (`upload: never`) |
| **Web imajında 2 CRITICAL** (taban imajın gömülü npm'i: `cross-spawn`, `tar`) | Çalışma imajından npm kaldırıldı, Next `node` ile başlatılır; imaj Trivy'de temiz |
| Next.js critical açıklar (Faz 5) | Next 16.5.0 |

## 4. Bilinen sınırlar / dürüst notlar
- **Tekil flake'ler** (3 farklı test, farklı koşularda birer kez; ilk ikisi ağır eşzamanlı yükle denk geldi) yeniden üretilemedi; kök neden kanıtlanamadı. Azaltıcılar: kuyruk yalıtımı, `TimeProvider`, CI'da TRX artifact. Final tam koşu ve önceki üç koşu bu flake'siz geçti.
- Mutasyon skoru yalnızca seçili kritik modülleri ölçer (Gate, Risk, Legacy, Auth yardımcıları, Outbox, Reconciler). Hayatta kalan 39 mutantın çoğu log mesajı/yan etki satırları.
- Web dal kapsamı %81; web sayfa testlerinin bir kısmı hâlâ "duman" niteliğinde (davranış testleri 3 sayfa + bileşenler için eklendi).
- Windows Agent ve Worker `Program` üst düzey kodu ölçülemez (DI kayıtları test edilir).
- Güvenlik iş akışlarının (CodeQL/Trivy/audit) düzeltilmiş hâli GitHub'da yeniden koşarak doğrulanmalı; `mutation.yml` elle tetiklenmedi.
- Büyük v6.1 sapmaları QODR-0167..0178 backlog'unda (bkz. `qodr-0166-v61-izlenebilirlik-matrisi.md`).
- Branch protection açılmadı (sahip kararı).

## 5. Yeniden üretme komutları
Bkz. `DEVIR-NOTU.md` §3 (backend/web/E2E/mutasyon).
