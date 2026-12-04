# QODR-0167 — Differential Scan Lite, scanMode, buildTestEnabled

Durum: **tamamlandı** (2026-12-04; CI/E2E doğrulaması push sonrası). Kaynak: v6.1 §6 (Scan türleri) ve §11 (`POST /api/projects/{id}/scans`: scanMode, analyzers, buildTestEnabled, timeout).

## Karar ve kapsam
| v6.1 maddesi | Uygulama |
|---|---|
| Full (varsayılan) | `ScanMode.Full` |
| Incremental (SHA256 hash indeksi) | `ScanMode.Incremental`; eski `incrementalScan` bayrağı geriye dönük uyumlu (scanMode verilmediyse Incremental) |
| **Differential Lite: working directory ↔ HEAD** | `ScanMode.Differential`: `GitWorkingCopyDiff` (Worker) `git diff --name-only --relative HEAD` + izlenmeyen dosyalar (`ls-files --others --exclude-standard`), NUL ayraçlı/`quotepath=off` (boşluk, Unicode), monorepo alt klasörü, commit'siz depo; yalnızca değişen dosyalar file-local analyzer'lardan geçer, proje-geneli analyzer'lar tam çalışır ("ilişkili kurallar"). Sonuç **hash referansı olmaz** ve eski bulgular taşınmaz. |
| "Git yoksa pasif" | API: `.git` (klasör/dosya, üst klasörlerde de aranır) yoksa 400; uzak Git URL'siyle Differential 400. Worker: Git yoksa/depo değilse **Failed + açık neden** (sessizce Full'a düşülmez). UI: Git sekmesinde seçenek pasif. |
| İki commit arası fark (Faz 2), uzak PR (Faz 3) | Enum'da yok; arayüzde "yol haritası" etiketiyle **pasif** seçenek (v6.1: "disabled açıklamalı"). |
| `buildTestEnabled` | Alan sözleşmede ve `ScanRun`'da; **true gönderilirse 400** ("henüz desteklenmiyor, QODR-0173") — sessizce yok sayılan seçenek yanılgı yaratırdı. Motor ve Build/Test→Block gate'i QODR-0173. UI'da pasif onay kutusu. |

## Değişen yüzeyler
`ScanMode` enum + `ScanRun.Mode/BuildTestEnabled` (migration `AddScanRunModeAndBuildTest`), `StartScanRequest.ScanMode/BuildTestEnabled`, `ScanRunResponse.scanMode/buildTestEnabled` (OpenAPI anlık görüntüsü + TS tipleri + zod şeması güncellendi), `ScanRequested` (API+Worker) `ScanMode/BuildTestEnabled`, Worker `ScanWorker.RunScanAsync`, web "Yeni Scan" tarama türü seçici, proje sayfasında "Tarama türü" sütunu.

## Testler
Api: `ScanModeTests` (saf çözümleme tablosu, HTTP: kalıcılık + outbox mesajı + reddedilen isteklerin iz bırakmaması). Worker: `DifferentialScanTests` (GERÇEK git: değişen/staged/untracked, .gitignore, Unicode/boşluk, monorepo, commit'siz depo, git olmayan klasör, RunScanAsync entegrasyonu). Web: `scan-mode.test.tsx`. E2E: `03-differential-scan.spec.ts` (gerçek git deposu → UI'dan Differential → yalnızca değişen+yeni dosya bulgusu; Git olmayan klasörde 400).

## Bu iş sırasında bulunan/giderilenler
`GitCloneExecutorTests` temp-sayım yarışı (flake kök nedeni) ve paylaşılan süreç durumu koruması (`TestHygieneTests`); `react-select 2.4.1` sonsuz odak döngüsü; EF 10622 uyarısı bilinçli bastırıldı; bkz. `architecture/qodr-0167-acik-notlar-analizi-ve-kararlar.md`.
