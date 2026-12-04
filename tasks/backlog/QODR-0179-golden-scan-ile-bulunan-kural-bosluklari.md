# QODR-0179 — golden-scan koşusunda bulunan kural hataları ve boşlukları

**Durum:** backlog · **Kaynak:** `operations/for-qodrion-beklenen-sonuclar.md` §5 (2026-12-04 koşusu) · **Doğrulama aracı:** `tools/golden-scan`

Her madde düzeltilince `golden-scan --check` fark verir; doğruysa `--update` + beklenti dokümanı §5 güncellenir.

## Hatalar (yanlış pozitif / yanlış negatif)
1. **Klasik `.csproj` `xmlns` nedeniyle okunmuyor** → `TargetFrameworkVersion v4.5` (LEGACY-EOL-001) ve `System.ServiceModel` referansı (PATTERN-001) kaçıyor (P10, P16). `LocalName` ile sorgula.
2. **CICD-001/002 yorumdaki anahtar kelimeyle yanlış negatif** (P23 `pr.yml`).
3. **SEC-001 yanlış pozitif:** yorum satırı, `%ENV%` biçimi (P17).
4. **QUAL-005 yanlış pozitif:** Task olmayan `.Result` özelliği (P17) → semantic model/tip kontrolü.
5. **ARCH-005 tek bulgu:** bağımsız ikinci döngü raporlanmıyor (P22).
6. **Partial controller yanlış pozitifi:** `[Authorize]` diğer yarıda (P24).
7. **Bozuk/BOM'lu/yorumlu JSON sessizce atlanıyor** (P24) → `CommentHandling.Skip` + ayrıştırılamayan dosya için uyarı.
8. **Yalnız-Dockerfile repoları reddediliyor**, `Dockerfile.*` taranmıyor (P13, P24).
9. ConfigSecurity `Password/Passphrase/AccountKey` anahtarlarını kapsamıyor (P19).
10. SEC-002: taban sınıf mirası ve minimal API (`MapGet(...)` + `RequireAuthorization`) kapsam dışı (P20).
11. Aynı sır için SEC-001 + CONFIG-003/001 çift bulgu → dedupe (P02, P15, P16, P28).

## Kapsam boşlukları (yeni kural adayları)
Taint tabanlı SQLi/komut/path/SSRF/XXE/deserialization (P18, ≈ QODR-0177), gizlenmiş sırlar ve ek token biçimleri (P19), Central Package Management/kayan sürüm/typosquat/`pull_request_target`/Jenkins-Circle (P23), razor/vb/fs/csx taraması (P24), performans/güvenilirlik (P25), gizlilik/TLS/kripto (P26), build ayarı gizlemeleri (P27), git geçmişi taraması (P29).
