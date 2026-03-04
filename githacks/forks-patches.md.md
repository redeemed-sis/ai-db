# Git Forks и Patching — Работа с внешними изменениями

## Мой вопрос
> Что такое форки и патчи в Git, когда использовать каждый подход, и как правильно вносить изменения в чужие репозитории или принимать изменения от внешних контрибьюторов?

## Ключевые выводы ИИ

### 📌 Что такое Fork и Patch

| Понятие | Описание | Когда использовать |
| :--- | :--- | :--- |
| **Fork** | Полная копия репозитория на стороне сервера (GitHub/GitLab) | Для долгосрочной работы, больших изменений, CI/CD |
| **Patch** | Файл с диффами изменений (`*.patch`, `*.diff`) | Для быстрых правок, офлайн-работы, email-контрибьюшн |
| **PR/MR** | Pull/Merge Request — запрос на слияние из форка | Стандартный workflow для open-source |

---

### 🍴 Fork Workflow (GitHub/GitLab)

**Сценарий:** Внесение изменений в чужой open-source проект.

```bash
# 1. Создать форк через веб-интерфейс (GitHub/GitLab UI)
#    https://github.com/owner/repo → Fork button

# 2. Склонировать свой форк
git clone git@github.com:YOUR_USERNAME/repo.git
cd repo

# 3. Добавить оригинальный репозиторий как upstream
git remote add upstream git@github.com:ORIGINAL_OWNER/repo.git

# 4. Проверить remote-ы
git remote -v
# origin    → ваш форк
# upstream  → оригинал

# 5. Синхронизироваться с upstream
git fetch upstream
git checkout main
git merge upstream/main

# 6. Создать ветку для изменений
git checkout -b feature/fix-bug-123

# 7. Внести изменения и закоммитить
git add .
git commit -m "fix: resolve memory leak in parser"

# 8. Отправить в свой форк
git push origin feature/fix-bug-123

# 9. Создать Pull Request через веб-интерфейс
#    Из вашего форка → в оригинальный репозиторий
```

**Визуальная схема:**
```
ORIGINAL (upstream)     YOUR FORK (origin)     LOCAL
      │                       │                    │
      ├─ main ────────────────┼───────────────────►│
      │                       │                    │
      │                       ├─ main ─────────────┤
      │                       │                    │
      │                       └─ feature ──────────┤
      │                                            │
      ◄─────────── Pull Request ───────────────────
```

---

### 📜 Patch Workflow (git format-patch / git am)

**Сценарий:** Отправка изменений по email, работа без доступа к репозиторию, Linux kernel style.

#### Создание патча

```bash
# 1. Создать патч для последнего коммита
git format-patch -1 HEAD

# 2. Создать патчи для нескольких коммитов
git format-patch -3 HEAD

# 3. Создать патч для конкретного диапазона
git format-patch HEAD~3..HEAD

# 4. Создать патч с покрытием (cover letter)
git format-patch --cover-letter -3 HEAD

# 5. Результат: файлы вида
# 0001-fix-resolve-memory-leak.patch
# 0002-feat-add-new-parser.patch
# 0000-cover-letter.patch
```

#### Применение патча

```bash
# 1. Применить один патч
git am 0001-fix-resolve-memory-leak.patch

# 2. Применить все патчи из директории
git am *.patch

# 3. Применить с пропуском проверки подписи
git am --no-gpg-sign *.patch

# 4. Если возникли конфликты
git am --abort          # Отменить
git am --continue       # После разрешения конфликтов
git am --skip           # Пропустить проблемный патч

# 5. Применить без коммита (для проверки)
git am --3way --keep-non-patch *.patch
```

**Визуальная схема:**
```
CONTRIBUTOR                          MAINTAINER
     │                                    │
     ├─ git format-patch -3 HEAD          │
     │                                    │
     ├─ 0001-fix.patch                    │
     ├─ 0002-feat.patch  ──email/ftp──►   │
     └─ 0003-docs.patch                   │
                                          │
                          git am *.patch  │
                                          │
                          Commits added   │
```

---

### 📊 Сравнение подходов

| Критерий | Fork + PR | Patch (format-patch/am) |
| :--- | :--- | :--- |
| **Платформа** | GitHub, GitLab, Bitbucket | Любой Git, email |
| **CI/CD интеграция** | ✅ Автоматически | ❌ Вручную |
| **Code review** | ✅ Веб-интерфейс, комментарии | ⚪ Email, git send-email |
| **История коммитов** | Сохраняется | Сохраняется (с авторством) |
| **Требует аккаунта** | ✅ Да | ❌ Нет |
| **Размер изменений** | Любые | Лучше небольшие (<1000 строк) |
| **Использование** | Modern open-source | Linux kernel, Git itself, email workflow |

---

### 💡 Практические примеры

#### Пример 1: Fork workflow для bugfix

```bash
# Синхронизация с upstream перед работой
git fetch upstream
git checkout main
git rebase upstream/main

# Создание ветки
git checkout -b fix/null-pointer-deref

# Внесение изменений
# ... edit files ...
git add src/parser.c
git commit -m "fix: prevent null pointer dereference in parse_header()"

# Push и создание PR
git push -u origin fix/null-pointer-deref
# Далее: создать PR через GitHub/GitLab UI
```

#### Пример 2: Отправка патча по email

```bash
# Создать патчи
git format-patch --to=maintainer@example.com -3 HEAD

# Отправить (требуется настроенный SMTP)
git send-email *.patch

# Или вручную через почтовый клиент
# Прикрепить *.patch файлы к письму
```

#### Пример 3: Применение патча от контрибьютора

```bash
# Получить патч (email/файл)
wget https://example.com/fix.patch

# Проверить патч без применения
git apply --check fix.patch

# Применить с созданием коммита
git am fix.patch

# Или применить без коммита (для проверки)
git apply fix.patch
git add .
git commit -m "fix: apply external patch from contributor"
```

#### Пример 4: Создание патча для конкретного файла

```bash
# Дифф между ветками для конкретного файла
git diff main feature -- src/driver.c > driver.patch

# Применить дифф (не сохраняет авторство коммита!)
git apply driver.patch

# Для сохранения авторства использовать format-patch
git format-patch main..feature -- src/driver.c
```

---

### 🔧 Продвинутые техники

#### git request-pull (запрос на pull)

```bash
# Отправить maintainer'у ссылку на ваши изменения
git request-pull main git://github.com/user/repo.git feature-branch

# Вывод: краткая сводка изменений для включения в email
```

#### git stash для временных патчей

```bash
# Сохранить изменения в патч
git stash push -m "WIP: driver fix"
git stash show -p > wip.patch

# Восстановить из патча
git stash pop
# Или
git apply wip.patch
```

#### Cherry-pick как альтернатива патчу

```bash
# Взять конкретный коммит из другой ветки/форка
git cherry-pick abc1234

# Из другого remote
git fetch origin
git cherry-pick origin/feature-branch^..origin/feature-branch
```

---

### ⚠️ Частые проблемы и решения

| Проблема | Причина | Решение |
| :--- | :--- | :--- |
| `git am` не применяет патч | Конфликты или устаревшая база | `git rebase upstream/main` затем `git am` |
| Патч не применяется (path not found) | Изменилась структура проекта | Использовать `git apply --directory=<prefix>` |
| Потеряно авторство в коммите | Применено через `git apply` вместо `git am` | Использовать `git am` для сохранения автора |
| Форк устарел от upstream | Давно не синхронизировались | `git fetch upstream && git rebase upstream/main` |
| Конфликты в PR | Upstream изменился после создания форка | Rebase с upstream main в локальной ветке |

---

### 📋 Чеклист для контрибьюшн

**Fork + PR:**
- [ ] Создать форк через веб-интерфейс
- [ ] Добавить upstream remote
- [ ] Синхронизироваться с upstream main
- [ ] Создать feature-ветку с понятным именем
- [ ] Сделать атомарные коммиты по Conventional Commits
- [ ] Запустить тесты локально
- [ ] Push в свой форк
- [ ] Создать PR с описанием изменений
- [ ] Ответить на комментарии ревьюеров
- [ ] Внести правки (force push после rebase)
- [ ] Удалить ветку после merge

**Patch workflow:**
- [ ] Убедиться, что изменения на актуальной базе
- [ ] Создать патчи через `git format-patch`
- [ ] Проверить патчи: `git am --show-current-patch`
- [ ] Отправить maintainer'у (email/трекер)
- [ ] Дождаться обратной связи
- [ ] Внести правки и отправить v2 патч

---

### 🎯 Когда что использовать

| Ситуация | Рекомендуемый подход |
| :--- | :--- |
| **GitHub/GitLab проект** | Fork + Pull Request |
| **Linux kernel / Git project** | Patch + git send-email |
| **Быстрая правка опечатки** | GitHub UI edit (без форка) |
| **Работа без интернета** | Patch файлы (перенести на USB) |
| **Внутренний корпоративный проект** | Fork + MR (GitLab) |
| **Конфиденциальные изменения** | Patch через защищённый канал |
| **Несколько независимых правок** | Отдельные PR или серия патчей |

---

## План действий
- [ ] Настроить SSH-ключи для GitHub/GitLab для работы с форками
- [ ] Добавить upstream remote в существующие проекты
- [ ] Потренироваться: создать форк, сделать PR в test-репозиторий
- [ ] Настроить git send-email для отправки патчей (если нужно)
- [ ] Добавить в CONTRIBUTING.md инструкции для контрибьюторов
- [ ] Создать шаблон PR/MR с чеклистом для команды
- [ ] Научиться использовать `git am --show-current-patch` для отладки
- [ ] Практиковать `git rebase upstream/main` перед созданием PR

## Источники и ссылки
- https://docs.github.com/en/get-started/quickstart/fork-a-repo — GitHub Fork Guide
- https://docs.gitlab.com/ee/user/project/repository/forking_workflow.html — GitLab Forking Workflow
- https://git-scm.com/docs/git-format-patch — Официальная docs git format-patch
- https://git-scm.com/docs/git-am — Официальная docs git am
- https://www.kernel.org/doc/html/latest/process/submitting-patches.html — Linux Kernel Patch Guide
- https://github.com/firstaidgit/io — Поиск по вопросам о Git
- https://learngitbranching.js.org/ — Интерактивная визуализация

## Связанные заметки

- [[git-best-practices.md]]