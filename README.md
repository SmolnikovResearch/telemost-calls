# Smolnikov Research Skill - `telemost-calls`

> **Category:** Calls & Meetings (Telemost / MeetScribe) · **License:** MIT · **Author:** [Smolnikov Research Center](https://github.com/SmolnikovResearch)

**EN:** Join Yandex Telemost, Zoom, Meet calls and transcribe.

**RU:** Подключение бота к звонкам Яндекс Телемост, Zoom, Webex и Google Meet с записью звука и расшифровкой по требованию.

---

## Договорённости после встречи

[Заметки встречи (.txt)](examples/after-meeting/zametki-vstrechi.txt) и [пример готового черновика](examples/after-meeting/primer-rezultata.md) можно открыть локально. Имена и события вымышлены. Пройдите по трём пунктам и проверьте, откуда взялись ответственные и сроки. В двух пунктах данных пока не хватает.

Чтобы повторить разбор в своём ИИ-агенте, приложите файл заметок и отправьте такой запрос.

> Разбери приложенные заметки встречи. Выпиши три договорённости. Для каждой укажи, что сделать, кто отвечает и к какому сроку. Приведи номер пункта и короткую цитату из заметок. Если ответственного или срока нет, так и напиши. Верни черновик в этот чат. Ничего не отправляй коллегам, не меняй календарь и не ставь задачи.

Навык `telemost-calls` подключает бота к звонку и получает расшифровку через локальный `meeting_recorder` или настроенный сервис MeetScribe. В примере разбор выполняет ваш агент по уже готовому тексту, поэтому встреча, рекордер и доступ к календарю для него не нужны. Перед реальной записью согласуйте с организатором и участниками подключение бота, запись и дальнейшее использование расшифровки.

[Тот же пример в браузере и инструкция для личного агента](https://capyagent.ru/ru/ii-assistent-telegram/?utm_source=github&utm_medium=referral&utm_campaign=personal_manager#primer-vstrechi)

## On-Demand Activation & Lazy Loading (`on-demand.json`)

This skill stays **disabled by default** (`auto_load_on_startup: false`) and loads dependencies/checkpoints strictly when you enable and run it:

| Component | Requirement |
|---|---|
| System binaries | `ffmpeg` |
| Python packages | `none (stdlib)` |
| Model checkpoints | `none` |

## Installation in CapyAgent

```bash
capyagent skills install SmolnikovResearch/telemost-calls/skills/telemost-calls
```

Or copy this directory into `~/.capyagent/skills/` (or `~/.agents/skills/`).

## Check Status & Bootstrap Dependencies

```bash
python3 scripts/optional_skill_bootstrap.py telemost-calls --status
python3 scripts/optional_skill_bootstrap.py telemost-calls --install
```

See [`SKILL.md`](SKILL.md) for agent instructions and workflow examples.

## Related

- Full multi-skill catalog: [SmolnikovResearch/skills](https://github.com/SmolnikovResearch/skills)
- License: [MIT](LICENSE)
