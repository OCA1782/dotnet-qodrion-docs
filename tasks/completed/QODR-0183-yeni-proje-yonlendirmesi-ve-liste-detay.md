# QODR-0183 — Yeni proje sonrası yönlendirme ve proje listesinde "sıradaki adım"

Durum: **uygulandı ve doğrulandı** (2026-12-07). Kaynak: kullanıcı geri bildirimi — "proje oluşturdum, tech stack hazır oldu, şimdi ne yapacağım? hiçbir yönlendirme/bilgilendirme yok"; ardından "listede de detay alanı, sonraki adım yönlendirmesi ve sonraki adımı bekleyen bir kart olmalı".

## Sorun
Proje oluşunca kullanıcı listeye atılıyor, "Tech Stack: Hazır" yazıyor ama taranmadığı, bulguların taramadan sonra oluşacağı hiçbir yerde söylenmiyordu; "Yeniden Başlat" adı hiç taranmamış projede yanıltıcıydı.

## Değişiklikler
| Alan | İçerik |
|---|---|
| Oluşturma sonrası | `projects/new` → `router.push("/projects/{id}")` (liste yerine yeni projenin sayfası) |
| Proje sayfası | Yeni `NextStepsCard`: hiç taranmamış projede "Sıradaki adım: taramayı başlatın" — 4 adım (proje eklendi → teknoloji analizi → tarama başlat → sonuçları incele) + büyük **Taramayı Başlat →**; yetkisizde (Admin/Reviewer dışı) düğme yerine açıklama; "Hazır = taranabilir, bulgu üretmez" açıklaması |
| Otomatik yenileme | `useProject`/`useProjects`: tech stack hazır olana kadar 3 sn'de bir `refetchInterval` |
| Liste — kart | 4. `StatTile` **Tarama Bekliyor** (yeni `info` tonu, `hint` alanı); Hazır/İşleniyor kartlarına açıklama |
| Liste — bant | Taranmamış (aktif, tech stack hazır, scan sayısı kesin 0) proje varsa tablo üstünde "Sıradaki adım: … taratın" kartı; tek projede doğrudan **Taramayı Başlat →** |
| Liste — satır | **Detay** düğmesi (tüm roller; "İşlemler" sütunu artık herkese görünür, yönetim düğmeleri yalnız Admin/Reviewer); "Yeniden Başlat" → **Tarama Başlat** (taranmamışta vurgulu); `LastScanCell`: "Henüz taranmadı — tarama bekliyor" |
| `useProjectScanCounts` | `useQueries` ile aynı `["project-scans", id]` anahtarı → `LastScanCell` ile önbellek paylaşımı, ek istek yok |

## Doğrulama
- Web vitest **459/459** (yeni: `next-steps-card.test.tsx` 3, `project-list-guidance.test.tsx` 4; `behavior.test.tsx` yeni yönlendirmeyi bekler); `tsc` + `eslint` temiz.
- E2E (`e2e/tests/01-ui.spec.ts`) yeni akışa göre güncellendi ama **koşulmadı**; ekranın tarayıcıda görsel doğrulaması ve GitHub CI (faturalama) koşulmadı.

## Sınırlar
- "Taranmadı" yalnızca scan geçmişi kesin 0 dönmüşse söylenir (yüklenemeyen/yüklenmekte olan proje saymaz).
- Tarama sonrası ekranlar (bulgular, risk skoru, rapor) için benzer yönlendirme bu görevde yok — yeni görev adayı.
