# Game Companion

A small, generic co-op companion for the portfolio of Mykola Kostiuk. It is a
local CLI plus a file-drop hook, not a mod for any commercial game and not a
clone of a specific character or project.

You edit a short personality file (the shipped example is **Cedar**, a calm
co-op partner). Optional chat goes through the shared Hub core. If Hub is
missing or skipped, the CLI still answers with a clear stub and exits 0.

This increment does not inject into games, does not read game memory, and does
not automate gameplay.

## How Hub is used

Hub is optional. This app adds `../hub-core` to `sys.path` and, when a live
reply is requested, imports `ModelClient` / `HubConfig`. Settings normally live
in `../hub-core/.env` (see that project's `.env.example`). This repo only ships
`.env.example` with optional overrides and `GAME_DISABLE_HUB`.

- `python -m gamecompanion chat "hello"` asks Hub for one reply when Hub looks
  configured.
- `--no-hub`, `GAME_DISABLE_HUB=1`, a missing Hub config, or a Hub error all
  print a stub that says Hub is not available, then exit 0. Nothing here starts
  Ollama or calls a paid API on its own.

## CLI

From this folder (Python 3.11+), after `pip install -r requirements.txt`:

```text
python -m gamecompanion chat "hello"
python -m gamecompanion chat "hello" --no-hub
python -m gamecompanion hook --once --no-hub
python -m gamecompanion hook
```

Useful flags: `--personality`, `--memory`, `--memory-cap` (default 20 messages),
`--hook-dir`. Personality is YAML or JSON (`name`, `bio`, `tone`). Rolling
memory is a gitignored `memory.json`, created on first run.

`serve` is not part of this increment; use the CLI and the file hook.

## File hook protocol

A future game adapter can drop a message into a local folder. This is only a
file exchange, never injection into a running game.

1. Write UTF-8 text to `hook/in.txt` (or another folder passed as `--hook-dir`).
2. Run `hook --once`, or leave `hook` running to poll that folder.
3. The companion writes `hook/out.txt` and then deletes or clears `in.txt`.
4. The adapter reads `out.txt`.

See `hook/README.md` and `hook/in.txt.example`. Do not point the hook folder at
a live game directory.

## Security

- No game injection, no memory reading, no input automation, no overlay hooks.
- Live hook files and `memory.json` stay local and are gitignored.
- Do not put API keys in this repo; Hub secrets belong in `hub-core/.env`.

```mermaid
flowchart LR
    CLI["gamecompanion CLI"] --> Personality["personality.yaml"]
    CLI --> Memory["memory.json local, gitignored"]
    Hook["hook/in.txt"] --> CLI
    CLI --> Out["hook/out.txt"]
    CLI -.->|"optional"| Hub["Hub ModelClient"]
    Hub --> Ollama["Local Ollama"]
    Hub --> API["OpenAI-compatible API"]
    Adapter["A future game adapter"] -.->|"file drop only, never injection"| Hook
```

## Tests

```text
python -m unittest discover -s tests
```

Tests use mocks and `--no-hub`. They do not open a network connection or start
a long-running watcher.

## TODO

- Voice input and output.
- Richer tools (structured notes, reminders) still local to this app.
- A real game adapter that uses the file hook protocol, without injection.
