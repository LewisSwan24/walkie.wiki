<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/walkie/images/top-pairing-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/walkie/images/top-pairing-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/walkie/images/top-pairing-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/walkie/images/top-pairing-light.webp" width="880" alt="Pairing. The sealed link, pairing and ADPCM."></picture>

**English** · [简体中文](Home-zh)

Over the cable the link can be sealed: every frame but HELLO and PAIR is AES-256-GCM under a session key derived from a pairing key that only walkie and this PC hold (`protocol/frames.md`, "Sealed frames" and "Pairing"). It is the groundwork for using walkie away from the cable; the transport is still USB.

```bash
node bridge/bin/walkie.js pair
```

`pair` makes a new key and offers it to the S3 over the cable. The S3 shows a confirmation: the front key accepts, the side key (or 30 s) refuses. Only after the S3 says OK does the key become `%APPDATA%\walkie\pair.key` (64 hex characters; the file is never printed or logged), and the bridge then talks to the S3 in sealed frames only and verifies that a sealed link comes up. A key that was offered and never answered stays as `pair.key.new` and is offered again next time, so a key the S3 did take is not lost. `pair --forget` makes the S3 forget its key (front key again) and this PC delete its own. With no `pair.key` the link is plain, as before, and refuses an S3 that is paired. Anyone with the cable can ask, so the key press on the S3 is the whole authority.

`walkie.js --codec adpcm` sends replies as ADPCM (4 bits a sample, a quarter of the bytes) and asks the S3 for ADPCM takes; the default stays PCM because the cable has bandwidth to spare. `walkie-dev selftest` has the S3 check its own HKDF, AES-GCM and sealed-session code against published test vectors (it needs no key and prints `selftest ok`).

`node tools/gate-p5.mjs [--port COMx] [--only "scene;scene"]` checks all of this on the S3 with no API: the self-test on the chip, pairing with a throwaway key by a TEST key press, a sealed link, a refused plain link and wrong key, a refused re-pair, and an ADPCM take. A paired S3 drops TEST frames, so two presses are yours: the side key in the "pair again" scene and the front key at the end, when the S3 forgets the gate's key (each is asked for on the screen and waits 35 s). It writes the S3's NVS (the key, then its removal) and refuses an S3 that already holds a key, so it never touches `pair.key`. The S3 must run the plan 5 firmware and nothing else may hold COM8.
