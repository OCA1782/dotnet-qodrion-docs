## QODR-0138 — Stale "Doğrulanamadı" Notlarının Düzeltilmesi

Tür: Documentation
Öncelik: Medium
Kaynak: Kullanıcının "analiz-geliştirmeler ve dokümanlar uyumlu mu,
eksik-hatalı-problemli alan var mı?" sorusu üzerine QODR-0136/0137'nin
devamında yapılan ek bir derinlemesine tarama.

Repository: `C:/PROJECTS/docs/qodrion`

### Talep

QODR-0136'da `architecture/` dizinindeki point-in-time raporlar
(qodr-0055, qodr-0056, veri-modeli-sprint1, project-fingerprint-...)
"tarihli, an fotoğrafı, güncel durum iddiası taşımıyor" gerekçesiyle
değiştirilmeden bırakılmıştı. Bu turda bu gerekçe yeniden gözden
geçirildi: iki dosyanın, yalnızca "o tarihte durum buydu" değil, aktif
bir "bu hâlâ doğrulanamıyor/bilinmiyor" iddiası taşıdığı, ve bu
iddianın YANLIŞ olduğu tespit edildi.

### Bulgular

1. `architecture/project-fingerprint-mesajlasma-tasarimi.md` — "##
   Doğrulanamayan kısım" başlığı altında, RabbitMQ üzerinden uçtan uca
   `project.fingerprint` akışının Docker/Podman TLS sorunu nedeniyle
   doğrulanamadığını söylüyordu. Ancak `QODR-0022` (Podman stack'in tam
   ayağa kaldırılması) bu TLS sorununu kalıcı olarak çözüp TAM OLARAK
   bu akışı (`POST /api/projects` → Worker taraması → dolu
   `techStackJson`) gerçek bir Podman stack'inde uçtan uca doğrulamıştı
   — doküman bunu hiç yansıtmıyordu.
2. `architecture/veri-modeli-sprint1.md` — `dotnet ef database update`
   komutunun bu ortamda doğrulanamadığını söylüyordu (Podman TLS
   sorunu). Aynı QODR-0022 görevi, bu migration'ın gerçek Postgres'e
   karşı başarıyla uygulandığını da doğrulamıştı (ve o şema o tarihten
   beri onlarca migration'ın temeli olmuştu) — doküman bunu da
   yansıtmıyordu.

Her iki durumda da kök neden aynı: bu iki doküman Sprint 1'de yazıldı,
QODR-0022 (Sprint 1/2 arası bir altyapı görevi) bu notları geçersiz
kıldı, ama hiçbir doküman geriye dönüp güncellenmedi.

### Kapsam

- Her iki dosyaya, orijinal (tarihsel olarak doğru) notu SİLMEDEN,
  QODR-0022 referanslı bir "güncelleme" notu eklendi — hem o zamanki
  durumu hem güncel durumu kayıt altında tutmak için.

### Kapsam dışı

- Diğer "doğrulanamadı" ibareleri taşıyan dosyalar (`QODR-0003`,
  `QODR-0009`, `QODR-0025` task dosyaları) — bunlar belirli bir görevin
  KENDİ yürütüldüğü andaki doğrulama durumunu kaydeden tarihsel task/
  session kayıtları, aktif referans dokümanı değil; değiştirilmedi
  (task-execution disiplini, geçmiş kayıtları revize etmez).

### Doğrulama

- Kod değişikliği yok, yalnızca `.md`.
- QODR-0022 task dosyası okunarak iddia doğrulandı (tablo: "✅ Gerçek
  Postgres'e migration uygulanabiliyor", "✅ Project → RabbitMQ →
  Worker → RabbitMQ → DB fingerprint zinciri uçtan uca çalışıyor").

### Sonuç

Tamamlandı. 2 doküman düzeltildi.

Git izinleri: Değişiklik yapıldı; commit/push kullanıcı onayı bekliyor.
