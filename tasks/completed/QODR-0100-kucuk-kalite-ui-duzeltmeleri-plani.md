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
Web değişiklikleri (0101'in proje seçici UI'ı, 0102) kod incelemesiyle
doğrulandı ama `podman compose build web` ile type-check
YAPILAMADI — `dl-cdn.alpinelinux.org` (Alpine paket CDN'i) bu oturum
sırasında host seviyesinde erişilemez durumdaydı (genel bir ağ
kesintisi değil, bu tek domain'e özgü; docker.io/npm registry gibi
diğer domain'ler erişilebilirdi). İki kez tekrar denendi, ikisinde de
aynı hata. Bir sonraki oturumda `podman compose build web` çalıştırılıp
gerçek bir type-check yapılması önerilir.

### Git izinleri

- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

### Not

Bu plan dosyası bir indekstir; her alt görev kendi `QODR-01XX`
dosyasında detaylandırılmıştır.
