# installing

this page is about putting a release of embr on your machine. building from source is in the [README](https://github.com/la-creatura/embr-lang#building).

## the install script

this is the linux one, windows is further down. it needs `curl` or `wget`, `tar` and `sha256sum`, and the libraries embr links with (libffi and libssl).

```
curl -fsSL https://raw.githubusercontent.com/la-creatura/embr-lang/main/install.sh | sh
```

it finds the latest release, downloads the tarball for your cpu, checks the `.sha256` file that sits next to it, and installs it. it stops before changing anything if the checksum is wrong, or if the new embr does not start on your machine.

| option | what it does |
|---|---|
| `--version X.Y.Z` | install that release, not the latest |
| `--from FILE` | install a tarball you already have (a `FILE.sha256` next to it is checked too) |
| `--system` | install for every user under `/usr/local`, run it as root |
| `--no-modify-path` | do not edit your shell config, it prints the two lines to add instead |
| `--no-desktop` | skip the menu entry, the icons and the file types |
| `--no-aembr` | do not add the `aembr` command |

## what it puts where

a normal (per-user) install, with `<data>` meaning `~/.local/share` (or `$XDG_DATA_HOME`):

| what | where |
|---|---|
| the release | `<data>/embr/<version>/`, and `<data>/embr/current` points at it |
| the `embr` command | `~/.local/bin/embr`, a link to `<data>/embr/current/bin/embr` |
| the `aembr` command | `~/.local/bin/aembr`, a link to `<data>/embr/current/bin/aembr`. only when the release has it. it finds its runtime in `<data>/embr/current/lib/embr/aembr-rt` and needs a C compiler (`cc`) on your machine |
| `PATH` and `EMBR_PATH` | `<data>/embr/env`, loaded by one marked block in `~/.bashrc` and `~/.zshrc` (a file in `~/.config/fish/conf.d` for fish) |
| your own plugins and modules | `<data>/embr/extra/plugins` and `<data>/embr/extra/modules`, which `EMBR_PATH` points at |
| the menu entry | `<data>/applications/embr.desktop` |
| the file types | `<data>/mime/packages/embr.xml`: `.embr` is `text/x-embr`, `.vmbr` is `application/x-embr-bytecode`, `.pmbr` is `application/x-embr-package` |
| the icons | `<data>/icons/hicolor/`, one for embr and one per file type |
| the uninstaller and a list of everything above | `<data>/embr/uninstall.sh` and `<data>/embr/manifest` |

the plugins and modules that come with embr are found next to the program, so `EMBR_PATH` is only for your own. see [module system](module-system) for the lookup order.

a system install puts the same things under `/usr/local` (`bin`, `share/embr`, `share/applications`, ...) and a small `/etc/profile.d/embr.sh` that sets `EMBR_PATH` to each user's own `~/.local/share/embr/extra`.

## double click

- a `.embr` or `.vmbr` file runs in a terminal, in the folder the file is in, and waits for enter at the end so the output can be read.
- a `.pmbr` file shows what the package holds (the same as `embr package FILE`).
- the menu entry with no file opens the repl.

right click and "open with" still lets you pick your editor for `.embr`, because `text/x-embr` counts as a text file.

## windows

64 bit windows, for your user only (no admin needed). it needs powershell 5 or newer, which every current windows has.

```
irm https://raw.githubusercontent.com/la-creatura/embr-lang/main/install.ps1 | iex
```

it works like the linux script: it finds the latest release, downloads `embr-<version>-windows-x86_64.zip`, checks the `.sha256` next to it and tries the new `embr.exe` before changing anything. to pass options, run the file instead: `.\install.ps1 -Version 1.0.0`.

| option | what it does |
|---|---|
| `-Version X.Y.Z` | install that release, not the latest |
| `-From FILE` | install a zip you already have (a `FILE.sha256` next to it is checked too) |
| `-NoModifyPath` | leave `PATH` and `EMBR_PATH` alone, it tells you what to set |
| `-NoFileTypes` | skip the icons and the file types |

| what | where |
|---|---|
| the release | `%LOCALAPPDATA%\embr\<version>\`, and `%LOCALAPPDATA%\embr\current` is a folder link to it |
| the `embr` command | `%LOCALAPPDATA%\embr\current\bin` is added to your user `PATH` |
| your own plugins and modules | `%LOCALAPPDATA%\embr\extra\plugins` and `extra\modules`, which your user `EMBR_PATH` points at |
| the file types | `.embr`, `.vmbr` and `.pmbr` under `HKCU\Software\Classes`, with the icon from `embr.exe` |
| the uninstaller | `%LOCALAPPDATA%\embr\uninstall.ps1`, and an "embr" entry in installed apps |

open a new terminal after installing, one that was already open does not see the new `PATH`. there is no `aembr` on windows yet.

double click on windows: a `.embr` or `.vmbr` file runs in a console that stays open, and a `.pmbr` file shows what the package holds.

to update, run the script again. to uninstall, use installed apps, or:

```
powershell -ExecutionPolicy Bypass -File "$env:LOCALAPPDATA\embr\uninstall.ps1"
```

it removes only the `PATH` and `EMBR_PATH` entries and registry keys the installer added, and keeps your `extra` folder unless you pass `-Purge`. close every running embr first, windows will not delete a program that is running.

## updating

run the install script again. it installs the new version next to the old one, switches `current`, and removes the old version. your shell config and `extra` folder are left as they are.

## uninstalling

```
~/.local/share/embr/uninstall.sh
```

it removes everything in the manifest, takes only the marked block out of your shell config files, and rebuilds the mime and icon caches. your own files in `extra` are kept, and it tells you so; `--purge` deletes them too. a system install has its copy in `/usr/local/share/embr/uninstall.sh`.

## the file icons

the menu entry uses the embr icon. each file type looks for its own `assets/embr-<kind>.svg` (`embr`, `vmbr`, `pmbr`) when the release is built, and uses the embr icon when there is none. see `CMakeLists.txt`, the install rules for `share/embr/integration`.
