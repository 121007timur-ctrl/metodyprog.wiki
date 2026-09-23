# Структура Git

## Схема веток

![Ветки](images/git_branches.png)

| Ветка | Назначение | Кто пишет |
|-------|------------|-----------|
| `main` | Стабильная версия для сдачи. Изменения — только через Pull Request | все, через PR |
| `develop` | Интеграция готовых задач перед `main` | все, через PR |
| `feature/client-update` | Клиент: окна, синглтон | Насыров Тимур |
| `feature/dalakov` | Вариант 4, UnitTest, Doxygen, UML, тест-кейсы | Далаков Аслан |
| `feature/<задача>` | Новая задача участника | автор задачи |
| `hotfix/<ошибка>` | Срочное исправление в `main` | любой |

```mermaid
gitGraph
    commit id: "Create README"
    commit id: "client + server"
    branch develop
    commit id: "сервер (Тимур)"
    checkout main
    branch feature/client-update
    commit id: "клиент (Тимур)"
    checkout main
    commit id: "Doxygen workflow"
    branch feature/dalakov
    commit id: "Вариант 4"
    commit id: "UnitTest"
    commit id: "Doxygen"
    commit id: "UML + тест-кейсы"
    checkout main
    merge feature/dalakov id: "PR"
```

## Структура репозитория

```
metodyprog/
├── .github/workflows/
│   ├── tests.yml          # CI: сборка и запуск юнит-тестов
│   └── doxygen.yml        # CI: документация, 0 предупреждений, gh-pages
├── server/                # сервер: MyTcpServer, Database, server_functions, newton
├── client/                # клиент: AUTHregForm, MainWindow, ClientAPI, functionclient
│   ├── test/              # тесты Тимура
│   └── test_case/         # тест-кейс и дефект клиента (xlsx)
├── tests/                 # юнит-тесты Qt Test (tests.pro)
├── docs/
│   ├── mainpage.md        # главная страница Doxygen
│   ├── uml/               # PlantUML-исходники и PNG диаграмм
│   └── testing/           # тест-кейсы и дефекты (xlsx)
├── test-cases/            # чек-лист и тест-кейсы (md)
├── bin/                   # собранные exe
├── Doxyfile               # конфигурация Doxygen
├── test-plan.md           # тест-план
└── README.md
```

## Три состояния файла

| Состояние | Команда перехода |
|-----------|------------------|
| Рабочая папка → индекс | `git add <файл>` |
| Индекс → локальный репозиторий | `git commit -m "сообщение"` |
| Локальный → GitHub | `git push` |

Порядок работы с ветками — на странице [Работа с Git](Работа-с-GIT).
