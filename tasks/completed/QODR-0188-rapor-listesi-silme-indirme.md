# QODR-0188 — Rapor listesi, silme, seçili indirme ve kalıcı rapor deposu

Durum: **uygulandı ve doğrulandı** (2026-12-08). Kaynak: kullanıcı geri bildirimi — "Rapor Oluştur" sonrası bir şey görünmüyor; oluşan raporlar listede görünmeli, çoklu talep, silme, listeden seçili indirme.

## Değişiklik
- Ortak `ScanReportsPanel` (`web/components/reports/scan-reports-panel.tsx`): tarama sonucu ve Rapor Merkezi'nde aynı. Talep sonrası bilgi mesajı, art arda talep, canlı durum (Kuyrukta/Üretiliyor/Hazır/Başarısız), önizleme/indirme/Retry, satır ve toplu **silme**, onay kutularıyla **Seçilenleri indir/sil**.
- `DELETE /api/reports/{id}` (Admin/Reviewer): kaydı ve dosyayı siler; üretimi süren rapor 409.
- **Kök neden düzeltmesi:** rapor/patch dosyaları API konteynerinin geçici dosya sisteminde tutuluyordu; yeniden oluşturulunca veritabanında "Completed" kalan raporların dosyası kayboluyordu. `docker-compose.yml`: `qodrion_api_data` birimi + `Reports__StorageRoot`/`Remediation__StorageRoot` = `/var/lib/qodrion/data/...`. Dosya yoksa indirme Türkçe açıklayıcı 409 döner. **Birim öncesi üretilmiş raporların dosyası geri gelmez** (silip yeniden oluşturulmalı).

## Doğrulama
Backend rapor testleri 15/15 (silme + dosya-yok testleri dahil). Web: `scan-reports-panel` testleri; tam paket **499/499**.
**Koşulmadı:** yeni rapor üretip konteyneri yeniden oluşturarak uçtan uca kalıcılık denemesi, tarayıcıda görsel doğrulama.
