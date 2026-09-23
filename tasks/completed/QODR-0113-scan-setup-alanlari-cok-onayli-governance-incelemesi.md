## QODR-0113 — Scan Setup Gizli Alanları / Çok Onaylı Governance İncelemesi

Tür: Investigation
Öncelik: Low
Tahmini efor: <0.5 gün
Kaynak: "Büyük/stratejik konular" bucket'ının son iki kalemi;
kullanıcıyla kapsam netleştirme görüşmesi (2026-09-23) sonucunda
ikisinden de vazgeçildi.

Talep:
İki bağımsız kalem araştırıldı:
1. Scan Setup formundaki "analyzer seçimi/timeout gibi işlevsiz
   alanlar"ın gerçekten işlevli hale getirilmesi.
2. Policy değişikliği/remediation planı onaylarının tek-onaylayandan
   çok-onaylayana (N-of-M, ör. 2-of-3) geçirilmesi.

## Sonuç

**İkisinden de vazgeçildi — araştırma her ikisinin de öncelikli bir
maliyet-fayda kararı gerektirdiğini gösterdi.**

### 1. Scan Setup gizli alanları

Araştırma, önceki taramanın iddiasını **yanlış** çıkardı: mevcut "Yeni
Scan" formunda yalnızca bir path alanı var; analyzer seçimi/timeout
gibi hiçbir alan **hiç yok** (çalışmayan/dekoratif değil — genel
olarak yok). `StartScanRequest` tek alanlı (`Path`), `ScanRequested`
mesajı da öyle, `Profile` sunucu tarafında sabit `"Full"`. Bu yüzden
bu kalem "var olan ama bozuk bir alanı düzeltmek" değil, **sıfırdan
yeni bir özellik** (UI → DTO → mesaj → orchestrator wiring) olurdu.
`ScanOrchestrator.RunAsync`'in zaten test amaçlı bir `analyzers`
parametresi var, ama hiçbir yerde kullanıcıya açık değil.

Kullanıcıya bu bulgu sunuldu (analyzer seçimi / timeout / vazgeçme
seçenekleriyle); **vazgeçme** seçildi — tek "Full Scan" profili
zaten sorunsuz çalışıyor, gerçek bir talep olmadan yeni bir özellik
eklemek gereksiz karmaşıklık olurdu.

### 2. Çok onaylı (N-of-M) governance

Araştırma, bunun gerçekten büyük bir değişiklik olduğunu doğruladı:
- Mevcut durum: hem `PolicyChangeRequest` (onay endpoint'i
  `PolicyEndpoints.cs`) hem `RemediationPlan` (`RemediationPlanEndpoints.cs`)
  tek-onaylayan modelinde — tek bir `Guid?` (`ReviewedByUserId`/
  `ApprovedByUserId`) alanı var, koleksiyon/join tablo yok. "Four-eyes"
  kontrolü zaten var (proposer kendi isteğini onaylayamaz).
- N-of-M'e geçiş gerektirecekleri: yeni bir onay tablosu (ör.
  `PolicyChangeApproval`/`RemediationPlanApproval`), yeni migration,
  `RequiredApprovalCount` alanı, 2 endpoint'in onay mantığının baştan
  yazılması (tekil "onayla → Approved" yerine "onayı kaydet → eşiğe
  ulaşıldı mı kontrol et"), yan etkilerin (pack aktivasyonu vb.) yalnızca
  eşik sağlandığında tetiklenmesi, response DTO'larının kısmi onay
  durumunu göstermesi, ve ayrıca UI değişiklikleri. "Bir bayrağı aç"
  gibi basit değil.

Kullanıcıya bu bulgu sunuldu (yalnızca Policy / her ikisi de / vazgeçme
seçenekleriyle); **vazgeçme** seçildi — mevcut tek-onaylayan + four-eyes
kontrolü zaten bir denge sağlıyor, gerçek bir ihtiyaç belirtilmeden bu
büyüklükte bir yatırım yapılmayacak.

## Sonraki adım

Yok. "Büyük/stratejik konular" listesinin tamamı (5 kalem) artık
çözümlendi: 2'si uygulandı (QODR-0108→0110 çoklu AI sağlayıcı,
QODR-0112 canlı CVE), 3'ü araştırma sonrası bilinçli olarak
ertelendi/vazgeçildi (QODR-0111 diferansiyel scan, bu görevin 2
kalemi). Gelecekte gerçek bir motivasyon ortaya çıkarsa (ör. somut bir
uyumluluk gereksinimi çok onaylı governance için), bu görev referans
alınarak yeniden değerlendirilebilir.

Git izinleri:
- Değişiklik: Evet (yalnızca doküman, kod değişikliği yok)
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
