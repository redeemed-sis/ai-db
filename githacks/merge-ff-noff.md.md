# Git Merge: --ff-only vs --no-ff (Визуальное сравнение)

## Мой вопрос
> В чём визуальная и практическая разница между флагами `--ff-only` и `--no-ff` при git merge, и когда какой использовать?

## Ключевые выводы ИИ

### 📊 Визуальное сравнение (ASCII-графы)

**Исходное состояние:**
```
main:     A──B──C
                   \
feature:            D──E──F
```

---

#### 🔹 Сценарий 1: Ветки НЕ расходились (возможно fast-forward)

```
main:     A──B──C
                   \
feature:            D──E──F  (HEAD -> feature)
```

**`git merge feature` (по умолчанию, fast-forward):**
```
main:     A──B──C──D──E──F  (HEAD -> main, feature)
                                 ↑
                         Просто сдвинули указатель
```
✅ Нет merge-коммита  
✅ История линейная  
⚠️ Не видно, где была фича

---

**`git merge --no-ff feature`:**
```
main:     A──B──C──M  (HEAD -> main)
                   \ /
feature:            D──E──F  (feature)
```
✅ Есть merge-коммит `M`  
✅ Видно границы фичи  
⚠️ История чуть менее линейная

---

**`git merge --ff-only feature`:**
```
main:     A──B──C──D──E──F  (HEAD -> main, feature)
```
✅ То же, что обычный fast-forward  
✅ Гарантирует линейность  
⚠️ Если бы ветки разошлись — команда упала бы с ошибкой

---

#### 🔹 Сценарий 2: Ветки РАЗОШЛИСЬ (fast-forward невозможен)

```
main:     A──B──C──G──H  (HEAD -> main)
                   \
feature:            D──E──F  (feature)
```

**`git merge feature` (по умолчанию, recursive):**
```
main:     A──B──C──G──H──M  (HEAD -> main)
                   \      /
feature:            D──E──F  (feature)
```
✅ Автоматическое трёхстороннее слияние  
✅ Создаётся merge-коммит `M`  
⚠️ Если есть конфликты — нужно решать вручную

---

**`git merge --no-ff feature`:**
```
main:     A──B──C──G──H──M  (HEAD -> main)
                   \      /
feature:            D──E──F  (feature)
```
✅ То же, что обычный merge (когда FF невозможен, `--no-ff` не меняет поведение)  
✅ Всегда создаёт merge-коммит

---

**`git merge --ff-only feature`:**
```
❌ ОШИБКА:
   fatal: Not possible to fast-forward, aborting.
```
✅ Гарантирует, что история останется линейной  
✅ Полезно в CI/CD для enforcement policy  
⚠️ Требует предварительного rebase фичи на main

---

### 📋 Сравнительная таблица

| Флаг | Если FF возможен | Если FF невозможен | История | Когда использовать |
| :--- | :--- | :--- | :--- | :--- |
| *(по умолчанию)* | Сдвиг указателя (нет M-коммита) | Создаёт merge-коммит (recursive) | Смешанная | Общая работа, когда не важно |
| `--no-ff` | **Создаёт merge-коммит** | Создаёт merge-коммит | Сохраняет "пузыри" фич | Хотим видеть границы фич в истории |
| `--ff-only` | Сдвиг указателя | **Ошибка, abort** | Строго линейная | CI/CD, защита main, линейная история |

---

### 🎯 Практические примеры

**1. Политика "линейная история в main":**
```bash
# В CI перед merge в main
git checkout main
git merge --ff-only feature-branch
# Если не вышло — разработчик должен сделать:
git checkout feature-branch
git rebase main
# И повторить merge
```

**2. Сохранение контекста фичи:**
```bash
# Для долгосрочных фич, которые хочется видеть в истории
git merge --no-ff feature-branch -m "Merge feature-x: add DDR4 support"
```

**3. Быстрый мердж мелких правок:**
```bash
# Для typo-fix, docs, мелких chore — не захламлять историю
git merge feature-typo-fix  # fast-forward, если возможно
```

---

### 🔍 Как проверить, что будет до реального merge

```bash
# Посмотреть, возможен ли fast-forward
git merge --ff-only --dry-run feature
# Если ничего не вывело — FF возможен

# Посмотреть, какие файлы изменятся
git merge --no-commit --stat feature

# Увидеть граф до слияния
git log --oneline --graph --all -20
```

---

### ⚠️ Частые ошибки

| Ошибка | Симптомы | Решение |
| :--- | :--- | :--- |
| `--ff-only` упал с ошибкой | Ветки разошлись | Сделать `git rebase main` в фиче |
| Забыл `--no-ff` | Фича "растворилась" в истории | Использовать `git reflog` для отката, перемерджить |
| Конфликты при merge | Git просит разрешения | `git status` → решить конфликты → `git add` → `git merge --continue` |
| Случайный merge не в ту ветку | История испорчена | `git reset --hard HEAD@{1}` (из reflog) |

---

## План действий
- [ ] Настроить в CI проверку: `git merge --ff-only` для ветки main
- [ ] Добавить в CONTRIBUTING.md правило: "долгосрочные фичи мерджить с --no-ff"
- [ ] Создать alias для частых сценариев:
  ```bash
  git config alias.merge-ff 'merge --ff-only'
  git config alias.merge-noff 'merge --no-ff -m'
  ```
- [ ] Научиться читать `git log --graph --oneline --all` для анализа истории
- [ ] Практиковаться на тестовом репо: создавать ветки, мерджить с разными флагами, смотреть на граф
- [ ] Добавить pre-merge хук, который предупреждает, если merge в main без --ff-only

## Источники и ссылки
- https://git-scm.com/docs/git-merge#Documentation/git-merge.txt---ff-only — Официальная docs по --ff-only
- https://git-scm.com/docs/git-merge#Documentation/git-merge.txt---no-ff — Официальная docs по --no-ff
- https://www.atlassian.com/git/tutorials/using-branches/git-merge — Atlassian: визуальные примеры merge
- https://learngitbranching.js.org/ — Интерактивная визуализация git-команд
- https://nvie.com/posts/a-successful-git-branching-model/ — Git Flow: когда какой merge использовать

## Связанные заметки

- [[merge.md]]