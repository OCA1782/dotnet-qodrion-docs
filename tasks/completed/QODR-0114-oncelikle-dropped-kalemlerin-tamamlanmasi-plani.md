## QODR-0114 — Önceden "Dropped" İşaretlenen 3 Kalemin Tamamlanması (Plan / İndeks)

Tür: Feature (3 alt görev, karma boyut)
Öncelik: Medium
Tahmini efor: ~1.5-2 gün (3 alt görev)
Kaynak: QODR-0111 ve QODR-0113'te araştırma sonrası "vazgeçildi" olarak
kapatılan 3 kalem; kullanıcı bu kararları gözden geçirdi ve üçünün de
tamamlanmasını istedi (2026-09-23).

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

### Alt görevler (artan karmaşıklık sırasına göre)

| # | Task ID | Başlık | Kaynak | Durum |
|---|---|---|---|---|
| 1 | QODR-0115 | Scan Setup: Analyzer Seçimi + Timeout | QODR-0113 | tamamlandı |
| 2 | QODR-0116 | Çok Onaylı (N-of-M) Governance | QODR-0113 | tamamlandı |
| 3 | QODR-0117 | Diferansiyel/Incremental Scan Modu | QODR-0111 | tamamlandı |

Bağımsız 3 alt görev; artan karmaşıklık sırasına göre yapılıyor
(en küçük/en net kapsamlı önce, en riskli/en büyük son).

### Önceki "vazgeçildi" kararının bağlamı (kayıt için)

QODR-0111/0113'te her 3 kalem de gerçek bir iş ihtiyacı belirtilmeden,
araştırma bulgularına (performans zaten yeterli / alan hiç yoktu / N-of-M
büyük bir yatırım) dayanarak ertelenmişti. Kullanıcı bu bulguları
gördükten sonra yine de üçünün tamamlanmasını istedi — araştırma
bulguları geçersiz kılınmadı, yalnızca kapsam kararı değişti.

### Git izinleri

- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Not

Bu plan dosyası bir indekstir; her alt görev kendi `QODR-01XX`
dosyasında detaylandırılmıştır.
