## QODR-0055 — Zero-False-Positive Baseline + Gerçek Repo Recall Doğrulaması

Tür: Task
Öncelik: High
Tahmini efor: 1-1.5 gün
Parent: QODR-0053 (Sprint 8 planı)
Bağımlılık: QODR-0054 (precision ölçüm harness'i — aynı karşılaştırma
altyapısı burada da kullanılır)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 17, satır 4-5):
- "Zero False-Positive Baseline — Temiz kod örneği → Critical/High
  yanlış alarm yok."
- "Real repo validation — En az 5 anonimleştirilmiş gerçek/açık kaynak
  .NET repo → Critical/High known issue recall %75+; false positive
  %15 altında."

Kullanıcı kararı (QODR-0053'te alındı): Sentetik/curated fixture değil
— **gerçek açık kaynak .NET repoları yerel olarak klonlanacak.**

Kapsam:
1. **Zero-FP baseline**: Temiz (bilinçli ihlal içermeyen), modern
   pratiklere uygun küçük bir örnek .NET projesi fixture'ı. Mevcut
   analyzer'lar bu proje üzerinde çalıştırıldığında Critical/High
   seviyesinde hiç bulgu üretmemelidir.
2. **Gerçek repo seçimi**: 5+ halka açık, permissive lisanslı (MIT/
   Apache/BSD) .NET reposu seçilir (seçim kriterleri: boyut — orta
   ölçekli, aktif/güncel, farklı proje türleri — Web API, konsol,
   kütüphane karışımı). Repolar yerel olarak klonlanır (`git clone`,
   yalnızca bu makinede — dışarı gönderilmez).
3. **Ground-truth belirleme**: Her repo manuel olarak incelenip
   "bilinen/beklenen" Critical/High bulgular (varsa gerçek güvenlik
   açıkları, hardcoded secret'lar, mimari ihlaller vb.) belirlenir ve
   belgelenir — bu bir ground-truth listesi oluşturur.
4. Analyzer'lar bu repolarda çalıştırılır; üretilen bulgular
   ground-truth ile karşılaştırılıp **recall** (bilinen bulguların kaçı
   yakalandı) ve **false-positive oranı** (yakalanan ama ground-truth'ta
   olmayan Critical/High bulgu oranı) hesaplanır.
5. Sonuçlar `docs/qodrion/` altında bir doğrulama raporunda (hangi repo,
   kaç bulgu, precision/recall hesap detayı) belgelenir.

Kapsam dışı:
- Repoların "anonimleştirilmesi" — zaten halka açık/açık kaynak
  olduklarından ayrıca bir anonimleştirme adımına gerek yoktur (spec'in
  "anonimleştirilmiş" ifadesi muhtemelen müşteri repoları senaryosunu
  kastediyor; açık kaynak repo kullanıldığında bu adım anlamsızdır —
  bu görev başlarken bu yorum task dosyasına not düşülür).

Kabul kriterleri:
1. Zero-FP baseline projesinde Critical/High bulgu sayısı = 0.
2. 5+ gerçek repo üzerinde toplam Critical/High recall ≥ %75.
3. False positive oranı < %15.
4. Sonuçlar (repo listesi, ground-truth, üretilen bulgular, precision/
   recall hesabı) `docs/qodrion/architecture/` veya `decisions/` altında
   bir doğrulama raporu olarak belgelenir.

Doğrulama:
- Zero-FP baseline için `dotnet test` (fixture üzerinde 0 Critical/High
  assertion'ı).
- Gerçek repo doğrulaması manuel/yarı-otomatik bir süreçtir (ground-truth
  belirleme insan incelemesi gerektirir) — sonuç bir doğrulama raporunda
  belgelenir, salt `dotnet test` ile sınırlı değildir.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
