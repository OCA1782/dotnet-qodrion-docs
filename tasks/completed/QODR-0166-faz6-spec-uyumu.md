# QODR-0166 — Faz 6: v6.1 spec uyumu

Durum: **tamamlandı** (2026-12-04) — "izlenebilirlik + kodlanabilen sapmalar + kalan sapmaların görevleştirilmesi" kapsamı. Kalan büyük sapmalar QODR-0167..0178 olarak `tasks/backlog/`'ta.
Plan: `architecture/qodr-0160-onleme-onerileri-ve-uygulama-plani.md` (Faz 6). Matris: `architecture/qodr-0166-v61-izlenebilirlik-matrisi.md`.

## Yapılanlar
| Madde | Çözüm |
|---|---|
| **Tarih duyarlı lifecycle registry** (v6.1 Ek B) | `DotNetLifecycleRegistry`: her .NET ana sürümü için destek bitiş tarihi; sınıflandırma şimdiki tarihe göre (`TimeProvider`). **Gerçek hata düzeltildi:** .NET 8/9 (10 Kasım 2026'da bitti) hâlâ "yakında EOL (Medium)" üretiyordu; artık EOL-001 (Critical). Yeni .NET çıkınca yalnız tabloya satır eklenir. |
| **Retention yapılandırılabilir** (v6.1 §13) | `RetentionOptions` (`Retention:{ReportDays,PatchRunDays,PromptRunDays,RawAnalyzerOutputDays,ScanArtifactDays}`), 4 job; varsayılanlar v6.1 değerleri; açılışta pozitiflik doğrulaması. |
| **Audit append-only DB seviyesinde** (v6.1 §13) | `AuditLogAppendOnlyTrigger` migration'ı: `UPDATE`/`DELETE` trigger ile reddedilir (SQLSTATE 23001); ham SQL ile bile değiştirilemez (gerçek PG testi). |
| İzlenebilirlik matrisi | v6.1 gereksinimi ↔ durum ↔ kanıt ↔ görev. |
| Kalan sapmaların görevleştirilmesi | QODR-0167..0178: sorun, önerilen çözüm, kabul ölçütleri. |
| PR şablonu + CODEOWNERS | `.github/pull_request_template.md` (endpoint yetki/tenant, outbox/idempotency, OpenAPI snapshot, migration, spec-sapma onayı), `.github/CODEOWNERS`. |

## Bilinçli olarak yapılmayanlar
- **Branch protection** (CI yeşil + inceleme zorunlu) repo ayarıdır ve şu an `main`'e doğrudan push yapıldığı için etkinleştirilirse iş akışını kırar; **sahibinin kararı** gerekir (öneri: etkinleştir, PR akışına geç; CODEOWNERS hazır).
- Büyük spec sapmaları (differential scan, child-process, gerçek gitleaks, AI slicer…) sprint ölçeğinde işlerdir; matriste ve backlog'da.

## Doğrulama
Worker: 32 lifecycle/legacy testi; Api: Phase6 (retention, validator, **PG audit trigger**) dahil ilgili testler geçti. Tam koşu: bkz. DEVIR-NOTU (final kapsamlı test).
