# Monetization — LocalDesk

## 1. Принципы

1. **Local-first не заложник подписки** — после окончания подписки локальная база доступна для просмотра и экспорта.
2. **Экспорт данных нельзя блокировать** тарифом.
3. **Проверка тарифа** — через `EntitlementProvider`, не в UI и не в DAO.
4. **MVP:** fake provider + unit tests; без Google Play Billing / RuStore billing.

## 2. Тарифы

| Tier | Цена | Ключевые возможности |
|------|------|----------------------|
| **Free** | 0 | ≤10 ACTIVE клиентов, базовые встречи/задачи, ручные оплаты, экспорт |
| **Local** | 1990 ₽ once | Unlimited clients, recurrence, packages, forecast, at-risk, encryption, backup, import/export |
| **Backup** | 149 ₽/mo | Auto encrypted cloud backup, version history, restore on new device |
| **Sync** | 299 ₽/mo | Multi-device sync, web, includes backup |
| **Business** | 499 ₽/mo | Online booking, client reminders, Telegram, extended forecast |

### Free tier limits

| Feature | Free | Local+ |
|---------|------|--------|
| Active clients | 10 | ∞ |
| Recurring appointments | ❌ | ✅ |
| Packages | ❌ | ✅ |
| At-risk detection | ❌ | ✅ |
| Financial forecast | Basic | Full |
| DB encryption | ✅ | ✅ |
| Manual backup | ✅ | ✅ |
| Export (CSV/ICS/full) | ✅ always | ✅ |

> Free включает шифрование и backup — privacy не монетизируем.

## 3. EntitlementProvider interface

```kotlin
interface EntitlementProvider {
    fun currentTier(): Flow<Tier>
    fun canCreateActiveClient(currentCount: Int): Boolean
    fun canUseRecurrence(): Boolean
    fun canUsePackages(): Boolean
    fun canUseAtRiskDetection(): Boolean
    fun canUseCloudBackup(): Boolean
    fun canUseSync(): Boolean
    fun canUseBusinessFeatures(): Boolean
}

enum class Tier { FREE, LOCAL, BACKUP, SYNC, BUSINESS }
```

### FakeEntitlementProvider (MVP)

```kotlin
class FakeEntitlementProvider @Inject constructor(
    private val dataStore: SettingsRepository,
) : EntitlementProvider {
    // Reads debug/local override or defaults to LOCAL for dev
}
```

Production implementation — Stage 2+ with RuStore Billing.

## 4. Enforcement points

| Operation | Check location |
|-----------|----------------|
| Create client (ACTIVE) | `CreateClientUseCase` |
| Create recurrence series | `CreateRecurrenceUseCase` |
| Create package | `CreatePackageUseCase` |
| At-risk cards on Today | `GetTodayDashboardUseCase` |
| Cloud backup upload | `UploadBackupUseCase` (Stage 2) |

**Not in:** Composable, ViewModel (only observes tier for UI badges), DAO.

## 5. UI treatment

- Soft paywall: explain value, show what's included
- Never block export/settings/delete data
- After subscription ends: cloud features stop; local remains
- No dark patterns («your data will be deleted» — false)

## 6. Post-subscription behavior

| State | Local DB | Export | Cloud backup | Sync |
|-------|----------|--------|--------------|------|
| Active paid | ✅ | ✅ | ✅ | ✅ |
| Expired Backup | ✅ | ✅ | ❌ new uploads | ❌ |
| Expired Sync | ✅ | ✅ | ❌ | ❌ read-only grace 30d (TBD) |
| Free downgrade | ✅ (read all) | ✅ | ❌ | ❌ |

Existing clients above Free limit after downgrade: **read-only** for excess clients; no new creates until under limit or upgrade.

## 7. Tests

```kotlin
@Test fun `free tier blocks 11th active client`()
@Test fun `free tier always allows export`()
@Test fun `expired backup tier blocks cloud upload`()
@Test fun `local tier allows recurrence`()
```

## 8. RuStore (Phase 7 prep)

- One-time purchase: Local tier
- Subscriptions: Backup, Sync, Business
- Receipt validation local-first where possible
- Entitlement cache in DataStore with expiry + grace period
