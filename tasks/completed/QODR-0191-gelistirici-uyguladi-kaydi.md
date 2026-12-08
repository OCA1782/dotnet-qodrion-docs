# QODR-0191 — "Geliştirici uyguladı" kaydı (commit/push geliştiriciye ait, değişiklikler loglanır)

Durum: **uygulandı ve doğrulandı** (2026-12-08). Kaynak: kullanıcı kararı — bulguları çözme talebi var; commit ve push kodu geliştirene aittir, yapılan değişiklikler loglansın.

## Tasarım kararı
Araç hiçbir yerde commit/push yapmaz (dry-run yalnızca diff + önerilen dal adı üretir; geri alma manuel). Bu görev bu ilkeyi **değiştirmez**; geliştiricinin kendi deposunda yaptığı uygulamayı kayıt altına alır.
Bulguyu `Fixed` yapan şey bu bildirim **değildir**; sonraki tarama doğrular (bildirime bakıp "çözüldü" demek yanlış güven verirdi).

## Değişiklik
- `RemediationPlan` yeni alanlar (nullable): `AppliedByUserId`, `AppliedAtUtc`, `AppliedCommitRef`(200), `AppliedBranch`(200), `AppliedNote`(1000). Migration `20261208103855_AddRemediationApplied` (API açılışında uygulanır).
- `POST /api/remediation-plans/{id}/mark-applied` (Admin/Reviewer): plan **Approved** olmalı (aksi 409), commit referansı zorunlu (boş 400), plan başına **tek** bildirim (ikincisi 409). Audit olayı **`RemediationAppliedByDeveloper`** (commit, dal, not, bulgu sayısı; kim/ne zaman). Plan yanıtı artık bu alanları da döndürür.
- Arayüz (`remediation-plans/[id]`): onaylı planda "Uygulandığını Bildir" formu (commit/PR, dal, not); bildirim sonrası "Geliştirici uyguladı" kartı (referans, dal, not, zaman) ve "doğrulamayı yeniden tarama yapar" notu.
- Mevcut audit kapsamı (değişmedi): plan oluşturma, onay/ret, dry-run, geri alma rehberi, bulgu durum/atama değişikliği, AI sağlayıcı ayarı.

## Doğrulama
Backend `RemediationPlanEndpointsTests` (2 yeni test: onay öncesi 409, boş commit 400, başarılı kayıt + GET'te kalıcılık + ikinci bildirim 409 + audit kaydı; Approver 403) — hedefli backend koşusu 30/30. Web: `remediation-applied.test.tsx` (4 test); tsc/eslint temiz.
**Koşulmadı:** tam backend paketi, tarayıcıda görsel doğrulama, E2E.
**Açık:** tarama sayfasından "Bulguları çöz" adımına giden kart; plan sayfasında iş akışı şeridi; yeniden taramada bulguların `Fixed` olarak doğrulandığının plana yansıması.
