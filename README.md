# Smolnikov Research Skill - `telemost-calls`

> **Category:** Calls & Meetings (Telemost / MeetScribe) · **License:** MIT · **Author:** [Smolnikov Research Center](https://github.com/SmolnikovResearch)

**EN:** Join Yandex Telemost, Zoom, Meet calls and transcribe.

**RU:** Подключение бота к звонкам Яндекс Телемост, Zoom, Webex и Google Meet с записью звука и расшифровкой по требованию.

---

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
