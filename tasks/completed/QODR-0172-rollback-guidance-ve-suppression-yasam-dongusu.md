# QODR-0172 — RollbackGuidanceShown audit + Suppression temizliği/ön bildirimi

Durum: **tamamlandı** (2026-12-04; Docker'da backend ve web tam takımıyla doğrulandı; GitHub CI push sonrası doğrulanmalı). Kaynak: `architecture/qodr-0166-v61-izlenebilirlik-matrisi.md`, `architecture/qodr-0155-v6-1-uyum-denetimi.md`

## Karar ve kapsam
| v6.1 maddesi | Uygulama |
|---|---|
| Rollback: auto-revert YOK, manuel dönüş | `POST /api/patch-runs/{id}/rollback-guidance` (tenant sahipliği; yalnız `DryRunSucceeded` + diff varsa, aksi 409). Sabit rehber (`RollbackGuidance.For`): `git apply -R`, yerel branch silme, `git revert`; `AutoRevert=false`. |
| `RollbackGuidanceShown` audit | Rehber gösterildiğinde endpoint audit olayı yazar (metadata: RemediationPlanId). UI "Geri alma rehberini göster" düğmesiyle çağırır (remediation plan sayfası). |
| `SuppressionExpiring` ön bildirimi | `SuppressionExpiryJob.RunOnceAsync`: bitişine `Governance:SuppressionExpiringNoticeDays` (varsayılan 7) kalan kayıtlar için **bir kez** olay (NotifySentAt işaretlenir). |
| Süresi dolanlar | Bulgu `Reopened` (önceki davranış korundu; zaman `TimeProvider` ile enjekte). |
| Suppression temizliği | `Retention:SuppressionDaysAfterExpiry` (varsayılan **365**, v6.1 "Expiry + 365 gün"): bitişinden bu kadar gün geçen Suppression KAYITLARI silinir; bulgu ve audit silinmez. |
| Yapılandırma doğrulaması | `StartupConfigValidator`: `Governance:SuppressionMaxDays`, `Governance:SuppressionExpiringNoticeDays`, `Retention:SuppressionDaysAfterExpiry` pozitif olmalı. |

## Not: QODR-0174 ile örtüşme
`GovernanceOptions` (`SuppressionMaxDays` = 90, `ValidateExpiry`) bu çalışmada geldi ve `FindingEndpoints`'te kullanılıyor — **QODR-0174'ün (AcceptedRisk azami süre) çekirdeği**. 0174'ün kabul ölçütleri ayrıca denetlenmeli; görev kapatılmadı.

## Değişen yüzeyler
`Findings/GovernanceOptions.cs`, `Findings/SuppressionExpiryJob.cs`, `Findings/FindingEndpoints.cs`, `Remediation/RollbackGuidance.cs`, `Remediation/PatchRunEndpoints.cs`, `Data/RetentionOptions.cs`, `Config/StartupConfigValidator.cs`, `Program.cs`; web: `remediation-plans/[id]/page.tsx`, `lib/api.ts`, `lib/queries/use-remediation.ts`; **OpenAPI anlık görüntüsü + TS tipleri** (+53/+43 satır, yalnız ekleme).

## Testler ve doğrulama (2026-12-04, Docker)
- Api: `SuppressionLifecycleTests` (10 test) + mevcut takım. **Backend toplam 728 test, 0 hata** (Api 548, Worker 172, WindowsAgent 8); satır kapsamı Api %93,9 · Worker %92,6 · WindowsAgent %82,5.
- Web: `rollback-guidance.test.tsx` (2 test); **web 418/418**, satır %94,08, dal %83,31; lint + typecheck temiz.
- **Doğrulamada bulunan hata:** OpenAPI anlık görüntüsü yeni ucu içermiyordu → `OpenApiDocument_MatchesTheCommittedSnapshot` kırıktı (CI'da da kırılırdı). `QODRION_UPDATE_OPENAPI=1` + `npm run gen:api` ile güncellendi, takım yeşil.
- Çalıştırma: backend Docker (`mcr.microsoft.com/dotnet/sdk:10.0`, ağ `qtest`, `qrabbit`+`qpg`); repo salt okunur bağlanıp konteyner içine kopyalanır (host `obj/bin` kirlenmez) — kopyada `web/lib/generated/openapi.json` bulunmalı, yoksa OpenAPI testi "yok" diye düşer. E2E (Playwright) bu görevde koşulmadı.
