## QODR-0108 — Çoklu AI Sağlayıcı Desteği (Plan / İndeks)

Tür: Feature (2 alt görev, büyük/stratejik)
Öncelik: Medium
Tahmini efor: ~1 gün (2 alt görev)
Kaynak: "Büyük/stratejik konular" bucket'ından, kullanıcıyla yapılan
kapsam netleştirme görüşmesi (2026-09-22) sonucunda seçildi.

### Kapsam netleştirme görüşmesi (kullanıcı kararları)

1. Hangi sağlayıcılar: **Anthropic + OpenAI** (önceden zaten kayıtlı
   olan `Stub` hariç).
2. Kim yapılandırır: **her tenant kendi API key'ini girer** (global
   appsettings/env yerine, tenant-bazında DB'de saklanır).
3. `IAiProvider` arayüzünün tasarım yorumu ("OpenAI/Claude/local model
   arasında geçiş soyutlanır") zaten bunun için tasarlanmıştı — QODR-0071
   yalnızca Anthropic'i uygulamıştı, çoklu sağlayıcı bilinçli olarak
   ayrı bir göreve bırakılmıştı.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

### Alt görevler

| # | Task ID | Başlık | Durum |
|---|---|---|---|
| 1 | QODR-0109 | Backend: Tenant-Bazlı AI Sağlayıcı Yapılandırması | completed |
| 2 | QODR-0110 | Web Console: AI Sağlayıcı Ayarları Ekranı | completed |

QODR-0110, QODR-0109'a bağımlıdır (UI, backend endpoint'lerini
kullanır) — sırayla yapılmalıdır.

### Kapanış notu

İki alt görev de tamamlandı. `dotnet test`: 397 toplam (307 Api + 88
Worker + 2 WindowsAgent), 0 regresyon (11 yeni test). `podman compose
build api`/`build web`: ikisi de temiz. Yeni bir EF Core migration
(`AddTenantAiConfig`) dev Postgres'e uygulandı; gerçek Podman stack +
`curl` ile canlı doğrulandı (key'in DB'de opak bir Data Protection
ciphertext'i olarak saklandığı, API yanıtlarında asla dönmediği).
Bilinçli bir kısıt not edildi: Data Protection key'leri için kalıcı
volume eklenmedi (mevcut `Reports:StorageRoot` kısıtıyla tutarlı) —
gerçek üretim için ayrı bir görev gerektirir.

### Git izinleri

- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Not

Bu plan dosyası bir indekstir; her alt görev kendi `QODR-01XX`
dosyasında detaylandırılmıştır.
