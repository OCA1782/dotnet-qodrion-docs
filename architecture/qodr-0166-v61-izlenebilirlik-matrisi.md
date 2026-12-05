# QODR-0166 — v6.1 ↔ kod izlenebilirlik matrisi

Tarih: 2026-12-04 · Kaynaklar: `analysis/…v6_1…pdf`, `architecture/qodr-0155-v6-1-uyum-denetimi.md` (denetim), bu turun (QODR-0158..0166) çalışmaları.
Amaç: her v6.1 gereksinimini **durum + kanıt (kod/test) + açık iş (görev)** ile eşlemek; yeni sapma sessizce oluşmasın. Güncelleme kuralı: bir gereksinim kapanınca satır güncellenir, açıksa görev kimliği yazılır (PR şablonundaki "v6.1 sapma" onay kutusu).

Durum: ✅ karşılandı · 🟡 kısmen · ❌ açık (görev var) · ⚪ v6.1 kapsamı dışı/kayıt kararı

## 1. Roller ve yetki (v6.1 §4)
| Gereksinim | Durum | Kanıt | Açık iş |
|---|---|---|---|
| Onay yetkisi yalnız Approver (Admin onaylayamaz) | ✅ | `Policies.ApproverOnly`; E2E "Admin plan onaylayamaz (403)"; QODR-0158 | — |
| Rol bazlı menü/ekran görünürlüğü | ✅ | `web/lib/roles.ts`; Playwright `02-roles.spec.ts` | — |
| Tenant izolasyonu | ✅ | 13 entity'de EF global filtre (QODR-0161), `CrossTenantRegressionTests`, endpoint sözleşme testi | — |

## 2. Mimari / güvenilirlik (v6.1 §12-13)
| Gereksinim | Durum | Kanıt | Açık iş |
|---|---|---|---|
| RabbitMQ retry / dead-letter | ✅ | `DeadLetter` (3 deneme → `*.dead`), QODR-0161 | — |
| Mesaj kaybı olmaması | ✅ | Outbox + SKIP LOCKED + reconciler (QODR-0160/0161) | — |
| Audit append-only | ✅ | ChangeTracker koruması + **DB trigger** (`AuditLogAppendOnlyTrigger`, QODR-0166; PG testi) | — |
| Retention süreleri (30/7/180/180/90/90) | 🟡 | Değerler doğru ve **yapılandırılabilir** (`Retention:*`, QODR-0166) | Suppression 365 gün temizliği + `SuppressionExpiring` ön bildirimi → **QODR-0172 tamamlandı** (`Retention:SuppressionDaysAfterExpiry`, `Governance:SuppressionExpiringNoticeDays`) |
| Raw analyzer output 30 gün, artifact 7 gün | ✅ | `ArtifactRetentionJob` (yapılandırılabilir) | — |
| Analyzer child-process izolasyonu ("crash ana worker'ı düşürmez") | ✅ | `ChildProcessAnalyzerExecutor`: analyzer başına süreç, zaman aşımı, bellek+çıktı sınırı, temiz ortam; çökme→analyzer Failed, scan PartialCompleted; gerçek StackOverflow/sonsuz döngü testleri | QODR-0168 (tamamlandı); süre ek yükü ölçümü |
| Gözlemlenebilirlik | ✅ | OpenTelemetry, korelasyon kimliği, `/health/*`, `/api/ops/messaging` (QODR-0161/0162/0165) | QODR-0178 (tamamlandı): Worker/Agent OTel (metrik+iz), sonuç mesajlarında `x-correlation-id`+`traceparent`, uçtan uca zincir testi; kalan: outbox'ta traceparent saklanmıyor |

## 3. Analyzer derinliği (v6.1 §6)
| Gereksinim | Durum | Kanıt | Açık iş |
|---|---|---|---|
| Legacy lifecycle registry güncellenebilir + tarih duyarlı | ✅ | `DotNetLifecycleRegistry` (QODR-0166): 8/9 bugün EOL-001 | Yeni .NET çıkınca tabloya satır eklemek |
| 36 kural fiilen üretiliyor | ✅ | QODR-0155 doğrulaması | — |
| Kural kapsamı (golden-scan boşlukları) | ✅ | QODR-0179: 36 → 43 kural (SEC-006/007/008, CONFIG-004/005, DEP-004, CICD-003); golden 211 bulgu; korpus precision %99,5 / recall %96,8 | Bkz. QODR-0179 "Kalanlar" (taint komut/path/SSRF, gizlenmiş sır, git geçmişi …) |
| Gerçek gitleaks / Roslyn semantic model / OSV varsayılan | ✅ | Genişletilmiş yerleşik sır kural seti + opsiyonel gerçek gitleaks (fail-open, `--redact`); Roslyn `CSharpCompilation` semantic (fail-safe sezgi); OSV varsayılan açık + diskte önbellek + opt-out; golden: +14 doğru SEC-001, 1 FP elendi | QODR-0169 (tamamlandı); **gerçek gitleaks ikilisiyle doğrulama** |
| SEC-005 SQL injection data-flow | ✅ | `SqlTaintAnalysis`: etiketli taint (REQ/parametre/UNK), değişken/StringBuilder/Format/yardımcı zincirleri (dosyalar arası), tür bilgisiyle temizleme, sink başına bulgu+satır+iz; birim korpusu 31+26 vaka recall %100 / FP %0; korpusta P03/P18 kaçırılanlar kapandı | QODR-0177 (tamamlandı); alan akışı, beyaz liste, gerçek repo FP ölçümü yok |
| Differential Scan Lite, `scanMode`, `buildTestEnabled` | 🟡 | ✅ scanMode (Full/Incremental/Differential working copy↔HEAD), Git-yoksa-pasif, roadmap seçenekleri pasif (QODR-0167). ✅ `buildTestEnabled` (QODR-0173): kabul edilir; Worker `dotnet build/test` motoru (operatör opt-in'li, sandbox sınırlı) | sandbox sertleştirme (ayrı kapsayıcı/egress) → görev adayı |

## 4. Risk ve gate (v6.1 §8-10)
| Gereksinim | Durum | Kanıt | Açık iş |
|---|---|---|---|
| Deterministik skor + ağırlıklar | ✅ | `RiskScoreCalculator`; mutasyon testi %79 (QODR-0164), kesin değer testleri | — |
| Blast Radius / Test Coverage Risk gerçek sinyal | ✅ | Blast Radius: `ProjectReference` bağımlılık grafı; Test Coverage Risk: ölçülen satır kapsamı (100−%); graf/kapsam yoksa kaynak `FileProxy/RuleProxy` olarak işaretli yaklaşıklık | QODR-0173 (tamamlandı) |
| Build/Test → Block, 5 gate, kategori skoru | ✅ | `GateMatrix` (BuildTest/Security/Policy/ReleaseRisk/PostRemediation), genel karar = en kötü; build/test hatası→Block; `RiskScore.GatesJson/CategoryScoresJson` | QODR-0173 (tamamlandı) |
| AcceptedRisk azami süre | ✅ | `Governance:SuppressionMaxDays` (90): gelecekte + azami süre, aşan 400; audit'te `ExpiresAt` | QODR-0174 (tamamlandı) |
| `thresholds_json`/scope RiskScore'da | ✅ | `RiskScore.ScopeType/ScopeId/ThresholdsJson` (gate eşikleri, kaynak default\|tenant) | QODR-0171 (tamamlandı) |

## 5. AI katmanı (v6.1 §9)
| Gereksinim | Durum | Kanıt | Açık iş |
|---|---|---|---|
| Tenant izolasyonlu AI uçları | ✅ | QODR-0155 G1 | — |
| Redaction (kod/sır dışarı çıkmaz) | ✅ | `SecretRedactor` (Api+Worker ortak): AWS, özel anahtar, JWT, Bearer, URL kimliği, bağlantı dizesi, sır atamaları, TC kimlik (sağlama toplamı), IBAN (mod-97), e-posta; pozitif+negatif korpus testi | QODR-0170 (tamamlandı) |
| AST Context Slicer, yapısal hallucination guard, TR forbidden-remediation | ✅ | Worker `CodeSliceExtractor` (Roslyn üye dilimi, redakte, SEC-001'de yok) → `FindingEvidence.RedactedSnippet` → AI bağlamı/prompt v4; `AiGroundingValidator` (uydurma kural/dosya/satır → NeedsReview); Türkçe yasaklı öneri; UI Stub uyarısı; Anthropic SDK 13 | gerçek Anthropic duman testi (SDK 13 Bearer farkı) |
| Sağlayıcı testleri | ✅ | `AiProviderHttpTests` (QODR-0160) | — |

## 6. Veri modeli ve rapor (v6.1 §7, §11)
| Gereksinim | Durum | Kanıt | Açık iş |
|---|---|---|---|
| `FindingEvidence`, `RepositorySnapshot` entity'leri | ✅ | Tablolar + migration geri doldurma; sapmalar: dizin özeti (`FileCount`+SHA256), `redacted_snippet` QODR-0170'te Worker tarafından dolduruluyor (SEC-001 hariç) | QODR-0171 (tamamlandı) |
| `RollbackGuidanceShown` audit event'i | ✅ | Rehber gösterildiğinde `POST /api/patch-runs/{id}/rollback-guidance` yazar | QODR-0172 (tamamlandı) |
| Remediation dry-run "temp sandbox + build", local branch | ✅ | Geçici kopyada yığılmış yamalar + gerçek birleşik diff (`git apply --check`) + `dotnet build/test` (BuildFailed→DryRunFailed) + yerel dal önerisi; kaynak klasör değişmez (testli) | QODR-0175 (tamamlandı); build için BuildTest opt-in |
| Rapor (MD/DOCX/PDF, secret sızmaz) | ✅ | E2E 70/70 | — |
| Golden Repo precision/recall (gerçek) | ✅ | Repoda etiketli korpus (29 proje, elle triyajlı doğruluk kümesi) + `CorpusPrecisionRecallTests` (eşik altı CI'yı kırar, rapor, performans bütçesi). Ölçüm: precision %98,3 · recall (eşlenebilir) %92,5 · recall (tümü) %64,7 | QODR-0176 (tamamlandı); **gerçek açık kaynak repo ölçümü yok** (sentetik korpus) |

## 7. Kayıt kararları (v6.1 kapsam dışı — kod eksiği değil)
Notification Center, DevOps/Agent Operator rolü, sekmeli Project Detail, ek scan profilleri, risk trendi, AI local-only modu, Roslyn SyntaxRewriter yamaları, beş ayrı gate (QODR-0173'te uygulandı), audit olay kataloğu genişletmesi, Golden Repo admin ekranı: **⚪** (bkz. qodr-0155 §6).

## 8. Bu turda (QODR-0158..0166) kapanan spec kalemleri
Approver-only (0158), tenant filtresi + dead-letter + audit-benzeri görünürlük (0161), yapılandırma doğrulaması/health (0162), OpenAPI sözleşme kilidi (0163), mutasyon testi (0164), DataProtection şifreleme (0165), **audit DB append-only, retention yapılandırılabilirliği, tarih duyarlı lifecycle (0166)**.
