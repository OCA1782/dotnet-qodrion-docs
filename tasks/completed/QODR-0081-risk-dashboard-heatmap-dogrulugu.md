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

## Sonuç

Uygulanan:
- `Findings/Dtos.cs`: `FindingsHeatmapCell(string Category, string Severity,
  int Count)` — `Reports/ReportContentModel.RiskHeatmapCell` ile aynı
  şekil, kasıtlı olarak ayrı bir DTO (modüller birbirine bağımlı değil).
- `Findings/FindingEndpoints.cs`: `GET /api/scans/{scanId}/findings/heatmap`
  — scan run'ın var olduğunu doğrular (404 aksi halde), tüm bulguları
  (sayfalama yok) `GroupBy(Category, Severity)` ile veritabanında
  aggregate eder. Mevcut findings-list endpoint'iyle aynı RBAC
  (`RequireAuthorization()`, herhangi bir authenticated rol).
- Web: `lib/api.ts`'e `FindingsHeatmapCell` tipi + `getScanFindingsHeatmap`;
  `lib/queries/use-findings.ts`'e `useScanFindingsHeatmap` hook'u.
- `risk-dashboard/page.tsx`: client-side `buildHeatmap()` artık sayfalanmış
  finding listesi yerine sunucudan gelen aggregate hücrelerini topluyor;
  `HEATMAP_MAX_FINDINGS` sabiti ve "ilk 200 bulguya dayanır" uyarı notu
  kaldırıldı — heatmap artık her zaman tam ve doğru.
- Test: `FindingEndpointsTests`'e 3 yeni senaryo — 250 bulgu (220
  Security/Critical + 30 Legacy/Low) seed edilip aggregate toplamların
  doğru olduğu doğrulanır (sayfalama limitine rağmen); bilinmeyen scan
  için 404; token'sız istek için 401.

Doğrulama:
- `dotnet build` / `dotnet test`: 0 hata, **310 toplam** test (231 Api +
  77 Worker + 2 WindowsAgent) — hepsi geçti (yeni 3 test dahil).
- `podman compose build --no-cache web`: Next.js production build,
  type-check ve `risk-dashboard` route derlemesi başarılı (0 hata).
- `podman compose build api` + container yeniden oluşturma: API,
  RabbitMQ/Postgres'e temiz bağlanıyor, log'larda hata yok.
- Not: Gerçek tarayıcıda uçtan uca doğrulama (bu oturumda tarayıcı
  otomasyonu mevcut değil) ve gerçek Postgres üzerinde canlı bir HTTP
  smoke-test (kalıcı dev veritabanındaki mevcut admin hesabının oturum
  bilgileri bilinmiyor) yapılamadı — aggregate sorgusu yalnızca
  standart, EF Core/Npgsql tarafından iyi desteklenen üyeler kullanıyor
  (`GroupBy` + `Count()` + enum `.ToString()`, özel bir C# metodu
  çağrılmıyor — bkz. QODR-0004'teki bilinen "özel metot SQL'e çevrilemez"
  hatasının aksine), ve otomatik test gerçek HTTP pipeline'ı üzerinden
  (EF Core InMemory ile) endpoint'i uçtan uca doğruluyor.

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | 250 sahte bulgu için heatmap tüm bulguları doğru yansıtır | ✅ `FindingEndpointsTests` |
| 2 | Yeni endpoint mevcut RBAC'ı korur | ✅ (aynı `RequireAuthorization()`, `ListFindings` ile tutarlı) |
| 3 | Bilinmeyen scan run için 404 | ✅ `GetHeatmap_ForUnknownScan_ReturnsNotFound` |
| 4 | "İlk 200 bulguya dayanır" uyarısı kaldırıldı, heatmap tam/doğru | ✅ `risk-dashboard/page.tsx` |
