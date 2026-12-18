<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/walkie/images/top-relay-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/walkie/images/top-relay-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/walkie/images/top-relay-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/walkie/images/top-relay-light.webp" width="880" alt="Away from the cable. The relay on Fly.io, Wi-Fi, and the checks."></picture>

**English** · [简体中文](Home-zh)

Once paired (above), walkie can reach this PC through a relay on the internet when it is not on the cable: the S3 joins one of its saved Wi-Fi networks and dials the relay, the bridge (`node bridge/bin/walkie.js`) dials the same relay, and the relay passes the sealed frames between them without being able to read them (`protocol/frames.md`, "Relay" and "The S3 on two transports"). The cable still wins: while the S3 is on USB, both ends use it.

**The relay** is `relay/`, a small Node server meant for one always-on Fly.io machine (`relay/fly.toml`, `relay/Dockerfile`). Setting it up is yours to do, because it needs your Fly account and publishes a service:

```bash
cd relay
```

```bash
fly launch --no-deploy --copy-config --name <app name> --region <region>
```

```bash
fly deploy
```

It then answers at `wss://<app name>.fly.dev`. `node relay/bin/relay.js` runs it on this machine instead (port 8080, plain `ws://`; only a loopback address may be used without TLS). It keeps nothing: a room exists while its two ends are connected, and a frame for an absent peer is dropped.

**Settings**, all over the cable to a paired S3:

```bash
node bridge/bin/walkie.js relay <app name>.fly.dev
```

```bash
node bridge/bin/walkie.js wifi add <network name>
```

`relay <host>` saves the host on this PC (`%APPDATA%\walkie\relay.txt`) and on the S3; `relay` alone shows it, `relay --forget` removes it from both, and `--pc-only` leaves the S3 alone. The S3 is told first, over the cable or over the relay it is on now, and this PC changes only once the S3 has it, so a change made over the relay never leaves the two on different relays. `wifi add` asks for the password twice in this terminal without echoing it (an empty one is an open network) and sends it sealed; the S3 keeps at most four networks and tries them in the order they were added. `wifi list` shows the names (never the passwords) and the relay host the S3 holds; `wifi remove <name>` forgets one. The S3 uses Wi-Fi only while it holds a key, a network and a relay host; with none of them it behaves as before.

**The bridge** looks for the S3 on USB first and uses the relay only when there is no cable and both a `pair.key` and a relay host are set; while on the relay it looks for the cable every 3 s and moves to it when it appears. A move is not seamless: a turn in progress is abandoned, as on any lost link. If a second bridge with the same key takes the relay room, the first stays off the relay for 5 minutes instead of taking it back. Away from the cable the S3's OFFLINE screen says what it lacks: 连不上 Wi-Fi, 连不上中继 (no relay), or 电脑没在线 (the relay is there, the PC is not: start the bridge). With no network set up it still says to plug in USB.

**Checks** before an S3 is involved:

```bash
node tools/check-relay-roots.mjs <app name>.fly.dev
```

```bash
node tools/gate-l.mjs --host <app name>.fly.dev
```

The S3 trusts two roots only, ISRG Root X1 and X2 (`firmware/src/relay_roots.h`, made by `node tools/gen-relay-roots.mjs` from the certifi bundle PlatformIO installs); `check-relay-roots` connects as the S3 would and says whether the relay's certificate chains to them. `gate-l` does the same check and then runs a stand-in S3 and a PC through the relay with a throwaway key: a sealed link, 75 s with nobody talking (past two of the relay's keep-alive pings), the S3 leaving and returning, and a second PC replacing the first. It needs no COM port, no API and no `pair.key`; `--hold <s>` changes the 75 s, and without `--host` it uses the host `walkie relay` saved.

**On the S3**, two more checks need you and the device. Gate M: with walkie paired, a network and the relay set, unplug the cable and start the bridge; a whole turn with an approval must work over Wi-Fi, and plugging the cable back in and out again mid-session must move the link to USB and back. Gate N: take the S3 to another network (a phone hotspot is enough), add it with `wifi add` beforehand, use it there, then leave it on standby with the bridge running for an hour. The bridge prints what the S3 says about its link: `[S3] transport usb|relay|none` when it moves, `[S3] link online|no-wifi|relay-down|pc-offline` when that changes, `[S3] wifi: joined <name>` and `[S3] relay: ...` from the connection, and every 5 minutes `[S3] health battery <n>% heap <bytes> min <bytes> block <bytes> rssi <dBm> link <state>`, from which an hour's standby drain is read. `min` is the lowest the heap has been since boot and `block` the largest free piece of internal memory, so the TLS handshake's peak shows even though it falls between two samples; a failed TLS connection says mbedtls's own error code and reason.
