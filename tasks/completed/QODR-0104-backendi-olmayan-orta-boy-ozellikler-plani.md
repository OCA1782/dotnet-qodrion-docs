## QODR-0104 — Backend'i Olmayan Orta Boy Özellikler (Plan / İndeks)

Tür: Feature (3 alt görev)
Öncelik: Medium
Tahmini efor: ~1 sprint (3 orta boy alt görev)
Kaynak: Multi-tenant zincirinin (0093→0099) ve küçük kalite/UI
düzeltmelerinin (0100→0103) kapanmasından sonra yapılan "açık kalemler"
taramasının "backend'i olmayan orta boy özellikler" bucket'ından
kullanıcının seçtiği 3 kalem.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

### Alt görevler

| # | Task ID | Başlık | Kaynak | Durum |
|---|---|---|---|---|
| 1 | QODR-0105 | Scan Cancel Endpoint'i + Retry UI Kısayolu | QODR-0063 | completed |
| 2 | QODR-0106 | Finding Owner Assignment | QODR-0064 | completed |
| 3 | QODR-0107 | Rapor Tarayıcı İçi Önizleme | QODR-0066 | completed |

Bağımsız 3 alt görev, sırayla yapılabilir (birbirine bağımlılık yok).

### Kapanış notu

3 alt görev de tamamlandı. Araştırma iki görevin kapsamını gerçekçi
kısıtlara göre düzeltti: QODR-0105'te "retry" (path hiçbir zaman DB'ye
yazılmadığı için) bir backend endpoint'i değil, "Yeni Scan" formuna
giden bir UI kısayoluna dönüştü; "cancel" ise Worker'ı gerçekten
durdurmak yerine geç gelen sonuçları görmezden gelen bir tasarıma
dönüştü (Worker'ın DB erişimi yok, QODR-0008). `dotnet test`: 296
toplam Api testi (9 yeni test), 0 regresyon. `podman compose build web`
başarılı. Yeni bir EF Core migration (`AddFindingAssignedToUser`) dev
Postgres'e uygulandı; gerçek Podman stack + `curl` ile cancel/assignee
endpoint'lerinin terminal-durum ve bilinmeyen-kayıt davranışları canlı
doğrulandı.

### Git izinleri

- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Not

Bu plan dosyası bir indekstir; her alt görev kendi `QODR-01XX`
dosyasında detaylandırılmıştır.
