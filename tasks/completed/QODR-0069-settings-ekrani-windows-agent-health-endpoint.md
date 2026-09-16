## QODR-0069 — Settings Ekranı (RBAC/Retention/Policy/Windows Agent Durumu) + Yeni Backend Endpoint'i

Tür: Feature
Öncelik: High
Tahmini efor: 1.5 gün
Parent: QODR-0065 (Sprint 10 planı)
Bağımlılık: Sprint 9 (QODR-0060-0064, foundation)

Repository:
- Code: `C:/PROJECTS/dotnet-qodrion` (`web/`, `src/Qodrion.Api/`,
  `src/Qodrion.WindowsAgent/`)
- Docs: `C:/PROJECTS/docs/qodrion`

Talep (v6.1 bölüm 4, ekran 12):
Kullanıcı/RBAC yönetimi, retention config görünümü, policy view,
Windows Agent durumu (health) — Admin-only.

Mevcut durum (backend):
- **Kullanıcı/RBAC**: `GET /api/users`, `POST /api/users`, `PATCH
  /api/users/{id}/role`, `PATCH /api/users/{id}/status` — hepsi
  `AdminOnly`, hazır.
- **Policy**: `GET /api/policies/active` (aktif pack + tüm kurallar,
  enabled/disabled durumu), `PATCH /api/policies/rules/{ruleId}`
  (enable/disable, disable için `Reason` zorunlu) — `AdminOnly`, hazır.
- **Retention**: Backend'de `ReportRetentionJob`/`PromptRunRetentionJob`/
  `PatchRunRetentionJob` periyodik çalışıyor (180 gün sabit), ama
  yapılandırmayı/son çalışma zamanını dışa açan bir endpoint yok.
- **Windows Agent durumu**: **Hiçbir endpoint yok.** Bu görev, minimal
  bir "heartbeat" mekanizması tasarlayıp uygular (aşağıya bkz.).

### Mimari karar — Windows Agent heartbeat mekanizması (bu görevde tasarlanır)

Agent, doğrudan bir HTTP bağlantısı ile Api'ye konuşmaz (yalnızca
RabbitMQ üzerinden Worker ile — QODR-0057). Windows Agent'ın
"bağlı/görülebilir" olup olmadığını Api'nin bilmesi için:

- `Qodrion.WindowsAgent`: `WindowsAgentWorker`'a (veya ayrı küçük bir
  `HeartbeatPublisher` `BackgroundService`'ine) periyodik (ör. 30
  saniyede bir) `WindowsAgentHeartbeat(DateTime SentAtUtc)` mesajı
  yayınlama eklenir — yeni bir kuyruk: `windowsagent.heartbeat`.
- `Qodrion.Api` (Worker değil — heartbeat'in DB'ye yazılması gerektiği
  ve Api zaten DB'ye erişebildiği için doğrudan Api tarafında
  tüketilir, Worker üzerinden röle gerekmez): yeni
  `Messaging/WindowsAgentHeartbeatConsumer.cs`, tek satırlık bir
  `WindowsAgentStatus` tablosu (`Id`, `LastHeartbeatAtUtc`) — her
  heartbeat'te upsert edilir.
- `GET /api/windows-agent/status` (AdminOnly) — `{ Connected: bool,
  LastHeartbeatAtUtc: DateTime? }`; `Connected`, son heartbeat'in
  makul bir eşik (ör. 2 dakika — 30sn aralığın ~4 katı, ağ
  gecikmesine tolerans) içinde olup olmadığına göre hesaplanır.

Kapsam:
- Yukarıdaki heartbeat mekanizmasının uygulanması (Agent + Api).
- `(app)/settings` sayfası, sekmeli (Tabs — shadcn) bir yapı:
  - **Users**: kullanıcı tablosu, yeni kullanıcı oluşturma (Dialog),
    rol değiştirme (Select), aktif/pasif toggle.
  - **Policy**: kural listesi (RuleId, Category, Severity, enabled
    toggle — disable edilirken Reason zorunlu Dialog).
  - **Retention**: statik bilgi metni (raporlar/PromptRun/PatchRun
    kayıtlarının 180 gün sonra otomatik silindiği) — dinamik
    yapılandırma yok.
  - **Windows Agent**: `GET /api/windows-agent/status`'u TanStack Query
    ile polling eder (ör. 30sn); "Connected" (yeşil Badge) veya "Not
    connected — last seen X ago / never" gösterir.

Kapsam dışı:
- Dinamik retention yapılandırması (yukarıda gerekçelendirildi).
- Windows Agent'ı UI'dan uzaktan başlatma/durdurma (yalnızca
  salt-okunur durum görüntüleme).

Kabul kriterleri:
1. Admin, kullanıcı oluşturabilir/rolünü değiştirebilir/aktif-pasif
   yapabilir; değişiklikler gerçek `Users` API'sini kullanır.
2. Admin, bir policy kuralını (gerekçe girerek) disable/enable
   edebilir; değişiklik gerçek `GET /api/policies/active` ile
   doğrulanabilir.
3. Windows Agent çalışırken (gerçek Podman + native Agent ile) Settings
   ekranı "Connected" gösterir; Agent durdurulduktan ~2 dakika sonra
   "Not connected" gösterir.
4. Reviewer/Approver/Viewer rolündeki bir kullanıcı için Settings
   ekranı nav'da görünmez (backend zaten `AdminOnly` ile kısıtlıyor).

Doğrulama:
- `dotnet test` — yeni `WindowsAgentHeartbeatConsumer` için test
  edilebilir statik `HandleMessage`/`HandleMessageAsync` (mevcut
  consumer desenleriyle tutarlı), yeni endpoint için entegrasyon testi.
- `npm run build`.
- Gerçek Podman stack + native Windows Agent ile uçtan uca manuel
  doğrulama (QODR-0057'deki yönteme benzer): Agent çalışırken/
  durdurulduktan sonra Settings ekranının doğru durumu gösterdiği
  doğrulanır.

Git izinleri:
- Değişiklik: Evet
- Commit: Evet (kullanıcı onayıyla)
- Push: Evet (kullanıcı onayıyla)
- Branch/PR/Merge/Rebase: Hayır

## Sonuç

### Uygulanan — Windows Agent heartbeat mekanizması

- **`Qodrion.WindowsAgent`**: yeni `HeartbeatPublisher` (`BackgroundService`)
  — 30 saniyede bir `windowsagent.heartbeat` kuyruğuna
  `WindowsAgentHeartbeat(SentAtUtc)` yayınlar (her yayında yeni bir
  bağlantı açılıp kapatılır — düşük frekanslı bir sinyal için kalıcı
  bağlantı yönetiminden daha basit/dayanıklı). `RabbitMqOptions`'a
  yeni kuyruk sabiti eklendi.
- **`Qodrion.Api`**: yeni `WindowsAgentHeartbeatConsumer`
  (`RemediationResultConsumer`'daki desenle birebir tutarlı —
  `IServiceScopeFactory` ile scope başına DbContext, statik/test
  edilebilir `HandleMessageAsync`), yeni tek satırlık
  `WindowsAgentStatus` entity'si (+ `AddWindowsAgentStatus` migration'ı),
  `GET /api/windows-agent/status` (`AdminOnly`) — `Connected`, son
  heartbeat'in 2 dakika (30sn aralığın ~4 katı) içinde olup olmadığına
  göre hesaplanır.

### Uygulanan — Settings ekranı

- **`web/lib/api.ts`**: Users (`listUsers`/`createUser`/
  `updateUserRole`/`updateUserStatus`), Policy (`getActivePolicy`/
  `updatePolicyRule`), Windows Agent (`getWindowsAgentStatus`) için
  fonksiyonlar; `web/lib/queries/use-{users,policy,windows-agent-status}.ts`.
- **`web/components/ui/tabs.tsx`** (yeni): `@radix-ui/react-tabs` ile
  shadcn "new-york" stiline uygun Tabs bileşeni.
- **`web/app/(app)/settings/page.tsx`** (yeni): Admin-only, 4 sekme
  (`components/settings/{users,policy,retention,windows-agent}-tab.tsx`):
  - **Users**: tablo, rol Select (inline PATCH), aktif/pasif toggle,
    "Yeni Kullanıcı" Dialog'u (gerçek `POST`).
  - **Policy**: aktif pack + tüm kurallar tablosu, Enable/Disable
    (Disable için Reason zorunlu inline form — Remediation Plan
    reddetme deseniyle tutarlı).
  - **Retention**: statik bilgi metni (dinamik yapılandırma kapsam
    dışı).
  - **Windows Agent**: `GET /api/windows-agent/status`'u 30sn'de bir
    polling eden Connected/Not connected rozeti + "son görülme".
- **`(app)/layout.tsx`**: rol bazlı "Settings" nav linki (yalnızca
  Admin).

### Doğrulama

- `dotnet build` (Api + WindowsAgent): 0 hata.
- `dotnet test tests/Qodrion.Api.Tests`: **192/192 geçti** (6 yeni
  test: `WindowsAgentHeartbeatConsumerTests` — upsert/no-duplicate-row
  mantığı; `WindowsAgentStatusEndpointsTests` — heartbeat yok/güncel/
  bayat senaryoları + Admin-only 403 kontrolü).
- `dotnet ef migrations add AddWindowsAgentStatus` + `dotnet ef
  database update`: gerçek Postgres'e uygulandı.
- `podman compose build web`: başarılı, 0 tip/derleme hatası.
- **Gerçek uçtan uca doğrulama (native Windows Agent + gerçek Podman
  stack)**: `dotnet run --project src/Qodrion.WindowsAgent` bu
  makinede native olarak çalıştırıldı (gerçek RabbitMQ kimlik
  bilgileriyle — appsettings.json'daki varsayılan guest/guest yerine
  .env'deki gerçek qodrion/changeme). Gerçek bir heartbeat yayınlandı,
  Api'nin consumer'ı gerçekten tükettі, `GET /api/windows-agent/status`
  gerçekten `Connected: true` + gerçek bir timestamp döndürdü. Süreç
  durdurulup ~3 dakika beklendikten sonra gerçekten `Connected: false`
  oldu — hem `curl` hem gerçek tarayıcıda (Claude in Chrome) Settings
  ekranının Windows Agent sekmesinde doğrulandı.
- Gerçek tarayıcıda, Admin ile: yeni bir kullanıcı ("Settings Test
  User") gerçekten oluşturuldu, rolü Select ile Reviewer'a
  değiştirildi (gerçek `PATCH`, API'den doğrulandı), bir kullanıcı
  Aktif/Pasif arası geçirildi; bir policy kuralı (`QD-DOCKER-SEC-002`)
  gerçek bir gerekçeyle disable edilip tekrar enable edildi.
- Viewer rolüyle: "Settings" ve "Audit Log" nav linkleri gizliydi;
  `/settings`'e doğrudan gidildiğinde nazik bir "Admin rolü gereklidir"
  mesajı gösterildi (çökme yok).

| # | Kabul kriteri | Durum |
|---|---|---|
| 1 | Admin kullanıcı oluşturabilir/rol değiştirebilir/aktif-pasif yapabilir | ✅ gerçek API çağrılarıyla |
| 2 | Admin policy kuralını (gerekçeyle) disable/enable edebilir | ✅ `GET /api/policies/active` ile doğrulandı |
| 3 | Windows Agent çalışırken Connected, durunca ~2dk sonra Not connected | ✅ gerçek native Agent süreciyle uçtan uca doğrulandı |
| 4 | Reviewer/Approver/Viewer için Settings nav'da görünmez | ✅ (Viewer ile test edildi; rol kontrolü tek bir `=== "Admin"` eşleşmesi olduğundan Reviewer/Approver için de aynı kod yolu geçerli) |

### Ek not: Windows Agent gerçek RabbitMQ kimlik bilgileri

`src/Qodrion.WindowsAgent/appsettings.json`'daki varsayılan
RabbitMq kullanıcı adı/şifresi (`guest`/`guest`), bu ortamdaki gerçek
RabbitMQ konteynerinin kimlik bilgileriyle (`.env`: `qodrion`/
`changeme`) eşleşmiyor — bu, QODR-0057'den beri var olan, bu görevde
düzeltilmeyen (kapsam dışı) bir gözlemdir. Native Agent'ı çalıştırırken
`RabbitMq__Username`/`RabbitMq__Password` ortam değişkenleriyle
ezildi; gerçek bir dev/prod ortamında bu, `appsettings.Development.json`
veya ortam değişkenleriyle yapılandırılması gereken normal bir
adımdır.
