<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/walkie/images/top-setup-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/walkie/images/top-setup-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/walkie/images/top-setup-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/walkie/images/top-setup-light.webp" width="880" alt="Setting it up. What you need, and where everything is."></picture>

**English** · [简体中文](Home-zh)

The S3 also runs on-the-beat. on-the-beat keeps app0 and walkie lives in app1, so never run
`pio test` for this firmware against the S3. `pio run -t upload` is routed to `tools/flash.mjs`, and `-t erase` /
`-t uploadfs` are refused by `firmware/guard.py`; use `tools/flash.mjs` and `tools/boot.mjs` for everything that
touches the S3.

## What you need

- Node 24. Run `npm --prefix bridge install` once, or the dev CLI cannot load serialport.
- `bridge/projects.json`: copy `bridge/projects.example.json` and list your own projects (name, aliases you say, folder). It is yours and is not committed.
- g++ (WinLibs) on PATH, for the firmware host tests that `npm test` runs.
- PlatformIO, for building the firmware: the tools use the `pio` in `%USERPROFILE%\.platformio\penv\Scripts` (under `PLATFORMIO_CORE_DIR` instead, when that is set).
- ffmpeg on PATH, for `walkie-dev play <file>`.
- Claude Code (`claude` on PATH, logged in), for `walkie-dev claude` against the real thing and for the bridge itself. The tests never start it: they run a stand-in, `bridge/test/claude/fake-claude.js`.
- API keys for the speech commands: `OPENAI_API_KEY` and `GEMINI_API_KEY`, one `NAME=value` per line in `%APPDATA%\walkie\keys.env` (outside the repo), or environment variables of the same names, which win. The bridge never prints a key. When a speech command finds one missing, its `[keys]` line says where it looked and whether the file names the key with no value, which is what an edit that was never saved looks like.

## Where things are

| Folder | What it holds |
|---|---|
| `protocol/` | the USB wire format (`frames.md`), its Python reference and the shared test vectors |
| `firmware/` | the S3 firmware (PlatformIO). `lib/proto` (frames and payloads) and `lib/ui` (key gestures, key scripts, text paging, the state machine) are portable C++ that `host/run.mjs` also builds and tests on the PC; `src/` holds what needs the hardware: the USB link, audio, the screen |
| `bridge/` | the PC side (Node 24): `src/link` is the USB link; `src/speech` talks to OpenAI and Gemini; `src/intent` and `src/config` decide what was said and read the settings; `src/claude` runs Claude Code, one process per project, resumed, stopped and switched, and `src/perm` is the permission endpoint it asks and the queue of approvals waiting for the wrist; `src/turn` takes a recording through speech and Claude and back (approvals, replies, the take that is a reason for a deny), `src/ui` decides what the S3 shows, `src/console.js` is the log and `src/main.js` wires it all together; `bin/walkie.js` is the bridge itself, `bin/walkie-dev.js` and `src/dev` are developer commands |
| `tools/` | writing walkie into app1, choosing which app the S3 boots, and `gate-h.mjs`, the check of the screens and keys on the S3, and `gate-p5.mjs`, the check of pairing, the sealed link and ADPCM on it |
