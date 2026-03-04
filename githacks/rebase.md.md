# Git Rebase — Полное руководство

## Мой вопрос
> Как использовать git rebase для поддержания чистой линейной истории проекта, какие сценарии применения существуют и какие флаги нужно знать для безопасной работы?

## Ключевые выводы ИИ
- **Назначение git rebase:**
  - Переписывание истории коммитов для создания линейной хронологии
  - Интеграция изменений из одной ветки в другую без merge-коммитов
  - Очистка локальной истории перед пушем в общий репозиторий
  - Разделение, объединение и редактирование коммитов

- **Основные сценарии использования:**

| Сценарий | Когда использовать | Команда |
| :--- | :--- | :--- |
| **Обновление фич-ветки** | Перед пушем, чтобы включить изменения из main | `git rebase main` |
| **Интерактивная очистка** | Редактирование последних N коммитов перед PR | `git rebase -i HEAD~N` |
| **Разделение коммита** | Один большой коммит нужно разбить на атомарные | `git rebase -i` → `edit` → `reset HEAD~1` |
| **Объединение коммитов** | Несколько WIP-коммитов → один чистый | `git rebase -i` → `squash` / `fixup` |
| **Перенос на другую базу** | Ветка создана от неправильного коммита | `git rebase --onto new-base old-base branch` |
| **Отмена rebase** | Если что-то пошло не так | `git rebase --abort` |

- **Таблица основных флагов и опций:**

| Флаг | Описание | Пример |
| :--- | :--- | :--- |
| `-i`, `--interactive` | Интерактивный режим для редактирования истории | `git rebase -i HEAD~3` |
| `--onto <newbase>` | Перенести ветку на новую базу | `git rebase --onto main feature old-base` |
| `--abort` | Отменить rebase, вернуть исходное состояние | `git rebase --abort` |
| `--continue` | Продолжить после разрешения конфликтов | `git rebase --continue` |
| `--skip` | Пропустить текущий коммит при конфликте | `git rebase --skip` |
| `--exec <cmd>` | Выполнить команду после каждого коммита | `git rebase -i --exec "make test"` |
| `--autosquash` | Автоматически объединять fixup/squash коммиты | `git rebase -i --autosquash main` |
| `--stat` | Показать статистику изменений после rebase | `git rebase --stat main` |
| `-X <strategy>` | Опции для стратегии слияния при конфликтах | `git rebase -X theirs main` |
| `--no-ff` | Создать merge-коммит даже если fast-forward возможен | `git rebase --no-ff main` |

- **Команды в интерактивном режиме (`git rebase -i`):**

| Команда | Сокр. | Описание |
| :--- | :--- | :--- |
| `pick` | `p` | Использовать коммит как есть |
| `reword` | `r` | Использовать коммит, изменить сообщение |
| `edit` | `e` | Остановиться для изменения содержимого коммита |
| `squash` | `s` | Объединить с предыдущим коммитом, сохранить оба сообщения |
| `fixup` | `f` | Объединить с предыдущим, отбросить сообщение |
| `drop` | `d` | Удалить коммит полностью |
| `break` | | Остановиться для ручных действий (Git 2.25+) |

- **Примеры для каждого сценария:**

**1. Обновление фич-ветки перед пушем:**
```bash
# Вы на ветке feature, нужно включить изменения из main
git checkout feature
git fetch origin
git rebase origin/main

# Если конфликты:
# 1. Решить конфликты в файлах
# 2. git add <resolved-files>
# 3. git rebase --continue

# После успешного rebase — пуш с force
git push --force-with-lease
```

**2. Интерактивная очистка последних 5 коммитов:**
```bash
git rebase -i HEAD~5
```
Откроется редактор:
```text
pick a1b2c3d feat: add DDR4 support
fixup d4e5f6g fix: typo in comment
fixup e5f6g7h fix: another small fix
reword f6g7h8i docs: update README
pick g7h8i9j test: add validation tests
```

**3. Разделение одного коммита на три атомарных:**
```bash
# Запускаем rebase с edit для нужного коммита
git rebase -i HEAD~1
# Меняем pick на edit, сохраняем

# Git остановится, распаковав коммит
git reset HEAD~1

# Добавляем изменения частями
git add -p src/file.c  # Часть 1
git commit -m "refactor: extract helper function"

git add -p src/file.c  # Часть 2
git commit -m "feat: add new API endpoint"

git add tests/file_test.c  # Часть 3
git commit -m "test: add unit tests for new API"

# Продолжаем rebase
git rebase --continue
```

**4. Перенос ветки на другую базу (--onto):**
```bash
# Ситуация: feature создана от old-feature, но должна быть от main
# Структура: main ← old-feature ← feature
git rebase --onto main old-feature feature

# Результат: main ← feature (old-feature изменения отброшены)
```

**5. Автоматический запуск тестов после каждого коммита:**
```bash
git rebase -i main --exec "make test"
# Если тесты падают на каком-то коммите — rebase остановится
# После фикса: git rebase --continue
```

**6. Отмена rebase при проблемах:**
```bash
# Если запутались или конфликты нерешаемы
git rebase --abort

# Вернёт ветку в состояние ДО начала rebase
# Все незакоммиченные изменения сохранятся в working directory
```

**7. Безопасный force-push после rebase:**
```bash
# НИКОГДА не используйте git push --force
# Всегда используйте --force-with-lease
git push --force-with-lease

# Это проверит, что никто не пушил в ветку после вашего последнего fetch
```

- **⚠️ Золотые правила безопасности:**

| Правило | Описание |
| :--- | :--- |
| **Не ребасить публичные коммиты** | Только локальную историю, которая ещё не в origin |
| **Всегда делать бэкап-ветку** | `git branch backup/feature` перед rebase |
| **Использовать --force-with-lease** | Никогда не `--force`, чтобы не потерять чужие коммиты |
| **Проверять сборку после rebase** | `make && make test` перед пушем |
| **Сохранять reflog** | Если потеряли коммит: `git reflog` для восстановления |

## План действий
- [ ] Создать бэкап-ветку перед первым rebase: `git branch backup/before-rebase`
- [ ] Настроить alias для безопасного rebase: `git config alias.rb '!git rebase -i'`
- [ ] Добавить pre-rebase хук для автоматической проверки сборки
- [ ] Документировать в команде: "Когда можно rebasing, когда только merge"
- [ ] Практиковаться на тестовом репозитории перед работой с продакшн-кодом
- [ ] Настроить CI для проверки, что PR после rebase собираются и тесты проходят
- [ ] Создать чеклист для code review: "Коммиты атомарны? История линейна? Rebase выполнен?"

## Источники и ссылки
- https://git-scm.com/docs/git-rebase — Официальная документация Git
- https://www.atlassian.com/git/tutorials/rewriting-history/git-rebase — Atlassian Git Tutorial
- https://github.com/firstaidgit/io — Поиск по вопросам о Git
- https://git-rebase.io/ — Интерактивный тур по git rebase
- https://www.conventionalcommits.org/ — Conventional Commits spec (для сообщений коммитов)
- https://github.blog/2022-06-08-writing-better-commit-messages/ — GitHub guide on commit messages
