# Mini-CRM (LocalDesk)

**Рабочее название продукта:** LocalDesk  
**Репозиторий:** [Galina-Dukhanina/Mini-CRM](https://github.com/Galina-Dukhanina/Mini-CRM.git)

Приватный local-first бизнес-диспетчер для частных специалистов: психологов, репетиторов, консультантов, юристов, тренеров и других специалистов с постоянными клиентами.

> **Ваша клиентская база остаётся у вас. Приложение показывает, что делать сегодня, чтобы не терять клиентов и деньги.**

## Статус проекта

| Этап | Статус |
|------|--------|
| Фаза 0 — Анализ и архитектура | ✅ Завершена (документация) |
| Фаза 1 — Технический фундамент | ⏳ Не начата |
| Фаза 2 — Первый вертикальный срез | ⏳ Не начата |

Код Android-приложения будет добавлен на **Фазе 1**. Сейчас в репозитории — архитектурная и продуктовая документация.

## Принципы (кратко)

- **Local-first** — основная база на устройстве, без обязательного аккаунта и интернета.
- **Privacy by default** — клиентская база не уходит на сервер без явного согласия.
- **Надёжность данных** — явные миграции Room, без `fallbackToDestructiveMigration`.
- **Проверенная криптография** — SQLCipher + Android Keystore, без самодельных алгоритмов.

## Документация

| Документ | Описание |
|----------|----------|
| [docs/PRODUCT_SPEC.md](docs/PRODUCT_SPEC.md) | Продуктовая спецификация MVP |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Архитектура, модули, стек |
| [docs/DATA_MODEL.md](docs/DATA_MODEL.md) | Модель данных и связи |
| [docs/SECURITY_MODEL.md](docs/SECURITY_MODEL.md) | Threat model и контроли |
| [docs/PRIVACY_DATA_FLOW.md](docs/PRIVACY_DATA_FLOW.md) | Потоки данных по функциям |
| [docs/BACKUP_FORMAT.md](docs/BACKUP_FORMAT.md) | Формат резервной копии |
| [docs/MONETIZATION.md](docs/MONETIZATION.md) | Тарифы и EntitlementProvider |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Дорожная карта разработки |
| [docs/TEST_STRATEGY.md](docs/TEST_STRATEGY.md) | Стратегия тестирования |
| [docs/adr/ADR-001-DATABASE-ENCRYPTION.md](docs/adr/ADR-001-DATABASE-ENCRYPTION.md) | ADR: шифрование базы |

## Стек (планируемый)

Kotlin · Gradle Kotlin DSL · Jetpack Compose · Material 3 · Room · SQLCipher · Hilt · Coroutines/Flow · DataStore · Android Keystore · BiometricPrompt · WorkManager

Актуальные версии зависимостей — в [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#зависимости). Перед каждым этапом сверяемся с официальными release notes AndroidX.

## Минимальная версия Android

**API 26 (Android 8.0)** — обоснование в [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#minsdk-api-26).

## Лицензия

TBD (будет определена перед публикацией).
