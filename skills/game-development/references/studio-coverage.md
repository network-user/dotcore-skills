# Карта адаптации Game Studios

Исходник: [Claude Code Game Studios](https://github.com/donchitos/claude-code-game-studios), snapshot `abc0de79d6ceb0b5d7aa693945849b3937afbe6a`, MIT. Пакет сохраняет модель студии как офлайн-справки и переносимые инструкции для Codex, Grok и OpenCode.

## Полный набор

Под [references/game-studios/](game-studios/) лежит почти полная копия исходного шаблона: 783 файла - `.claude/` (78 SKILL.md, 49 агентов, hooks, rules, scripts, docs, genres, engines), корневые `CLAUDE.md`, `project.yaml`, `README.md`, `UPGRADING.md`, а также каталоги `design/`, `docs/`, `production/`, `src/` и `studio-tests/`. Исключены служебные файлы `.git/` и пути с именами `secret`, `token`, `credential`, `password`, `private`, `.env`, ключами и сертификатами. Это справки для чтения, а не исполняемая инфраструктура.

| Исходная часть | Где в пакете |
|----------------|--------------|
| 78 SKILL.md в `.claude/skills/` (75 операций и 3 старых имени) | [game-studios/.claude/skills/](game-studios/.claude/skills/) и краткий каталог в [studio-operations.md](studio-operations.md) |
| 49 агентов | [game-studios/.claude/agents/](game-studios/.claude/agents/); сводка ролей в [studio-operations.md](studio-operations.md) |
| 18 hooks, permissions, `settings.json`, `statusline.sh` | [game-studios/.claude/hooks/](game-studios/.claude/hooks/) и [game-studios/.claude/settings.json](game-studios/.claude/settings.json); перенос проверок в [studio-quality.md](studio-quality.md) |
| 14 path-scoped правил | [game-studios/.claude/rules/](game-studios/.claude/rules/) и таблица доменов в [studio-quality.md](studio-quality.md) |
| 62 шаблона документов | [game-studios/.claude/docs/templates/](game-studios/.claude/docs/templates/) и семь компактных форм в [studio-deliverables.md](studio-deliverables.md) |
| Seven фаз проекта, `project.yaml`, `modes.rigor` | [game-studios/CLAUDE.md](game-studios/CLAUDE.md), [game-studios/project.yaml](game-studios/project.yaml), [studio-workflow.md](studio-workflow.md), [studio-operations.md](studio-operations.md) |
| Движковые таблицы, жанры и справочники | [game-studios/.claude/engines/](game-studios/.claude/engines/), [game-studios/.claude/genres/](game-studios/.claude/genres/), [game-studios/.claude/docs/](game-studios/.claude/docs/) |
| Система тестирования шаблона | [game-studios/studio-tests/](game-studios/studio-tests/); self-check в [studio-quality.md](studio-quality.md) |
| 79 модулей из awesome-gamedev | [gamedev-skills/skills/](gamedev-skills/skills/) через [игровой роутер](gamedev-skills/SKILL.md) |

## Правила использования

- Скопированные `.claude/`-файлы - это архив исходника. Не запускай hooks, скрипты, slash-команды и агентов как исполняемую инфраструктуру текущего хоста.
- Используй их как детальные справки, когда кратких файлов пакета недостаточно. Для обычной работы хватает [studio-operations.md](studio-operations.md), [studio-quality.md](studio-quality.md) и [studio-deliverables.md](studio-deliverables.md).
- Claude-специфичные поля frontmatter (`allowed-tools`, `model`, `hooks`) не являются разрешениями для текущего агента. Права и ограничения задаёт хост и правила проекта.
- Минимальный режим остаётся значением по умолчанию. Увеличивай вес процесса только по задаче или просьбе пользователя.

Это адаптация поведения, а не копия wrapper-инфраструктуры Claude Code. История git и каталог `.git/` не являются частью скилла.
