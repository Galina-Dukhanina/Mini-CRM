# Security Model — LocalDesk

## 1. Scope

Этот документ описывает threat model для **Этапа 1 (локальный MVP)**. Этапы 2–3 (backup/sync) потребуют отдельных дополнений.

## 2. Assets (активы)

| Asset | Критичность | Хранение |
|-------|-------------|----------|
| Client PII (имена, контакты) | High | Encrypted Room |
| ClientNote content | Critical | Encrypted Room |
| Financial data | High | Encrypted Room |
| Schedule | High | Encrypted Room |
| DB encryption key (DEK) | Critical | Wrapped in Android Keystore |
| Backup passphrase | Critical | Только в памяти пользователя |
| App lock PIN | Medium | Не используется как DEK; только gate + Keystore auth |
| Settings (non-sensitive) | Low | DataStore |
| ChangeLog metadata | Medium | Encrypted Room |

## 3. Trust boundaries

```mermaid
flowchart LR
    subgraph device [User Device TCB]
        APP[LocalDesk App]
        KS[Android Keystore]
        DB[(Encrypted DB)]
    end

    subgraph untrusted [Untrusted]
        FS[Other Apps / ADB backup]
        LOGS[Logcat / Crash reporters]
        NET[Internet]
    end

    APP --> KS
    APP --> DB
    FS -.->|blocked by encryption| DB
    APP -.->|no PII| LOGS
    APP -.->|no network MVP| NET
```

## 4. Threat actors

| Actor | Capability | Goal |
|-------|------------|------|
| T1: Thief with unlocked phone | Physical access | Read client data |
| T2: Thief with locked phone | Physical access | Extract storage |
| T3: Malware app | Storage read, overlay | Steal DB file |
| T4: Attacker with backup file | Offline | Decrypt backup |
| T5: Developer mistake | Logs, crash reports | Leak PII |
| T6: Future: server attacker | Network (Stage 2+) | Read cloud blobs |

## 5. STRIDE analysis (MVP)

| Threat | Category | Mitigation |
|--------|----------|------------|
| PII in logcat | I | No entity logging; Timber only in debug; ProGuard release |
| Unencrypted DB on disk | I | SQLCipher AES-256 |
| DEK in SharedPreferences | I | Keystore-wrapped DEK only |
| PIN brute force | D | Rate limit, exponential backoff, optional wipe (post-MVP) |
| Silent DB wipe on decrypt fail | T | Explicit recovery UI; never auto-create empty DB |
| Screenshot exfiltration | I | FLAG_SECURE on notes/contacts (configurable) |
| Android Auto Backup leaks DB | I | `android:allowBackup="false"` + data extraction rules |
| Notification shoulder surfing | I | Private notification templates by default |
| Malware reads DB file | I | Encryption; key in Keystore |
| Forgotten backup password | T | User education; no recovery (by design) |

## 6. Security controls

### 6.1. Database encryption

- **Algorithm:** SQLCipher 4 (AES-256-CBC page encryption + HMAC)
- **DEK:** 32 bytes from `SecureRandom`
- **KEK:** Android Keystore AES-256-GCM key, non-exportable
- **Wrap:** AES-GCM encrypt DEK → store ciphertext + IV in private app file (`dek.wrap`)
- **Open flow:** Unlock app → unwrap DEK → `SupportOpenHelperFactory(dek, clearPassphrase=false)` → Room open
- **Memory:** Minimize DEK lifetime; never log; avoid copying to String

### 6.2. App lock

- Methods: BiometricPrompt, device credential, app PIN (6+ digits)
- PIN **не** хешируется как sole DB key; используется для UI gate + optional Keystore user authentication
- Timeouts: 1 / 5 / 15 min, immediate on background (configurable)
- Lock state in memory; re-prompt on resume

### 6.3. Keystore invalidation

Triggers: factory reset, key invalidation, biometric enrollment change (depending on key auth config).

**Behavior:**
1. Detect `KeyPermanentlyInvalidatedException`
2. Show dedicated screen: «Ключ защиты недоступен»
3. Offer: restore from backup OR export what is readable (if partial — none)
4. Never silently reset database

### 6.4. Notifications

Default templates without: client name, phone, amounts, service names, note content.

### 6.5. Logging policy

| Allowed | Forbidden |
|---------|-----------|
| Event type codes | Entity dumps |
| UUID suffix (last 4 chars) | SQL with bind args |
| Migration version numbers | Keys, passphrases |
| Generic error classes | Backup contents |

Release: R8 + strip debug logs.

### 6.6. Android backup exclusion

`AndroidManifest.xml`:
- `android:allowBackup="false"`
- `android:fullBackupContent="@xml/backup_rules"`
- `android:dataExtractionRules="@xml/data_extraction_rules"`

Exclude: databases/, dek.wrap, cache/, exports/

### 6.7. Root / debug

- Не блокируем root (usability), но предупреждаем в Settings
- Debug builds: optional unencrypted DB **только** через explicit dev flag (never in release)

## 7. Key hierarchy

```
User PIN / Biometric
        │
        ▼ (UI unlock only)
Android Keystore Key (hardware-backed when available)
        │
        ▼ AES-GCM wrap/unwrap
Database Encryption Key (DEK) ──► SQLCipher
        │
        ▼
Backup passphrase ──► KDF ──► Backup encryption key (independent from DEK)
```

Backup key ≠ DEK: компрометация backup password не раскрывает локальный Keystore без файла backup.

## 8. Security testing requirements

| Test | Type |
|------|------|
| DB file not readable without DEK | Instrumented |
| Wrong DEK → open fails | Instrumented |
| Keystore invalidation → recovery screen | Instrumented |
| No PII in release logs | Lint / manual checklist |
| Backup rules exclude DB | Manifest test |
| Restore wrong password → DB intact | Instrumented |

## 9. Out of scope (MVP)

- Certificate pinning (no network)
- Server-side security (Stage 2+)
- Zero-knowledge claims
- Medical compliance (HIPAA) — product doesn't store clinical records

## 10. Open decisions (→ ADR)

| ID | Topic | Status |
|----|-------|--------|
| ADR-001 | Database encryption | Accepted |
| ADR-002 | Backup KDF (Argon2id vs PBKDF2) | Pending Phase 6 |
| ADR-003 | Sync encryption | Pending Stage 3 |
