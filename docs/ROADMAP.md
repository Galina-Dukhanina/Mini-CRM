# Roadmap — LocalDesk

## Обзор фаз

```mermaid
gantt
    title LocalDesk Development Phases
    dateFormat YYYY-MM-DD
    section Foundation
    Phase 0 Analysis           :done, p0, 2026-07-01, 7d
    Phase 1 Tech Foundation    :p1, after p0, 14d
    section Vertical Slices
    Phase 2 Client-Appt-Today  :p2, after p1, 14d
    Phase 3 Payments Forecast  :p3, after p2, 10d
    Phase 4 Packages           :p4, after p3, 7d
    Phase 5 At-Risk Clients    :p5, after p4, 7d
    Phase 6 Backup Export      :p6, after p5, 10d
    Phase 7 Release Prep       :p7, after p6, 10d
    section Product Stages
    Stage 2 Cloud Backup       :s2, after p7, 21d
    Stage 3 Sync               :s3, after s2, 30d
    Stage 4 Business           :s4, after s3, 30d
```

---

## ✅ Фаза 0 — Анализ (завершена)

**Deliverables:**
- [x] PRODUCT_SPEC, ARCHITECTURE, DATA_MODEL
- [x] SECURITY_MODEL, PRIVACY_DATA_FLOW
- [x] BACKUP_FORMAT, MONETIZATION
- [x] ROADMAP, TEST_STRATEGY
- [x] ADR-001 Database Encryption
- [x] README, .gitignore

**Не начато:** код приложения.

---

## Фаза 1 — Технический фундамент

**Цель:** собираемое приложение с encrypted Room, lock screen, DI, navigation shell.

### Задачи

1. Gradle multi-module skeleton (`app`, `core:*`)
2. Version catalog `libs.versions.toml`
3. Compose + Material 3 + Navigation
4. Hilt setup
5. Design system (theme, typography, core components)
6. `DatabaseKeyManager` (Keystore wrap/unwrap DEK)
7. SQLCipher + Room integration
8. Empty Room DB v1 schema (minimal: placeholder or settings table)
9. App lock (Biometric + PIN)
10. DataStore preferences
11. Android backup rules + manifest security
12. Migration test infrastructure
13. Instrumented test: DB not readable without key

### Acceptance criteria — Фаза 1

| # | Criterion | Verification |
|---|-----------|--------------|
| AC-1.1 | `./gradlew assembleDebug` succeeds | CI / local |
| AC-1.2 | App launches to lock/onboarding shell | Manual |
| AC-1.3 | Room opens only after successful unlock | Instrumented |
| AC-1.4 | Raw DB file on disk is not valid SQLite plaintext | Instrumented |
| AC-1.5 | Wrong/unavailable Keystore key shows recovery screen, not empty DB | Instrumented |
| AC-1.6 | No `fallbackToDestructiveMigration` in codebase | Code review |
| AC-1.7 | Schema v1 exported to `core/database/schemas/` | File exists |
| AC-1.8 | `MigrationTest` template passes | Unit/Instrumented |
| AC-1.9 | No PII in Timber logs (release tree no-op) | Lint + review |
| AC-1.10 | `allowBackup=false` + extraction rules | Manifest test |
| AC-1.11 | Hilt graph resolves without errors | Build |
| AC-1.12 | Compose navigation between placeholder tabs | UI smoke |

### Exit gate

Все AC-1.x green → можно начинать Фазу 2.

---

## Фаза 2 — Первый вертикальный срез

**Scope:** Client → Service → Appointment → Today screen

- CRUD clients, services
- Single + recurring appointments (basic weekly)
- Today: today's appointments list
- Repositories, use cases, ViewModels, UI
- Unit tests: use cases
- UI test: create client → appointment → see on Today

**Exit gate:** Acceptance Scenario 1 from PRODUCT_SPEC.

---

## Фаза 3 — Оплаты и прогноз

- Payment CRUD, overdue detection (WorkManager)
- Financial goal setting
- Fact + confirmed forecast on Today/Finance
- Tests: no double counting

**Exit gate:** Scenarios 2, 3.

---

## Фаза 4 — Пакеты

- Package CRUD, unit consumption on appointment complete
- Expiry, pause, renew prompts
- Transactional tests

**Exit gate:** Scenario 2 (package branch).

---

## Фаза 5 — Потерянные клиенты

- Rule engine, configurable thresholds
- At-risk cards on Today + Clients filter
- Explain reason + actions

**Exit gate:** Scenario 4.

---

## Фаза 6 — Backup и экспорт

- `.localdesk` backup/restore
- CSV import wizard, CSV/ICS export
- Corrupted archive + wrong password tests

**Exit gate:** Scenario 5.

---

## Фаза 7 — Подготовка релиза

- R8/ProGuard rules
- Accessibility pass
- Localization structure (ru + strings extraction)
- UI tests for critical flows
- Privacy report, RuStore checklist
- Migration test v1→v2 sample (prove process)

**Exit gate:** Scenario 6 + release checklist.

---

## Этап 2 — Cloud Backup (post-MVP)

- Auto encrypted backup
- Server blob storage only
- Threat model update + ADR
- EntitlementProvider → RuStore Backup tier

---

## Этап 3 — Sync

- CRDT or last-write-wins with conflict UI
- ChangeLog sync
- Web client
- Threat model + ADR-003

---

## Этап 4 — Business

- Online booking, Telegram, client SMS/email reminders
- Per-integration consent dialog
- Extended forecast

---

## Module extraction schedule

| After phase | Extract to module |
|-------------|-------------------|
| Phase 2 | `feature:today`, `feature:clients` |
| Phase 3 | `feature:payments` |
| Phase 4 | `feature:packages` |
| Phase 5 | `feature:analytics` |
| Phase 6 | `core:backup`, `feature:importexport` |

---

## Risks tracker

| Risk | Mitigation | Owner phase |
|------|------------|-------------|
| SQLCipher/Room incompatibility | Prototype in Phase 1 | P1 |
| Recurrence complexity | RecurrenceEngine + extensive tests | P2 |
| Backup password loss | UX warnings | P6 |
| Scope creep | Strict phase gates | All |
