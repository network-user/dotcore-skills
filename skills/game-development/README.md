# Game Development

Пакет объединяет 79 игровых модулей из [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) и переносимую модель студии из [Claude Code Game Studios](https://github.com/donchitos/claude-code-game-studios). В ней сохранены 49 ролей и 75 workflow-операций; hooks и 62 шаблона адаптированы к инструкциям и семи компактным формам артефактов для Codex, Grok и OpenCode. Snapshot модулей взят из commit `523eb36dee00ab9c4c1d7a5eff1406e49ea5bc10`, исходной модели студии из commit `abc0de79d6ceb0b5d7aa693945849b3937afbe6a`.

## Установка

Из корня `dotcore-skills` установи пакет во все настроенные user-level каталоги:

```powershell
.\scripts\install.ps1 -Skill game-development
```

## Источники и лицензии

- Вложенные игровые модули распространяются по Apache License 2.0; сохранены лицензия и NOTICE.
- Адаптация workflow и ролевой модели опирается на MIT-лицензированный шаблон Game Studios; текст лицензии сохранён.
- Состав и границы переноса перечислены в [studio-coverage.md](references/studio-coverage.md).
