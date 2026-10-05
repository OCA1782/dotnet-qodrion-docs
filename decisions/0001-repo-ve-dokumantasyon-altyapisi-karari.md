## QODR-0001 — Proje repo ve dokümantasyon altyapısı kararı

Tarih: 2026-09-11
Tür: Karar kaydı (Decision)

### Karar
- Qodrion kod ve dokümantasyonu, mevcut 11 merkezi projeden farklı olarak
  kullanıcının kişisel GitHub hesabı (`OCA1782`) altında, iki ayrı **private**
  repo olarak barındırılacak:
  - Kod: `https://github.com/OCA1782/dotnet-qodrion`
  - Dokümantasyon: `https://github.com/OCA1782/dotnet-qodrion-docs`
- Local dokümantasyon yapısı, `C:/PROJECTS/docs/<proje>` için kullanılan
  merkezi şablonla birebir aynı desende kurulmuştur (`CLAUDE.md`, `tasks/`,
  `sessions/`, `decisions/`, `architecture/`, `operations/`).
- Görev öneki: `QODR-XXXX`.
- Kimlik doğrulama: GitHub fine-grained Personal Access Token, yalnızca bu
  iki repo için scope edilmiş (Contents, Pull requests, Actions, Workflows,
  Commit statuses — read/write).
- Commit e-postası bu iki repo için **local** olarak
  `ozgurcanaltun85@gmail.com` (GitHub hesabına bağlı e-posta) olarak
  ayarlanmıştır; global git kullanıcı e-postası (`ozgur.altun@mikro.com.tr`)
  değiştirilmemiştir.
- Kaynak ürün/teknik analiz dokümanları `C:/PROJECTS/docs/analysis/qodrion/`
  altında kalmaya devam eder (taşınmadı); en güncel/yetkin referans v6.1
  dokümanıdır (`Qodrion_Urun_Gereksinim_..._v6_1_..._Final.pdf`).

### Gerekçe
- Kullanıcı Qodrion'u kişisel bir proje olarak, mevcut kurumsal proje
  setinden ayrı biçimde GitHub'da versiyonlamak istedi.
- "Her adımın eksiksiz kayıt altına alınması" gerekliliği (kullanıcı talebi)
  nedeniyle mevcut merkezi `task-execution` protokolü aynen uygulanır; ek
  bir doküman/kayıt standardı icat edilmemiştir.

### Etki
- `docs/README.md` proje tablosuna `qodrion` satırı eklendi.
- İlk session kaydı: `docs/qodrion/sessions/2026/09/QODR-0001-2026-09-11.md`.
- İlk görev kaydı: `docs/qodrion/tasks/completed/QODR-0001-proje-repo-ve-dokumantasyon-altyapisi.md`
  (görev tamamlanınca `active/`'dan `completed/`'e taşındı).
