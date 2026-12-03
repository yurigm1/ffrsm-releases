# FINAL FANTASY RESONANCE Save Manager — Releases

A homebrew save manager for **FINAL FANTASY RESONANCE** on a modded Nintendo Switch (custom firmware). It runs straight
on the console, with no PC or web tool needed.

This repository only hosts the downloads. The easiest way to get and update it is **[FFSM Hub](https://github.com/yurigm1/ffsm-hub-releases)**,
one app that installs and updates every FFSM save manager. You can also get the latest `ffrsm.nro` from the
[Releases](../../releases) page, or let [sphaira](https://github.com/ITotalJustice/sphaira) download it (see below).

> **Unofficial fan project.** Not affiliated with or endorsed by Square Enix or Nintendo.
> Always keep your own backups. Use at your own risk.

## What it is for

One app that understands the game's saves and lets you inspect and tweak them directly on the Switch, safely:

- Every write to the game is preceded by a **verified backup zip of all saves** (JKSV-compatible).
- The new data is verified before it is committed, and again after; any failure leaves the game untouched.
- Everything is documented in **Mod history**, and most changes can be undone from there.

## Status

In development. No release yet.

## Planned features

- [ ] Pick a Switch user and open that user's saves; save info
- [ ] **Back up all saves** to `switch/ffsm/ffrsm/backups/<title id>/<user>/`
- [ ] **Restore** a whole backup zip or a single file
- [ ] Edit Gil, items, characters, equipment, Visions and more
- [ ] **Save mode**: `safe` (zip for JKSV, default) or direct writes into the game, always after a backup
- [ ] **Mod history** with undo
- [ ] Optional **diagnostics upload** (crash reports and log) to a GitHub repo you own

## Install

**With FFSM Hub (recommended):** install [FFSM Hub](https://github.com/yurigm1/ffsm-hub-releases) once, open it and pick **FFR Save Manager**
to install or update it (stable and test builds, with checks before anything is written).

**Alternative, with sphaira's GitHub downloads:**

1. Download [`ffrsm.json`](ffrsm.json) and copy it to `sdmc:/config/sphaira/github/ffrsm.json` on your SD card.
2. Open sphaira, go to the GitHub menu and select **FFR Save Manager**.
3. Pick the latest release. The app installs to `/switch/ffsm/ffrsm.nro`.

**Manually:** download `ffrsm.nro` from the latest release and copy it to `sdmc:/switch/ffsm/`. Launch it from the
homebrew menu.

Test builds (also available in FFSM Hub; these JSONs are the sphaira alternative): [`ffrsm-dev.json`](ffrsm-dev.json) installs the rolling development build (tag `dev`) to
`/switch/ffsm/`; [`ffrsm-diag.json`](ffrsm-diag.json) extracts troubleshooting binaries (tag `diag`) to
`/switch/ffsm/`. They are not meant for normal use.

## Using it

1. Start the game while holding **R** and open the homebrew menu from there (title override), then launch
   **FFR Save Manager**. Started from the album (applet mode) it only offers Diagnostics and About.
2. Pick the user, then a save.

> Direct writes change the real save data. They follow backup -> verify -> commit -> verify, but keep your own JKSV
> backup too.

## License

GPL-3.0. See [LICENSE](LICENSE).
