## QODR-0007 — Project Import API

Tür: Feature
Öncelik: High
Tahmini efor: 0.5-1 gün
Parent: QODR-0003 (Sprint 1 planı)
Bağımlılık: QODR-0004 (Data katmanı)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 4 "New Project / Import Wizard", bölüm 12):
- `POST /api/projects` — name, localPathHash, domain, criticality,
  ignoreRules.
- `GET /api/projects` — proje listesi (latest scan score/status alanları
  bu sprintte boş/placeholder kalabilir, scan henüz yok).
- `GET /api/projects/{id}` — proje detayı.

Mevcut durum:
- `Project` entity'si QODR-0004 ile geldi; API endpoint'i yok.

Kapsam:
- DTO'lar: `CreateProjectRequest` (path, domain, criticality, ignoreRules),
  `ProjectResponse`.
- Path validasyonu: verilen local path'in var olduğu, erişilebilir olduğu
  kontrolü (gerçek path Worker/Windows Agent tarafında işlenecek; API
  katmanında yalnızca temel doğrulama).
- `local_path_hash`: gerçek path DB'ye açık yazılmaz (v6.1 güvenlik ilkesi
  — "kod DB'ye yazılmaz" ilkesinin bir parçası); path bir hash ile saklanır.
- Domain enum: E-commerce, Fintech, Internal Tool, Public API, Backoffice,
  Other (v6.1 bölüm 4.2).
- Criticality enum: Low, Normal, High, Critical.
- Reviewer/Admin rolü proje oluşturabilir; Viewer yalnızca listeleyebilir
  (QODR-0006 RBAC'a bağımlı — paralel ilerlerse geçici olarak `[Authorize]`
  ile herhangi bir authenticated user'a açılabilir, rol kısıtı QODR-0006'da
  sıkılaştırılır).

Kapsam dışı:
- Fingerprint çıkarımının kendisi (QODR-0008'de Worker tarafında).
- Scan başlatma (Sprint 2+).

Kabul kriterleri:
1. `POST /api/projects` geçerli girdiyle `201 Created` + proje kaydı döner.
2. Geçersiz/eksik path veya domain/criticality değeriyle `400 Bad Request`.
3. `GET /api/projects` ve `GET /api/projects/{id}` beklenen alanları döner.
4. Gerçek dosya sistemi path'i DB'de açık saklanmaz (yalnızca hash).

Doğrulama:
- `dotnet test`
- `.http` ile örnek proje oluşturma/listeleme akışı.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
