<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/walkie/images/top-commands-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/walkie/images/top-commands-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/walkie/images/top-commands-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/walkie/images/top-commands-light.webp" width="880" alt="Commands. Flashing, booting, the bridge and the developer commands."></picture>

**English** · [简体中文](Home-zh)

From the repo root:

```bash
npm test
```

```bash
node tools/flash.mjs
```

```bash
node tools/boot.mjs app0
```

```bash
node tools/boot.mjs app1
```

```bash
node bridge/bin/walkie-dev.js
```

`npm test` runs the bridge, tools and firmware host tests. `flash.mjs` builds walkie, writes it to app1 and boots it.
`boot.mjs app0` boots on-the-beat and `boot.mjs app1` boots walkie. `walkie-dev.js` with no arguments lists the
developer commands: ping, cmd, term, listen, loopback, play, hear, say, classify, claude, press, ui, snap, inject, selftest. `hear`, `say` and `classify` send text or recordings to OpenAI (and to Gemini when OpenAI fails), so they need the keys above and cost a little each time. `--provider openai` or `--provider gemini` (or `--provider=openai`) uses that provider alone. An option the dev CLI does not know, a flag without a value and a flag given twice all stop it with exit 2 before any key is loaded.

`claude` runs the session manager from a terminal, with no S3. It reads one command per line on stdin (`say <text>`, `yes`, `no [reason]`, `stop`, `continue`, `compact`, `new`, `status`, `switch <project>`, `wait idle`, `wait approval`, `sleep <s>`, `quit`; the header of `bridge/src/dev/claude.js` lists them all) and prints what the device would show. It starts the real `claude`, with his login and his quota, in the folder of `--cwd <dir>` (default: the current one) or in a project of `projects.json` with `--project <name>`; the permission server and the approvals are the real ones. Inside the Claude desktop app's own shell it needs `--clean-env`, because the variables of that shell point a nested `claude` at the app. `--command '<json array>'` replaces the program, for the stand-in of the tests. It keeps its state in memory and never touches `%APPDATA%\walkie\state.json`.

`press`, `ui`, `snap` and `inject` use the S3's TEST hooks, so nobody has to touch it: `press` presses its keys, `ui` shows a screen or an approval as the bridge would, `snap` saves what the screen shows as a PNG, and `inject <wav>` feeds a 16 kHz recording to it as its microphone and prints the take that comes back (no API, no Claude).

`node bridge/bin/walkie.js` is the bridge itself. It runs until Ctrl+C, starts Claude Code in the active project of `bridge/projects.json` ahead of the first message (`claude.prewarm`) and waits for the S3 on USB. Hold the front key to talk and release it to send; both keys together for 3 s open the switch to on-the-beat. It runs the real `claude` (his login and quota) and calls the speech APIs, so there is no dry run except with `--command '<json array>'`, a stand-in for `claude` such as `'["node","C:/path/to/bridge/test/claude/fake-claude.js"]'` (a Windows path: the `/c/...` form of Git Bash is one node cannot open, and the stand-in then exits at once). `--port COMx` names the port and `--clean-env` is needed inside the Claude desktop app's own shell, as for `claude` above. `--inject <wav>` feeds a recording to the S3 as its microphone, as if the front key were held while it was said, waits for the whole turn (speech, Claude, the reply spoken) and stops: exit code 0 when Claude replied or the words were a command for walkie, 1 for unclear, a failure, a timeout or no S3. It calls the APIs and runs the real `claude`, so the first turn of a process costs about $0.4 and the session stays in the project's history. The bridge keeps the active project and the last session of each project in `%APPDATA%\walkie\state.json`; a stand-in cannot resume a real session, so set that file aside for a run with `--command`.

`node tools/gate-h.mjs [--port COMx] [--only "scene;scene"]` checks the screens and keys on the S3 with no hands and no API: 11 scenes that show a screen as the bridge would, press keys by TEST frames and check the buttons, verdicts, takes and header colours that come back. walkie must be running on the S3. Its last scene opens the switch to on-the-beat and closes it again; if it is interrupted with that screen open, a tap on the front key reboots the S3 into on-the-beat, and `node tools/boot.mjs app1` brings walkie back.

`flash.mjs` and `boot.mjs` take `--port COMx` (or `--port=COMx`); without it they use the `WALKIE_PORT` environment variable, else
COM8. `flash.mjs --skip-build` writes the last build without running PlatformIO first.

Only one program can hold the S3's port (COM8) at a time: stop the dev CLI before flashing or switching.
Takes recorded by `listen` are voice recordings; they go to `bridge/takes/`, which git ignores.
