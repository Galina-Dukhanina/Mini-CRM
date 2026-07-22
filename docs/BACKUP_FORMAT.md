# Backup Format — LocalDesk

## 1. Обзор

Ручная резервная копия (Этап 1) — **версионированный зашифрованный архив**, создаваемый через Storage Access Framework (SAF).

Расширение файла: `.localdesk`

> **Предупреждение пользователю:** «Если устройство будет потеряно или повреждено, данные можно восстановить только из созданной вами резервной копии.»

## 2. Архивная структура

ZIP archive (store/compress):

```text
backup.localdesk (ZIP)
├── manifest.json          # plaintext metadata + integrity
├── database.enc           # encrypted SQLite file (SQLCipher format)
├── settings.enc           # optional encrypted DataStore snapshot
└── attachments/           # reserved for future; empty in MVP
    └── .keep
```

## 3. manifest.json

```json
{
  "formatVersion": 1,
  "schemaVersion": 1,
  "createdAt": "2026-07-22T10:30:00Z",
  "appVersion": "1.0.0",
  "deviceId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "contentHash": "sha256:base64...",
  "encryption": {
    "algorithm": "AES-256-GCM",
    "kdf": "PBKDF2-HMAC-SHA256",
    "kdfIterations": 600000,
    "salt": "base64...",
    "nonce": "base64..."
  },
  "files": [
    {
      "path": "database.enc",
      "sizeBytes": 1234567,
      "sha256": "hex..."
    },
    {
      "path": "settings.enc",
      "sizeBytes": 4096,
      "sha256": "hex..."
    }
  ]
}
```

| Поле | Описание |
|------|----------|
| formatVersion | Версия формата backup (не schema Room) |
| schemaVersion | Room DB version на момент backup |
| deviceId | Анонимный UUID установки (не IMEI, не Android ID) |
| contentHash | HMAC-SHA256 over all file hashes + manifest canonical form |
| encryption | Параметры KDF для backup password |

**ADR-002 (Phase 6):** рассмотреть Argon2id как preferred KDF; PBKDF2 — fallback для совместимости.

## 4. Шифрование содержимого

### 4.1. Backup password

- Задаётся пользователем при каждом backup (или сохраняется в password manager пользователя — не в app)
- Минимум 8 символов; рекомендация 12+
- **Не хранится** в приложении, Keystore, сервере
- Забыт → восстановление **невозможно** (explicit UX)

### 4.2. Backup Encryption Key (BEK)

```
BEK = KDF(backup_password, salt, params)
```

Each file (`database.enc`, `settings.enc`):

```
ciphertext = AES-256-GCM(BEK, nonce, plaintext)
output = nonce || ciphertext || auth_tag
```

### 4.3. database.enc content

Plaintext перед шифрованием backup = raw SQLCipher database file (already encrypted with DEK).

**Двойной слой:**
1. DEK + SQLCipher — защита at rest на устройстве
2. BEK — защита backup файла offline

Компрометация backup password не раскрывает DEK без Keystore device.

## 5. Integrity

1. Per-file SHA-256 в manifest
2. `contentHash` = HMAC-SHA256(manifest_key, canonical_json(files))
3. `manifest_key` = HKDF(BEK, "manifest-integrity")

При restore:
1. Parse manifest
2. Derive BEK from password + salt
3. Verify contentHash
4. Verify each file sha256
5. Decrypt database.enc → temp file
6. Validate SQLCipher header / pragma cipher_version

Любая ошибка → **abort**, текущая DB не тронута.

## 6. Restore flow

```mermaid
sequenceDiagram
    participant U as User
    participant A as App
    participant FS as SAF
    participant T as Temp dir
    participant DB as Current DB

    U->>A: Select backup file
    U->>A: Enter password
    A->>A: Verify manifest + decrypt
    A->>T: Write decrypted candidate DB
    A->>DB: Create local safety snapshot
    A->>DB: Atomic swap (rename)
    A->>A: Reopen Room, verify schema
    alt Success
        A->>U: Restore complete
    else Failure
        A->>DB: Rollback from safety snapshot
        A->>U: Error, data preserved
    end
```

### Safety snapshot

Before replace:
- Copy current `localdesk.db` + WAL → `files/pre_restore_snapshot/` 
- Only delete snapshot after successful reopen + user confirmation OR after 7 days

## 7. Wrong password behavior

- KDF derive → decrypt → GCM auth fail
- Show: «Неверный пароль или повреждённый файл»
- Current DB: **unchanged**
- No partial writes

## 8. Version migration

| formatVersion | Changes |
|---------------|---------|
| 1 | Initial: manifest + database.enc + settings.enc |

Room schema migration happens **after** restore, on app startup, via normal Room migrations.

## 9. CSV / ICS (не backup)

Обычный экспорт — **незашифрованный**, отдельный flow:

| Format | Content | Notes excluded default |
|--------|---------|------------------------|
| clients.csv | Client fields | ✅ |
| payments.csv | Payment fields | N/A |
| appointments.csv | Appointment fields | N/A |
| calendar.ics | VEVENT | Client name optional toggle |

Warning dialog обязателен.

## 10. Stage 2 (Cloud backup) — preview

- Same `.localdesk` blob uploaded
- Server stores opaque blob
- No password on server
- Encryption keys never leave device unwrapped
- Detailed in separate ADR when Stage 2 starts

## 11. Test matrix

| Case | Expected |
|------|----------|
| Valid backup + password | Full restore |
| Wrong password | Fail, DB intact |
| Truncated file | Fail at hash verify |
| Tampered database.enc | GCM auth fail |
| Newer formatVersion | «Update app» message |
| Restore older schemaVersion | Room migration on open |
