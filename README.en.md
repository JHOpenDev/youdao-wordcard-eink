# Youdao Word Card M3 e-ink mod · real-time data display

[中文](README.md) | **English**

**Turn a Youdao Word Card M3 (YDW011) e-ink device into a real-time BLE-driven display.**

This project converts the NetEase Youdao Word Card M3 (model YDW011, 296×152 e-ink) into a
real-time info panel driven by a Mac over Bluetooth. It reverse-engineers the device's JieLi
proprietary BLE protocol (authentication + image file transfer), and ships a complete working
example: pushing a ZCode session's token consumption to the e-ink screen in real time.

> In action: the e-ink refreshes a panel every 20 seconds showing cumulative session tokens,
> IN/OUT, request counts and rates; refreshes are skipped when the numbers don't change.
> Data source, protocol and transfer state machine are all verified on the real device.

## Architecture

```
llm-usage service (LaunchAgent com.jh.llm-usage)
        │  Zhipu/Kimi/Xiaomi quotas + Zcode 7/30-day usage
        ▼
http://127.0.0.1:8787/quota.json  (web panel / JSON)
        │  bridge.py  renders 296×152 JPEG + RCSP auth + file transfer
        ▼
/tmp/wordscan.write (hex frames)  ──►  ble-agent (Swift/CoreBluetooth, launchd)
        │  BLE: service AE00, write AE01, notify AE02
        ▼
Youdao Word Card M3 e-ink (device pulls in 512B blocks / 4KB windows and does its own JPEG decode & refresh)
```

Components:

| Component | Purpose |
|---|---|
| `llm-usage` (standalone service, see `~/.agents/skills/llm-usage`) | Zhipu/Kimi/Xiaomi quotas + Zcode usage, `GET /quota.json` |
| `bridge.py` | Authentication, RCSP transfer state machine, renders the panel from /quota.json and pushes on a timer |
| `ble-agent/agent.swift` | CoreBluetooth agent: scan/connect/tx-rx, controlled through a file interface |
| `auth/` | JieLi auth crypto (tables + implementation from open-source reversing projects, MIT) |
| `docs/protocol.md` | Full protocol reversing notes (frame format, auth, transfer state machine, pitfalls) |
| `docs/macos-ble-pitfalls.md` | The three big macOS Bluetooth/LaunchAgent pitfalls |
| `launchd/` | Launchd plist templates for the resident services |

## Quick start

Prerequisites: macOS (Apple Silicon), Xcode CLT (`swiftc`), Python 3 + Pillow,
a powered-on Youdao Word Card (M3/YDW011 or another JieLi-based sibling).

```bash
# 1. Build the BLE agent and install the launchd services (BLE must be driven by a LaunchAgent — see docs/macos-ble-pitfalls.md)
cd ble-agent && swiftc -O agent.swift -o WordScan.app/Contents/MacOS/wordscan   # create the bundle structure first, see launchd/ notes
cp launchd/*.plist ~/Library/LaunchAgents/   # adjust paths and username inside
launchctl load ~/Library/LaunchAgents/local.wordscan.plist

# 2. Start metering and bridging (find the device's peripheral UUID in the DISCOVER lines of /tmp/wordscan.log first)
launchctl load ~/Library/LaunchAgents/local.tokenmeter.plist
WORDCARD_TARGET_UUID=<uuid> launchctl load ~/Library/LaunchAgents/local.tokenbridge.plist
```

Logs: `/tmp/wordscan.log` (BLE), `/tmp/tokenbridge.out` (bridge — `UPLOAD_OK` means success).

### Environment variables

| Variable | Purpose |
|---|---|
| `WORDCARD_TARGET_UUID` | Target device's macOS peripheral UUID (required) |
| `TOKEN_DISPLAY_INTERVAL` | Refresh interval in seconds, default 20 |
| `WORDCARD_STATS` | Stats JSON path, default `/tmp/tokenmeter.json` |
| `WORDCARD_FONT` | Panel font path |

To show your own data: run a daemon that writes the same JSON shape and adapt `bridge.py::render()`.

## Known limitations

- The firmware requires transfer filenames to be **exactly 12 characters**; the device resumes
  interrupted transfers by filename across reboots.
- The device stops advertising when asleep: press any key to wake it; the service reconnects and re-authenticates automatically.
- CoreBluetooth on macOS only works when driven by a LaunchAgent (running from a shell hangs silently) — see the pitfalls doc.

## Protocol reversing

`docs/protocol.md` documents the GATT layout, the mutual challenge-response handshake (including
where the key tables came from), the FE frame format, the command table, and the device-pull file
transfer state machine. Highlights:

- Service `AE00`: `AE01` write (≤244B per write), `AE02` notify; advertised name `YDW:<SN>`.
- Auth is mutual challenge-response, ending with `02 pass` both ways; encryption is JieLi's proprietary block cipher.
- File declaration `0x1B`: 4B size (BE) + 2B whole-file CRC16/XMODEM + 12-char filename + NUL.
- The device uses `0x1D` ACKs to request "read N bytes from offset X"; **the final ACK(offset=0) means done** —
  sending more data after that triggers a checksum failure (reason 02).

## Disclaimer & credits

This is personal interoperability research on a self-owned device, for learning only; not affiliated
with NetEase Youdao. "Youdao", "Word Card" etc. are trademarks of their owners. Reversing was done
from public material and black-box testing of a purchased device; no vendor firmware or proprietary
code is included. Don't use this to infringe; use at your own risk.

The protocol and auth implementation builds on these excellent open-source reversing efforts (thanks!):

- [hybridherbst/web-bluetooth-e87](https://github.com/hybridherbst/web-bluetooth-e87) (MIT) — JieLi auth cipher tables and E87 badge captures
- [jumpingmushroom/e87_badge](https://github.com/jumpingmushroom/e87_badge) — real-device ae01/ae02 captures and jadx notes
- [MinatiScape/boat-crest](https://github.com/MinatiScape/boat-crest), [auroraphtgrp01/smart-health](https://github.com/auroraphtgrp01/smart-health) — `jl_rcsp` decompiled sources

## License

MIT
