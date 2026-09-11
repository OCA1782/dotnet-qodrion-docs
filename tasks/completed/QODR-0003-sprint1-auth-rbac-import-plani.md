## QODR-0003 — Sprint 1: Auth/RBAC + Import (Sprint Planı / İndeks)

Tür: Feature (çok parçalı / dalga bazlı — tek session'da bitmez)
Öncelik: High
Tahmini efor: 1 sprint (v6.1 Sprint 1)
Kaynak: v6.1 doküman — bölüm 2 (PRD-006A, PRD-009), bölüm 4 (UI), bölüm 12
(API), bölüm 13 (DB), bölüm 14 (Worker), bölüm 18 (Sprint 1 DoD).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

### Amaç
Sprint 0 altyapısı üzerine ilk fonksiyonel katmanı eklemek: kullanıcı
kimlik doğrulama, rol bazlı yetkilendirme (RBAC) ve proje import + tech
stack fingerprint çıkarma.

### v6.1 Sprint 1 Definition of Done
"Admin/Reviewer/Viewer rol sınırları çalışır; proje import edilir."

### Alt görevler (bağımlılık sırasına göre)

| # | Task ID | Başlık | Bağımlılık | Durum |
|---|---|---|---|---|
| 1 | QODR-0004 | Data katmanı: EF Core + Tenant/User/Project + ilk migration | Sprint 0 | completed |
| 2 | QODR-0005 | Auth: first admin setup, login/logout, password hashing | QODR-0004 | completed |
| 3 | QODR-0006 | RBAC: rol enum'u, authorization policy'leri, user yönetim API | QODR-0005 | completed |
| 4 | QODR-0007 | Project Import API (POST/GET /api/projects) | QODR-0004 | completed |
| 5 | QODR-0008 | ProjectFingerprintJob (Worker + RabbitMQ mesajlaşma) | QODR-0007 | completed |
| 6 | QODR-0009 | Web UI: Login, Project List/Dashboard, Import Wizard | QODR-0006, QODR-0007 | completed |
| 7 | QODR-0010 | Audit log temeli (AuditLog tablosu + ilk event'ler) | QODR-0004 | completed |

Önerilen çalışma sırası: **0004 → 0005 → 0006 → 0010 → 0007 → 0008 → 0009**
(Audit log, kullanıcı/proje işlemlerinden event üreteceği için data +
auth'tan hemen sonra, API endpoint'lerinden önce temellendirilmesi daha
tutarlı olur.)

### Kapsam dışı (bu sprint'te yapılmayacak)
- Analyzer/scanner motoru (Sprint 2 — `QODR-00XX` ileride açılacak).
- Risk scoring, gate mantığı (Sprint 3).
- Policy Lite (Sprint 5).
- Gerçek Windows Agent entegrasyonu.
- Remote Git/PR entegrasyonları (Beta/Faz 3).

### Ortak kabul kriterleri (sprint genelinde)
1. Admin/Reviewer/Viewer rol sınırları API düzeyinde çalışır — yetkisiz
   istek `403 Forbidden` döner.
2. İlk admin kurulum akışı çalışır (ilk kullanıcı oluşturma, sonrasında
   tekrar first-setup akışına izin verilmez).
3. Kullanıcı local klasör/Git working copy path'i vererek proje import
   edebilir.
4. Import sonrası fingerprint job tetiklenir ve `tech_stack_json` üretilir;
   desteklenmeyen proje tipinde `UnsupportedProjectWarning` üretilir.
5. Kritik aksiyonlar (`UserCreated`, `ProjectCreated`, `FindingStatusChanged`
   henüz yok ama ilk ikisi) `AuditLog`'a düşer.
6. Yukarıdaki akışlar için en az temel entegrasyon/unit test mevcuttur.

### Doğrulama stratejisi
- `dotnet test` (yeni test projesi `tests/Qodrion.Api.Tests` eklenecek).
- Manuel API testi (`.http` dosyası) ile: first-admin-setup → login →
  proje oluşturma → fingerprint sonucu görme akışı.
- Podman compose stack üzerinde uçtan uca deneme (bkz. QODR-0002 —
  `podman compose up --build`).

### Git izinleri
- Değişiklik: Evet
- Commit: Evet (her alt görev tamamlandığında, kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla, tercihen her alt görev sonunda küçük
  commit'ler halinde — büyük tek commit yerine)
- Branch/PR/Merge/Rebase: Hayır (MVP aşamasında `main` üzerinde ilerleniyor)

### Not
Bu plan dosyası bir indekstir; her alt görev kendi `QODR-00XX` dosyasında
detaylandırılmıştır (`tasks/backlog/`). Bir alt görev başladığında ilgili
dosya `tasks/active/`'a taşınır; bittiğinde `tasks/completed/`'a.

---

## Sonuç (2026-09-11)

Durum: **completed** — Sprint 1'in 7 alt görevinin tamamı tamamlandı.

### Kümülatif doğrulama
- `dotnet build` (tüm solution: Api, Worker, 2 test projesi) → 0 Error(s).
- `dotnet test` (tüm solution) → **20 Passed**, 0 Failed.
- Web UI (`web/`) yapısal olarak tamamlandı; Node.js bu ortamda kurulu
  olmadığı için `npm run build`/tarayıcı testi **kullanıcı tarafından**
  doğrulanmalı.
- Gerçek RabbitMQ/PostgreSQL üzerinden uçtan uca akış (Podman TLS sorunu
  nedeniyle) bu ortamda doğrulanamadı; kullanıcının Podman ortamında
  doğrulaması gereken açık risk olarak kayıtlı (bkz. QODR-0002, QODR-0004,
  QODR-0008 session kayıtları).

### v6.1 Sprint 1 Definition of Done karşılandı mı?
"Admin/Reviewer/Viewer rol sınırları çalışır; proje import edilir." —
**Evet**, backend'de otomatik testlerle kanıtlandı; frontend'de yapısal
olarak tamamlandı (kullanıcı doğrulaması bekliyor).

### Sonraki adım
Kullanıcının açık risklerin (Docker/Podman stack, Node.js web build)
doğrulaması, ardından Sprint 2 (Analyzer Engine v1) planlaması.
