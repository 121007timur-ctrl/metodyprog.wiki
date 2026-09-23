# Работа с Git

## Новая задача

```bash
git checkout main
git pull
git checkout -b feature/<задача>     # например feature/variant4-newton
# ... работа ...
git add <файлы>
git commit -m "Вариант 4: команда NEWTON на сервере"
git push -u origin feature/<задача>
```
Затем на GitHub: **Compare & pull request** → база `main` (или `develop`) → описать изменения.

## Правила

1. Не коммитить напрямую в `main` — только Pull Request.
2. PR сливается, когда зелёные проверки **Unit Tests** и **Doxygen**.
3. Одна ветка — одна задача. Имя: `feature/…`, `bugfix/…`, `hotfix/…`.
4. Сообщение коммита — что сделано, по-русски: «UnitTest: тесты базы данных».
5. Не коммитить сборку: папки `build/`, `build-*/`, `*.o`, `*.exe` (кроме `bin/`), `docs/html/` — в `.gitignore`.

## Полезные команды

| Задача | Команда |
|--------|---------|
| Статус | `git status` |
| История с ветками | `git log --oneline --graph --all` |
| Переключиться | `git checkout develop` |
| Обновить ветку из main | `git pull origin main` |
| Отменить правки в файле | `git checkout -- <файл>` |
| Список веток на GitHub | `git branch -r` |
