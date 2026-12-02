# Dynamic Raid Events — SPT 4.1.6

**[Скачать готовый ZIP / Download](https://github.com/cortezi4/Dynamic-Raid-Events-SPT-4.1.6/releases/latest/download/Dynamic-Raid-Events-SPT-4.1.6.zip)**

Неофициальная адаптация для **SPT 4.1.6 / EFT 0.16.9.5.40743**. EXE и сборка не нужны.

## Установка

1. Закрой игру и сервер. Сохрани старые файлы мода отдельно; не оставляй включёнными две копии.
2. Только серверная часть. При первом запуске создаётся config.json рядом с DLL. Просмотри настройки до рейда: события могут добавлять боссов и группы ботов и снижать FPS. Личные настройки не включены.
3. Скачай ZIP выше, распакуй и скопируй папки из него в корень SPT, где лежит EscapeFromTarkov.exe. Объедини папки; не удаляй существующие папки игры.
4. Проверь пути относительно корня игры:

```text
SPT_Runtime/user/mods/DynamicRaidEvents/DynamicRaidEvents.dll
```

5. Запускай SPT обычным способом.

## Проверка и откат

Экспериментальный порт: проверены загрузка сервера и откат временных изменений при завершении, ошибке и отмене. Полный игровой тест событий не подтверждён. В локальной сборке мод отключён ради производительности.

Откат: На закрытых игре и сервере убери DLL или выставь Enabled: false в config.json и перезапусти сервер.

## Авторство

Оригинал: **Cobra / CobraSnipper** — [исходный проект](https://github.com/CobraSnipper/DynamicRaidEvents). Порт совместимости: **cortezi4**. Исходные авторы сохранены; это не официальный релиз автора оригинала. [MIT](LICENSE).

## English

Unofficial SPT 4.1.6 / EFT 0.16.9.5.40743 compatibility port. Close client and server, back up old mod files, extract the release ZIP into the SPT game root (next to EscapeFromTarkov.exe), and merge folders. Exact destinations are listed above. No installer or SDK required. Experimental server-only port. Generates config.json on first start. Extra AI events can reduce FPS; review the generated settings before raiding. Server loading and rollback were checked, not all events in a real raid. Original author(s): Cobra / CobraSnipper. Port by cortezi4.
