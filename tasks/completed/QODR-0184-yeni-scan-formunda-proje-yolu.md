# QODR-0184 — "Yeni Scan" formunda projenin yolu hazır gelsin

Durum: **uygulandı ve doğrulandı** (2026-12-07). Kaynak: kullanıcı geri bildirimi — "burada seçili projeye ait yol seçili gelmeli, istenirse değiştirilebilir olmalı".

## Kısıt ve karar
Yerel klasör yolu sunucuda **açık metin tutulmaz** (yalnızca `LocalPathHash`; QODR-0151 gizlilik kararı), bu yüzden form sunucudan doldurulamaz. Çözüm: son kullanılan yol **yalnızca bu tarayıcıda** (`localStorage`, proje başına anahtar `qodrion_project_path:<id>`) hatırlanır; sunucu tarafı gizlilik kararı değişmedi. Alternatif (yolu DB'ye açık metin yazmak) ayrı bir karar olarak sunuldu, uygulanmadı.

## Değişiklikler
| Parça | İçerik |
|---|---|
| `web/lib/project-source.ts` | `getRememberedProjectPath` / `rememberProjectPath` (SSR/depolama hatasına dayanıklı; boş yol kaydedilmez; Git URL'si hatırlanmaz) |
| `projects/new` | Başarılı oluşturmada yerel yol proje id'siyle hatırlanır |
| `projects/[id]/scan/new` | Yol input'u hatırlanan yolla gelir (değiştirilebilir, Gözat çalışır); durum notu ("son kullanılan klasör getirildi" / "yol değiştirildi" / "bu tarayıcıda kayıtlı yol yok"); başarılı taramadan sonra kullanılan yol hatırlanır; proje Git kaynaklıysa Git sekmesi varsayılan açılır |

## Doğrulama
- Web vitest **463/463** (yeni `scan-prefill.test.tsx` 4 test); `tsc` + `eslint` temiz; web yığını yeniden derlendi.
- **Koşulmadı:** tarayıcıda görsel doğrulama, E2E, GitHub CI (faturalama).

## Sınırlar
- Bu özellikten önce oluşturulmuş projeler (ör. `test1`) için yol bilinmez: ilk taramada bir kez seçilir, sonra hatırlanır.
- Tarayıcı verisi silinirse/başka tarayıcı kullanılırsa kayıt yoktur.
