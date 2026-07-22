# Test Strategy — LocalDesk

## 1. Принципы

1. Каждая фаза завершается зелёной сборкой и тестами своего scope.
2. Финансы, recurrence, packages, backup, encryption — **обязательны** unit/integration tests.
3. Без PII в test logs; fixtures используют synthetic data.
4. Не переходить к следующей фазе при падающих тестах.

## 2. Пирамида тестов

```text
        ┌─────────────┐
        │  UI Tests   │  ~10% — critical flows
        ├─────────────┤
        │ Instrumented│  ~25% — Room, migrations, crypto
        ├─────────────┤
        │ Unit Tests  │  ~65% — use cases, domain, utils
        └─────────────┘
```

## 3. Инструменты

| Tool | Purpose |
|------|---------|
| JUnit 4 | Unit tests |
| MockK | Mocks |
| Coroutines Test | `runTest`, `TestDispatcher` |
| Room Testing | In-memory DB (unencrypted for logic tests only) |
| MigrationTestHelper | Schema migrations |
| Compose UI Test | Screen flows |
| AndroidX Test | Instrumented |
| Robolectric | Optional for pure Android unit (minimal use) |

**Encrypted DB tests:** always instrumented on device/emulator with real SQLCipher.

## 4. Coverage by layer

| Layer | What to test |
|-------|--------------|
| Domain / UseCase | Business rules, validation, error mapping |
| Repository | Mapping, transaction boundaries (with fake DAO) |
| DAO | CRUD, queries, FK (instrumented) |
| Migration | vN→vN+1 data preservation |
| Security | Key wrap, decrypt fail, no silent reset |
| ViewModel | State transitions (Fake use cases) |
| UI | Critical user journeys |

## 5. Phase-specific test plans

### Phase 1

| Test | Type |
|------|------|
| `DatabaseKeyManagerTest` wrap/unwrap | Unit (Robolectric/Instrumented) |
| `EncryptedDatabaseOpenTest` | Instrumented |
| `EncryptedDatabaseWrongKeyTest` | Instrumented |
| `KeystoreInvalidationTest` | Instrumented |
| `MigrationTest_v1` | Instrumented |
| `BackupRulesManifestTest` | Unit |

### Phase 2

| Test | Type |
|------|------|
| `CreateClientUseCaseTest` | Unit |
| `CreateAppointmentUseCaseTest` | Unit |
| `RecurrenceWeeklyGenerationTest` | Unit |
| `GetTodayAppointmentsUseCaseTest` | Unit |
| `ClientDaoTest` | Instrumented |
| `TodayScreenTest` create flow | UI |

### Phase 3

| Test | Type |
|------|------|
| `PaymentOverdueWorkerTest` | Unit |
| `ForecastNoDoubleCountTest` | Unit |
| `MarkAppointmentPaidUseCaseTest` | Unit |
| `FinancialGoalProgressTest` | Unit |

### Phase 4

| Test | Type |
|------|------|
| `ConsumePackageUnitTransactionalTest` | Instrumented |
| `PackageExhaustedStatusTest` | Unit |
| `CompleteAppointmentWithPackageTest` | Unit |

### Phase 5

| Test | Type |
|------|------|
| `AtRiskNoNextActionRuleTest` | Unit |
| `AtRiskInactivityThresholdTest` | Unit |
| `AtRiskOverduePaymentRuleTest` | Unit |
| Each rule → dedicated test class | Unit |

### Phase 6

| Test | Type |
|------|------|
| `BackupCreateRestoreRoundTripTest` | Instrumented |
| `BackupWrongPasswordTest` | Instrumented |
| `BackupCorruptedFileTest` | Instrumented |
| `BackupRestoreRollbackTest` | Instrumented |
| `CsvImportDedupTest` | Unit |
| `CsvExportExcludesNotesByDefaultTest` | Unit |

### Phase 7

| Test | Type |
|------|------|
| Full acceptance scenarios 1–6 | UI + Manual |
| `MigrationV1ToV2Test` with seed data | Instrumented |
| Accessibility scanner | Manual / CI |
| Release log scan (no PII) | Script |

## 6. Critical acceptance scenarios

### Scenario 1 — First launch

1. Open app (no registration)
2. Setup lock
3. Create service
4. Add client
5. Create recurring appointment with price
6. See appointment on Today

**Automated partial:** UI test steps 3–6 with pre-unlocked state.

### Scenario 2 — Appointment workflow

1. Open appointment → complete
2. Record payment → appears in monthly fact
3. Package unit decremented if applicable
4. Prompt for next action

### Scenario 3 — Overdue payment

1. Payment past due → OVERDUE
2. Card on Today
3. Create reminder task
4. Mark paid → removed from overdue

### Scenario 4 — At-risk client

1. Active client, no future appointment/action
2. Inactivity threshold exceeded
3. Appears in at-risk with reason
4. User creates action

### Scenario 5 — Backup

1. Create encrypted backup via SAF
2. Delete test data
3. Restore with password
4. Data restored
5. Wrong password → current DB intact

### Scenario 6 — DB migration

1. Install old schema version with seed data
2. Upgrade app
3. Migration succeeds, data + relations preserved
4. Financial totals correct

## 7. CI pipeline (target)

```yaml
# .github/workflows/android.yml (Phase 7)
- lint
- unitTests
- assembleDebug
- connectedCheck (instrumented, optional on emulator)
```

Phase 1–6: local `./gradlew test connectedAndroidTest` before phase sign-off.

## 8. Test data conventions

```kotlin
object TestFixtures {
    val clientId = ClientId("11111111-1111-1111-1111-111111111111")
    const val CLIENT_NAME = "Test Client Alpha" // not real PII
    val money = Money(50_000) // 500.00 RUB
}
```

## 9. Definition of Done (per phase)

- [ ] All phase tests green
- [ ] No new critical lint issues
- [ ] `./gradlew assembleDebug` OK
- [ ] Documentation updated if schema/API changed
- [ ] Security checklist reviewed for touched areas
- [ ] Manual smoke on physical device (encryption phases)

## 10. Explicit non-goals

- 100% code coverage (target: 80% domain, 100% financial/crypto critical paths)
- E2E against real RuStore billing in MVP
- Load testing (single user app)
