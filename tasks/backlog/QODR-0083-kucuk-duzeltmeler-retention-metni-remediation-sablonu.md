## QODR-0083 — Küçük Düzeltmeler: Retention Metni + 4. Remediation Şablonu

Tür: Bugfix/Feature (küçük, bağımsız iki kalem)
Öncelik: Low
Tahmini efor: 0.25 gün
Parent: QODR-0080 (Sprint 14 planı)
Bağımlılık: Sprint 7 (Remediation Lite), Sprint 10 (Settings ekranı)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`web/components/settings/retention-tab.tsx`, `src/Qodrion.Api/Remediation/`, `src/Qodrion.Worker/Remediation/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
İki küçük, birbirinden bağımsız, tek başına ayrı bir görev açmaya
değmeyecek kadar dar kalem — bu görevde birlikte ele alınıyor
(QODR-0040'ın "konsolidasyon kontrolü" deseniyle tutarlı).

### Kalem 1 — Retention metni düzeltmesi (bug)

Mevcut durum: `web/components/settings/retention-tab.tsx`, `PromptRun`
(AI prompt kayıtları) için retention süresini **"180 gün"** olarak
gösteriyor. Gerçek değer, `Ai/PromptRunRetentionJob.cs`'te
`TimeSpan.FromDays(90)` — yani **90 gün**. `Report`/`PatchRun`
retention'ları (`ReportRetentionJob`/`PatchRunRetentionJob`) gerçekten
180 gün, bu doğru gösteriliyor; yalnızca `PromptRun` satırı yanlış.

Kapsam: `retention-tab.tsx`'teki metni `PromptRunRetentionJob`'un
gerçek değeriyle (90 gün) eşleşecek şekilde düzeltmek. Kod tarafında
hiçbir değişiklik yok — yalnızca UI metni.

### Kalem 2 — 4. Remediation şablonu: `QD-DOCKER-SEC-002`

Mevcut durum: `RemediationRuleCatalog`/`PatchTemplateRegistry`
yalnızca 3 kural→şablon eşlemesi destekliyor (`QD-DOTNET-SEC-001`→
`SecretPlaceholder`, `QD-DOCKER-SEC-001`→`DockerfileUser`,
`QD-DOTNET-TEST-002`→`TestSkeleton` — Sprint 7'nin bilinçli "Lite"
kapsam daraltması, bir hata değil). `QD-DOCKER-SEC-002`
(Dockerfile'da HEALTHCHECK direktifi eksikliği), yapısal olarak
mevcut `QD-DOCKER-SEC-001` şablonuna (`ApplyDockerfileUser` — son
`FROM` stage'inden sonra bir direktif ekliyor) çok benzer; bir
`ApplyDockerfileHealthcheck` şablonu eklemek düşük riskli ve mevcut
Remediation Plan/Diff Viewer akışından **hiçbir frontend değişikliği
gerekmeden** geçer.

Kapsam: `RemediationRuleCatalog`'a `QD-DOCKER-SEC-002`→
`DockerfileHealthcheck` eşlemesi, `Worker/Remediation/
PatchTemplateRegistry`'ye karşılık gelen `ApplyDockerfileHealthcheck`
şablonu (son `FROM` stage'inden sonra bir `HEALTHCHECK` direktifi
ekler — tam sözdizimi implementasyon sırasında Dockerfile
best-practice'lerine göre belirlenir, ör. basit bir `CMD`/`curl`
kontrolü).

Kapsam dışı:
- Başka herhangi bir yeni remediation şablonu (bu görev yalnızca
  `QD-DOCKER-SEC-002`'yi ekler).
- Retention sürelerinin kendisinin yapılandırılabilir hale getirilmesi
  (yalnızca UI metni düzeltiliyor, mekanizma değişmiyor).

Kabul kriterleri:
1. Settings → Retention sekmesi, `PromptRun` için doğru süreyi (90 gün)
   gösterir.
2. `QD-DOCKER-SEC-002` bulgusu için bir `RemediationPlan` oluşturulup
   dry-run tetiklenebilir; üretilen diff, Dockerfile'a doğru bir
   `HEALTHCHECK` direktifi ekler (mevcut `QD-DOCKER-SEC-001` akışıyla
   birebir aynı UI/API akışından geçer, regresyonsuz).

Doğrulama:
- `dotnet test` — `RemediationRuleCatalogTests`/`PatchTemplateRegistryTests`'e
  (veya en yakın karşılığına) yeni bir senaryo; mevcut testler
  regresyonsuz geçer.
- `podman compose build web` — 0 hata (metin değişikliği için).
- Gerçek Podman stack: `QD-DOCKER-SEC-002` bulgusu için gerçek bir
  remediation plan + dry-run akışı çalıştırılıp üretilen diff'in
  doğru olduğu doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
