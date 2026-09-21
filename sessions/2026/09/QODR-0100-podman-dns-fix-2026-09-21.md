# QODR-0100 takip — Podman Machine DNS Sorunu Teşhisi ve Çözümü

Tarih: 2026-09-21
Kaynak: QODR-0101/0102'nin önceki oturumda (2026-09-18) tamamlanamayan
`podman compose build web` doğrulaması.

## Özet

Önceki oturumda `podman compose build web`, "Alpine CDN'e özgü bir
kesinti" olarak yorumlanmıştı. Bu oturumda gerçek neden bulundu ve
çözüldü.

## Teşhis

- Windows host'tan `curl https://dl-cdn.alpinelinux.org` her zaman
  `CRYPT_E_NO_REVOCATION_CHECK` (Schannel sertifika iptal kontrolü
  hatası) veriyordu — bu, Windows'a özgü bir OCSP/CRL erişim sorunu,
  podman'ın asıl build ortamıyla (Linux VM) ilgisiz bir kanıttı.
- Gerçek sorun: `podman machine ssh -- getent hosts google.com` bile
  başarısız oluyordu (RC=2) — podman machine'in (WSL VM) DNS
  çözümlemesi TAMAMEN bozuktu, yalnızca Alpine CDN değil.
- `podman ps -a` tüm container'ların 2 gün önce (host'un muhtemel bir
  yeniden başlatması/ağ değişikliğiyle aynı zamanda) durduğunu gösterdi.

## Çözüm

`podman machine stop` + `podman machine start` — DNS çözümlemesi
düzeldi (`getent hosts google.com`/`dl-cdn.alpinelinux.org` artık
başarılı). `podman compose build web` bu kez temiz tamamlandı
(`Compiled successfully`, tüm route'lar derlendi).

## Etki

QODR-0101 ve QODR-0102'nin (`tasks/completed/`) Sonuç bölümleri
güncellendi: web değişiklikleri artık gerçek type-check ile
doğrulanmış durumda (önceden yalnızca kod incelemesiydi).

## Not

Bu, kullanıcının host/network ortamına özgü bir durumdu (muhtemelen
bir VPN bağlantısı/ağ değişikliği sonrası WSL'in DNS relay'inin
bozulması — bilinen bir WSL2 davranışı). Gelecekte benzer bir "podman
build DNS hatası" görülürse, önce `podman machine ssh -- getent hosts
google.com` ile podman machine'in DNS'inin genel olarak çalışıp
çalışmadığı kontrol edilmeli; çalışmıyorsa `podman machine stop`+`start`
genellikle yeterli.
