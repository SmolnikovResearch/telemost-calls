# Smolnikov Research Skill - `telemost-calls`

> **Category:** Calls & Meetings (Telemost / MeetScribe) · **License:** MIT · **Author:** [Smolnikov Research Center](https://github.com/SmolnikovResearch)

**EN:** Join Yandex Telemost, Zoom, Meet calls and transcribe.

**RU:** Подключение бота к звонкам Яндекс Телемост, Zoom, Webex и Google Meet с записью звука и расшифровкой по требованию.

---

## Договорённости после встречи

[Заметки встречи (.txt)](examples/after-meeting/zametki-vstrechi.txt) и [образец для сверки](examples/after-meeting/primer-rezultata.md) можно открыть локально. Мы вручную сверили образец с тремя строками учебной встречи. Сравните его с ответом своего агента. В заметках Антон обещал подготовить ссылки, но срок остался открытым. А у проверки формы есть срок, но пока нет ответственного.

Чтобы повторить разбор в своём ИИ-агенте, приложите файл заметок и отправьте такой запрос.

> Разбери приложенные заметки встречи. Выпиши три договорённости. Для каждой укажи, что сделать, кто отвечает и к какому сроку. Приведи номер пункта и короткую цитату из заметок. Если ответственного или срока нет, так и напиши. В конце добавь короткий черновик письма клиенту. Включай только подтверждённые обещания и сроки. Если в заметках пропущен срок или ответственный, задай об этом вопрос в письме. Покажи оба раздела в этом чате. Ничего не отправляй коллегам, не меняй календарь и не ставь задачи.

Навык `telemost-calls` подключает бота к звонку и получает расшифровку через локальный `meeting_recorder` или настроенный сервис MeetScribe. В примере разбор выполняет ваш агент по уже готовому тексту, поэтому встреча, рекордер и доступ к календарю для него не нужны. Перед реальной записью согласуйте с организатором и участниками подключение бота, запись и дальнейшее использование расшифровки.

Учебные заметки можно разобрать в бесплатном демо Capy AI в Telegram. На странице есть готовый запрос, а в протоколе Word - таблица и письмо клиенту с двумя вопросами для уточнения. [Открыть пример и демо](https://capyagent.ru/ru/ii-assistent-telegram/?utm_source=github&utm_medium=referral&utm_campaign=personal_manager#primer-vstrechi) · [Скачать протокол Word (.docx)](https://capyagent.ru/ru/ii-assistent-telegram/itogi-vstrechi.docx)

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
