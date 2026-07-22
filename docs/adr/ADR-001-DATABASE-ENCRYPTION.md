# ADR-001: Database Encryption

**Status:** Accepted  
**Date:** 2026-07-22  
**Deciders:** Architecture team  
**Context:** LocalDesk MVP (Этап 1)

## Context

LocalDesk хранит PII клиентов, финансовые данные и чувствительные заметки локально. Требования:

- Шифрование at rest
- Ключ не основан на предсказуемом PIN
- Keystore для защиты ключа
- Не создавать пустую БД при ошибке расшифровки
- Room без built-in encryption
- Без самодельной криптографии

## Decision

Использовать **SQLCipher for Android** (`net.zetetic:sqlcipher-android`) с интеграцией в Room через `SupportOpenHelperFactory`, с **DEK (Database Encryption Key)**, обёрнутым через **Android Keystore**.

### Rejected alternatives

| Alternative | Reason rejected |
|-------------|-----------------|
| Room without encryption | Insufficient for PII at rest |
| SQLDelight + custom encryption | Higher migration cost; Room requirement in spec |
| EncryptedSharedPreferences for all data | Not suitable for relational CRM data |
| Legacy `android-database-sqlcipher` | Deprecated; replaced by `sqlcipher-android` |
| File-level encryption only | Room/SQLite expect transparent page encryption |
| PIN-derived DEK | Violates requirement; PIN too low entropy |

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Application                          │
├─────────────────────────────────────────────────────────┤
│  AppLock (PIN/Biometric) ──► UI gate only               │
├─────────────────────────────────────────────────────────┤
│  DatabaseKeyManager                                     │
│    generateDek(): 32 bytes SecureRandom                 │
│    wrapDek(dek): Keystore AES-256-GCM → dek.wrap file   │
│    unwrapDek(): requires unlock + valid Keystore key    │
├─────────────────────────────────────────────────────────┤
│  Room.databaseBuilder()                                 │
│    .openHelperFactory(SupportOpenHelperFactory(dek))    │
├─────────────────────────────────────────────────────────┤
│  SQLCipher encrypted SQLite (localdesk.db)              │
└─────────────────────────────────────────────────────────┘
```

## Implementation details

### 1. Library

```kotlin
// gradle/libs.versions.toml — verify on Phase 1 sync
// sqlcipher = "4.17.0"  (github.com/sqlcipher/sqlcipher-android/releases)
// room = "2.8.4"        (developer.android.com/jetpack/androidx/releases/room)
```

```kotlin
System.loadLibrary("sqlcipher")

val factory = SupportOpenHelperFactory(
    dek,
    null,       // SQLiteDatabaseHook — null for default
    false       // clearPassphrase = false (Room lazy open reuses factory)
)
```

> **Critical:** Do NOT zero `dek` byte array while factory may reopen connection (see Zetetic/Room discussions). Clear only on app process death or explicit DB close.

### 2. DEK lifecycle

| Event | Action |
|-------|--------|
| First install | Generate DEK, wrap, store; create encrypted DB |
| App unlock | Unwrap DEK to memory, open Room |
| App background + lock timeout | Close Room, clear DEK reference |
| Keystore invalidation | Show recovery; do NOT regenerate silently |

### 3. dek.wrap file format

```text
[version:1 byte][iv:12 bytes][ciphertext+tag:variable]
```

Stored in `context.filesDir` (not external storage).

### 4. Keystore key spec

```kotlin
KeyGenParameterSpec.Builder(
    KEY_ALIAS,
    KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT
)
    .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
    .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
    .setKeySize(256)
    .setUserAuthenticationRequired(false) // App lock is separate gate
    // Optional Phase 7: setUserAuthenticationRequired(true) with timeout
    .build()
```

**Note:** App PIN validates user; Keystore key protects DEK at rest from offline file extraction without app code execution.

### 5. Error handling

```kotlin
sealed class DatabaseOpenResult {
    data class Success(val db: LocalDeskDatabase) : DatabaseOpenResult()
    data object DecryptionFailed : DatabaseOpenResult()
    data object KeystoreInvalidated : DatabaseOpenResult()
    data object FirstRun : DatabaseOpenResult()
}
```

`DecryptionFailed` / `KeystoreInvalidated` → Navigate to `RecoveryScreen`:
- Restore from backup
- Contact support (no data upload)
- **Never** `fallbackToDestructiveMigration` or delete DB automatically

### 6. Room configuration

```kotlin
Room.databaseBuilder(context, LocalDeskDatabase::class.java, dbPath)
    .openHelperFactory(sqlCipherFactory)
    // .addMigrations(MIGRATION_1_2) — explicit only
    .build()
// NO fallbackToDestructiveMigration()
```

## Security properties

| Property | Achieved |
|----------|----------|
| Confidentiality at rest | ✅ AES-256 (SQLCipher) |
| Key not in source/BuildConfig | ✅ |
| Key not in SharedPreferences plaintext | ✅ |
| PIN ≠ DEK | ✅ |
| Offline file theft protection | ✅ (encrypted pages) |
| Zero-knowledge | ❌ Not claimed |

## Testing requirements (Phase 1)

1. **EncryptedDatabaseNotPlaintextTest** — read file header, assert not `SQLite format 3`
2. **OpenWithoutDekFailsTest** — wrong 32-byte array → exception
3. **KeystoreInvalidationRecoveryTest** — simulate → recovery UI, file preserved
4. **FactoryReuseTest** — reopen after first query succeeds with `clearPassphrase=false`

## Consequences

### Positive

- Industry-proven encryption
- Room API unchanged for DAO layer
- Clear separation PIN vs DEK

### Negative

- APK size increase (native libs per ABI)
- Slightly slower DB open
- Instrumented tests required (no JVM SQLCipher easily)
- Backup requires separate password layer (see BACKUP_FORMAT.md)

## References

- [sqlcipher-android README](https://github.com/sqlcipher/sqlcipher-android)
- [Room releases](https://developer.android.com/jetpack/androidx/releases/room)
- [Android Keystore](https://developer.android.com/privacy-and-security/keystore)
- LocalDesk SECURITY_MODEL.md

## Follow-up ADRs

- ADR-002: Backup KDF selection (Phase 6)
- ADR-003: Sync encryption (Stage 3)
