# QODR-0177 — SEC-005 (SQL injection) veri akışı (taint) izleme

Durum: **uygulandı ve doğrulandı** (2026-12-05; backend 1161/1161; **GitHub CI ve E2E koşulmadı**). Kaynak: `architecture/qodr-0166-v61-izlenebilirlik-matrisi.md`, `architecture/qodr-0155-v6-1-uyum-denetimi.md`.

## Sorun
SEC-005 yalnızca `new SqlCommand("..." + x)` biçimindeki DOĞRUDAN ifadeyi yakalıyordu: sorgu önce değişkende birleştirilirse, `StringBuilder`/`Format`/`Join` ile kurulursa, yardımcı metottan dönerse KAÇIRIYORDU; tamsayı/sabit birleştirmeleri ise yanlış pozitif üretebiliyordu. Dosya başına tek bulgu, satır numarası yoktu.

## Uygulama (`Analyzers/DataFlow/SqlTaintAnalysis`, QODR-0169 semantic derlemesi üzerinde)
- **Taint etiketleri:** `REQ` (kesin kullanıcı girdisi: `Request.Query/Form/Headers/…`, `Console.ReadLine`, Minimal API lambda parametresi), `P{i}:{ad}` (metot parametresi), `UNK` (sabit olmayan, kökeni bilinmeyen dize: alan/özellik/çözümlenemeyen çağrı).
- **Yayılım:** atama, `+=`, birleştirme, enterpolasyon, `string.Format/Concat/Join`, dize-koruyan metotlar (`Trim/Replace/ToLower…`), `StringBuilder` (akıcı zincir dahil) → `ToString`, liste `Add` → `Join`, `?:`, `??`, `await`, DTO özellikleri (`req.Name`), foreach. **Akış-duyarsız** (güvenli yön; belgeli sahte pozitif kaynağı).
- **Temizleyiciler:** sabitler (`const`, `nameof`, literal) ve **tür bilgisiyle enjekte edilemeyen tipler** (sayısal, bool, enum, Guid, DateTime…): `"… WHERE Id=" + id` (int) artık sahte pozitif değil. EF Core `FromSql`/`ExecuteSql`/`*Interpolated` parametreleştirir → **sink değil**.
- **Sink'ler:** `new SqlCommand/NpgsqlCommand/…(sql)`, `*.CommandText =/+=`, `ExecuteSqlRaw(Async)`, `FromSqlRaw`, Dapper `Query*/Execute*` (genel adlarda yalnız dinamik dize/değişken).
- **Metotlar arası (dosyalar arası dahil):** metot başına özet — hangi parametreler sink'e akar, dönüş hangi parametreye/girdiye bağlı — sabit noktaya (≤4 tur). Özel/internal yardımcı sink'leri **çağrı yerinden** ("via Yardımcı"), public/protected metotlar kendi parametreleri için raporlanır. Controller action = yüksek güven.
- **Bulgu biçimi:** **sink başına** bir bulgu, **satır numaralı**, `EvidenceType="dataflow"`, okunur iz (`parametre 'name' → 'sql' değişkeni → SQL (satır 12) [SqlCommand]`). Güven/ciddiyet: kesin girdi / action parametresi → Critical·High; public metot parametresi → Critical·Medium; yalnızca kökeni bilinmeyen dinamik dize → High·Low. >1500 dosyada dosya başına derleme (dosya içi akış).
- `SecurityAnalyzer` 2.0.0; ortak `SemanticCompilation` yardımcısı.

## Ölçüm (kabul ölçütü: pozitif/negatif korpus, sahte pozitif oranı)
**Etiketli birim korpusu (`SqlTaintAnalysisTests`): 31 zafiyetli + 26 güvenli vaka** → TP 32 · FN 0 · FP 0 · TN 26 → **recall %100, precision %100, sahte pozitif oranı %0** (korpus bizim yazdığımız vakalardır; gerçek kodda oran farklı olabilir). Vakalar: doğrudan/değişkende/enterpolasyon/Format/Concat/StringBuilder/`+=`/CommandText/EF Raw/Dapper/yardımcı zincirleri (2 seviye, sink yardımcıda)/Request/Minimal API/üçlü/`??`/Trim-ToLower/yetersiz `Replace` kaçışı/DTO/liste/foreach/async/yerel işlev/ReadLine; güvenli: sabit, parametreli, `const` bileşimi, int/Guid/DateTime/enum, `int.Parse`/`Convert`/`TryParse`, EF `FromSql*`/`ExecuteSql*`, yalnız sabitle çağrılan yardımcılar, kullanılmayan girdi.
**Korpus (29 fixture, golden-scan + `CorpusPrecisionRecallTests`):** SEC-005 değişimi yalnızca P03/P18: **kaçırılan kapandı** (P03 `UnsafeViaVariable.cs` değişkende birleştirme; P18 `SearchController` — `QueryBuilder.Where/Select` iki yardımcılı StringBuilder+Format zinciri → `CommandText`), P03 dosyaları sink başına 2 bulgu (gerçekten iki ayrı enjekte edilebilir sink: `FindUser`+`Delete(table)`, `ByCustomer`+`Purge`). **Yeni yanlış pozitif yok**; diğer 27 projede çıktı birebir aynı. Golden 175→179 bulgu; `labels.json` (P03/P18) elle güncellendi; eşikler tutuyor.

## Belgeli sınırlar (testle kilitli)
- **Alan/özellik üzerinden akış izlenmez** (`_name = n` başka metotta kullanılırsa kaçmaz; yine de alan "kökeni bilinmeyen dize" olarak düşük güvenle raporlanır).
- **Beyaz liste doğrulaması tanınmaz** (`if (!Allowed.Contains(col)) throw;` sonrası birleştirme sahte pozitif).
- **Akış-duyarsızlık:** taint'li atamadan sonra sabit yeniden atama yine bulgu üretir (güvenli yön).
- **Genel adlı çağrılar** (`Execute`/`Query`) dinamik+taint'li argümanla SQL sayılır (SQL olmayan `runner.Execute("echo "+cmd)` sahte pozitif).
- Üçüncü taraf paket tipleri çözümlenmez (NuGet başvurusu yok): sink'ler ad ile eşlenir; yansıma/delegeler/dinamik tipler izlenmez; `UNK` kökenli bulgular düşük güvenlidir.
- Metotlar arası: yalnız projede tanımlı metotlar; sanal/arayüz çağrıları çözümlenemezse özet kullanılmaz.
- Sink başına bulgu = eski dosya-başına-tek-bulgu ile **sayılar farklıdır** (raporlama/skor etkisi: aynı dosyada çok sink varsa risk skoru için bulgu sayısı artar; skor en yüksek severity'ye bakar, kategori sayımı etkilenir).

## Doğrulama (Docker)
**Backend 1161/1161** (Api 717, Worker 436, WindowsAgent 8; PostgreSQL+RabbitMQ), satır kapsamı Api %94,15 · Worker %92,79 · WindowsAgent %82,49. Yolda: araç katmanı python içinde `\n` kaçışını bozdu (test dosyası elle düzeltildi); `PostfixUnaryExpressionSyntax.Operand`. Koşulmadı: GitHub CI, E2E, mutasyon, **gerçek açık kaynak repolarda sahte pozitif oranı**.
