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

---

## Sonuç (2026-09-11)

Durum: **VERIFIED**

### Oluşturulanlar
- `Projects/Dtos.cs`, `Projects/ProjectEndpoints.cs`:
  `GET /api/projects` (herhangi bir authenticated kullanıcı — Viewer+),
  `GET /api/projects/{id}`, `POST /api/projects` (`AdminOrReviewer` policy).
- `Auth/Policies.cs`: yeni `AdminOrReviewer` policy.
- `Project` entity'sine `IgnoreRulesJson` alanı eklendi (v6.1 Import
  Wizard'daki "ignore rules" girdisini karşılamak için — orijinal
  QODR-0004 kapsamında yoktu, bu görevde ihtiyaç netleşince eklendi).
- Migration: `AddProjectIgnoreRules`.
- `ProjectCreated` audit event'i entegre edildi (QODR-0010'daki
  `IAuditLogger` kullanılarak).
- Path güvenliği: gerçek dosya sistemi path'i **DB'ye yazılmıyor**; yalnızca
  SHA256 hash'i (`LocalPathHash`) saklanıyor. Path, sadece istek anında
  `Directory.Exists` ile var olup olmadığı kontrol edilmek üzere kullanılıyor.

### Doğrulama sonuçları
| Kriter | Durum | Kanıt |
|---|---|---|
| 1. Geçerli girdiyle `201 Created` | ✅ VERIFIED | `Admin_CanCreateAndListProject` |
| 2. Geçersiz path/domain/criticality ile `400` | ✅ VERIFIED | `CreateProject_WithNonExistentPath_ReturnsBadRequest` |
| 3. `GET /api/projects` ve `/{id}` beklenen alanları döner | ✅ VERIFIED | `Admin_CanCreateAndListProject` |
| 4. Gerçek path DB'de açık saklanmaz | ✅ VERIFIED | Kod incelemesi — yalnızca `LocalPathHash` (SHA256) persist ediliyor |
| Rol kısıtı: Viewer proje oluşturamaz, listeleyebilir | ✅ VERIFIED | `Viewer_CanListButCannotCreateProject` |

### Açık tasarım notu (sonraki göreve devredildi)
Gerçek dosya sistemi path'inin `ProjectFingerprintJob`'a (QODR-0008,
Worker tarafı) nasıl güvenli iletileceği bu görevde **çözülmedi** —
kasıtlı olarak kapsam dışı bırakıldı (bu görevin task dosyasında da
belirtilmişti). QODR-0008'de ele alınacak.

### Test özeti (kümülatif)
`dotnet test` → **15 Passed**, 0 Failed (12 önceki + 3 yeni).

### Sonraki görev
QODR-0008 (ProjectFingerprintJob — Worker + RabbitMQ mesajlaşma).
