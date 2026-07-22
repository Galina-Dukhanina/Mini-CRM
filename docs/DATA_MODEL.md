# Data Model — LocalDesk

## 1. Общие правила

- **ID:** UUID v4 (`String`, lowercase, с дефисами)
- **Деньги:** `amountMinor: Long` + `currencyCode: String` (ISO 4217). Никогда `Double`/`Float`.
- **Время:** `Instant` (UTC) в domain; в БД — `Long` epoch millis или ISO text + `timeZoneId` где нужен local context
- **Soft delete:** `deletedAt: Instant?` для sync-ready сущностей
- **Optimistic lock / sync:** `version: Int` (default 1), инкремент при update
- **Audit:** все мутации → `ChangeLog` (без полных значений чувствительных полей)

## 2. ER-диаграмма

```mermaid
erDiagram
    Client ||--o{ ClientNote : has
    Client ||--o{ Appointment : has
    Client ||--o{ Task : has
    Client ||--o{ Payment : has
    Client ||--o{ Package : has
    Service ||--o{ Appointment : defines
    Service ||--o{ Package : defines
    RecurrenceSeries ||--o{ Appointment : generates
    Appointment ||--o| Payment : may_have
    Package ||--o{ Payment : may_have
    Appointment }o--o| Package : may_consume

    Client {
        uuid id PK
        string displayName
        enum status
        instant lastContactAt
        long defaultPriceMinor
    }
    ClientNote {
        uuid id PK
        uuid clientId FK
        string text
    }
    Service {
        uuid id PK
        string name
        int durationMinutes
        long defaultPriceMinor
    }
    RecurrenceSeries {
        uuid id PK
        enum frequency
        json rule
        instant endsAt
    }
    Appointment {
        uuid id PK
        uuid clientId FK
        uuid serviceId FK
        uuid seriesId FK
        instant startsAt
        enum status
    }
    Task {
        uuid id PK
        uuid clientId FK
        enum type
        enum status
    }
    Payment {
        uuid id PK
        uuid clientId FK
        uuid appointmentId FK
        uuid packageId FK
        long amountMinor
        enum status
    }
    Package {
        uuid id PK
        uuid clientId FK
        uuid serviceId FK
        int totalUnits
        int usedUnits
        enum status
    }
    ChangeLog {
        uuid id PK
        string entityType
        uuid entityId
        enum operation
        instant timestamp
    }
```

## 3. Сущности

### 3.1. Client

| Поле | Тип | Описание |
|------|-----|----------|
| id | UUID | PK |
| displayName | String | Отображаемое имя |
| firstName | String? | |
| lastName | String? | |
| phone | String? | E.164 preferred |
| email | String? | |
| telegram | String? | @username |
| preferredContactMethod | Enum | PHONE, EMAIL, TELEGRAM, OTHER |
| source | String? | Откуда пришёл |
| status | Enum | LEAD, ACTIVE, PAUSED, COMPLETED, ARCHIVED |
| tags | String | JSON array или join table (MVP: JSON) |
| lastContactAt | Instant? | |
| expectedNextContactAt | Instant? | |
| defaultServiceId | UUID? | FK → Service |
| defaultPriceMinor | Long? | |
| currencyCode | String | |
| inactivityThresholdDays | Int? | Override глобального порога |
| createdAt | Instant | |
| updatedAt | Instant | |
| archivedAt | Instant? | |

**Индексы:** `status`, `displayName`, `phone`, `email`, `lastContactAt`

### 3.2. ClientNote ⚠️ Sensitive

| Поле | Тип |
|------|-----|
| id | UUID |
| clientId | UUID FK |
| text | String |
| createdAt | Instant |
| updatedAt | Instant |

Политика: не в уведомлениях, не в CSV по умолчанию, не в crash logs, не в ChangeLog values.

### 3.3. Service

| Поле | Тип |
|------|-----|
| id | UUID |
| name | String |
| durationMinutes | Int |
| defaultPriceMinor | Long |
| currencyCode | String |
| active | Boolean |
| createdAt, updatedAt | Instant |

### 3.4. RecurrenceSeries

| Поле | Тип |
|------|-----|
| id | UUID |
| clientId | UUID |
| serviceId | UUID |
| frequency | Enum | NONE, DAILY, WEEKLY, BIWEEKLY, MONTHLY |
| daysOfWeek | Int? | Bitmask Mon–Sun |
| interval | Int | default 1 |
| startsAt | Instant |
| endsAt | Instant? | null = бесконечно |
| endAfterCount | Int? | |
| timeZoneId | String |
| templatePriceMinor | Long |
| currencyCode | String |
| createdAt, updatedAt | Instant |

**Стратегия:** series хранит правило; `Appointment` — materialized instances с `seriesId`. Edit scope: SINGLE / THIS_AND_FUTURE / ENTIRE_SERIES.

### 3.5. Appointment

| Поле | Тип |
|------|-----|
| id | UUID |
| clientId | UUID |
| serviceId | UUID |
| seriesId | UUID? |
| startsAt, endsAt | Instant |
| timeZoneId | String |
| status | Enum | PLANNED, COMPLETED, CANCELLED_BY_CLIENT, CANCELLED_BY_SPECIALIST, NO_SHOW |
| locationType | Enum | IN_PERSON, ONLINE, PHONE, OTHER |
| locationText | String? |
| priceMinor | Long |
| currencyCode | String |
| paymentStatus | Enum | UNPAID, PARTIAL, PAID, PACKAGE, WAIVED |
| packageId | UUID? | Если списание с пакета |
| reminderSettings | String? | JSON |
| createdAt, updatedAt | Instant |
| version | Int |

### 3.6. Task

| Поле | Тип |
|------|-----|
| id | UUID |
| clientId | UUID? |
| title | String |
| description | String? |
| dueAt | Instant? |
| priority | Enum | LOW, NORMAL, HIGH |
| status | Enum | OPEN, COMPLETED, CANCELLED |
| type | Enum | CONTACT_CLIENT, REQUEST_PAYMENT, PREPARE_DOCUMENT, FOLLOW_UP, RENEW_PACKAGE, CUSTOM |
| createdAt, updatedAt, completedAt | Instant |

### 3.7. Payment

| Поле | Тип |
|------|-----|
| id | UUID |
| clientId | UUID |
| appointmentId | UUID? |
| packageId | UUID? |
| type | Enum | APPOINTMENT, PACKAGE, PREPAYMENT, ADJUSTMENT, REFUND |
| amountMinor | Long |
| currencyCode | String |
| dueAt | Instant? |
| paidAt | Instant? |
| status | Enum | EXPECTED, PARTIALLY_PAID, PAID, OVERDUE, CANCELLED, REFUNDED |
| method | Enum? | CASH, CARD, TRANSFER, OTHER |
| comment | String? |
| createdAt, updatedAt | Instant |

**Инвариант:** одна сумма не может одновременно входить в «факт» и «подтверждённый прогноз».

### 3.8. Package

| Поле | Тип |
|------|-----|
| id | UUID |
| clientId | UUID |
| serviceId | UUID |
| title | String |
| totalUnits | Int |
| usedUnits | Int |
| priceMinor | Long |
| currencyCode | String |
| startsAt | Instant |
| expiresAt | Instant? |
| status | Enum | ACTIVE, PAUSED, EXHAUSTED, EXPIRED, CANCELLED |
| autoRenew | Boolean |
| createdAt, updatedAt | Instant |

**Транзакция:** `completeAppointment` + `consumePackageUnit` — одна DB transaction.

### 3.9. ChangeLog

| Поле | Тип |
|------|-----|
| id | UUID |
| entityType | String | Client, Appointment, ... |
| entityId | UUID |
| operation | Enum | CREATE, UPDATE, DELETE |
| changedFields | String? | JSON array имён полей, без values для sensitive |
| timestamp | Instant |
| deviceId | String | Анонимный UUID устройства |

### 3.10. AppSettings (DataStore, не Room)

| Ключ | Тип | Описание |
|------|-----|----------|
| defaultCurrency | String | RUB default |
| inactivityThresholdDays | Int | default 30 |
| financialGoalMinor | Long? | |
| lockTimeoutMinutes | Int | 1, 5, 15, 0=immediate |
| notificationDetailLevel | Enum | PRIVATE, STANDARD |
| screenshotProtection | Enum | NOTES, CONTACTS, ALL, OFF |
| onboardingCompleted | Boolean | |
| tierOverride | Enum? | Debug fake tier |

## 4. Domain value types

```kotlin
@JvmInline value class Money(val amountMinor: Long)
data class Currency(val code: String) // ISO 4217 validation

@JvmInline value class ClientId(val value: String)
// ... other ID wrappers
```

## 5. Room schema versioning

- v1: Client, Service, ClientNote, Appointment, RecurrenceSeries, Task, Payment, Package, ChangeLog
- Каждое изменение → `Migration(vN, vN+1)` + export schema в `core/database/schemas/`
- Тест: `MigrationTestHelper` для каждой миграции

## 6. Связи и каскады

- DELETE Client: soft archive (`archivedAt`), не hard delete по умолчанию
- FK constraints enabled in SQLite
- ON DELETE RESTRICT для Payment/Appointment где есть история
