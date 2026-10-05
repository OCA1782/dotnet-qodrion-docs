## QODR-0136 — Dokümantasyon/Kaynak Kod Hizalama Denetimi

Tür: Documentation
Öncelik: Medium
Kaynak: Kullanıcının açık isteği — "şu ana kadar geldiğin noktada,
local yada git te güncellemen/eklemen gereken doküman var mı ?
kaynak kod ile dokümanlar hizalı mı ? kontrol-teyit ve gerekiyorsa
revize et." (2026-10-05)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

### Talep

Her iki repodaki (local ve git'te izlenen) tüm dokümanları mevcut
kaynak kod/proje durumuyla karşılaştır; güncel olmayanları tespit edip
revize et.

### İncelenen dosyalar

- `dotnet-qodrion/README.md`
- `dotnet-qodrion/infra/certs/README.md`
- `docs/qodrion/CLAUDE.md`
- `docs/qodrion/architecture/*.md` (7 dosya)
- `docs/qodrion/decisions/0001-*.md`
- `docs/qodrion/operations/` (boş, incelemeye konu değil)

### Bulgular

**Güncellenmesi gereken (bu görevde düzeltildi):**

1. `dotnet-qodrion/README.md` — "Sprint 0 tamamlandı" durumu, `npm
   install` (artık `npm ci` + lockfile), "Docker doğrulanamadı" notu
   (bu oturumda defalarca canlı doğrulandı), eksik klasör girdileri
   (`infra/certs/`) — tamamı QODR-0001/0002 döneminden kalma, hiç
   güncellenmemiş.
2. `docs/qodrion/CLAUDE.md` — son satır "Uygulama kodu (Sprint 0
   solution/altyapı iskeleti) henüz oluşturulmadı" diyor; gerçekte
   QODR-0135'e kadar tam bir platform (10 analyzer, 35 kural,
   incremental scan, N-of-M governance, AI reasoning, remediation,
   report center) inşa edildi.
3. `docs/qodrion/architecture/qodr-0059-mvp-cikis-kriterleri-kontrol-listesi.md`
   — "Risk" kategorisi "⚠️ Kısmen Karşılandı" (22/30 kural, Golden Repo
   30 bulgu) olarak işaretli; önerdiği "Faz 2" takibi (eksik Security
   analyzer'ları + Golden Repo genişletmesi) o zamandan beri fiilen
   TAMAMLANDI: QODR-0085 (SEC-002..005 eklendi), QODR-0121 (9 yeni
   kural, toplam 35), QODR-0135 (Golden Repo 38 bulguya genişletildi,
   gerçek precision %100 ölçüldü). Doküman bu kapanışı yansıtmıyordu.
4. `docs/qodrion/architecture/report-uretimi-mimarisi.md` — QuestPDF
   sürümü "2026.8.0" yazıyor, gerçek (QODR-0131 sonrası) sürüm
   `2026.9.1`.
5. `docs/qodrion/decisions/0001-repo-ve-dokumantasyon-altyapisi-karari.md`
   — "İlk görev kaydı: tasks/active/QODR-0001-..." diyor, dosya artık
   `tasks/completed/`'de (görev tamamlandığı için beklenen bir durum,
   ama referans yanlış).

**İncelendi, güncel/doğru bulundu (değişiklik yapılmadı):**

- `dotnet-qodrion/infra/certs/README.md` — QODR-0112 referansı güncel,
  mevcut Dockerfile mekanizmasıyla tutarlı.
- `docs/qodrion/architecture/ai-saglayici-ve-context-mimarisi.md` —
  "AST Context Slicer kapsam dışı" kararı QODR-0120'de yeniden
  değerlendirilip TEYİT EDİLDİ (değiştirilmedi); dokümana küçük bir
  referans notu eklendi (bilgilendirici, zorunlu değil).
- `docs/qodrion/architecture/project-fingerprint-mesajlasma-tasarimi.md`,
  `qodr-0055-real-repo-validation-raporu.md`,
  `qodr-0056-performans-benchmark-raporu.md`,
  `veri-modeli-sprint1.md` — bunlar açıkça tarihli/kapsamlı "an
  fotoğrafı" (point-in-time) raporları/kararları; o tarihteki durumu
  doğru yansıtıyorlar, "güncel durum" iddiası taşımıyorlar — revizyon
  gerektirmiyor.

### Kapsam dışı

- Kod değişikliği (bu tamamen dokümantasyon görevi).
- `docs/analysis/qodrion/` altındaki v6.1 PRD kaynağı (harici referans
  doküman, bu projenin değil).

### Doğrulama

- Her değişiklik, karşılaştırıldığı kaynak kod/task dosyasıyla
  manuel olarak çapraz kontrol edildi (rule count `grep`, NuGet sürüm
  `grep`, dosya konumu `ls`).
- Kod build/test gerekmez (yalnızca `.md` değişiklikleri).

Git izinleri:
- Değişiklik: Evet
- Commit/Push: Her repo için ayrı ayrı, açık onay sonrası.

### Sonuç

Tamamlandı. 2 repo, 8 doküman incelendi; 5'i güncel olmadığı tespit
edilip revize edildi, 3'ü güncel/doğru bulunup değiştirilmedi.

**Revize edilenler:**
1. `dotnet-qodrion/README.md` — "Durum" bölümü, klasör yapısı, yerel
   geliştirme talimatları (npm ci, podman) güncel platform durumunu
   yansıtacak şekilde yeniden yazıldı.
2. `docs/qodrion/CLAUDE.md` — "uygulama kodu henüz oluşturulmadı" yanlış
   ifadesi kaldırılıp güncel durum referansıyla değiştirildi.
3. `docs/qodrion/architecture/qodr-0059-mvp-cikis-kriterleri-kontrol-listesi.md`
   — Risk kategorisi ⚠️ Kısmen Karşılandı → ✅ Karşılandı; "2026-10-05
   güncellemesi" bölümü eklenerek QODR-0085/0121/0135'in Faz 2 takibini
   nasıl kapattığı belgelendi; özet tablo ve kapanış paragrafı eşleştirildi.
4. `docs/qodrion/architecture/report-uretimi-mimarisi.md` — QuestPDF
   sürüm notu güncellendi (2026.8.0 → 2026.9.1).
5. `docs/qodrion/decisions/0001-repo-ve-dokumantasyon-altyapisi-karari.md`
   — ilk görev kaydı yol referansı düzeltildi (active → completed).

**Bilgilendirici küçük ekleme:**
6. `docs/qodrion/architecture/ai-saglayici-ve-context-mimarisi.md` —
   QODR-0120'nin Karar 2'yi yeniden teyit ettiğine dair referans eklendi.

**Değişiklik yapılmayanlar (güncel/doğru bulundu):**
- `dotnet-qodrion/infra/certs/README.md`
- `docs/qodrion/architecture/project-fingerprint-mesajlasma-tasarimi.md`,
  `qodr-0055-real-repo-validation-raporu.md`,
  `qodr-0056-performans-benchmark-raporu.md`, `veri-modeli-sprint1.md`
  (tarihli, point-in-time raporlar/kararlar — güncel durum iddiası
  taşımıyorlar).

### Doğrulama

- Tüm değişiklikler yalnızca `.md` dosyalarında; kod build/test
  gerekmedi.
- Her iddia (rule count, NuGet sürümü, dosya konumu) ilgili kaynağa
  karşı `grep`/`ls` ile çapraz kontrol edildi.
