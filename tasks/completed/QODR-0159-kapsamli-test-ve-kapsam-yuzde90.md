# QODR-0159 — Kapsamlı test, birim test yazımı ve ≥%90 kod kapsamı

Durum: kod tamamlandı (QODR-0160 ile aynı çalışma ağacında commit'lendi).

## Kapsam
Uygulamanın çok yönlü test edilmesi, eksik birim testlerin yazılması, kod kapsamının ≥%90'a çıkarılması.

## Yapılanlar
- **Kapsam ölçümü:** `tests/coverlet.runsettings` — yalnızca `GeneratedCodeAttribute` ve `**/Migrations/**` hariç. `CompilerGenerated` bilerek hariç TUTULMAZ (async gövdeleri ve endpoint lambda'larını gizlerdi; ilk %96 ölçümü bu yüzden reddedildi, dürüst başlangıç %79,4).
- **Backend:** RabbitMQ'ya bağlı Worker/Agent/Api servisleri için GERÇEK broker'a karşı entegrasyon testleri (`QODRION_TEST_RABBITMQ_HOST`, yoksa atlanır); GERÇEK PostgreSQL migration testi (`QODRION_TEST_POSTGRES`); arka plan job döngü testleri; GitCloneExecutor/OSV istemci testleri; çapraz-tenant ve eksik-tenant-claim regresyonları. Ortak destek: `tests/Shared/`.
- **Web:** Vitest 4 + React Testing Library + jsdom; fetch-seviyesi API yönlendirici (`installApi`), fixture'lar, hook/bileşen/sayfa testleri, rol varyantlı etkileşim "smoke" gezgini. Eşikler `web/vitest.config.mts`'te.
- **CI:** dotnet işine rabbitmq + postgres service'leri, `-m:1` sıralı test, kapsam kapısı (satır ≥%90); web işine lint + kapsam eşiği + build.
- **Canlı E2E:** izole compose yığınında 70 kontrol (kurulum, RBAC, tarama, gate, break-glass, 3 rapor formatı, remediation dry-run, AI stub, policy, tenant izolasyonu, audit).

## Testlerin bulduğu ve düzeltilen gerçek hatalar
1. **Çapraz-tenant açık:** policy change-request approve/reject'te tenant kontrolü yoktu (`PolicyEndpoints.cs`).
2. **API şemayı hiç migrate etmiyordu** — temiz kurulumda her istek "Users tablosu yok" veriyordu (`Database:MigrateOnStartup`, varsayılan açık).
3. Boş gövdeli remediation planı isteği 400 yerine 500 veriyordu.
4. Web: rapor/analyzer API'si hata döndürünce `TypeError` ile çökme.
5. Retention job'ları normal kapanışta hata logluyordu.
6. `npm ci`: `jest-dom@8` ↔ `vitest@4` uyumsuzluğu (6.x'e sabitlendi).

## Sonuç (bu görev sonunda)
Backend 575 test, satır %92,9; Web 385 test, satır %91,9; canlı E2E 70/70.
