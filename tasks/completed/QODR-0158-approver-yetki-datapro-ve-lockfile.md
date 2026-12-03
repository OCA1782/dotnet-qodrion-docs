# QODR-0158 — Approver-only yetki modeli, DataProtection anahtar kalıcılığı, web lockfile

Durum: tamamlandı · Kod commit'leri: `df6406a`, `eec2e3c` (dotnet-qodrion, main'e push edildi, CI yeşil).

Kaynak: v6.1 analiz dokümanı ile kod uyum denetiminde (QODR-0155 sonrası yeniden doğrulama) bulunan üç açık.

## 1. Web CI lockfile
`web/package-lock.json` Windows'ta üretildiği için Linux `@next/swc`/lightningcss native paketlerinin (`linux-x64-gnu`) girdileri eksikti; CI'da `npm ci` kırılıyordu. Eksik girdiler eklendi.

## 2. Admin onay yetkisi (v6.1 bölüm 4 rol tablosu)
- Yeni `Policies.ApproverOnly`; remediation plan approve/reject, break-glass gate-override ve bulgu `AcceptedRisk`/`Suppressed` geçişleri yalnızca **Approver**'a açık. Admin 403 alır.
- Audit log, prompt-runs ve policy change-request onayı `AdminOrApprover` olarak kaldı (v6.1 bunlarda Admin'i yasaklamıyor).
- Web: `isApprover()` yardımcısı; remediation, risk-dashboard ve finding-detail'de buton görünürlüğü ve yardım metinleri.

## 3. DataProtection anahtarları
Konteyner yeniden oluşturulunca şifreli Git PAT / AI API anahtarları çözülemez hale geliyordu. `DataProtection:KeysPath` ayarı (`FileSystemXmlRepository`), compose'ta `qodrion_api_dp_keys` volume'u ve `DataProtection__KeysPath` env'i eklendi; kalıcılık testi yazıldı.

## Doğrulama
15 test güncellendi/eklendi; CI yeşil.
