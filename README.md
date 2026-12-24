<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: AGPL-3.0-or-later -->

# catch3.uk

The site of [Catch3](https://github.com/Canonique/catch3), the C++17 test framework that keeps Catch2's way of
writing tests and adds property testing, snapshots and a runner of its own, at [catch3.uk](https://catch3.uk/).
It is built with Nuxt 4, Nuxt Content and Nuxt i18n, in English, German, Russian and French.

## What it serves

| Address                                                   | What                                                             |
| --------------------------------------------------------- | ---------------------------------------------------------------- |
| `catch3.uk/`                                              | the home page                                                    |
| `catch3.uk/download`                                      | sends the visitor to the download page of their operating system |
| `catch3.uk/download?os=macos`, `?os=windows`, `?os=linux` | how to install Catch3 on that system                             |
| `catch3.uk/releases/`                                     | every release with its notes and files                           |
| `catch3.uk/docs/`, `catch3.uk/docs/<page>/`               | the documentation of Catch3; `/docs/changelog/` its changelog    |
| `sh.catch3.uk/…`                                          | the install scripts of each release                              |
| `survey.catch3.uk`                                        | the user survey, a Nitro server of its own                       |

## Installing Catch3

Catch3 is the library and the `catch3` command, which runs test binaries, reads their results and reports them,
and imports the results of other test frameworks. The command links the C++ standard library statically.

| System  | With                                                 | Requires                    |
| ------- | ---------------------------------------------------- | --------------------------- |
| Linux   | the Canonique Linux Repositories (below)             | glibc 2.28 or later         |
| macOS   | `install.sh`                                         | macOS 13 or later           |
| Windows | `Install-Catch3.ps1` (PowerShell 7) or `install.cmd` | Windows 10 or later, 64-bit |

A script downloads the archive of its system and processor with curl, together with its `.sha256sums` file, and
checks the archive against it. A mismatch stops it before anything is extracted. It then extracts the archive into a temporary directory and
installs from there. Without arguments it installs for the current user.

|                          | `install.sh`                          | `Install-Catch3.ps1`                     | `install.cmd`                                           |
| ------------------------ | ------------------------------------- | ---------------------------------------- | ------------------------------------------------------- |
| for every user           | `-g`                                  | `-Global`                                | `/global`                                               |
| language of the messages | `-l en-us`, `de-de`, `ru-ru`, `fr-fr` | `-Language EnUs`, `DeDe`, `RuRu`, `FrFr` | `/langenus` or `/lang:enus`, and `dede`, `ruru`, `frfr` |
| help                     | `-h`                                  | `-Help`                                  | `/?`, `/HELP`                                           |
| upper and lower case     | told apart                            | not told apart                           | told apart, but `/HELP` in any case                     |

### The Canonique Linux Repositories

| Package manager | Repository                                                                                                      |
| --------------- | --------------------------------------------------------------------------------------------------------------- |
| APT             | `apt.canoniqueapis.com`                                                                                         |
| DNF             | `dnf.canoniqueapis.com`                                                                                         |
| Zypper          | `zypper.canoniqueapis.com`                                                                                      |
| Nix             | `nix.canoniqueapis.com/flakes`, a Git repository of flakes, and `nix.canoniqueapis.com/cache`, its binary cache |
| pacman          | `pacman.canoniqueapis.com`                                                                                      |

### Canonique Storage and sh.catch3.uk

The files of every release are on Canonique Storage, at `storage.canoniqueapis.com/catch3/<version>/`:

```text
catch3-<version>.tar.xz
catch3-<version>.zip
catch3-<version>-darwin-arm64.tar.xz
catch3-<version>-darwin-x86_64.tar.xz
catch3-<version>-windows-arm64.zip
catch3-<version>-windows-x64.zip
catch3_doxygen-<version>.tar.xz
SHA256SUMS
```

Beside each archive are `<archive>.sha256sums` and `<archive>.cdx.json`, its CycloneDX SBOM. The install scripts are
on `sh.catch3.uk`: `/posix/catch3/install.sh`, `/powershell/catch3/Install-Catch3.ps1` and `/cmd/catch3/install.cmd`
lead to the latest release's, and `/<kind>/catch3/<version>/…` holds each release's own. The old addresses on
`storage.catch3.uk` answer `301` to the new ones.

## Development

The pages of `/docs/` are made from the `docs` folder of a checkout of
[Canonique/catch3](https://github.com/Canonique/catch3), where the documentation lives with the source and keeps
its licenses; `tools/docs.mjs` copies it into `content/docs`, which is not committed. CI uses the devel branch.

```bash
node tools/docs.mjs ../catch3   # before anything else
npm ci
npm run dev           # http://localhost:3000
npm run generate      # .output/public: every page in every language, and sitemap.xml
npm run check         # types
npm test              # system detection, release order, translations
npm run format:check
npx playwright install chromium
npm run test:layout   # after generate
```

The messages of each language are in `i18n/locales`; a test fails when a language lacks a message of en-US or
changes its placeholders. Each release of Catch3 is a file in `content/releases`. The hero animation is
`app/components/HeroField.vue`, drawn on a canvas.

`npm run test:layout` serves `.output/public` locally with Python's `http.server` and opens every page of the sitemap, and the download page of
each system, in Chromium at 360, 390, 768 and 1280 pixels; catch3.uk resolves to that local server. It fails when
anything reaches past the edge of the screen, the header takes more than one line, a control is smaller than 24 by
24 pixels, or the phone menu opens outside the screen. CI runs it after `generate`.

## Licence

[AGPL-3.0-or-later](LICENSE.txt). Progmasoft's own code is also covered by the
[Progmasoft Patent Grant 1.1](PATENTS.md). Participation follows the [Code of Conduct](CODE_OF_CONDUCT.md).
