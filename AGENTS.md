# AGENTS.md: flipper-ble-page-turner

Operating context for coding agents working on this repository. It holds what
is specific to this project; general agent rules live with the maintainer.

## What this is

A Flipper Zero external app (FAP, C) that turns the Flipper into a standard
Bluetooth HID keyboard (HOGP) remote, mainly to turn pages on e-readers with
the D-pad. Verified hosts: Xteink X4 Pro (CrossPoint Reader) and Android.
Other HOGP hosts are expected to work but untested: say so in any user-facing
text. The GATT profile is adapted from `zuyan9/Flipper-Zero-Kindle-Click`
(MIT, credited in LICENSE).

## Language

Everything in the repository (docs, comments, commit messages, UI strings) is
in English. The conversation with the maintainer may be in Italian.

## Build & toolchain

- Toolchain via `mise` (see `mise.toml`): `mise run setup` installs ufbt,
  `mise run sdk-momentum` selects the Momentum SDK (mntm-012, API 87.1, the
  firmware on the test device), `mise run fap` builds, `mise run launch`
  builds, uploads and runs over USB, `mise run cli` is the serial console.
- The code must build on both Momentum and the official firmware SDK: CI and
  the Apps Catalog build against official release/dev only. To check the
  official SDK locally without touching the Momentum selection, use a separate
  ufbt home: `UFBT_HOME=<dir> ufbt update --channel=release && UFBT_HOME=<dir> ufbt`.
- `ufbt launch` cannot start the app while an older instance is open: the
  maintainer closes it on the Flipper and reopens it.

## Testing

- No host emulator: test on the real device, one test at a time, coordinated
  with the maintainer, who presses the Flipper and host buttons.
- Any change to BLE, advertising or key handling needs an on-device retest
  before it is described as verified.
- Verified on 2026-12-20 (Momentum mntm-012, Xteink X4 Pro/CrossPoint):
  advertising with name and HID UUID 0x1812, pairing and bond, page turn both
  directions, auto-reconnect, queued page turn, button remap persistence,
  forget and rebond, stress reconnect; after the rename to "Flipper PageTurn",
  fresh pairing and page turn. Android: pairing and page turn.

## BLE and app quirks (do not regress these)

- `GapConfig.adv_name[0]` must be the AD type (`AD_TYPE_COMPLETE_LOCAL_NAME`);
  the GAP sends the rest as the name.
- `adv_name` is 21 bytes on Momentum but 18 on the official firmware: the name
  is at most 16 characters. `BPT_ADV_NAME` is checked by a static assert.
- Hold `furi_hal_power_insomnia_enter()` while the app runs: if the Flipper
  sleeps, advertising stops.
- The GAP slows advertising after 60 s; the app restarts it every 55 s.
- The button map saved on SD (`apps_data/ble_page_turner/buttons`) overrides
  the defaults: after changing defaults, test with Buttons → Reset defaults.
- Pairing with Linux/BlueZ fails. Observed, cause not confirmed (suspected
  pairing-method negotiation with the ST stack).

## Git & GitHub

- Fetch before working: more than one machine may write here.
- Never rewrite pushed history on `main` (no force-push, amend or squash of
  pushed commits): the repository is public, rewritten commits stay readable
  by SHA, and the catalog pins commit SHAs.
- Push only with green CI in mind: check the run after every push and fix a
  red build before pushing anything else.
- Commit messages in English, imperative mood.
- Never commit secrets, keys, bond files or local paths (e.g.
  `.vscode/compile_commands.json`).
- Local-only, gitignored: `materials/`, `refs/`, `research/`, `PIANO.md`,
  `catalog/`. Never link them from tracked docs.
- Actions on repositories you don't own (catalog PRs, issues, comments) need
  the maintainer's explicit confirmation each time.

## Flipper Apps Catalog submission

- PR: flipperdevices/flipper-application-catalog#1508, manifest at
  `applications/Bluetooth/ble_page_turner/manifest.yml` on the fork branch.
- Update by adding commits to the fork branch; point `commit_sha` at a pushed
  commit with green CI.
- Validate before pushing: `python3 tools/bundle.py --nolint <manifest> bundle.zip`
  from a catalog checkout.
- Screenshots: qFlipper captures, unscaled (512x256). Never resize them.
- `description` points to `docs/catalog.md`: the catalog accepts only level
  1-2 headers, bold/italic, lists and links (no tables, code or backticks).
- Fill the catalog's PR template, including the AI usage disclosure.
