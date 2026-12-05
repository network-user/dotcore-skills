# dotcore-skills

<p>
  <img src="https://img.shields.io/badge/Runtime-PowerShell%20%7C%20Bash-5391FE?style=flat" alt="Runtime" />
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-555?style=flat" alt="Platform" />
  <img src="https://img.shields.io/badge/Category-Agent%20Skills-orange?style=flat" alt="Category" />
  <!-- loc:start --><img src="https://img.shields.io/badge/lines_of_code-58451-lightgrey?style=flat" alt="58451 lines of code" /><!-- loc:end -->
</p>

<img src="docs/cover.svg" width="720" alt="dotcore-skills" />

<!-- audit:start -->
<p>
  <a href="docs/audit/latest.md"><img src="https://img.shields.io/badge/security_audit-passed_with_warnings-dbab09?style=flat" alt="security audit passed with warnings - full, leaks + code" /></a>
  <a href="docs/audit/2026-10-03-quiet-harbor.md"><img src="https://img.shields.io/badge/date-2026--10--03-555?style=flat" alt="audit date" /></a>
</p>
<!-- audit:end -->

Монорепо хранит Agent Skills экосистемы **DotCore** в формате `<name>/SKILL.md` и устанавливает их в поддерживаемые coding-агенты. `agents.targets.json` задаёт пути, которые читают PowerShell- и Bash-установщики.

## Что внутри

<img src="docs/readme/inside.svg" width="720" alt="Группы скиллов dotcore-skills" />

## Скиллы

Установщик ставит 13 скиллов. Папка `_template` пропускается.

| Скилл | Назначение | Триггеры |
|-------|------------|----------|
| [generate-readme](skills/generate-readme/) | README в стандарте DotCore и правила агентов. Перед записью спрашивает уровень, степень иллюстраций и лицензию, текст секций короткий, схема по выбору | «обнови README», «полный режим», «настрой правила проекта» |
| [sync-project-rules](skills/sync-project-rules/) | Только `AGENTS.md` и rule-файлы, без README, обложки и LoC | «обнови AGENTS.md», «синхронизируй правила проекта» |
| [pre-deploy-audit](skills/pre-deploy-audit/) | Утечки и код перед деплоем или public; полный режим пишет findings и coverage ledger | «аудит безопасности», «найди уязвимости», «проверь на утечки» |
| [generate-dotcore-image](skills/generate-dotcore-image/) | Картинки в стиле DotCore: генерация или restyle, raster либо SVG | «картинка в стиле dotcore», «перерисуй в .ядро» |
| [generate-styled-image](skills/generate-styled-image/) | Кадр в стиле из файла канона этого запроса, сюжет только из текущего фрагмента | «в этом стиле», «по канону», «иллюстрация к фрагменту» |
| [dotcore-design](skills/dotcore-design/) | UX/UI для web, mobile и desktop: сценарии, дизайн-система, ревью | «спроектируй интерфейс», «проверь UX/UI» |
| [sepia](skills/sepia/) | De-AI: художественный текст и профессиональная проза, русский регистр DotCore | «убери ИИ-слог», «humanize» |
| [author-voice](skills/author-voice/) | Профиль собственного голоса: создать, обновить и применить | «сохрани мой стиль», «пиши как я» |
| [text-naturalizer](skills/text-naturalizer/) | Редактура сообщений и прозы без обещаний обхода детекторов | «сделай текст живым», «убери шаблонность» |
| [launch-video](skills/launch-video/) | Короткий ролик по реальным функциям проекта: раскадровка, видео и подпись | «сделай launch video», «product demo» |
| [html-motion](skills/html-motion/) | Автономные HTML-сцены; по умолчанию режим DotCore | «сгенерируй HTML-анимацию», «animated hero» |
| [android-development](skills/android-development/) | Маршрутизатор для 42 Android-модулей и локальных справочных материалов | «Android-приложение», «Jetpack Compose», «Android API» |
| [game-development](skills/game-development/) | Маршрутизатор для 79 игровых модулей, полный офлайн-набор Game Studios (78 скиллов, 49 ролей) и переносимый workflow | «разработка игры», «Godot/Unity/Unreal», «игровой прототип» |
| [_template](skills/_template/) | Заготовка нового скилла, не устанавливается | - |

Как добавить скилл: [docs/ADDING_SKILL.md](docs/ADDING_SKILL.md).

## Запуск

Из корня репозитория запусти установщик для всех настроенных агентов или выбери отдельные пакеты.

```powershell
.\scripts\install.ps1
.\scripts\install.ps1 -Skill android-development,game-development
```

```bash
./scripts/install.sh
./scripts/install.sh android-development,game-development
```

## Куда ставится

Полная таблица user-level и project-level путей: [docs/AGENTS_PATHS.md](docs/AGENTS_PATHS.md).

| ID | Агент | User-level каталог |
|----|-------|--------------------|
| `cursor` | Cursor | `~/.cursor/skills/<name>/` |
| `claude` | Claude Code | `~/.claude/skills/<name>/` |
| `codex` | OpenAI Codex | `~/.codex/skills/<name>/` |
| `gemini` | Gemini CLI | `~/.gemini/skills/<name>/` |
| `agents` | Universal | `~/.agents/skills/<name>/` |
| `opencode` | OpenCode | `~/.config/opencode/skills/<name>/` |
| `goose` | Goose | `~/.config/goose/skills/<name>/` |
| `roo` | Roo Code | `~/.roo/skills/<name>/` |
| `junie` | Junie | `~/.junie/skills/<name>/` |
| `amp` | Amp | `~/.config/agents/skills/<name>/` |
| `grok` | Grok | `~/.grok/skills/<name>/` |

## Команды

| Команда | Назначение |
|---------|------------|
| `.\scripts\install.ps1` | Все скиллы во все user-level каталоги |
| `.\scripts\install.ps1 -Skill android-development,game-development` | Только Android- и game-development пакеты |
| `.\scripts\install.ps1 -Agent cursor,claude` | Выбранные агенты |
| `.\scripts\install.ps1 -Link` | Junction вместо копии |
| `.\scripts\install.ps1 -ListAgents` | ID агентов и пути |
| `.\scripts\sync-to-project.ps1 -Target <path> -Skill a,b` | Выбранные скиллы в проект |
| `.\scripts\sync-to-project.ps1 -Target <path> -AllAgents` | Все project-level каталоги из конфига |

Bash-вариант: `./scripts/install.sh`, фильтры `AGENTS=cursor,claude` и `LINK=1`, список `--list-agents`. Для проекта используются `./scripts/sync-to-project.sh <path> a,b` и `ALL_AGENTS=1`.

## Стек

<p>
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white" alt="PowerShell" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
</p>

## Тесты

CI проверяет frontmatter и ссылки аудита, а также запускает два Node.js валидатора контрактов `pre-deploy-audit`.

```bash
node skills/pre-deploy-audit/validate-findings.test.cjs
node skills/pre-deploy-audit/validate-coverage-ledger.test.cjs
```

## Архитектура

Контент хранится в `skills/<name>/`; установщики копируют папку целиком. Android- и game-development пакеты содержат вложенные модули, которые открываются по запросу.

```text
dotcore-skills/
├── skills/
│   ├── <name>/SKILL.md
│   ├── android-development/
│   │   ├── SKILL.md
│   │   └── references/android/       # 42 Android-модуля
│   ├── game-development/
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── gamedev-skills/       # router и 79 игровых модулей
│   │       ├── game-studios/         # полная копия шаблона Game Studios
│   │       └── studio-*.md           # краткие инструкции и карта адаптации
│   └── _template/                    # установщик пропускает
├── scripts/
│   ├── agents.targets.json           # пути агентов
│   ├── install.{ps1,sh}
│   └── sync-to-project.{ps1,sh}
├── docs/
└── .github/workflows/validate-skills.yml
```

- **Пути агентов:** один источник правды в `agents.targets.json`.
- **Установка:** корневые skill-папки копируются целиком; вложенные модули остаются частью пакета.
- **Валидация:** имя папки совпадает с `name` во frontmatter `SKILL.md`.
- **Bash:** установщик читает JSON через Python 3, без `jq`.

## Лицензия

© 2026 DotCore.

Исходный код открыт. Личное некоммерческое использование разрешено: запуск, локальная копия и правка для себя. Бизнес, коммерция, использование в организации или для заказчика, публикация и распространение требуют предварительного письменного согласия автора. Это не open source. См. [LICENSE](LICENSE). Вложенные Android- и game-development материалы сохраняют исходные лицензии и уведомления в `skills/<name>/LICENSES/`.
