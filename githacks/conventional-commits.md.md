# Conventional Commits Spec v1.0 — Краткая выжимка

## Мой вопрос
> Как правильно форматировать коммиты по спецификации Conventional Commits v1.0 для улучшения истории Git, code review и автоматизации релизов?

## Ключевые выводы ИИ
- **Универсальный шаблон коммита:**
  ```
  <type>(<scope>): <subject>
  
  <body>
  
  <footer>
  ```

- **Таблица типов коммитов:**

| Тип | Описание | Когда использовать |
| :--- | :--- | :--- |
| `feat` | Новая функциональность | Добавление фичи для пользователя |
| `fix` | Исправление бага | Исправление ошибки в логике |
| `refactor` | Рефакторинг кода | Изменение структуры без изменения поведения |
| `test` | Работа с тестами | Добавление/исправление тестов, не продакшн-кода |
| `docs` | Документация | Изменения только в README, комментариях, доках |
| `build` | Сборка/зависимости | CMake, Cargo, package.json, compiler flags |
| `ci` | CI/CD конфигурация | GitHub Actions, GitLab CI, Jenkinsfile |
| `chore` | Рутинные задачи | Обновление линтеров, gitignore, не влияющее на код |
| `style` | Стиль кода | Форматирование, пробелы, точка с запятой (no logic change) |
| `perf` | Оптимизация производительности | Улучшение скорости/памяти без изменения API |

- **Таблица частей коммита и требований:**

| Часть | Обязательна? | Требования | Что писать |
| :--- | :--- | :--- | :--- |
| `type` | ✅ Да | Один из типов выше | Что сделано: `feat`, `fix`, `refactor`... |
| `scope` | ⚪ Нет | Коротко, без пробелов, в скобках | Модуль: `test/rfmc9000`, `build/cmake`, `docs` |
| `subject` | ✅ Да | ≤72 символов, императив, без точки в конце | Кратко: "add DDR4 setup validation" |
| `body` | ⚪ Нет | ≤100 символов/строка, пустая строка после subject | Контекст: почему и что изменилось |
| `footer` | ⚪ Нет | Ключ: значение | `BREAKING CHANGE:`, `Refs: #123`, `Co-authored-by:` |

- **Примеры реальных коммитов:**

```text
feat(test): add DDR4 validation for RFMC9000

Implement ddr_lfm test with circular buffer setup.
Verify spectrum and time series generation in DDR mode.

Refs: #293
```

```text
fix(rustbais): prevent double-free in ScopeGuard destructor

Nullify resource pointer after cleanup to avoid UB
if guard is accidentally used after destruction.
```

```text
refactor(test): adapt rfmc9000 tests to int8_t API signatures

Cast script/graph name arguments to (int8_t*) to align
with updated library interface. No logic changes.
```

```text
docs(lib): update FFI guide with macro-based GPIO example

Replace manual #[no_mangle] bindings with make_*! macros.
Document error handling pattern for C wrappers.

BREAKING CHANGE: Manual FFI bindings deprecated.
```

```text
build(cmake): add rustbais include path for test target

Required to locate generated headers from gen_headers.sh.
Enables compilation of updated RFMC9000 API tests.
```

## План действий
- [ ] Сохранить эту заметку в Obsidian как шаблон для ревью коммитов
- [ ] Добавить pre-commit хук для валидации формата: `commitlint` или простой regex-чек
- [ ] Обновить CONTRIBUTING.md проекта ссылкой на эту спецификацию
- [ ] Настроить CI-чек: отклонять PR, если коммиты не соответствуют spec
- [ ] Создать сниппет в IDE для быстрой вставки шаблона коммита

## Источники и ссылки
- https://www.conventionalcommits.org/ru/v1.0.0/ — Официальная спецификация (рус.)
- https://github.com/conventional-commits/conventionalcommits.org — Репозиторий spec
- https://commitlint.js.org/ — Линтер для проверки коммитов
- https://github.com/commitizen/cz-cli — Интерактивный CLI для коммитов

## Связанные заметки

- [[git-best-practices.md]]
- [[Code Review Checklist]]
- [[Semantic Versioning]]