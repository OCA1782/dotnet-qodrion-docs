# CLAUDE.md — qodrion

Bu dosya `qodrion` projesi için kalıcı, oturumlar arası geçerli kurallardır.
Çalışma dizini kod reposu olduğundan (`C:/PROJECTS/dotnet-qodrion`), bu
dosyanın Claude Code tarafından otomatik yüklenmesi için session başlangıç
mesajında açıkça referans verilmesi gerekir (bkz. aşağıdaki "Session
başlangıcı").

## Özel not — GitHub barındırma

Merkezi `docs/README.md` altındaki diğer 11 proje yalnızca local docs/task
yapısı kullanır ve GitHub'a bağlı değildir. `qodrion` bunun istisnasıdır:
kod ve dokümantasyon, kullanıcının **kişisel** GitHub hesabı (`OCA1782`)
altında iki ayrı **private** repo olarak barındırılır. `docs/qodrion/`
klasörünün kendisi ayrı, bağımsız bir git deposudur (üst klasör `docs/`
git deposu değildir; nested repo).

## Proje kimliği
- Görev öneki: `QODR-XXXX`
- Code repo (local): `C:/PROJECTS/dotnet-qodrion`
- Code repo (GitHub): `https://github.com/OCA1782/dotnet-qodrion` (private)
- Docs repo (local): `C:/PROJECTS/docs/qodrion`
- Docs repo (GitHub): `https://github.com/OCA1782/dotnet-qodrion-docs` (private)
- Ortak protokol: `C:/PROJECTS/docs/_shared/skills/task-execution/SKILL.md`
- Şablonlar: `C:/PROJECTS/docs/_shared/templates/`
- Commit e-postası (bu iki repo için local `user.email`, global config
  değiştirilmez): `ozgurcanaltun85@gmail.com`

### Kaynak analiz dokümanları (kod tabanı değil, referans)
`C:/PROJECTS/docs/analysis/qodrion/`
- `Qodrion_Kararli_Konsolide_Proje_Surec_Teknik_Analiz_v5_2_6_2.pdf`
- `Qodrion_v5_2_6_2-IS_AKISI_Yatay_Gorsel_Akis_Final_Duzeltilmis.pdf`
- `Qodrion_Urun_Gereksinim_Teknik_Tasarim_ve_Uygulama_Baslangic_Dokumani_v6_1_AI_Katmani_Gorunur_Final.pdf`
  — **en güncel/yetkin referans**; MVP kapsamı, API/DB tasarımı ve sprint
  planı (Sprint 0-8) bu dokümana dayanır.

## Klasör yapısı (docs repo)
```
docs/qodrion/
├── CLAUDE.md
├── tasks/{backlog,active,blocked,completed,cancelled}/
├── sessions/YYYY/MM/
├── decisions/
├── architecture/
└── operations/
```

## Varsayılan Git izinleri
- Değişiklik yap: Evet
- Commit: Hayır
- Push: Hayır
- Branch/PR/Merge/Rebase: Hayır

(Aksi CLI mesajında açıkça belirtilmedikçe bu varsayılan geçerlidir. GitHub'a
push — hem kod hem docs reposu için — her seferinde ayrıca ve açıkça
onaylanır; hiçbir zaman varsayılan olarak yapılmaz.)

## Session başlangıcı
Yeni bir görev için CLI mesajı:
```
`task-execution` protokolünü kullan (C:/PROJECTS/docs/_shared/skills/task-execution/SKILL.md).
Bu projenin kuralları: C:/PROJECTS/docs/qodrion/CLAUDE.md
Session adı: `QODR-XXXX-kisa-baslik`
Code: C:/PROJECTS/dotnet-qodrion
Docs: C:/PROJECTS/docs/qodrion
```

## Proje notları
- MVP kapsamı, mimari, PRD, API/DB tasarımı ve sprint planı: v6.1 dokümanı
  esas alınır (bkz. yukarıdaki kaynak analiz dokümanları).
- Hedef teknoloji: Web Console (Next.js + React + TypeScript), Backend API
  (.NET 10 LTS / ASP.NET Core), Worker (.NET), PostgreSQL, RabbitMQ.
- Qodrion; local-first, evidence-first, deterministic risk scoring ve
  human-approved remediation ilkeleriyle çalışan bir yazılım yönetişim
  platformudur (bkz. v6.1 doküman, bölüm 1).
- MVP (Sprint 0-8, `QODR-0001`-`QODR-0059`) ve post-MVP sertleştirme
  turları (`QODR-0060`-...) tamamlandı; güncel durum için
  `docs/qodrion/architecture/qodr-0059-mvp-cikis-kriterleri-kontrol-listesi.md`
  ve `tasks/completed/` dizinine bakınız.
