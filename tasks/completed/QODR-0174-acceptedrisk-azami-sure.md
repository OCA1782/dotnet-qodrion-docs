# QODR-0174 — AcceptedRisk azami süre

Durum: **tamamlandı** (2026-12-04; Docker'da backend + host'ta web doğrulaması; GitHub CI push sonrası doğrulanmalı). Kaynak: `architecture/qodr-0166-v61-izlenebilirlik-matrisi.md`, `architecture/qodr-0155-v6-1-uyum-denetimi.md`

## Sorun
AcceptedRisk için süre isteniyor ama üst sınır uygulanmıyor (geçmiş tarih ya da 10 yıl sonrası kabul ediliyordu).

## Uygulama
`GovernanceOptions` (`Governance:SuppressionMaxDays`, varsayılan **90**, v6.1 "Max 90 gün") + `ValidateExpiry(expiresAt, nowUtc, kind)`; `PATCH /api/findings/{id}/status` hem `AcceptedRisk` hem `Suppressed` için kullanır: süre zorunlu → gelecekte olmalı ("expiresAt must be in the future.") → en fazla N gün ("Accepted risk cannot exceed N days." / "Suppression cannot exceed N days."), aksi 400 ve **hiçbir kayıt/audit yazılmaz**. Açılışta N>0 doğrulanır (`StartupConfigValidator`). Süre dolunca otomatik `Reopened`: `SuppressionExpiryJob` (QODR-0172; AcceptedRisk de Suppression kaydı üretir).

## Karar: tenant ayarı yerine global yapılandırma
Önerilen çözümde "tenant ayarı `AcceptedRiskMaxDays`" geçiyordu. Uygulama **uygulama yapılandırmasında tek değer** (`Governance:SuppressionMaxDays`) kullanır ve Suppression ile AcceptedRisk için ortaktır; tenant başına ayar gerekmedi (v6.1 sabit 90 gün tanımlar, tenant özelleştirmesi yok). Tenant bazlı sınır istenirse yeni görev.

## Kabul ölçütü denetimi
| Ölçüt | Sonuç | Kanıt |
|---|---|---|
| Sınır testleri (zaman) | ✅ | `ValidateExpiry_*` birim testleri (şimdi/+1 sn/+90 gün dahil/+90 gün+1 sn/−1 gün/10 yıl/yapılandırılmış 30 gün; saat parametre olarak enjekte) + **bu görevde eklenen** HTTP testleri: `AcceptedRisk_WithPastOrTooLongExpiry_…` (−1, 91, 3650 gün → 400, mesaj, bulgu durumu değişmez, Suppression/audit yok) ve `AcceptedRisk_WithinNinetyDays_IsAccepted_AndAuditRecordsTheExpiry` (89 gün → 200) |
| UI mesajı | ✅ | Diyalog "Expires At (en fazla 90 gün)" ipucu + tarih girişi `min/max`; sunucu 400 mesajı formda gösterilir ve form açık kalır — **eklenen** web testi `QODR-0174: hints the 90-day maximum…`. Not: UI'daki 90 sabit; `Governance:SuppressionMaxDays` değiştirilirse ipucu/`max` da güncellenmeli (sunucu mesajı her durumda doğru sınırı söyler). |
| Audit | ✅ (**bu görevde tamamlandı**) | `FindingStatusChanged` metadata'sına `ExpiresAt` eklendi (daha önce yalnız From/To/Reason); testle doğrulanır |
| Otomatik Reopened | ✅ | `SuppressionLifecycleTests` (AcceptedRisk süresi dolunca Reopened, dolmamışsa dokunmaz) |

## Doğrulama (2026-12-04)
Backend (Docker, SDK 10): **732 test, 0 hata** (Api 552 [+4: 3 tekrar + 1 yeni], Worker 172, WindowsAgent 8); satır kapsamı Api %93,9. Web: `finding-detail-dialog.test.tsx` 13/13 (+1), lint + typecheck temiz; web tam takım bu görevde yeniden koşulmadı (yalnız test eklendi; son tam koşu QODR-0172'de 418/418). OpenAPI değişmedi (sözleşme aynı). E2E koşulmadı.
