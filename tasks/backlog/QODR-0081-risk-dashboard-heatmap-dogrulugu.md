## QODR-0081 — Risk Dashboard Heatmap Doğruluğu (Gerçek Aggregate Endpoint)

Tür: Bugfix
Öncelik: Medium
Tahmini efor: 0.5 gün
Parent: QODR-0080 (Sprint 14 planı)
Bağımlılık: Sprint 9 (QODR-0064 — Risk Dashboard'ın ilk hâli)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Findings/`, `web/app/(app)/scans/[scanId]/risk-dashboard/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep:
QODR-0064'ün kendi notu: Risk Dashboard'daki Kategori × Severity
heatmap, `GET /api/scans/{scanId}/findings?take=200` ile çekilen
**sayfalanmış** bir listeden client-side hesaplanıyor. 200'den fazla
bulgusu olan bir scan için heatmap eksik/yanlış kalıyor — kullanıcıya
bir uyarı notu gösteriliyor ("ilk 200 bulguya dayanır") ama veri hâlâ
yanlış. Bu görev, gerçek bir sunucu-taraflı aggregate endpoint'i
ekleyerek bunu düzeltiyor.

Mevcut durum:
- `FindingEndpoints.cs`'teki `GET /api/scans/{scanId}/findings`,
  `Take(Math.Clamp(take, 1, 200))` ile sınırlı — bu limit, sayfalama
  amacıyla bilinçli ve doğru (liste görünümü için); heatmap'in bu
  aynı endpoint'i kötüye kullanması sorunun kaynağı.
- `web/app/(app)/scans/[scanId]/risk-dashboard/page.tsx`'teki
  `buildHeatmap()` fonksiyonu, çekilen (sayfalanmış) finding
  listesinden `Category`/`Severity` kırılımını client-side sayıyor.

Kapsam:
- **`GET /api/scans/{scanId}/findings/heatmap`** (yeni endpoint,
  mevcut findings-list endpoint'iyle aynı RBAC — herhangi bir
  authenticated rol): scan run'ın **tüm** bulgularını (sayfalama
  yok) `GROUP BY Category, Severity` ile veritabanında aggregate eder,
  `{ category, severity, count }[]` döner (mevcut `RiskHeatmapCell`
  şekliyle tutarlı — `Reports/ReportContentModel.cs`'teki
  `RiskHeatmapCell`'in aynısı, farklı bir DTO olarak tekrar tanımlanır
  çünkü `Reports` ve `Findings` modülleri birbirine bağımlı değil).
- **Frontend**: `risk-dashboard/page.tsx`, client-side `buildHeatmap()`
  hesaplamasını kaldırıp yeni endpoint'i çağırır; `HEATMAP_MAX_FINDINGS`
  sabiti ve "ilk 200 bulguya dayanır" uyarı notu kaldırılır (artık
  gerçek, tam bir aggregate olduğu için gerekmiyor).

Kapsam dışı:
- Heatmap'in kendisinin görsel/etkileşimli olarak genişletilmesi
  (ör. bir hücreye tıklayınca o kategori/severity'deki bulguların
  listesine gitme) — mevcut statik tablo görünümü korunur.
- Findings list endpoint'inin (`GET /api/scans/{scanId}/findings`)
  kendisinde herhangi bir değişiklik.

Kabul kriterleri:
1. 200'den fazla bulgusu olan bir scan run için heatmap, **tüm**
   bulguları doğru şekilde yansıtır (yeni bir testle: 250 sahte bulgu
   seed edilip toplamların doğru olduğu doğrulanır).
2. Yeni endpoint, mevcut RBAC'ı korur (authenticated herhangi bir rol
   erişebilir, mevcut findings-list ile tutarlı).
3. Bilinmeyen bir scan run için `404` döner.
4. Web Console'daki "ilk 200 bulguya dayanır" uyarısı kaldırılır;
   heatmap artık her zaman tam ve doğru.

Doğrulama:
- `dotnet test` — yeni `FindingEndpointsTests` senaryosu (250 bulgu
  seed edilip aggregate'in doğru olduğu doğrulanır); mevcut testler
  regresyonsuz geçer.
- `podman compose build web` — 0 hata.
- Gerçek tarayıcıda (Claude in Chrome): 200+ bulgulu bir scan run için
  Risk Dashboard'ın artık doğru, tam bir heatmap gösterdiği doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
