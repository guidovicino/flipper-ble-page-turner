# BLE Page Turner (Flipper Zero)

A Flipper Zero app that turns the Flipper into a **Bluetooth Low Energy HID keyboard (HOGP)** remote, mainly to **turn pages on e-readers** with the D-pad — no proprietary protocol needed.

Unlike Amazon's Kindle Click (custom BLE protocol — see [zuyan9/Flipper-Zero-Kindle-Click](https://github.com/zuyan9/Flipper-Zero-Kindle-Click)), this app speaks **standard HID over GATT (HOGP)**, so it pairs with any host that accepts Bluetooth keyboards.

## Works with

| Device | Notes |
|---|---|
| **Xteink X4 / X4 Pro** (stock firmware) | Pair from the Bluetooth menu inside a book. Default keys: `Page Down`/`Page Up` (0x4E/0x4B); arrows also accepted |
| **Xteink with CrossPoint Reader** | Settings → Connectivity → Bluetooth Page Turner, optional "Learn Page Keys" |
| Kobo, PocketBook, Tolino | Standard BT keyboard hosts |
| Android e-readers (Boox, etc.) | BT keyboard in system settings |
| Phones, tablets, PCs | Any HOGP host — send any key, not just page turns |
| Kindle (stock) | ❌ uses a custom protocol, not standard HOGP — use the Kindle Click app instead |

## Keys (configurable in-app)

- D-pad **Right / Left** → page forward / back (default `Page Down` 0x4E / `Page Up` 0x4B); **OK** also = next page
- **Up / Down** default to *Off* — remap them in the menu if you want (arrow keys 0x4F/0x50, volume 0xE9/0xEA, media next/prev 0xB5/0xB6)
- **Back** → menu (key mapping, forget bonded host); Back again exits
- Pressed keys are buffered while disconnected and delivered on reconnect
- Battery level is advertised via the standard Battery Service (0x180F)

## Known issues

- **iOS/iPhone**: the device is visible but pairing may fail — iOS is strict about HOGP/Just Works negotiation. **Android pairs and works correctly**, as do e-readers (Xteink verified).

## Build & install

Requirements: Linux/macOS/Windows, Python 3.8+, [mise](https://mise.jetr.dev) (optional but used here) or plain `pipx install ufbt`.

```bash
# toolchain (mise tasks in mise.toml)
mise run setup          # uv tool install ufbt
mise run sdk-momentum  # ufbt SDK for Momentum release (mntm-012, API 87.1)
# or: mise run sdk-official   # official firmware release SDK

mise run launch         # build + upload + run on the Flipper over USB
# equivalently: ufbt launch
```

Manual install: build with `ufbt` → `dist/ble_page_turner.fap`, copy to `apps/Bluetooth` on the SD card (qFlipper / Flipper mobile app), then open **Apps → Bluetooth → BLE Page Turner**.

The FAP must match the firmware API on the device (Momentum mntm-012 → API 87.1). On mismatch, `ufbt flash_usb` or switch SDK as above.

## Pairing (example: Xteink X4 Pro) — verified working

1. On the Flipper: Apps → Bluetooth → **BLE Page Turner** (keep it open; the app holds the device awake via insomnia so advertising never stops).
2. On the e-reader, open a book → Bluetooth menu → scan → select **"Flipper Page Turner"** (advertises itself as "Flipper Page Turner" with HID UUID 0x1812) → confirm pairing.
3. Press Right/Left on the Flipper to turn pages. If the page doesn't turn, open the app menu (Back) and switch the key mapping (arrows vs page up/down vs volume).

## Similar projects

On the Flipper Apps Catalog (lab.flipper.net):

- `kindle_click` (zuyan9) — Kindle-only: emulates Amazon's proprietary Kindle Click protocol
- `hid_ble` "Bluetooth Remote" — the built-in HID app with BLE transport: generic HID remote over BLE, but no page-turner UX (you drive it key by key)
- `anki_remote` — customizable BLE keyboard remote, tied to Anki flashcards
- `talk_timer`, `zoom_remote` — presentation/Zoom clickers over USB/BT HID

On GitHub: `zuyan9/Flipper-Zero-Kindle-Click` (same as the catalog one), plus BLE shutter/mouse remotes. **No generic HOGP page-turner aimed at e-readers** (Xteink/Kobo/PocketBook) exists — this app fills that gap.

## Future work

Currently a focused page-turner with remappable keys (page up/down, arrows, volume, media). Possible future extensions, to be investigated: a free-form HID keymap editor (any usage, combos like Ctrl+C), more consumer-control actions (play/pause, home, back), mouse reports, and per-host profiles.

## How it works

The app registers a custom BLE GATT profile on the Flipper (`FuriHalBleProfileTemplate`, `furi_ble/profile_interface.h`) exposing the standard **HID service (0x1812)** — HID Information, Report Map (boot keyboard + consumer collection), Report (notify) with Report Reference, HID Control Point — plus **Battery (0x180F)** and **Device Information (0x180A)** services. Key presses are sent as HID input reports (key-down + key-up). Reference implementation pattern: [zuyan9/Flipper-Zero-Kindle-Click](https://github.com/zuyan9/Flipper-Zero-Kindle-Click) (`kc_profile.c`). See `PIANO.md` for the full development plan and `research/risorse.md` for all collected references.

## Development

```bash
mise run fap     # build dist/ble_page_turner.fap
mise run cli     # serial console (device_info, log info, ...)
```

Debug with SWD: enable Settings → System → Debug on the Flipper, connect a probe (SWCLK pin 10, SWDIO pin 12, GND pin 8), `ufbt vscode_dist` + VS Code Ctrl+Shift+D.

## License

MIT
