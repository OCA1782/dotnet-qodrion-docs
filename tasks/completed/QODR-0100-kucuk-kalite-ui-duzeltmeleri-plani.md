## QODR-0100 — Küçük Kalite/UI Düzeltmeleri (Plan / İndeks)

Tür: Feature/Bugfix (3 alt görev)
Öncelik: Medium
Tahmini efor: <1 sprint (3 küçük-orta alt görev)
Kaynak: Multi-tenant zincirinin (0093→0099) kapanmasından sonra yapılan
"açık kalemler" taramasının "küçük kalite/UI düzeltmeleri" bucket'ından
kullanıcının seçtiği 3 kalem.

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion`
- Docs: `C:/PROJECTS/docs/qodrion`

### Alt görevler

| # | Task ID | Başlık | Kaynak | Durum |
|---|---|---|---|---|
| 1 | QODR-0101 | Audit Log Ekranında Proje Filtresi | QODR-0068 | completed |
| 2 | QODR-0102 | Remediation Diff Viewer Syntax Highlight | QODR-0067 | completed |
| 3 | QODR-0103 | AI Yanıt Uzunluk/Format Sınırı | QODR-0072/0088 | completed |

Bağımsız 3 alt görev, sırayla yapılabilir (birbirine bağımlılık yok).

### Kapanış notu

3 alt görev de tamamlandı. Backend değişiklikleri (0101, 0103)
`dotnet test` ile tam doğrulandı (377 toplam test, 0 regresyon).

Web değişiklikleri (0101'in proje seçici UI'ı, 0102) bu oturumda
`podman compose build web` çalıştırılamadığı için ilk kapanışta yalnızca
kod incelemesiyle doğrulanmıştı. **Güncelleme (2026-09-21)**: gerçek
neden bulundu — Alpine CDN'e özgü bir kesinti değil, podman machine'in
(WSL VM) DNS çözümlemesi host'un bir yeniden başlatması/ağ
değişikliğinden sonra genel olarak bozulmuştu (`google.com` bile
çözülemiyordu). `podman machine stop`+`start` ile DNS düzeldi;
`podman compose build web` bu kez başarılı oldu (`Compiled
successfully`, ilgili route'lar temiz derlendi). QODR-0101/0102'nin
Sonuç bölümleri güncellendi.

### Git izinleri

- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Not

Bu plan dosyası bir indekstir; her alt görev kendi `QODR-01XX`
dosyasında detaylandırılmıştır.
