## QODR-0029 — Finding Lifecycle + Suppression

Tür: Feature
Öncelik: High
Tahmini efor: 1 gün
Parent: QODR-0023 (Sprint 3 planı)
Bağımlılık: QODR-0026 (Finding listeleme)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 8.5):
- Durumlar: `Open, InReview, AcceptedRisk, Suppressed, Fixed, Reopened,
  FalsePositive`.
- Kurallar:
  - `Open` → `InReview`: sahip atanabilir.
  - `InReview` → `AcceptedRisk`: gerekçe (`reason`) ve `expiresAt`
    **zorunlu**.
  - `InReview` → `Suppressed`: gerekçe zorunlu, **max 90 gün**
    (`expiresAt` bu aralıkta olmalı).
  - `Suppressed`/`AcceptedRisk` süresi dolunca → `Reopened` (bu görev
    kapsamında bir `SuppressionExpiryJob` — Sprint 1'deki
    `AuditLogger`/scheduled job desenine benzer, günlük tetiklenen bir
    `IHostedService` veya basit bir zamanlayıcı).
  - Herhangi bir durumdan → `FalsePositive`.
  - `Fixed` bir sonraki scan'de aynı `rule_id`+`file_path` tekrar
    çıkarsa → `Reopened` (bu kısım QODR-0025'teki scan sonucu
    işleme mantığına küçük bir ekleme gerektirir).

Mevcut durum:
- `Finding.LifecycleStatus` alanı QODR-0024 ile DB'de var ama yalnızca
  varsayılan `Open` değerinde kalıyor; durum değiştiren bir endpoint yok.
- `Suppression` entity'si yok.

Kapsam:
- `Data/Entities/Suppression.cs`: `FindingId, Reason, ExpiresAt,
  ApproverId, NotifySentAt`.
- `Findings/FindingEndpoints.cs`'e `PATCH /api/findings/{findingId}/status`
  eklenir — body: `{status, reason?, expiresAt?}`; geçersiz geçişler
  (ör. gerekçesiz `AcceptedRisk`) `400` döner.
- `AcceptedRisk`/`Suppressed` → `Approver` rolü zorunlu (bkz. QODR-0006
  RBAC policy'leri; yeni bir `AdminOrApprover` zaten QODR-0010'da var).
- `SuppressionExpiryJob`: günlük (veya bu ortamda test edilebilir kısa
  bir aralıkla) çalışan `BackgroundService`; süresi dolan
  suppression/accepted-risk kayıtlarını bulup ilgili `Finding`'i
  `Reopened` yapar ve `AuditLog`'a yazar.
- Durum değişiklikleri `AuditLog`'a düşer (`FindingStatusChanged`,
  QODR-0010'daki `IAuditLogger` kullanılarak).

Kapsam dışı:
- E-posta/bildirim gönderimi ("7 gün önce bildirim" — v6.1'de var ama bu
  MVP'de sadece AuditLog'a yazılır, gerçek bildirim kanalı yok).

Kabul kriterleri:
1. Gerekçesiz `AcceptedRisk`/`Suppressed` isteği `400` döner.
2. 90 günden uzun `Suppressed` süresi isteği `400` döner.
3. Süresi dolmuş bir suppression, `SuppressionExpiryJob` tarafından
   `Reopened`'a çevrilir (test edilebilir kısa bir süre ile fixture'da
   doğrulanır — ör. "geçmişte" bir `expiresAt` ile oluşturup job'ı
   manuel tetiklemek).
4. Viewer rolü durum değiştiremez (`403`).
5. Her durum değişikliği `AuditLog`'da görünür.

Doğrulama:
- `dotnet test` — geçiş kuralları, yetki kontrolü, expiry job için
  entegrasyon testleri.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
