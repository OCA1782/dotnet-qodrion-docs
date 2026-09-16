## QODR-0065 — Sprint 10: Web Console UI — Tamamlayıcı/Yönetim Ekranları (Plan / İndeks)

Tür: Feature (çok parçalı / dalga bazlı — tek session'da bitmez)
Öncelik: High
Tahmini efor: 1 sprint
Kaynak: v6.1 doküman — bölüm 4 (MVP ekran haritası, ekran 9-12). Faz
2'nin ikinci sprint'i; QODR-0060'ın "iki sprint'e bölünme" kararının
devamıdır.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`web/`, küçük bir backend
  eklemesi: `src/Qodrion.Api/`)
- Docs: `C:/PROJECTS/docs/qodrion`

### Bağımlılık

QODR-0060-0064 (Sprint 9 — Foundation, layout, auth guard, TanStack
Query altyapısı, Dashboard/Scan/Finding/Risk ekranları) tamamlanmış
olmalıdır. Bu sprintin tüm alt görevleri, Sprint 9'un kurduğu
layout/component/query altyapısını kullanır — yeni bir foundation
kurulumu gerekmez.

### Kapsam (v6.1 bölüm 4, ekran 9-12)

| # | Ekran | Amaç | Rol erişimi |
|---|---|---|---|
| 9 | Report Center | Rapor geçmişi, oluşturma, indirme, retry | İndirme Viewer+; oluşturma Reviewer+ |
| 10 | Remediation Plan / Diff Viewer | Plan oluşturma, approve/reject, dry-run, diff görüntüleme | Onay Approver |
| 11 | Audit Log | Kritik aksiyon geçmişi, filtre | Admin/Approver |
| 12 | Settings | RBAC/kullanıcı yönetimi, retention görünümü, policy view/toggle, Windows Agent durumu | Admin |

### Mimari kararlar / bilinen boşluklar (bu planlamada netleşen)

- **Windows Agent health endpoint'i yok**: Ayrıntı QODR-0053/QODR-0057'de
  not edilmişti — Windows Agent şu an yalnızca RabbitMQ üzerinden
  build talebi/sonucu alışverişi yapıyor, bir "durum/health" sorgusu
  API'de mevcut değil. Settings ekranının bunu göstermesi için küçük
  bir backend eklemesi gerekir (QODR-0069'un kapsamında, detaylar
  orada).
- **Policy Lite RBAC**: `GET /api/policies/active`/`PATCH /api/policies/
  rules/{ruleId}` ikisi de Admin-only — Settings ekranındaki "policy
  view" bu iki endpoint'i kullanır, ek bir backend değişikliği
  gerekmez.
- **Retention "görünümü"**: Backend'de retention job'ları (Report/
  PromptRun/PatchRun) zaten periyodik çalışıyor ama bunların
  yapılandırmasını (180 gün vb.) veya son çalışma zamanını dışa açan
  bir endpoint yok. Bu sprintte retention için yalnızca **statik bir
  bilgi metni** (ör. "Raporlar/PromptRun/PatchRun kayıtları 180 gün
  sonra otomatik silinir") gösterilir — dinamik/yapılandırılabilir
  retention UI'ı kapsam dışı.

### Alt görevler (bağımlılık sırasına göre)

| # | Task ID | Başlık | Bağımlılık | Durum |
|---|---|---|---|---|
| 1 | QODR-0066 | Report Center Ekranı | Sprint 9 (foundation) | completed |
| 2 | QODR-0067 | Remediation Plan / Diff Viewer Ekranı | Sprint 9 (foundation) | completed |
| 3 | QODR-0068 | Audit Log Ekranı | Sprint 9 (foundation) | completed |
| 4 | QODR-0069 | Settings Ekranı (RBAC/retention/policy/Windows Agent durumu + yeni backend endpoint'i) | Sprint 9 (foundation) | completed |

Önerilen çalışma sırası: 4 alt görev birbirinden bağımsızdır (hepsi
yalnızca Sprint 9'un foundation'ına bağımlı) — paralel de
düşünülebilir, ama tek session akışında sıralı ilerlenecek
(0066 → 0067 → 0068 → 0069).

**Sprint 10 durumu: tamamlandı** (4/4 alt görev completed). Bununla
Faz 2'nin Web Console UI kapsamı (Sprint 9 + Sprint 10) tamamen
kapandı.

### Kapsam dışı (bu sprint'te yapılmayacak)

- Dinamik/yapılandırılabilir retention süresi UI'ı (yukarıda
  gerekçelendirildi).
- Windows Agent'ın gerçek zamanlı (canlı) durumu — yalnızca "son
  görülme zamanı" gibi basit bir health-check yeterlidir (aşağıda
  QODR-0069'da detaylandırılır).
- Custom policy pack oluşturma/import (yalnızca mevcut built-in pack'in
  kural enable/disable'ı — backend'in fiilen sunduğu).

### Ortak kabul kriterleri (sprint genelinde)

1. Kullanıcı bir scan sonucundan rapor oluşturup indirebilir; rapor
   geçmişini görebilir; başarısız bir raporu retry edebilir.
2. Uygun bulgulardan bir remediation planı oluşturulup Approver
   tarafından onaylanıp dry-run tetiklenebilir; diff sonucu
   görüntülenebilir.
3. Admin/Approver, audit log'u filtreleyerek inceleyebilir.
4. Admin, kullanıcı/rol yönetimini, policy kural durumunu ve Windows
   Agent'ın bağlı olup olmadığını Settings ekranından görebilir.

### Doğrulama stratejisi

- `npm run build`.
- Yeni backend endpoint'i (Windows Agent health, QODR-0069) için
  `dotnet test`.
- Gerçek Podman stack + (mümkünse) native Windows Agent ile uçtan uca
  manuel tarayıcı doğrulaması (QODR-0057'deki gibi).

### Git izinleri

- Değişiklik: Evet
- Commit: Evet (her alt görev tamamlandığında, kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Not

Bu plan dosyası bir indekstir; her alt görev kendi `QODR-00XX`
dosyasında detaylandırılmıştır (`tasks/backlog/`).
