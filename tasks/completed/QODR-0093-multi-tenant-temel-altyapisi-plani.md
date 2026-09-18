## QODR-0093 — Multi-Tenant Temel Altyapısı: Claim-Bazlı Çözümleme + Çoklu Tenant Sign-up (Plan / İndeks)

Tür: Feature/Bugfix (2 alt görev)
Öncelik: Medium-High
Tahmini efor: ~1 sprint (2 alt görev)
Kaynak: Kullanıcıyla yapılan görüşmede (2026-09-17), Sprint 9-16'da
tekrar tekrar "bilinen, kabul edilmiş MVP sınırlaması" olarak not edilen
`db.Tenants.FirstAsync()` deseninin gerçek bir düzeltmeye dönüştürülmesi
seçildi.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Api/Auth/`, ve
  `db.Tenants.FirstAsync()` kullanan tüm modüller — bkz. aşağıdaki
  tam liste)
- Docs: `C:/PROJECTS/docs/qodrion`

### Araştırmadan netleşen kritik bulgu

İlk planlama sırasında araştırma şunu ortaya çıkardı: `db.Tenants.
FirstAsync()` deseni gerçek bir gözlemlenebilir bug'a yol açmıyor,
çünkü **hiçbir deployment'ta ikinci bir tenant zaten oluşamıyor**.
`POST /api/setup/first-admin`, `db.Users.AnyAsync()` ile **global**
(tenant'a özgü değil) bir kontrol yapıyor ve ikinci çağrıda her zaman
`409 Conflict` dönüyor — sistemde başka hiçbir "tenant oluştur"
endpoint'i yok. `Tenant.Mode = "local"` sabiti ve onun yanındaki yorum
("MVP'de 'local' sabittir; Faz 3+ multi-tenant SaaS için ayrım
noktasıdır") bunun bilinçli bir MVP kararı olduğunu doğruluyor.

Kullanıcıyla bu bulgu paylaşıldı; **kapsamı genişletme** kararı verildi:
yalnızca mevcut kod yolunu claim-bazlı çözümlemeye geçirmek değil, aynı
zamanda ikinci (ve sonraki) bir tenant'ın **gerçekten** oluşabileceği
bir sign-up akışı da eklemek.

### Alt görevler

| # | Task ID | Başlık | Bağımlılık | Durum |
|---|---|---|---|---|
| 1 | QODR-0094 | Claim-Bazlı Tenant Çözümlemesi (17 çağrı yeri) | Sprint 1 (Auth/JWT) | completed |
| 2 | QODR-0095 | Çoklu Tenant Sign-up Akışı | QODR-0094 | completed |

QODR-0095, QODR-0094'e bağımlıdır (yeni sign-up akışının anlamlı olması
için önce mevcut kodun ikinci bir tenant'ı doğru izole ettiğinden emin
olunmalı) — sırayla yapılmalıdır, paralel değil.

### Kapanış notu (implementasyon sırasında ortaya çıkan takip görevleri)

QODR-0095 sırasında, ikinci bir tenant'ın gerçekten var olabilmesinin
`GET /api/projects`'te sistemik bir tenant-izolasyon boşluğunu gerçek
bir sızıntıya çevirdiği keşfedildi. Bu, planlanmamış iki takip görevine
yol açtı:
- **QODR-0096** — aynı boşluğun Scans/Findings/Reports/Remediation/
  PatchRuns altındaki tüm `GET` endpoint'lerinde denetimi ve düzeltmesi.
- **QODR-0097** — aynı boşluğun kalan mutasyon (`POST`/`PATCH`)
  endpoint'lerinde denetimi ve düzeltmesi.

Her ikisi de tamamlandı (`tasks/completed/`). Bu plan dosyasının
kapsamı (0094+0095) artık bu iki takip göreviyle birlikte tam anlamıyla
kapanmıştır.

### Kapsam dışı bırakılan (bu görevde ele alınmayan) ilgili kalemler

- Tenant başına özel branding/domain/subdomain routing (v6.1'de hiç
  tanımlı değil, "Faz 3+ SaaS" kapsamına daha da uzak bir kalem).
- Var olan tek tenant'ın verisinin birden fazla alt-tenant'a bölünmesi/
  migrasyonu (anlamsız — QODR-0095 yalnızca YENİ tenant'ların doğru
  oluşabilmesini sağlar, var olan `local` tenant'ı değiştirmez).
- Tenant'lar arası herhangi bir paylaşım/işbirliği özelliği (ör.
  cross-tenant PolicyPack registry — daha önce de kapsam dışı
  bırakılmış bir fikir, bkz. QODR-0074/0084).
- Tenant silme/deaktivasyon.

### Git izinleri

- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Not

Bu plan dosyası bir indekstir; her alt görev kendi `QODR-00XX`
dosyasında detaylandırılmıştır (`tasks/backlog/`).
