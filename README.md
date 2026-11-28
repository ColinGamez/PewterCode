<p align="center">
  <img src="logo.png" alt="PewterCode" width="360" />
</p>

<h1 align="center">PewterCode</h1>

<p align="center">
  A Windows desktop AI workspace with a network deck.<br />
  WARP-first routing, automatic rotation, limit recovery, relaunch resume.
</p>

<p align="center">
  <b>1.0.5</b> · Windows x64 · MIT
</p>

---

## Download

**[PewterCode-Setup-1.0.5.exe](https://github.com/ColinGamez/PewterCode/releases/latest)** — the setup wizard. That is the whole download.

There is no source release and no build guide. This repository carries the published product, not the tree it is made from.

## What it is

PewterCode is a standalone desktop application built on the [opencode](https://github.com/sst/opencode) engine. It keeps its own executable, its own data folder and its own settings, and it never launches, replaces or modifies an OpenCode installation. Two layers:

**The workspace.** Sessions and tabs, streaming tool output, file diffs, a terminal, a built-in browser, voice dictation, themes and accent colours, and a HUD you can rearrange by dragging.

**The network deck.** A row of routes, one click each, sitting under the session bar:

| Route | What it does |
|---|---|
| **Auto** | Picks a healthy route in order and reports which one it used |
| **WARP** | Cloudflare WARP in proxy mode. Required; the installer puts it in place first |
| **Proxy** | Your HTTP proxy list, or the free public list when yours is empty |
| **SOCKS5** | Your own SOCKS5 servers, served to the engine through a local HTTP bridge |
| **Route64** | A route64 WireGuard tunnel from your `.conf` |
| **Mullvad** | Switches server through the Mullvad app |
| **Windscribe** | Switches location through the Windscribe app |
| **None** | Direct. Honest about it: no IP is claimed to have changed |

When a session hits a limit, **Reset limit** archives the session, renews the IP and restores the session on the new exit, even when the rotation fails. Waiting chats are written to disk, so a relaunch resumes them and sends `continue` once a new route is ready. **Help** shows the last error with the fixes and copyable commands for it.

**The deck in the terminal.** The bundled `pewtercode` CLI reaches the running desktop over a loopback-only control port and uses the same guarded flows as the window: `pewtercode status`, `fix`, `reset`, `rotate`, and `route [mode]`. The TUI has the same actions as `/deck`, `/fix`, `/reset`, `/rotate`, and `/route`. `--json` is available on every deck command for scripts.

WARP rotation uses `warp-cli tunnel rotate-keys`: a new local key makes Cloudflare hand out a new exit without a new registration, so the "does not accept new ones for now" rate limit no longer stops **New IP**. A redial is next, and a registration only once per ten minutes when both fail.

**Tor is not part of this product.** No bundled binary, no route, no code path. The routes above are the whole deck.

## Requirements

- Windows 10 or 11, 64-bit. No administrator account needed.
- **Cloudflare WARP** — required. The setup wizard installs it from Cloudflare's own package before anything else, or links the download page.
- **OpenCode Desktop** — required. PewterCode runs on the OpenCode engine and shares its sign-in store.

WireGuard, Mullvad and Windscribe are optional and only matter for the route you actually use. The wizard can install any of them from their official packages.

## Install

1. Download `PewterCode-Setup-1.0.5.exe` from [Releases](https://github.com/ColinGamez/PewterCode/releases/latest).
2. Run it. The wizard checks WARP and OpenCode Desktop, offers to install what is missing, then asks which shortcuts and routes you want.
3. Launch from the desktop shortcut, the Start menu, or `pewtercode` in a terminal.

The setup is interactive by design and refuses silent installs, so PewterCode is only installed by a person running the wizard. It installs per user into `%LOCALAPPDATA%\Programs\PewterCode`, and the uninstaller is in the same folder and in Apps & features.

PewterCode does not update itself. There is no launch check, background download, update feed or restart prompt: a new build is a manual download, installed over the current one. Settings and chats stay in the profile.

## License

MIT. PewterCode is a fork of [opencode](https://github.com/sst/opencode), also MIT; the original copyright notice is kept in [LICENSE](LICENSE) and the changes are described in [NOTICE.md](NOTICE.md).
