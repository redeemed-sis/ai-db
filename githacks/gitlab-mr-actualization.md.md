# GitLab MR: Актуализация feature-ветки с master

## Мой вопрос
> Как правильно обновить feature-ветку изменениями из master для успешного слияния Merge Request в GitLab, какие есть стратегии и какая предпочтительна для embedded-проекта?

## Ключевые выводы ИИ

### 📊 Доступные стратегии

| Стратегия | Команда | История | Когда использовать |
| :--- | :--- | :--- | :--- |
| **Rebase** | `git rebase origin/master` | Линейная, чистая | ✅ **Рекомендуется** для атомарных коммитов |
| **Merge** | `git merge origin/master` | С merge-коммитом | Если важен контекст, когда фича обновлялась |
| **GitLab UI** | Кнопка "Rebase" в MR | Линейная | Быстро, без локальных действий |

---

### 🎯 Рекомендуемый workflow (Rebase)

**Почему rebase предпочтительнее:**
- ✅ Сохраняет линейную историю
- ✅ Упрощает `git bisect`
- ✅ Соответствует best practices из [[git-best-practices.md]]
- ✅ Меньше merge-коммитов в истории

**Пошаговая инструкция:**

```bash
# 1. Переключиться на feature-ветку
git checkout feature/293-rfmc-ddr4

# 2. Получить актуальные изменения из remote
git fetch origin

# 3. Ребазить feature на master
git rebase origin/master

# Если конфликты:
# ────────────────────────────────────────
# 1. Посмотреть статус
git status

# 2. Разрешить конфликты в файлах
#    (открыть редактор, найти <<<<<<<, =======, >>>>>>>)

# 3. Отметить разрешённые файлы
git add src/file.c test/file_test.cc

# 4. Продолжить rebase
git rebase --continue

# 5. Повторять пока rebase не завершится
# ────────────────────────────────────────

# 4. Если rebase прошёл успешно — протестировать
make clean && make
ctest --output-on-failure

# 5. Отправить изменения в GitLab (force push!)
git push --force-with-lease origin feature/293-rfmc-ddr4

# ⚠️ ВАЖНО: 
# --force-with-lease безопаснее чем --force
# Он проверит, что никто не пушил в ветку после вашего fetch
```

---

### 🔄 Альтернатива: Merge master в feature

**Когда использовать:**
- Если команда договорилась использовать merge вместо rebase
- Если нужно сохранить историю, когда именно фича обновлялась
- Если в фиче уже работают несколько разработчиков

```bash
git checkout feature/293-rfmc-ddr4
git fetch origin
git merge origin/master -m "Merge master into feature/293-rfmc-ddr4"

# Разрешить конфликты если есть
git add .
git commit  # Или git merge --continue

# Push без force (так как это новый merge-коммит)
git push origin feature/293-rfmc-ddr4
```

**Результат в истории:**
```
master:   A──B──C──G──H
                   \    \
feature:            D──E──F──M  (M = merge commit)
```

---

### 🌐 GitLab UI: Rebase через веб-интерфейс

**Самый простой способ (GitLab 12.8+):**

1. Открыть Merge Request
2. Нажать кнопку **"Rebase"** (справа, рядом с "Merge")
3. Подождать завершения
4. Если конфликты — GitLab покажет ошибку, нужно решать локально

**Преимущества:**
- ✅ Не нужно ничего делать локально
- ✅ GitLab сам выполнит `git rebase`
- ✅ Автоматически запустит CI/CD пайплайн

**Недостатки:**
- ⚠️ Нельзя контролировать разрешение конфликтов
- ⚠️ Если конфликты сложные — всё равно придётся делать локально

---

### ⚠️ Разрешение конфликтов: пошагово

**Сценарий:** Конфликт в `test/rfmc9000.cc`

```bash
# Git сообщает о конфликте
Auto-merging test/rfmc9000.cc
CONFLICT (content): Merge conflict in test/rfmc9000.cc
error: could not apply abc1234... feat(test): add DDR4 validation
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".

# 1. Открыть файл, найти маркеры конфликтов
<<<<<<< HEAD
TEST(Rfmc9000, ddr_lfm) {
    // Старый код из feature
=======
TEST(Rfmc9000, ddr_lfm) {
    // Новый код из master
>>>>>>> abc1234... feat(test): add DDR4 validation

# 2. Принять решение:
#    - Оставить только HEAD (ваш код)
#    - Оставить только incoming (код из master)
#    - Скомбинировать оба

# 3. После редактирования файла
git add test/rfmc9000.cc

# 4. Продолжить rebase
git rebase --continue

# 5. Если нужно пропустить коммит (редко!)
git rebase --skip

# 6. Если всё сломалось — откатиться
git rebase --abort
```

---

### 🔍 Проверка перед push

```bash
# 1. Убедиться, что rebase завершён
git status
# Должно быть: "nothing to commit, working tree clean"

# 2. Проверить историю
git log --oneline --graph -10

# 3. Убедиться, что коммиты атомарны и соответствуют Conventional Commits
git log --oneline HEAD~5..HEAD

# 4. Запустить тесты
make test

# 5. Проверить, что можно сделать force push безопасно
git push --force-with-lease --dry-run origin feature/293-rfmc-ddr4

# 6. Если dry-run ок — делать реальный push
git push --force-with-lease origin feature/293-rfmc-ddr4
```

---

### 🛡 Безопасность при force push

**Всегда используйте `--force-with-lease` вместо `--force`!**

| Флаг | Поведение | Риск |
| :--- | :--- | :--- |
| `--force` | Перезаписывает remote без проверок | 🔴 Может затереть чужие коммиты |
| `--force-with-lease` | Проверяет, что remote не изменился | 🟢 Безопасно для командной работы |

**Сценарий катастрофы с `--force`:**
```
# Разработчик A:
git push origin feature  # Коммит abc1234

# Разработчик B:
git checkout feature
git commit -m "New work"  # Коммит def5678
git push origin feature   # Успешно

# Разработчик A (не зная о def5678):
git rebase master
git push --force origin feature  # 😱 СТИРАЕТ коммит def5678!
```

**С `--force-with-lease`:**
```
git push --force-with-lease origin feature
# ! [remote rejected] feature -> feature (stale info)
# error: failed to push some refs to '...'
# 
# Git говорит: "Подожди, кто-то пушил после твоего fetch!"
```

---

###  Чеклист перед обновлением feature

- [ ] Сохранить все локальные изменения (`git stash` если нужно)
- [ ] Получить актуальный master (`git fetch origin`)
- [ ] Переключиться на feature (`git checkout feature/...`)
- [ ] Сделать rebase (`git rebase origin/master`)
- [ ] Разрешить конфликты если есть
- [ ] Запустить сборку (`make`)
- [ ] Запустить тесты (`ctest`)
- [ ] Проверить историю (`git log --oneline --graph`)
- [ ] Push с `--force-with-lease`
- [ ] Проверить, что MR в GitLab обновился
- [ ] Убедиться, что CI/CD пайплайн зелёный

---

### 🎓 Когда что использовать

| Ситуация | Стратегия | Обоснование |
| :--- | :--- | :--- |
| **Индивидуальная фича** | `rebase` | Чистая история, легко ревьюить |
| **Командная фича (несколько dev)** | `merge` | Не ломает работу других |
| **Срочный хотфикс** | GitLab UI rebase | Быстро, минимум действий |
| **Долгосрочная ветка** | Периодический `merge` | Сохраняет точки синхронизации |
| **Перед финальным MR** | `rebase` + squash | Один чистый коммит в main |

---

## План действий
- [ ] Настроить GitLab MR: разрешить только "Rebase" или "Squash" при merge в master
- [ ] Добавить в `.gitlab-ci.yml` проверку: `git merge-base --is-ancestor origin/master HEAD`
- [ ] Создать alias для быстрого rebase: `git config alias.up '!git fetch origin && git rebase origin/master'`
- [ ] Документировать в CONTRIBUTING.md: "Перед MR всегда делайте rebase с master"
- [ ] Настроить pre-push хук: автоматический запуск тестов перед force push
- [ ] Провести workshop: "Как разрешать конфликты при rebase без паники"
- [ ] Добавить в MR template чеклист: "Rebased with master: [ ]"

## Источники и ссылки
- https://docs.gitlab.com/ee/user/project/merge_requests/rebase_workflow.html — GitLab Rebase Workflow
- https://git-scm.com/docs/git-rebase — Официальная docs по rebase
- https://www.atlassian.com/git/tutorials/merging-vs-rebasing — Merge vs Rebase
- https://docs.gitlab.com/ee/user/project/merge_requests/squash_and_merge.html — GitLab Squash and Merge
- https://github.blog/2022-06-08-writing-better-commit-messages/ — Best practices for commit messages

## Связанные заметки
- [[merge.md]]
- [[rebase.md]]
- [[merge-ff-noff.md]]