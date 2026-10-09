## QODR-0143 — GuideBanner İçeriğinin Okunabilirlik Düzeltmesi

Tür: Bug
Öncelik: Medium
Kaynak: Kullanıcının geri bildirimi — "bilgi vermek için eklediğin
kutularda yazılar üst üste karışık duruyor. başlıklar sıralı - tane
tane anlaşılır olmalı."

Repository: `C:/PROJECTS/dotnet-qodrion` (yalnızca `web/`)

### Talep

QODR-0141'de eklenen `GuideBanner` bileşeninin bazı kullanımları,
birden fazla farklı başlığı (ör. "Users", "Policy", "Retention"...)
tek bir akan paragrafta `<strong>` + "·" ayracıyla yan yana
dizmişti — bu, satır kaydığında okunması zor, kalabalık bir metin
bloğu oluşturuyordu.

### Bulgu

3 ekranda bu desen tespit edildi (`grep <strong>` ile sayım yapılarak,
en yoğun olanlar önceliklendirildi):
1. `app/(app)/settings/page.tsx` — 5 sekmeyi ("·" ayraçlı) tek
   paragrafta açıklıyordu.
2. `app/(app)/remediation-plans/[id]/page.tsx` — 4 aşamalı
   (PendingApproval → Approved → Dry-Run / Rejected) akışı oklarla tek
   cümlede anlatıyordu.
3. `components/settings/policy-tab.tsx` — Admin vs Reviewer
   davranışını tek paragrafta karşılaştırıyordu.

### Kapsam

- `components/ui/guide-banner.tsx` — yeni bir `items` prop'u eklendi
  (`{ term, description }[]`); verildiğinde her kalem kendi satırında,
  kalın başlık + açıklama olarak render edilir (`children` hâlâ tek
  paragraflık serbest metin için kullanılabilir, ikisi birlikte de
  kullanılabilir).
- Yukarıdaki 3 ekran, akan paragraf yerine `items` listesine
  dönüştürüldü.

### Kapsam dışı

- Tek bir `<strong>` içeren, doğal bir cümle akışı içindeki banner'lar
  (ör. Scan Sonucu, Login) — bunlar zaten sıralı bir başlık listesi
  değil, normal bir cümle içinde vurgu; değiştirilmedi.

### Doğrulama

- `npx tsc --noEmit` → 0 hata.
- `podman compose build web` → başarılı.
- Canlı tarayıcı testi: Settings ana sayfası ve Settings → Policy
  sekmesi, her başlığın artık kendi satırında, kalın ve net şekilde
  ayrıldığı doğrulandı.

### Sonuç

Tamamlandı. `GuideBanner` artık çok-kalemli içerik için net bir liste
deseni destekliyor; 3 ekrandaki kalabalık metin düzeltildi.

Git izinleri: Değişiklik yapıldı; commit/push kullanıcı onayı bekliyor.
