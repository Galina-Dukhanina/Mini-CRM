# Privacy Data Flow — LocalDesk

Для каждой функции: какие данные используются, где хранятся, покидают ли устройство, зачем, как удаляются, входят ли в экспорт/backup.

**Легенда:** 🏠 = только устройство · 📤 = покидает устройство (opt-in) · 🔒 = зашифровано

---

## 1. Первый запуск / Онбординг

| Аспект | Детали |
|--------|--------|
| Данные | Флаг onboarding, настройки lock (DataStore) |
| Хранение | DataStore |
| Сеть | 🏠 Нет |
| Зачем | UX первого запуска |
| Удаление | Clear app data |
| Экспорт | Нет |
| Backup | Только если пользователь создаст backup позже |

---

## 2. Клиентская база (Client)

| Аспект | Детали |
|--------|--------|
| Данные | displayName, контакты, статус, теги, цены |
| Хранение | 🔒 Room |
| Сеть | 🏠 Нет (MVP) |
| Зачем | Основная CRM-сущность |
| Удаление | Archive → soft delete; hard delete с подтверждением |
| CSV экспорт | ✅ Да (с предупреждением о PII) |
| Full backup | ✅ Зашифрованный blob |
| ChangeLog | ID + operation, без значений полей |

---

## 3. Заметки клиента (ClientNote) ⚠️

| Аспект | Детали |
|--------|--------|
| Данные | Свободный текст |
| Хранение | 🔒 Room |
| Сеть | 🏠 Нет; **никогда** в Stage 4 без отдельного consent |
| Зачем | Внутренние заметки специалиста |
| Удаление | Cascade с клиентом или отдельно |
| CSV экспорт | ❌ По умолчанию нет; opt-in с доп. предупреждением |
| Full backup | ✅ Внутри encrypted DB |
| Уведомления | ❌ Никогда |
| Логи | ❌ Никогда |
| Crash reports | ❌ Никогда |

---

## 4. Услуги (Service)

| Аспект | Детали |
|--------|--------|
| Данные | name, duration, price |
| Хранение | 🔒 Room |
| Сеть | 🏠 |
| CSV | ✅ |
| Backup | ✅ encrypted |

---

## 5. Встречи и календарь (Appointment, RecurrenceSeries)

| Аспект | Детали |
|--------|--------|
| Данные | Время, клиент, услуга, локация, цена, статус |
| Хранение | 🔒 Room |
| Сеть | 🏠 |
| ICS экспорт | ✅ С предупреждением (содержит время; имена — по настройке) |
| CSV | ✅ |
| Уведомления | ⏰ Время без имён клиентов (private mode) |
| Backup | ✅ |

---

## 6. Задачи (Task)

| Аспект | Детали |
|--------|--------|
| Данные | title, description, due, client link |
| Хранение | 🔒 Room |
| Уведомления | Generic: «Новое действие на сегодня» |
| CSV | ✅ title может содержать PII — предупреждение |
| Backup | ✅ |

---

## 7. Оплаты (Payment)

| Аспект | Детали |
|--------|--------|
| Данные | Суммы, статусы, связи |
| Хранение | 🔒 Room |
| Уведомления | «Просроченная оплата» без суммы и имени |
| CSV | ✅ |
| Backup | ✅ |
| Логи | Только status transitions без amounts |

---

## 8. Пакеты (Package)

| Аспект | Детали |
|--------|--------|
| Данные | Units, price, expiry |
| Хранение | 🔒 Room |
| Backup | ✅ |
| CSV | ✅ |

---

## 9. Экран «Сегодня» / Аналитика

| Аспект | Детали |
|--------|--------|
| Данные | Агрегаты из локальных таблиц |
| Хранение | In-memory / Room queries |
| Сеть | 🏠 |
| Внешняя аналитика | ❌ Нет Firebase Analytics с PII |
| Crashlytics | ❌ На MVP — нет; если добавим — без PII keys |

---

## 10. Потерянные клиенты

| Аспект | Детали |
|--------|--------|
| Данные | Rule evaluation на Client/Appointment/Task/Payment |
| Хранение | Вычисляется on-read; опционально cache в memory |
| Сеть | 🏠 |
| Объяснимость | Причина + дата в UI |

---

## 11. Блокировка приложения

| Аспект | Детали |
|--------|--------|
| Данные | PIN hash (PBKDF2), lock settings |
| Хранение | DataStore / EncryptedSharedPreferences для hash only |
| Keystore | Biometric key |
| Сеть | 🏠 |
| PIN | Не отправляется, не логируется |

---

## 12. Ручной backup

| Аспект | Детали |
|--------|--------|
| Данные | Full encrypted DB + manifest |
| Хранение | Файл по выбору пользователя (SAF) |
| Сеть | 🏠 (если пользователь выбрал облако через SAF — его решение) |
| Пароль | Только на устройстве в памяти на время операции |
| Формат | См. BACKUP_FORMAT.md |

---

## 13. CSV / ICS экспорт

| Аспект | Детали |
|--------|--------|
| Данные | Выбранные сущности |
| Предупреждение | «Файл содержит персональные данные и не зашифрован» |
| Заметки | Исключены по умолчанию |
| Сеть | 🏠 |

---

## 14. Импорт CSV / контакты

| Аспект | Детали |
|--------|--------|
| Контакты | READ_CONTACTS — только по action пользователя, picker конкретных |
| CSV | Parse locally, preview, dedup |
| Сеть | 🏠 |

---

## 15. Настройки / DataStore

| Аспект | Детали |
|--------|--------|
| Данные | Currency, thresholds, goals, privacy toggles |
| Хранение | DataStore (не encrypted — non-sensitive) |
| Backup | Входит в full backup как part of DB/settings export |

---

## 16. WorkManager фон

| Аспект | Детали |
|--------|--------|
| Операции | Overdue payments, package expiry, reschedule notifications |
| Данные | IDs only in worker input (Encrypted where needed) |
| Сеть | 🏠 |

---

## 17. Будущие функции (не MVP)

| Функция | Данные на сервер | Consent |
|---------|------------------|---------|
| Cloud backup (Stage 2) | 🔒 Encrypted blob only | Explicit opt-in |
| Sync (Stage 3) | 🔒 Encrypted deltas | Explicit opt-in |
| Telegram (Stage 4) | Client contact, message | Per-integration dialog |
| Online booking (Stage 4) | Schedule slots, client name | Per-integration dialog |

Текст consent (Stage 4+):

> «Для работы этой функции часть данных будет передаваться через интернет.»

---

## 18. Удаление всех данных

Settings → «Удалить все данные»:
1. Подтверждение + ввод «УДАЛИТЬ»
2. Close DB
3. Delete database files, dek.wrap, DataStore, cache
4. Cancel all WorkManager jobs
5. Reset onboarding flag

---

## 19. Compliance notes

- MVP не обрабатывает данные на сервере → минимальный Data Safety form (no collection)
- Пользователь контролирует экспорт → GDPR-like portability через CSV/full backup
- 152-ФЗ: данные на устройстве пользователя; разработчик не получает доступ без backup/sync opt-in
