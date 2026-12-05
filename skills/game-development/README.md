# Game Development

Пакет объединяет роутер и 79 модулей из [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) с адаптированным циклом playable-first из [Claude Code Game Studios](https://github.com/donchitos/claude-code-game-studios). Первый snapshot взят из commit `523eb36dee00ab9c4c1d7a5eff1406e49ea5bc10`, второй из commit `abc0de79d6ceb0b5d7aa693945849b3937afbe6a`.

## Установка

Из корня `dotcore-skills` установи пакет во все настроенные user-level каталоги:

```powershell
.\scripts\install.ps1 -Skill game-development
```

## Источники и лицензии

- Вложенные игровые модули распространяются по Apache License 2.0; сохранены лицензия и NOTICE.
- Адаптация workflow опирается на MIT-лицензированный шаблон Game Studios; текст лицензии сохранён.
- Claude Code hooks, permissions и агентские файлы не переносились.
