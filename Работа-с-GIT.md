```markdown
# Работа с Git

## Ветки

### Основные ветки

| Ветка | Назначение |
|-------|------------|
| `main` | Стабильная версия, готовая к релизу |
| `develop` | Основная ветка разработки |

### Временные ветки

| Тип ветки | Формат имени | Пример |
|-----------|--------------|--------|
| Новая функциональность | `feature/краткое-описание` | `feature/chat-messages` |
| Исправление бага | `bugfix/краткое-описание` | `bugfix/connection-drop` |
| Срочное исправление | `hotfix/краткое-описание` | `hotfix/crash-on-start` |

### Как создавать новые ветки

```bash
git checkout develop
git pull origin develop
git checkout -b feature/название-фичи
git push -u origin feature/название-фичи
gitGraph