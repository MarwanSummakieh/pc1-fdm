# pc1-fdm

A modified Free Download Manager Classic 3.9.7 (C++/MFC, HTTP and BitTorrent) with a
full-screen controller interface, so it runs as a download manager app on PC1 under
Wine/Proton.

## What it is

PC1 is a controller-only console OS (see
[MarwanOS](https://github.com/MarwanSummakieh/MarwanOS)). It needed a download and
torrent client that works with a gamepad alone. This repository takes the GPLv3
source of FDM Classic 3.9.7, keeps its download engine and bundled BitTorrent
support, and adds a controller view that opens by default. Upstream history is
retained up to commit `1bd57c2f5aef2a06ba51990a876aa3632071630c` (2016), together
with the original license and copyright files. It is unrelated to the closed-source
modern FDM.

MarwanOS records this repository's integrated commit and exported files in its
`pc1-components.json`.

## Features of the controller view

- Large download rows with progress, speed, status, pause/resume, file selection,
  seeding controls and open-folder.
- Add downloads from `.torrent` files, magnet links or HTTP/HTTPS URLs, with an
  on-screen link keyboard and a review step for the save folder.
- Folder browser with Up, This PC and Back.
- Notifications routed to the MarwanOS system inbox
  ([pc1-services](https://github.com/MarwanSummakieh/pc1-services)).
- The classic desktop interface stays available (Start/Menu or F10) for advanced
  settings.

| Control | Action |
| --- | --- |
| D-pad / left stick | Move focus |
| A / Enter | Activate |
| B / Escape | Back |
| X / F5 | Browse local `.torrent` files |
| Y / F6 | Enter a magnet link or URL |
| LB / RB | Change queue filter, or page through folders/files |
| Start / Menu | Switch to the classic desktop view |

Full behaviour, evidence and limitations:
[docs/fdm-classic-controller-20261005.md](docs/fdm-classic-controller-20261005.md)
and [docs/fdm-controller-bench-20261005.md](docs/fdm-controller-bench-20261005.md).

## Tech stack

C++ with MFC (Visual Studio solution `trunc/FDM.sln`), XInput, libtorrent,
PowerShell build scripts.

## Project layout

| Path | Purpose |
|---|---|
| `trunc/` | FDM Classic source tree; the controller UI is `FdmControllerWnd.*` and `FdmControllerInput.h` |
| `build-local.ps1`, `acquire-msvc.ps1`, `legacy-msvcrt.def` | Local Windows/MSVC build |
| `scripts/run-fdm-classic-local.ps1` | Starts a local build in controller mode |
| `scripts/install-fdm-*.sh` | Dated scripts that deployed builds to the development bench |
| `tests/` | Controller input test and torrent probe |
| `assets/fdm-controller/` | App icon |
| `docs/` | Build, controller and bench reports |

## Building and testing

The controller input logic has a portable test, which the CI also runs:

```bash
g++ -std=c++14 tests/controller-input-test.cpp -o /tmp/pc1-fdm-input
/tmp/pc1-fdm-input
```

The full application is a legacy Windows/MSVC build. `build-local.ps1` builds
`trunc/FDM.sln` but needs an existing MSBuild installation plus downloaded toolchain,
SDK and Boost folders that are not committed; the exact validated setup is in
[docs/fdm-classic-local-build-20261005.md](docs/fdm-classic-local-build-20261005.md).
A local build is started in controller mode with:

```powershell
pwsh -NoProfile -File scripts/run-fdm-classic-local.ps1
```

which sets `FDM_LOCAL_TEST=1` and `FDM_CONTROLLER_UI=1` and runs `FDM.exe -nelvcheck`.
Do not deploy a new binary until its transfer and input checks pass.

## Status

Part of the [PC1 project](https://github.com/users/MarwanSummakieh/projects/3).
Organized as its own repository on 2026-10-06 from work done in MarwanOS on
2026-10-05 (MarwanOS commit `a634e6ce3001f197524daa8cf357b160383890db`).

## License

GPL-3.0, as the upstream FDM Classic source. See [LICENSE](LICENSE).
