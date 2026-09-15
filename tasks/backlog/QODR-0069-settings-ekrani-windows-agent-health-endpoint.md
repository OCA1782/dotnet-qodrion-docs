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
