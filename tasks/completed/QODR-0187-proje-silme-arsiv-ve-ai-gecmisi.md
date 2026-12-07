# QODR-0187 — Proje silme/arşiv tutarlılığı ve AI Geçmişi

Durum: **uygulandı ve doğrulandı** (2026-12-08). Kaynak: kullanıcı geri bildirimi — proje listesinde silme yok; proje silindiği halde "AI Geçmişi"nde ne olduğu/neden durduğu belirsiz bir kayıt kalıyor; silme/arşiv ilgili tüm alanları kapsamalı.

## Proje silme
- `DELETE /api/projects/{id}` (yalnız **Admin**, kalıcı). Liste satırında "Sil" + onay penceresi; geri alınabilir seçenek "Arşivle".
- Veritabanı zinciriyle giden (tarama, bulgu, rapor, istisna) kayıtlara ek olarak **açıkça** silinenler: AI denetim kayıtları (`PromptRun`), düzeltme planları, patch kayıtları, planların onayları (`GovernanceApproval`) ve **diskteki** rapor/patch diff dosyaları. (Daha önce planlar/onaylar yetim kalıyordu.)
- Denetim günlüğü `ProjectDeleted`: ad, tarama/rapor/plan/AI kayıt sayıları. Denetim günlüğünün kendisi silinmez (append-only).
- Arşiv: arşivli projede yeni tarama başlatılamaz (backend 400); projenin AI kayıtları AI Geçmişi'nde varsayılan gizlenir ("Arşivlenmiş projelerin kayıtlarını da göster").

## AI Geçmişi
- Migration `AddPromptRunReviewReason`: `PromptRuns.ReviewReason` (NeedsReview nedeni). `AiResponseValidator.ExplainNeedsReview` gerekçeyi üretir; elle işaretlemede sabit açıklama.
- Liste: proje adı (arşivli rozeti), anlaşılır şablon adı, neden; tek eylem **Detay**.
- `GET /api/ai/prompt-runs/{id}/detail` + Detay penceresi: süreç (çağrı → otomatik kontrol → inceleme, kim/ne zaman/not), proje/tarama bağlantıları, dayanak bulgular, "yapmanız gerekenler", teknik hash'ler; işlemler: incelemeye al / incelemeyi tamamla / kaydı sil (Admin). `DELETE /api/ai/prompt-runs/{id}` (Admin).
- Liste uç noktası `includeArchived`, yanıt `ProjectId/ProjectName/ScanRunId/ProjectArchived/ReviewReason` içerir.

## Doğrulama
Backend: proje/AI/tarama testleri geçti (ProjectEndpointsTests 11 dahil). Web: tam paket **499/499**, `tsc` + `eslint` temiz.
**Koşulmadı:** tam backend paketi, tarayıcıda görsel doğrulama, E2E, GitHub CI (faturalama).
