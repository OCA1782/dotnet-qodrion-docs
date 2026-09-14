## QODR-0050 — Worker Patch Şablonları + Dry-Run Doğrulama Job'u

Tür: Feature
Öncelik: High
Tahmini efor: 1.5 gün
Parent: QODR-0047 (Sprint 7 planı)
Bağımlılık: QODR-0048 (DB şeması + uygunluk kataloğu)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`src/Qodrion.Worker`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 11, 14 — `DryRunValidationJob`):
Gerçek dosyaya erişip (yalnızca Worker'da mümkün) 3 şablondan birine
göre bir patch/diff üretmek ve syntax-parse ile doğrulamak. "Patch
uygulanmış gibi sunulmaz" — başarısız bir dry-run asla başarılı gibi
raporlanmaz.

Mevcut durum:
- Worker'da remediation ile ilgili hiçbir kod yok. Mesajlaşma
  sözleşmesi (`Messaging/ScanMessages.cs` deseni) henüz remediation
  için tanımlı değil.

Kapsam:
- `Messaging/RemediationMessages.cs`: `RemediationDryRunRequested(Guid
  PatchRunId, string Path, IReadOnlyList<RemediationFindingInfo>
  Findings)` (`RemediationFindingInfo(Guid FindingId, string RuleId,
  string FilePath, int? LineStart, int? LineEnd)`),
  `RemediationDryRunCompleted(Guid PatchRunId, string Status, string?
  DiffText, string? ValidationDiagnostics)`.
- `Remediation/PatchTemplateRegistry.cs`: 3 şablon —
  - `SecretPlaceholder` (`QD-DOTNET-SEC-001`): `FilePath`'teki
    `LineStart` satırını `Environment.GetEnvironmentVariable(...)`
    okuyan bir satırla değiştirir.
  - `DockerfileUser` (`QD-DOCKER-SEC-001`): Dockerfile'a `USER app`
    satırı ekler (son stage'e).
  - `TestSkeleton` (`QD-DOTNET-TEST-001`/`002`): İlgili servis için
    yeni bir `{Servis}Tests.cs` iskelet dosyası oluşturur (xUnit).
  Her şablon, orijinal/değiştirilmiş içerik + basit bir unified-diff
  metni üretir (genel bir diff kütüphanesi kullanılmaz — değişiklikler
  yeterince lokalize olduğu için elle üretilen hunk formatı yeterli).
- `Remediation/DryRunValidator.cs`: `.cs` dosyaları için
  `CSharpSyntaxTree.ParseText` ile syntax-parse (hata varsa
  `DryRunFailed`); `.cs` olmayan dosyalar (Dockerfile) için temel
  well-formedness kontrolü (ör. satırın başarıyla eklendiği doğrulanır).
  **Gerçek `dotnet build` çalıştırılmaz** (QODR-0047 mimari kararı).
- `RemediationWorker.cs`: `BackgroundService`, `RemediationDryRunRequested`
  tüketir, ilgili şablonu bulup uygular, `DryRunValidator` ile doğrular,
  `RemediationDryRunCompleted` yayınlar. Worker'ın diğer akışlarıyla
  (`Worker.cs`, `ScanWorker.cs`) aynı resilient retry deseni.
- `Program.cs` (Worker): `AddHostedService<RemediationWorker>()`.

Kapsam dışı:
- Api tarafı (dry-run tetikleme endpoint'i, sonuç consumer — QODR-0051).

Kabul kriterleri:
1. `SecretPlaceholder` şablonu, fixture bir dosyada belirtilen satırı
   doğru şekilde değiştirir; sonuç geçerli C# syntax'ıdır (Roslyn parse
   hatasız).
2. `DockerfileUser` şablonu, Dockerfile'a `USER` satırını doğru
   ekler.
3. `TestSkeleton` şablonu, geçerli C# syntax'ına sahip yeni bir test
   dosyası içeriği üretir.
4. Bilerek bozuk bir şablon çıktısı (syntax hatası enjekte edilmiş)
   `DryRunValidator` tarafından `DryRunFailed` olarak tespit edilir.
5. `RemediationWorker`, fixture bir `RemediationDryRunRequested`
   mesajını işleyip doğru `RemediationDryRunCompleted` yanıtı üretir
   (gerçek RabbitMQ olmadan, doğrudan çağrılabilir bir statik/saf
   metotla test edilir — `ScanOrchestrator` deseniyle tutarlı).

Doğrulama:
- `dotnet test` — geçici klasörlerde (`Directory.CreateTempSubdirectory`)
  fixture dosyalarla şablon/validator testleri (Sprint 2'deki analyzer
  fixture deseniyle tutarlı).

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır
