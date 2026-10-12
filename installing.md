# installing

this page is about putting a release of embr on your machine. building from source is in the [README](https://github.com/la-creatura/embr-lang#building).

## the install script

linux only for now. it needs `curl` or `wget`, `tar` and `sha256sum`, and the libraries embr links with (libffi and libssl).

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

## what it puts where

a normal (per-user) install, with `<data>` meaning `~/.local/share` (or `$XDG_DATA_HOME`):

| what | where |
|---|---|
| the release | `<data>/embr/<version>/`, and `<data>/embr/current` points at it |
| the `embr` command | `~/.local/bin/embr`, a link to `<data>/embr/current/bin/embr` |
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

## updating

run the install script again. it installs the new version next to the old one, switches `current`, and removes the old version. your shell config and `extra` folder are left as they are.

## uninstalling

```
~/.local/share/embr/uninstall.sh
```

it removes everything in the manifest, takes only the marked block out of your shell config files, and rebuilds the mime and icon caches. your own files in `extra` are kept, and it tells you so; `--purge` deletes them too. a system install has its copy in `/usr/local/share/embr/uninstall.sh`.

## the file icons

the menu entry uses the embr icon. each file type looks for its own `assets/embr-<kind>.svg` (`embr`, `vmbr`, `pmbr`) when the release is built, and uses the embr icon when there is none. see `CMakeLists.txt`, the install rules for `share/embr/integration`.
