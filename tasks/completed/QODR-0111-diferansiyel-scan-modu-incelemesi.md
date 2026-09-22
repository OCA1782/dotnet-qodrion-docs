## QODR-0111 — Diferansiyel/Incremental Scan Modu İncelemesi

Tür: Investigation
Öncelik: Low
Tahmini efor: <0.5 gün
Kaynak: "Büyük/stratejik konular" bucket'ından; kullanıcıyla kapsam
netleştirme görüşmesi (2026-09-22) sonucunda vazgeçildi.

Talep:
Her scan şu an tam taramadır — değişen dosyaları tespit edip yalnızca
onları yeniden analiz eden bir mod eklemek istenip istenmediği
araştırıldı.

## Sonuç

**İnceleme sonucunda vazgeçildi — gerçek bir performans sorunu yok.**

Araştırma şunu ortaya çıkardı:
1. **Performans zaten hedefin çok üzerinde**: QODR-0056'nın performans
   benchmark'ı (App-vNext/Polly, 105K LOC, 21 .csproj — hedef ölçek
   aralığının temsilcisi) tam taramanın **~5 saniyede** tamamlandığını
   gösteriyor. v6.1 spesifikasyonundaki hedef 5-10 **dakika** idi —
   yani mevcut performans hedefin 60-100x üzerinde. Diferansiyel scan
   çözecek bir performans problemi yok.
2. **8 analyzer'dan 2'si (`RoslynArchitectureAnalyzer`'ın circular
   reference kontrolü, `TestDiscoveryAnalyzer`) dosya-bazında değil,
   proje-genelinde çalışıyor** — tek bir dosyanın "değişmediği"
   varsayımıyla atlanması, bu iki analyzer'ın sonucunu yanlış/eski
   bırakabilir (ör. başka bir .csproj'daki bir değişiklik circular
   reference durumunu değiştirebilir, ama "değişmeyen" dosya
   atlandığı için bu tespit edilemez). Doğruluk riski, performans
   kazancının (zaten mevcut olmayan) çok üzerinde.
3. Şu an herhangi bir dosya-bazlı fingerprint/hash takibi yok
   (`ProjectFingerprintScanner` yalnızca proje-genelinde tech-stack
   sınıflandırması yapıyor); bu görevin sıfırdan gerektireceği bir
   altyapı olurdu.

Kullanıcıya bu bulgu sunuldu; kullanıcı "vazgeç, bu bir performans
sorunu değil" seçeneğini seçti.

## Sonraki adım

Yok. Gelecekte gerçek bir motivasyon ortaya çıkarsa (ör. çok daha
büyük repo'lar, CI maliyeti) bu görev referans alınarak yeniden
değerlendirilebilir — özellikle 2 numaralı doğruluk riski (proje-
genelinde çalışan analyzer'lar) o zaman da geçerli olacaktır.

Git izinleri:
- Değişiklik: Evet (yalnızca doküman, kod değişikliği yok)
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
