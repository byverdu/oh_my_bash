# oh_my_bash

Personal collection of shell scripts, dotfiles, and setup notes for a macOS
development machine, plus a few Linux server and Raspberry Pi guides. It covers
machine bootstrap, a custom zsh prompt, git and GitHub helpers, nginx and SSL
setup, and a pre-push test hook.

## Contents

| Path                                   | Type     | Purpose                                                                                                                                                     |
| -------------------------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [init.sh](./init.sh)                   | Script   | Entry point for a fresh Mac. Optionally installs Xcode Command Line Tools and Homebrew, shows hidden files in Finder, then runs `custom.sh` and `setup.sh`. |
| [setup.sh](./setup.sh)                 | Script   | Installs apps, fonts, and CLI tools with Homebrew, sets global git identity, and appends the shell configuration to `~/.zshrc`.                             |
| [custom.sh](./custom.sh)               | Script   | Shared aliases and shell functions (git shortcuts, `killport`, `findAndMove`, `create_repo`, and others). Sourced from `~/.zshrc`.                          |
| [prompt.sh](./prompt.sh)               | Script   | Custom zsh prompt. Shows user and time, current directory, git branch and status icons, and the last non-zero exit code.                                    |
| [git_repos.sh](./git_repos.sh)         | Script   | Creates a local git repo, a GitHub repo with `gh`, and pushes the initial commit to `master`.                                                               |
| [pre-push-hook.sh](./pre-push-hook.sh) | Git hook | Husky pre-push hook. Runs frontend or component tests only when those folders changed compared to `origin/<branch>`.                                        |
| [nginx_setup.sh](./nginx_setup.sh)     | Script   | Creates an nginx reverse-proxy server block for a domain and port, opens the port with `ufw`, and optionally enables Let's Encrypt SSL with HTTP/2.         |
| [config files/](./config%20files)      | Dotfiles | `.zshrc` and `.vimrc` used as the reference configuration.                                                                                                  |
| [digitalOcean.md](./digitalOcean.md)   | Notes    | Ubuntu server setup on DigitalOcean: users, firewall, zsh, Node, nginx, certbot, and Docker.                                                                |
| [raspberrypi.md](./raspberrypi.md)     | Notes    | Raspberry Pi setup: exFAT, Samba, Plex, static IP, and ExpressVPN.                                                                                          |
| [sshConfig.md](./sshConfig.md)         | Notes    | Using two GitHub accounts on one machine with separate SSH keys and host aliases.                                                                           |
| [snippets.md](./snippets.md)           | Notes    | Code snippets, including PostCSS color functions and a webpack config.                                                                                      |

## Requirements

- macOS for `init.sh`, `setup.sh`, `prompt.sh`, and `custom.sh`. Some aliases
  use macOS-only commands such as `ipconfig`, `open`, and `brew`.
- [Homebrew](https://brew.sh) (installed by `init.sh` if you choose)
- [GitHub CLI](https://cli.github.com) (`gh`) for `create_repo` and
  `git_repos.sh`
- zsh, with
  [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions) and
  [zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting).
  `setup.sh` installs both.
- Optional: `fzf`, `zoxide`, `bat`, `fd`, `fnm`, which `setup.sh` installs and
  the dotfiles use.

## Installation

The scripts expect the repo to live at `~/Projects/repos/oh_my_bash`, because
`prompt.sh`, `custom.sh`, and the generated `~/.zshrc` source from that path.

```bash
mkdir -p ~/Projects/repos
git clone <this-repo-url> ~/Projects/repos/oh_my_bash
cd ~/Projects/repos/oh_my_bash

# Bootstrap a new Mac (prompts before each step)
./init.sh
```

To run only the package and shell setup on a machine that already has Homebrew:

```bash
./setup.sh
```

`setup.sh` appends a block to `~/.zshrc`. Run it once, or the block will be
duplicated.

## Homebrew packages (`setup.sh`)

Everything `setup.sh` installs with `brew install` / `brew install --cask`,
grouped the same way as the script.

| Package                                          | Type    | Purpose                                                                            |
| ------------------------------------------------ | ------- | ---------------------------------------------------------------------------------- |
| **Mac applications**                             |         |                                                                                    |
| `raycast`                                        | Cask    | Spotlight replacement and launcher for apps, scripts, and clipboard history.       |
| `betterdisplay`                                  | Cask    | Manage external monitor resolutions, scaling, and virtual/HiDPI displays.          |
| `logi-options+`                                  | Cask    | Configuration app for Logitech mice and keyboards.                                 |
| `runjs`                                          | Cask    | Scratchpad that runs and live-previews JavaScript/TypeScript snippets.             |
| `claude`                                         | Cask    | Claude desktop app.                                                                |
| **Browsers**                                     |         |                                                                                    |
| `helium-browser`                                 | Cask    | Lightweight, privacy-focused Chromium-based browser.                               |
| `google-chrome`                                  | Cask    | Google Chrome.                                                                     |
| `firefox-developer-edition`                      | Cask    | Firefox build with early access to developer tools.                                |
| `brave-browser`                                  | Cask    | Brave, Chromium-based with built-in ad/tracker blocking.                           |
| **Terminals**                                    |         |                                                                                    |
| `ghostty`                                        | Cask    | GPU-accelerated terminal emulator.                                                 |
| `iterm2`                                         | Cask    | Terminal emulator for macOS.                                                       |
| **Text editors**                                 |         |                                                                                    |
| `visual-studio-code@insiders`                    | Cask    | VS Code nightly/preview build.                                                     |
| `visual-studio-code`                             | Cask    | VS Code stable build.                                                              |
| `cursor`                                         | Cask    | AI-assisted code editor built on VS Code.                                          |
| `zed@preview`                                    | Cask    | Zed editor preview build.                                                          |
| `zed`                                            | Cask    | Zed editor stable build.                                                           |
| `jetbrains-toolbox`                              | Cask    | Installer and updater for JetBrains IDEs (WebStorm, IntelliJ, etc.).               |
| **Dev tools**                                    |         |                                                                                    |
| `postman`                                        | Cask    | GUI client for building and testing HTTP requests.                                 |
| `docker`                                         | Cask    | Docker Desktop, for running containers.                                            |
| `expressvpn`                                     | Cask    | VPN client.                                                                        |
| **Messaging apps**                               |         |                                                                                    |
| `microsoft-teams`                                | Cask    | Microsoft Teams.                                                                   |
| `microsoft-outlook`                              | Cask    | Microsoft Outlook.                                                                 |
| `whatsapp`                                       | Cask    | WhatsApp desktop client.                                                           |
| `slack`                                          | Cask    | Slack desktop client.                                                              |
| **Databases**                                    |         |                                                                                    |
| `robo-3t`                                        | Cask    | GUI client for MongoDB.                                                            |
| `studio-3t`                                      | Cask    | GUI client/IDE for MongoDB, successor to Robo 3T.                                  |
| **Home apps**                                    |         |                                                                                    |
| `plex-media-server`                              | Cask    | Media server for streaming a local movie/TV/music library.                         |
| `transmission`                                   | Cask    | BitTorrent client.                                                                 |
| `dropbox`                                        | Cask    | Dropbox desktop client.                                                            |
| `vlc`                                            | Cask    | VLC media player.                                                                  |
| **Fonts**                                        |         |                                                                                    |
| `font-fira-code`                                 | Cask    | Monospaced font with programming ligatures.                                        |
| `font-jetbrains-mono`                            | Cask    | JetBrains' monospaced coding font (install manually from jetbrains.com/lp/mono).   |
| `font-meslo-lg-nerd-font`                        | Cask    | Meslo font patched with Nerd Font glyphs, used for the prompt/powerline icons.     |
| **CLI programs**                                 |         |                                                                                    |
| `deno`                                           | Formula | Deno JavaScript/TypeScript runtime.                                                |
| `node`                                           | Formula | Node.js runtime.                                                                   |
| `yarn`                                           | Formula | Yarn package manager.                                                              |
| `python3`                                        | Formula | Python 3.                                                                          |
| `tree`                                           | Formula | Recursive directory listing tool (used by the `tree` alias in `custom.sh`).        |
| `pnpm`                                           | Formula | pnpm package manager.                                                              |
| `mongodb-community@4.4` (via `mongodb/brew` tap) | Formula | MongoDB server, version 4.4.                                                       |
| `gh`                                             | Formula | GitHub CLI, used by `create_repo` and `git_repos.sh`.                              |
| `shellcheck`                                     | Formula | Static analysis/linter for shell scripts.                                          |
| `bat`                                            | Formula | `cat` replacement with syntax highlighting, used in `fzf` previews.                |
| `fd`                                             | Formula | Fast, user-friendly alternative to `find`.                                         |
| `zsh-syntax-highlighting`                        | Formula | Highlights shell commands as you type.                                             |
| `zsh-autosuggestions`                            | Formula | Suggests commands from history as you type.                                        |
| `fnm`                                            | Formula | Fast Node Manager, for switching Node versions.                                    |
| `zoxide`                                         | Formula | Smarter `cd` that jumps to frequently/recently used directories (aliased to `cd`). |
| `fzf`                                            | Formula | Command-line fuzzy finder, used by the `fe` function and shell integration.        |
| `android-commandlinetools`                       | Cask    | Android SDK command-line tools (`sdkmanager`, `avdmanager`, emulator, etc.).       |
| `temurin`                                        | Cask    | Eclipse Temurin OpenJDK distribution, required by the Android tooling.             |

## Usage

### Shell helpers (`custom.sh`)

Once sourced, these are available in your shell:

| Command                                   | What it does                                                                                                          |
| ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `g-a`, `g-c`, `g-ac`, `g-s`, `g-b`, `g-o` | Shortcuts for `git add`, `commit -m`, `commit -am`, `status`, `branch`, `checkout`.                                   |
| `g-hi`                                    | Compact graph view of the git log.                                                                                    |
| `g-name`                                  | Amend the last commit's author.                                                                                       |
| `g-d`                                     | Delete every local branch except `master`.                                                                            |
| `git_name` / `git_email`                  | Set the global git `user.name` / `user.email`.                                                                        |
| `killport <port>`                         | Kill the process listening on a TCP port.                                                                             |
| `ports`                                   | List listening sockets.                                                                                               |
| `myip`                                    | Print the local IP address (macOS).                                                                                   |
| `server`                                  | Start a Python HTTP server on port 8888.                                                                              |
| `chromeRaw`                               | Launch Chrome Canary with web security and site isolation disabled, for local dev.                                    |
| `mongo-start` / `mongo-stop`              | Start/stop the local `mongodb-community@4.4` service via `brew services`.                                             |
| `repos`                                   | `cd` to `~/Projects/repos`.                                                                                           |
| `zedpre`                                  | Open the current directory in a new Zed preview window.                                                               |
| `code`                                    | Open the current directory in a new VS Code Insiders window.                                                          |
| `tree`                                    | `tree`, excluding `node_modules`.                                                                                     |
| `findAndMove <pattern> <dest>`            | Move files in the current folder matching a name pattern into `dest`.                                                 |
| `getAllFiles <dir> <ext>`                 | Write the paths of all files with a given extension to `<ext>Files.txt`.                                              |
| `removeNumbersFromFileName`               | Strip leading numbers and hyphens from file names in the current folder.                                              |
| `fe`                                      | Fuzzy-find a file with `fzf` and open it in VS Code.                                                                  |
| `cd`                                      | Aliased to `zoxide` (`z`), so it jumps to frequently used folders.                                                    |
| `ios-sim`                                 | Open Device Hub, macOS 27's iOS simulator picker.                                                                     |
| `ios-sim-boot <url>`                      | Open Device Hub, wait for "iPhone 18 Pro" to finish booting, then open `<url>`.                                       |
| `ios-sim-open <url>`                      | Open `<url>` in the already-booted iOS simulator.                                                                     |
| `ios-boot`                                | Interactive picker to boot any simulator from a list of iPhone/iPad devices.                                          |
| `and-sim`                                 | Start the Android `medium_phone` emulator.                                                                            |
| `and-sim-boot <url>`                      | Start the Android emulator, wait until it's ready, then open `<url>` in Chrome (rewriting `localhost` to `10.0.2.2`). |

### Creating a repository

```bash
create_repo my-new-project
```

This creates `$GLOBAL_PATH/repos/my-new-project`, runs `git init`, adds a
README, `.gitignore`, and `package.json`, creates a public GitHub repo with
`gh`, and pushes to `main`. `git_repos.sh` does the same from the command line,
but pushes to `master`.

### Prompt

`prompt.sh` sets `PS1` to a two-line prompt:

- Segments for `user@HH:MM` and the current directory
- Git branch, with icons for added (`✚`), modified (`✹`), deleted (`✖`), renamed
  (`➜`), conflicted (`═`), and untracked (`✭`) files, or `✔` when clean
- A `👻` segment with the reason when the last command failed (for example
  `Error`, `Usage`, `Not Found`, or `Canceled`)

The prompt uses zsh-specific syntax (`setopt PROMPT_SUBST`), so it only works in
zsh.

### Nginx reverse proxy

```bash
# Proxy example.com to localhost:3000 over HTTP
sudo ./nginx_setup.sh example.com 3000

# Same, and enable Let's Encrypt SSL with HTTP/2
sudo ./nginx_setup.sh example.com 3000 ssl
```

Requirements: nginx, `ufw`, and, for SSL, `certbot` with the nginx plugin. The
script writes to `/etc/nginx/sites-available`, enables the site, opens the port,
and reloads nginx. It does not check for an existing config with the same name,
so review `/etc/nginx/sites-available` before rerunning it.

### Pre-push hook

`pre-push-hook.sh` is written for [Husky](https://typicode.github.io/husky/) and
a monorepo layout with `libs/components/src/lib` and `apps/frontend/src`. It
compares the working branch with `origin/<branch>`:

- If the component library changed, it runs
  `npm run test:frontend && npm run test:components`.
- If only the frontend changed, it runs `npm run test:frontend`.
- If neither changed, it skips the tests.

To use it, copy it to `.husky/pre-push` in the target project and adjust the
folder variables and npm scripts.

## Configuration

Several values are hard-coded for the original author. Change them before
reusing the scripts:

- **Git identity:** `setup.sh`, `git_repos.sh`, and `custom.sh` (`create_repo`)
  set a name and email. Update them to your own.
- **GitHub SSH host:** `create_repo` and `git_repos.sh` use
  `git@github.com-byverdu:`, which is a host alias from
  [sshConfig.md](./sshConfig.md).
- **Paths:** `setup.sh` and `init.sh` use `/Users/<name>/...` and the
  `~/Projects/repos/oh_my_bash` location. `config files/.zshrc` contains a
  hard-coded NVM and pnpm path. Replace them with your own.
- **Homebrew packages:** `setup.sh` installs a long list of casks and formulae.
  Comment out any you don't need.

## Dotfiles

`config files/.zshrc` shows the full setup that `setup.sh` writes to `~/.zshrc`.
It also includes:

- `fzf` integration with `fd` and `bat` previews, and a Catppuccin Mocha color
  scheme
- `EDITOR` and `VISUAL` set to `code --wait`
- A Kiro CLI shell integration block, which can be removed if you don't use it

`config files/.vimrc` is a Vim configuration.

## Mobile simulators

### iOS

Install xCode from AppStore, since MacOS 27 there's no more Simulator App as now
is called "Device Hub".

> Check `custom.sh` for more utilities and commands to open an iOS simulator.

```sh
# Create some helpers to run commands
alias ios-sim="open -a 'Device Hub'"

function ios-sim-open() {
 # a device needs to be booted
 xcrun simctl openurl booted "$1"
}

# Usage

> ios-sim
# Boot a device and wait until it's ready to open url programmatically
> ios-sim-open http://localhost:8081/STRIPEP
```

`ios-sim-boot <url>` combines both steps: it opens Device Hub, waits for
"iPhone 18 Pro" to finish booting, and then opens `<url>`. `ios-boot` instead
shows a numbered list of iPhone/iPad simulators and boots whichever one you
pick.

### Android

```sh
brew install --cask android-commandlinetools
brew install --cask temurin

android sdk install "platform-tools" "emulator" "system-images;android-35;google_apis;arm64-v8a"
android emulator create # will create medium_phone by default
android emulator start
```

1. `android sdk install "platform-tools" "emulator" "system-images;android-35;google_apis;arm64-v8a"`
   This command downloads three packages:
   - `platform-tools` is the command-line tools for talking to devices, mainly adb,
     which you use to install apps and read logs.
   - `emulator` is the emulator program itself.
   - `system-images;android-35;google_apis;arm64-v8a` is the Android OS image the virtual phone will run.
     It breaks down as Android API level 35 (Android 15),
     the "Google APIs" variant (includes Google services but not the Play Store),
     and the arm64 CPU architecture, which suits Apple Silicon Macs.

```sh
# open a specific url in Chrome
adb shell am start -a android.intent.action.VIEW -d "http://10.0.2.2:3000" com.android.chrome

# If adb is not in the $PATH add below code to .zshrc
export ANDROID_HOME=/opt/homebrew/share/android-commandlinetools
export PATH=$PATH:$ANDROID_HOME/platform-tools:$ANDROID_HOME/emulator
```

`and-sim-boot <url>` wraps the steps above: it starts the `medium_phone`
emulator, waits for `adb` to report the device as booted, and then opens
`<url>` in Chrome (rewriting `localhost` to `10.0.2.2`, since that's how the
emulator reaches the host machine).

## Notes

- Several scripts run `sudo` or change system settings. Read them before
  running.
- `init.sh` and `setup.sh` are interactive or install many packages. Run them on
  a machine you are prepared to change.
- `custom.sh` defines `cd` as `z` (zoxide). Scripts that rely on the builtin
  `cd` should not source it.
- The `.md` files are reference notes, not runnable scripts. Commands in them
  are meant to be copied one at a time.
