# Qodrion — Dokümantasyon

Bu repo, Qodrion projesinin ürün gereksinimleri, teknik tasarım, karar
kayıtları, görev (task) ve session (oturum) dokümantasyonunu içerir.

- Kaynak kod: https://github.com/OCA1782/dotnet-qodrion
- Görev öneki: `QODR-XXXX`
- Çalışma protokolü: bkz. `CLAUDE.md`

## Klasör yapısı

```
.
├── CLAUDE.md              (kalıcı proje kuralları, oturumlar arası geçerli)
├── tasks/
│   ├── backlog/
│   ├── active/
│   ├── blocked/
│   ├── completed/
│   └── cancelled/
├── sessions/
│   └── YYYY/MM/           (günlük/oturum ilerleme kayıtları)
├── decisions/              (karar kayıtları)
├── architecture/           (mimari notlar/diyagramlar)
└── operations/             (operasyonel notlar)
```

## Kaynak analiz dokümanları

Ürünün ilk kapsam/teknik analiz dokümanları bu repoda değil, ana çalışma
alanının `docs/analysis/qodrion/` klasöründe tutulur (local-only, henüz bu
repoya dahil edilmedi):

- `Qodrion_Kararli_Konsolide_Proje_Surec_Teknik_Analiz_v5_2_6_2.pdf`
- `Qodrion_v5_2_6_2-IS_AKISI_Yatay_Gorsel_Akis_Final_Duzeltilmis.pdf`
- `Qodrion_Urun_Gereksinim_Teknik_Tasarim_ve_Uygulama_Baslangic_Dokumani_v6_1_AI_Katmani_Gorunur_Final.pdf`
  (en güncel/yetkin referans)
