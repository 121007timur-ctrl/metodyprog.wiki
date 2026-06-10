# Структура Git репозитория

## Что такое Git репозиторий?

Git репозиторий — это хранилище всех файлов проекта и полной истории изменений.

## Три состояния файла в Git

| Состояние | Описание | Команда |
|-----------|----------|---------|
| Working Directory | Файлы на вашем компьютере | git status |
| Staging Area | Файлы, подготовленные к коммиту | git add file |
| Local Repository | Коммиты, сохранённые локально | git commit -m "message" |
| Remote Repository | Коммиты на GitHub сервере | git push |

## Структура репозитория metodyprog

- .github/workflows/doxygen.yml - GitHub Actions
- client/main.cpp - Точка входа клиента
- client/client.pro - Qt проект
- server/ - Серверная часть
- test-cases/01_menu_test_cases.md - Тесты меню
- test-cases/02_list_elements_test_cases.md - Тесты списков
- test-cases/03_filters_test_cases.md - Тесты фильтров
- test-cases/04_sorting_test_cases.md - Тесты сортировки
- tests/test_filter.cpp - Юнит-тесты
- tests/README.md - Инструкция по тестам
- Doxyfile - Настройки документации
- README.md - Главный файл проекта
- test-plan.md - Стратегия тестирования
- report.md - Отчёт о работе

## Ветки в проекте

- main - Стабильная версия
- develop - Интеграция фич
- feature/test-cases - Тест-кейсы

## Как создать новую ветку

git checkout -b feature/название

## Как переключиться между ветками

git checkout main
git checkout develop

## Как отправить ветку на GitHub

git push origin feature/название

## Правила работы с ветками

1. Не пушить напрямую в main и develop
2. Любые изменения через Pull Request
3. PR проверяет минимум один участник

## Полезные команды Git

git branch - Показать все ветки
git checkout -b name - Создать ветку и переключиться
git branch -d name - Удалить ветку локально
git status - Показать статус файлов
git add . - Добавить все файлы
git commit -m "msg" - Создать коммит
git push - Отправить на GitHub
git pull - Скачать изменения