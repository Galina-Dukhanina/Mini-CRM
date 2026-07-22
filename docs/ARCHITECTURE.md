# Architecture — LocalDesk

## 1. Краткое понимание продукта

LocalDesk — однопользовательский local-first диспетчер: клиенты, расписание, задачи, деньги и «что делать сегодня». Данные живут на устройстве в зашифрованной Room-базе. Сеть — только opt-in на Этапах 2–4.

## 2. Архитектурные противоречия и риски

| # | Противоречие / риск | Решение |
|---|---------------------|---------|
| 1 | **Полная модульность vs скорость MVP** — 12+ feature-модулей увеличивают время Фазы 1 | Упрощённая структура на старте; границы слоёв сохраняются внутри пакетов; вынос в модули по вертикальным срезам |
| 2 | **SQLCipher + Room + Keystore** — lazy open, `clearPassphrase`, invalidation Keystore | ADR-001; прототип и instrumented-тест до бизнес-логики; явный экран восстановления |
| 3 | **Повторяющиеся встречи** — сложная доменная логика (edit one / future / series) | Отдельный domain-сервис `RecurrenceEngine`; materialized instances + `RecurrenceSeries` |
| 4 | **Пакеты + встречи + оплаты** — риск двойного учёта | Единый `LedgerService` / use cases с транзакциями; idempotency по связям |
| 5 | **Free tier (10 клиентов) vs «экспорт нельзя блокировать»** | Ограничение только на создание новых ACTIVE; просмотр и экспорт всегда |
| 6 | **WorkManager vs точные напоминания** | Точные alarm только для напоминаний о встречах; batch-задачи через WorkManager |
| 7 | **Заметки клиента** — высокая чувствительность | Отдельная таблица; исключены из CSV по умолчанию, уведомлений, логов |
| 8 | **Room 2.x vs Room 3.x** | Room **2.8.4** (stable) на MVP; миграция на 3.x — отдельное ADR после стабилизации |
| 9 | **Имя репозитория Mini-CRM vs бренд LocalDesk** | Кодовое имя пакета `com.localdesk.app`; репозиторий — Mini-CRM |

## 3. Архитектурная схема

```mermaid
flowchart TB
    subgraph presentation [Presentation]
        UI[Compose Screens]
        VM[ViewModels]
    end

    subgraph domain [Domain]
        UC[Use Cases]
        DM[Domain Models]
        ENT[EntitlementProvider]
    end

    subgraph data [Data Local]
        REPO[Repositories]
        DAO[Room DAOs]
        DB[(Encrypted SQLite)]
        DS[DataStore Prefs]
    end

    subgraph crosscut [Cross-cutting]
        SEC[Security Keystore Lock]
        NOTIF[Notifications WorkManager]
        IO[Import Export Backup]
    end

    UI --> VM
    VM --> UC
    UC --> REPO
    UC --> ENT
    REPO --> DAO
    REPO --> DS
    DAO --> DB
    SEC --> DB
    NOTIF --> REPO
    IO --> DB
    IO --> SEC
```

**Правила потока данных (UDF):**

```
UI → Event → ViewModel → UseCase → Repository → DAO/DS
DAO/DS → Flow → Repository → UseCase → UiState → UI
```

- UI не вызывает DAO
- DAO без бизнес-правил
- Domain не зависит от Android Context
- Сетевой слой не входит в `:core:*` на Этапе 1

## 4. Структура модулей

### 4.1. MVP (Фазы 1–2) — упрощённая

```text
Mini-CRM/
├── app/                      # Application, Navigation, Hilt, feature wiring
├── core/
│   ├── model/                # Domain types, enums, Money, errors
│   ├── database/             # Room entities, DAOs, migrations, schema export
│   ├── security/             # Keystore, SQLCipher key, app lock
│   ├── designsystem/         # Theme, typography, components
│   ├── common/               # Result, dispatchers, date/money utils
│   └── testing/              # Fakes, test rules, fixtures
├── docs/
└── gradle/
    └── libs.versions.toml    # Version catalog (единый источник версий)
```

Feature-код на Фазах 1–2 живёт в `app` в пакетах:

```text
com.localdesk.app.feature.{today,clients,calendar,...}
```

### 4.2. Целевая структура (Фазы 3–7)

```text
feature:onboarding
feature:today
feature:clients
feature:calendar
feature:appointments
feature:tasks
feature:payments
feature:packages
feature:analytics      # forecast + at-risk (не внешняя аналитика)
feature:settings
feature:importexport
feature:security       # lock screen UI
core:notifications
core:backup
```

Вынос: после стабилизации вертикального среза, начиная с `feature:clients` и `feature:today`.

## 5. Слои и ответственность

| Слой | Ответственность |
|------|-----------------|
| **Presentation** | Compose UI, `UiState` (Loading/Content/Empty/Error), навигация |
| **Domain** | Use cases, валидация, бизнес-правила, typed errors |
| **Data** | Repository impl, mapping Entity ↔ Domain, транзакции |
| **Core:security** | Key management, BiometricPrompt, lock timeout |
| **Core:database** | Room, migrations, ChangeLog writer |

### Состояния экрана

```kotlin
sealed interface ScreenState<out T> {
    data object Loading : ScreenState<Nothing>
    data class Content<T>(val data: T) : ScreenState<T>
    data object Empty : ScreenState<Nothing>
    data class Error(val error: AppError) : ScreenState<Nothing>
}
```

### Типизированные ошибки

```kotlin
sealed interface AppError {
    data object DatabaseLocked : AppError
    data object DecryptionFailed : AppError
    data class Validation(val field: String, val reason: String) : AppError
    // ...
}
```

Исключения — для truly exceptional cases (OOM, programmer error), не для валидации формы.

## 6. minSdk: API 26

| Критерий | API 26+ |
|----------|---------|
| Notification channels | Обязательны с API 26 |
| Keystore | AES-GCM, strongbox optional на новых устройствах |
| BiometricPrompt | Unified API с API 28; fallback через Credential/lock на 26–27 |
| Охват устройств (2026) | >95% активных устройств в РФ |
| SQLCipher native libs | Стабильная поддержка arm64-v8a, armeabi-v7a |

**compileSdk / targetSdk:** актуальный stable SDK на момент Фазы 1 (проверить Android Studio SDK Manager).

## 7. Зависимости

Версии фиксируются в `gradle/libs.versions.toml`. Перед добавлением — сверка с официальными release notes.

| Зависимость | Версия (на 2026-07) | Назначение | Источник | Лицензия | Приватность |
|-------------|---------------------|------------|----------|----------|-------------|
| Kotlin | 2.1.x (stable) | Язык | [kotlinlang.org](https://kotlinlang.org/docs/releases.html) | Apache 2.0 | Нет сети |
| AGP | 8.9.x (stable) | Сборка | [developer.android.com](https://developer.android.com/build/releases/gradle-plugin) | Apache 2.0 | N/A |
| Compose BOM | 2025.xx / см. BOM | UI | [Compose BOM](https://developer.android.com/jetpack/compose/bom) | Apache 2.0 | Нет сети |
| Material 3 | via BOM (1.4.0) | Design | AndroidX | Apache 2.0 | Нет сети |
| Navigation Compose | 2.9.8 | Навигация | AndroidX | Apache 2.0 | Нет сети |
| Room | 2.8.4 | БД | [Room releases](https://developer.android.com/jetpack/androidx/releases/room) | Apache 2.0 | Локально |
| sqlcipher-android | 4.17.0 | Шифрование SQLite | [Zetetic](https://github.com/sqlcipher/sqlcipher-android) | BSD-style | Локально |
| Hilt | 1.4.0 | DI | AndroidX | Apache 2.0 | Нет сети |
| DataStore | 1.2.1 | Настройки | AndroidX | Apache 2.0 | Локально |
| Biometric | 1.1.0 | Блокировка | AndroidX | Apache 2.0 | Нет сети |
| WorkManager | 2.11.2 | Фон | AndroidX | Apache 2.0 | Локально |
| Coroutines | 1.10.x | Async | Kotlin | Apache 2.0 | Нет сети |
| JUnit | 4.13.2 | Unit tests | junit.org | EPL 1.0 | N/A |
| MockK | 1.14.x | Mocks | mockk.io | Apache 2.0 | N/A |
| Compose UI Test | via BOM | UI tests | AndroidX | Apache 2.0 | N/A |

> **Примечание:** Точные minor-версии Kotlin, AGP, Coroutines, MockK уточняются при создании `libs.versions.toml` на Фазе 1 через Android Studio New Project wizard и Gradle sync.

### Compose Compiler

При Kotlin 2.0+ используется **Compose Compiler Gradle plugin** (не `kotlinCompilerExtensionVersion` в `composeOptions`).

## 8. Шифрование Room (summary)

Детали: [SECURITY_MODEL.md](SECURITY_MODEL.md), [adr/ADR-001-DATABASE-ENCRYPTION.md](adr/ADR-001-DATABASE-ENCRYPTION.md).

```
┌─────────────┐     wrap      ┌──────────────────┐
│ Random DB   │ ────────────► │ Android Keystore │
│ Key 256-bit │ ◄──────────── │ (AES-GCM wrap)   │
└──────┬──────┘     unwrap     └──────────────────┘
       │
       ▼
┌──────────────────┐
│ SQLCipher        │
│ SupportOpenHelper│
│ Factory          │
└────────┬─────────┘
         ▼
   localdesk.db (encrypted)
```

- Ключ БД: 256-bit CSPRNG, не из PIN
- PIN/биометрия: только разблокировка UI + unwrap Keystore
- При ошибке decrypt: **не** создавать пустую БД; экран восстановления из backup

## 9. Backup (summary)

Детали: [BACKUP_FORMAT.md](BACKUP_FORMAT.md).

- Ручной backup через SAF
- Архив `.localdesk` (zip): manifest + encrypted DB blob + HMAC
- Пароль backup ≠ ключ БД; KDF: Argon2id (или PBKDF2-HMAC-SHA256 ≥600k iter как fallback — решение в ADR backup на Фазе 6)

## 10. Допущения

1. Один специалист = одна валюта по умолчанию (мультивалютность — post-MVP).
2. Часовой пояс встречи хранится явно (`timeZoneId`).
3. Пакет «единица» = одно занятие услуги (1:1 с appointment completion).
4. RuStore — первичный канал дистрибуции в РФ.
5. Репозиторий GitHub — Mini-CRM; applicationId — `com.localdesk.app` (уточним на Фазе 1).
6. Нет медицинских/терапевтических полей в Client — только CRM-метаданные.

## 11. Acceptance criteria — Фаза 1

См. [ROADMAP.md#фаза-1-технический-фундамент](ROADMAP.md#фаза-1-технический-фундамент).
