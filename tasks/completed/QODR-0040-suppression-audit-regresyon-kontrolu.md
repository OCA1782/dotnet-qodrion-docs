## QODR-0040 — Suppression Expiry + Audit Log Regresyon/Konsolidasyon Kontrolü

Tür: Task
Öncelik: Medium
Tahmini efor: 0.25-0.5 gün
Parent: QODR-0036 (Sprint 5 planı)
Bağımlılık: QODR-0038 (Policy view + toggle API)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 18 — Sprint 5 Ana İşler: "... suppression expiry,
audit log."):
Dokümanın Sprint 5 için tekrar saydığı bu iki madde, projede zaten
tamamlanmış durumda (`SuppressionExpiryJob` — QODR-0029, Sprint 3;
`AuditLog` temeli — QODR-0010, Sprint 1). Bu görev, bunları yeniden
inşa etmek yerine (a) hâlâ hatasız çalıştıklarını doğrulamak ve (b) bu
sprintte eklenen yeni `PolicyRuleDisabled`/`PolicyRuleEnabled` audit
event'lerinin mevcut audit altyapısına doğru şekilde oturduğunu
göstermek içindir.

Mevcut durum:
- `SuppressionExpiryJob` ve `AuditLog`/`IAuditLogger` Sprint 1/3'te
  tamamlanıp test edildi; Sprint 5'in yeni policy event'leriyle birlikte
  bir arada çalıştıkları ayrıca doğrulanmadı.

Kapsam:
- Mevcut `SuppressionExpiryJob`/`AuditLog` testlerinin (Sprint 3/1)
  hâlâ geçtiğini teyit etmek (`dotnet test` ile, kod değişikliği
  gerekmiyorsa).
- Yeni bir entegrasyon testi: `GET /api/audit-logs?action=PolicyRuleDisabled`
  (veya `action=PolicyRuleEnabled`) filtresinin QODR-0038'de yazılan
  event'leri doğru döndürdüğünü doğrulamak (audit log'un yeni event
  tiplerini de sorunsuz desteklediğini kanıtlamak — `AuditEndpoints`
  kodunda `action` parametresi zaten generic olduğu için değişiklik
  gerekmeyebilir, yalnızca doğrulama).
- Bu görevin sonuç dokümanında, dokümanın Sprint 5 Ana İşler listesiyle
  proje durumu arasındaki eşleşme açıkça özetlenir (şeffaflık için).

Kapsam dışı:
- Yeni bir suppression/audit özelliği eklemek — bu görev yalnızca
  doğrulama/konsolidasyondur.

Kabul kriterleri:
1. `dotnet test` (tüm solution) — mevcut `SuppressionExpiryJob`/`AuditLog`
   testlerinin tamamı hâlâ geçiyor.
2. Yeni bir test, `PolicyRuleDisabled`/`PolicyRuleEnabled` event'lerinin
   `GET /api/audit-logs` ile filtrelenip görüntülenebildiğini kanıtlıyor.
3. Sonuç dokümanı, "Sprint 5 Ana İşler" ile mevcut kod arasındaki
   eşleşmeyi (hangisi yeni, hangisi zaten vardı) açıkça özetliyor.

Doğrulama:
- `dotnet test` — tüm solution + yeni audit filtreleme testi.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç (2026-09-14)

Durum: VERIFIED

Yapılanlar:
- Mevcut `SuppressionExpiryJob` testleri (`FindingLifecycleTests.cs`,
  QODR-0029) ve `AuditLog` testleri (`AuditLogTests.cs`,
  `AuditLogAppendOnlyTests.cs`, QODR-0010) — `dotnet test` ile teyit
  edildi, hepsi hâlâ geçiyor (kod değişikliği gerekmedi).
- Yeni test: `AuditLogPolicyConsolidationTests.cs` —
  `PolicyRuleDisabled`/`PolicyRuleEnabled` event'lerinin (QODR-0038'de
  zaten action-bazlı filtreyle test edilmişti) bu kez **heterojen**
  event tipleriyle (`UserCreated` dahil) bir arada, genel
  `GET /api/audit-logs` listesinde doğru sırayla ve birbirini
  bozmadan göründüğünü kanıtlıyor. `AuditEndpoints`/`IAuditLogger`
  kodunda hiçbir değişiklik gerekmedi — generic `action`/`entityType`
  tasarımı yeni event tiplerini sorunsuz destekliyor.

### Sprint 5 Ana İşler ↔ Kod durumu eşleşmesi (şeffaflık için)

| Ana İşler maddesi (v6.1 bölüm 18) | Durum | Kaynak |
|---|---|---|
| Built-in policy view | ✅ Bu sprintte yeni | QODR-0037/0038 |
| Limited rule toggle | ✅ Bu sprintte yeni | QODR-0038/0039 |
| Suppression expiry | ♻️ Zaten tamamlanmıştı, bu sprintte yalnızca regresyon doğrulandı | QODR-0029 (Sprint 3) |
| Audit log | ♻️ Zaten tamamlanmıştı, bu sprintte yeni event tipleriyle konsolide edildi | QODR-0010 (Sprint 1) |

Kabul kriterleri:

| Kriter | Durum | Kanıt |
|---|---|---|
| Mevcut SuppressionExpiryJob/AuditLog testleri hâlâ geçiyor | ✅ | `dotnet test --filter "SuppressionExpiryJob\|AuditLog"` → 10/10 |
| Yeni test, policy event'lerinin audit log'da görüntülendiğini kanıtlıyor | ✅ | `AuditLogPolicyConsolidationTests.AuditLog_ListsPolicyEventsAlongsideOtherEventTypes_WithoutInterference` |
| Sonuç dokümanı Ana İşler ↔ kod eşleşmesini özetliyor | ✅ | Yukarıdaki tablo |

Test durumu: Api.Tests 97 → 98 (+1), Worker.Tests 53 (değişmedi). Toplam 151
test, tümü geçti (`dotnet test` — Passed: 151, Failed: 0).

Doğrulama detayı:
- `dotnet test` → 151/151 geçti.
- Canlı Podman stack: `podman compose build/up api` — temiz derlendi ve
  başladı (bu görevde production kodu değişmedi, yalnızca test eklendi;
  yine de sprint kapanışı için doğrulandı).

Değişen dosyalar (code repo):
- `tests/Qodrion.Api.Tests/AuditLogPolicyConsolidationTests.cs` (yeni)

Sonraki görev: Sprint 5 kapanışı (QODR-0036'nın sonuç bölümü) — Sprint 5'in
4 alt görevinin tamamı (QODR-0037..0040) tamamlandı.
