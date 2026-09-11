## QODR-0001 — Qodrion proje ve dokümantasyon altyapısının kurulması

Tür: Task
Öncelik: High
Tahmini efor: 1 session

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (GitHub: `OCA1782/dotnet-qodrion`, private)
- Docs: `C:/PROJECTS/docs/qodrion` (GitHub: `OCA1782/dotnet-qodrion-docs`, private)

Talep:
- Qodrion projesi için kod ve dokümantasyon repolarının GitHub'da
  hazırlanması, local'de merkezi docs şablonuna uygun yapının kurulması ve
  ilk içeriklerin (CLAUDE.md, task/session/decision kayıtları, README,
  .gitignore) her iki repoya da push edilmesi.

Mevcut durum:
- Qodrion için yalnızca 3 analiz PDF'i mevcuttu (`docs/analysis/qodrion/`);
  kod ve merkezi docs yapısı yoktu.
- Repolar kullanıcı tarafından GitHub'da boş (private) olarak oluşturuldu;
  fine-grained PAT ile Contents/PR/Actions/Workflows/Commit-statuses
  izinleri doğrulandı.

Kapsam:
- GitHub repo erişimi/izin doğrulama, local docs iskeleti, ilk commit/push.

Kapsam dışı:
- Uygulama kodu (Sprint 0 solution/Docker Compose iskeleti) — ayrı görev
  olarak planlanacak, bu görevde yapılmayacak.

Kabul kriterleri:
1. `docs/qodrion/` merkezi şablonla birebir aynı yapıda oluşturuldu.
2. `docs/README.md` proje tablosuna qodrion eklendi.
3. Her iki GitHub reposuna (kod, docs) ilk commit push edildi ve GitHub API
   ile doğrulandı.
4. CLAUDE.md, decision ve session kayıtları oluşturuldu.

Doğrulama:
- `git log`, `git remote -v`.
- GitHub REST API üzerinden repo içerik kontrolü (`/repos/{owner}/{repo}/contents`).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (bu görev için kullanıcı onayı ayrıca alınacak)
- Push: Evet (bu görev için kullanıcı onayı ayrıca alınacak)
- Branch/PR/Merge/Rebase: Hayır

Dokümantasyon etkisi:
- `docs/qodrion/decisions/0001-repo-ve-dokumantasyon-altyapisi-karari.md`
- `docs/qodrion/sessions/2026/09/QODR-0001-2026-09-11.md`
- `docs/README.md` (proje tablosu güncellemesi)

Sonuçta raporla:
- oluşturulan/değiştirilen dosyalar
- commit hash'leri
- push sonucu (her iki repo için)
- doğrulama durumu
- açık riskler
- önerilen sonraki görev (Sprint 0)
