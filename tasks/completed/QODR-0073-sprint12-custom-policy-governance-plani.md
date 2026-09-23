## QODR-0073 — Sprint 12: Custom Policy Governance (Plan / İndeks)

Tür: Feature (çok parçalı)
Öncelik: High
Tahmini efor: ~1 sprint (3 alt görev)
Kaynak: v6.1 bölüm 10 "Policy Lite Sınırı" — Sprint 5'te (`QODR-0036`)
MVP kapsamına alınmayan, "Faz 2+" olarak bırakılan 4 kabiliyet (bkz.
`docs/qodrion/tasks/completed/QODR-0036-sprint5-policy-lite-governance-plani.md`
satır 30-39, 99-103). Bu, **Faz 3**'ün ikinci sprint'idir — Sprint 11
(Gerçek AI Sağlayıcı Entegrasyonu, QODR-0070-0072) tamamen kapandıktan
sonra kullanıcıyla yapılan planlama görüşmesinde seçilen öncelik alanı.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/PolicyLite/`)
- Docs: `C:/PROJECTS/docs/qodrion`

### Mevcut durum (Sprint 5'ten — değişmeyecek kısım)

`PolicyPack`/`PolicyRule` şeması ve `GET /api/policies/active` +
`PATCH /api/policies/rules/{ruleId}` (Admin-only, disable'da `reason`
zorunlu, audit'li) zaten çalışıyor. Tenant başına yalnızca **tek,
built-in bir pack** seed ediliyor (`PolicyPackSeeder`); `ContentYaml`
alanı şemada var ama kullanılmıyor. Web Console'daki Settings → Policy
sekmesi (QODR-0069) bu tek pack'in kural tablosunu gösterip
enable/disable yapıyor — pack seçici/oluşturma/import yok.

**Önemli, önceden var olan bir boşluk**: `PolicyEndpoints.
GetActivePackAsync`, aktif pack'i **hiçbir TenantId filtresi olmadan**
sorguluyor (`Where(p => p.IsActive)` — tüm tenant'lar arasında tek bir
"aktif" pack varsayıyor). Bu sprintte "çoklu pack" kavramı
eklendiğinde bu artık gizlenemeyecek bir varsayım haline geliyor;
QODR-0074 bunu TenantId'ye göre filtreleyerek düzeltir.

### v6.1 bölüm 10 — bu sprintte ele alınan 4 kabiliyet

| Kabiliyet | Sprint 5 MVP kararı | Bu sprintte |
|---|---|---|
| Kuruma özel pack varyantları | Yok | QODR-0074 — tenant başına çoklu pack, birini aktive etme |
| Custom YAML editor | Yok | QODR-0074 — YAML import + schema/parse validasyonu |
| Policy import/export | Yok | QODR-0074 — YAML import + export (round-trip) |
| Policy diff + approval workflow | Yok | QODR-0075 — öner/onayla/reddet akışı |
| Rol bazlı policy approval | Yok (Admin-only toggle) | QODR-0075 — Reviewer önerir, Approver/Admin onaylar |

**Bu sprintin kapsamına alınmayan bir kabiliyet**: "Custom gate
threshold editor" — bu, `PolicyLite` modülünü değil `Risk` modülünü
ilgilendiriyor (risk skoru gate eşikleri farklı bir yerde tanımlı);
ayrı bir görev olarak bırakılır (bkz. Kapsam dışı).

### Alt görevler

| # | Task ID | Başlık | Bağımlılık | Durum |
|---|---|---|---|---|
| 1 | QODR-0074 | Çoklu Custom Policy Pack + YAML İçe/Dışa Aktarma | Sprint 5 (Policy Lite) | completed |
| 2 | QODR-0075 | Policy Governance Onay Akışı (Rol Bazlı Approval) | QODR-0074 | completed |
| 3 | QODR-0076 | Web Console — Policy Yönetimi Ekranı Genişletmesi | QODR-0074, QODR-0075 | completed |

Önerilen çalışma sırası: sıralı (0074 → 0075 → 0076) — 0075, 0074'ün
kurduğu çoklu-pack/aktivasyon mekanizmasını "öner/onayla" akışının
arkasına alır; 0076, ikisinin de web arayüzüdür.

### Kapsam dışı (bu sprintte yapılmayacak)

- Custom gate threshold editor (Risk modülü, ayrı bir görev).
- Cross-tenant policy pack registry/marketplace (pack'lerin
  tenant'lar arası paylaşımı/versiyonlanması) — yalnızca tenant-içi
  çoklu pack bu sprintin kapsamında.
- Çoklu onaylayıcı (2-of-3 approval), bildirim/email entegrasyonu,
  onay zaman aşımı/otomatik red — QODR-0075'in onay akışı tek-onaylı,
  senkron kalır.
- `PolicyPack.ContentYaml`'ın canlı bir "diff" görünümü (yalnızca
  ham YAML saklanır/dışa aktarılır; görsel diff QODR-0076'nın
  kapsamı dışında, ileride ayrı bir iyileştirme olabilir).

### Doğrulama stratejisi (sprint genelinde)

- `dotnet test` — mevcut `PolicyEndpointsTests`/`PolicyPackTests`/
  `ScanResultConsumerPolicyFilteringTests` regresyonsuz geçmeli; yeni
  YAML import/export, çoklu pack ve onay akışı için yeni testler
  eklenir.
- Gerçek Podman stack üzerinde `podman compose build/up api` ile
  temiz başlama + gerçek bir YAML pack import/export/activate akışı
  manuel doğrulanır.
- QODR-0076 için gerçek tarayıcıda Admin/Reviewer/Approver rolleriyle
  uçtan uca doğrulama (önceki Web Console görevleriyle tutarlı desen).

### Git izinleri

- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Not

Bu plan dosyası bir indekstir; her alt görev kendi `QODR-00XX`
dosyasında detaylandırılmıştır (`tasks/backlog/`).
