# URL Protocol

GoExport can register a `goexport://` URL protocol for your user account. Once it is registered, a web page, browser extension, or other application can open a link such as

```text
goexport://record?movie_id=m-123
```

and GoExport opens in a terminal window, shows exactly what the link asks for, and starts a normal [`record`](Recording‐Guide) export after you confirm it.

Registration is optional and you manage it yourself. GoExport never registers the protocol automatically, needs no installer, and never needs administrator rights.

## Contents

- [Manage the registration](#manage-the-registration)
- [Status values](#status-values)
- [Request format](#request-format)
- [What happens when a link is opened](#what-happens-when-a-link-is-opened)
- [How registration works on each platform](#how-registration-works-on-each-platform)
- [Moving GoExport](#moving-goexport)
- [Security](#security)
- [GoExport V1 links](#goexport-v1-links)
- [Troubleshooting](#troubleshooting)

## Manage the registration

Use either the CLI or the GUI's **Advanced ▸ Components** page ([GUI Guide](GUI‐Guide#components)). Both use the same implementation inside GoExport: the GUI runs the commands below.

In a release folder, run `.\GoExport.exe` (Windows) or `./GoExport` (Linux). In a source checkout, run `python main.py` instead.

```sh
# Show the current state
./GoExport status protocol

# Register goexport:// links for this copy of GoExport
./GoExport install protocol

# Repair a stale or damaged registration, or point it at this copy
./GoExport install protocol --reinstall

# Remove GoExport's registration
./GoExport uninstall protocol
```

`install` and `uninstall` show the current status, then ask before changing anything. Add `-y`/`--yes` to approve without a prompt. It may be placed before or after the command (`GoExport -y install protocol` or `GoExport install protocol --yes`). A non-interactive session, or `--json` mode, without `--yes` fails instead of waiting for an answer.

Both commands are idempotent:

| You run | Current state | Result |
| --- | --- | --- |
| `install protocol` | Not installed | Asks, then installs. |
| `install protocol` | Installed for this copy | Nothing to do; no prompt. |
| `install protocol` | Installed for another GoExport copy | Refuses and suggests `--reinstall`, so a registration is never silently redirected. |
| `install protocol` | Stale, or GoExport's registration was damaged | Asks, then repairs it. |
| `install protocol --reinstall` | Installed or stale | Asks, then rewrites it for this copy. |
| `install protocol` | Registered by another application | Refuses and explains the conflict; nothing is changed. |
| `uninstall protocol` | Installed, stale, or damaged | Asks, then removes GoExport's registration. |
| `uninstall protocol` | Not installed, or registered by another application | Nothing to do; another application's registration is left alone. |

The status output names the registration location, the GoExport executable that links open, and any problems:

```text
GoExport URL Protocol: Installed
  goexport:// links open this copy of GoExport.
  System: Windows
  Scope: Current user (HKCU)
  Location: HKEY_CURRENT_USER\Software\Classes\goexport
  This GoExport: C:\Tools\GoExport\GoExport.exe
```

With `--json`, every command ends with a `result` event; see [Automation and JSON Output](Automation‐and‐JSON‐Output#component-results).

## Status values

| Status | Meaning | Available actions |
| --- | --- | --- |
| **Installed** | `goexport://` links open GoExport. The status says whether that is this copy or another copy. | Reinstall / Repair, Uninstall |
| **Not installed** | No `goexport://` handler is registered for your account. | Install |
| **Stale registration** | GoExport's registration points to an executable that no longer exists, usually because the GoExport folder was moved or deleted. | Reinstall / Repair, Uninstall |
| **Registration error** | Either GoExport's own registration is incomplete or was changed (repairable), or another application owns `goexport://` (GoExport changes nothing; the message explains what to do). | Reinstall / Repair and Uninstall only for GoExport's own registration |
| **Unsupported** | GoExport cannot register URL protocols on this operating system. | None |

## Request format

```text
goexport://record?movie_id=<id>[&<parameter>=<value>...]
```

`record` is currently the only action. A request becomes a `record` command with the matching options, so it runs exactly the same workflow, dependency checks, browser verification and output processing as the CLI. Parameters that are omitted use the same defaults as `record`, including your `config.toml` ([Configuration](Configuration)).

| Parameter | Required | `record` option | Accepted values |
| --- | --- | --- | --- |
| `movie_id` | Yes | `--movie-id` | 1–128 letters, digits, `.`, `_` or `-`, starting with a letter or digit. |
| `user_id` | No | `--user-id` | Same rules as `movie_id`. |
| `format` | No | `--format` | `mp4`, `mov`, or `mkv`. |
| `resolution` | No | `--resolution` | `WIDTHxHEIGHT`, for example `1920x1080`; each side 1–16384. |
| `wide` | No | `--no-wide` when false | `true`/`false` (also `1`/`0`, `yes`/`no`). |
| `outro` | No | `--no-outro` when false | `true`/`false` (also `1`/`0`, `yes`/`no`). |
| `url` | No | `--url` | `http://` or `https://` URL of the Wrapper-compatible server. |
| `api_url` | No | `--api-url` | `http://` or `https://` URL. |
| `swf_url` | No | `--swf-url` | `http://` or `https://` URL. |
| `store_path` | No | `--store-path` | `http://` or `https://` URL template (may contain `<store>`). |
| `client_theme_path` | No | `--client-theme-path` | `http://` or `https://` URL template (may contain `<client_theme>`). |

Values must be URL-encoded. Encode `<` and `>` as `%3C` and `%3E`, `&` inside a value as `%26`, and so on. The scheme and action are case-insensitive, and an empty path or a single trailing `/` is allowed (`goexport://record/?movie_id=1`).

GoExport rejects the whole request, and records nothing, if any of these are true:

- the URL is not `goexport://`, is longer than 4096 characters, or contains spaces, control characters or a `#fragment`;
- the action is missing or is not `record`;
- `movie_id` is missing, or any value fails the rules above;
- a parameter is repeated, or a parameter is not in the table.

Parameters for paths and programs (output paths, Chromium, ChromeDriver, Flash, FFmpeg, outro files) and any other `record` option are deliberately not accepted.

### Examples

Record a movie from the default local Wrapper Offline server:

```text
goexport://record?movie_id=m-123
```

Record at 1080p as MKV without the outro:

```text
goexport://record?movie_id=m-123&resolution=1920x1080&format=mkv&outro=false
```

Record from a remote server with encoded asset templates:

```text
goexport://record?movie_id=0AbCdEf&user_id=1042&url=https%3A%2F%2Fflashthemes.net%2F&api_url=https%3A%2F%2Fflashthemes.net%2F&store_path=https%3A%2F%2Flightspeed.flashthemes.net%2Fstatic%2Fstore%2F%3Cstore%3E%3Fv%3D%7Buser_id%7D
```

`goexport://export?url=https://example.com` is **not** supported. Frame-by-frame [`export`](Frame‐by‐Frame‐Export) needs local movie XML and asset folders, which a URL must not be able to choose, and a server URL alone does not identify a movie.

### Invoke GoExport from another application

Open the URL through the operating system rather than starting GoExport directly:

```sh
# Windows (PowerShell)
Start-Process 'goexport://record?movie_id=m-123'

# Linux
xdg-open 'goexport://record?movie_id=m-123'
```

From a web page, a normal link works. The browser asks whether to open GoExport first:

```html
<a href="goexport://record?movie_id=m-123">Export with GoExport</a>
```

An application that needs progress events or unattended operation should run the CLI with `--json` instead ([Automation and JSON Output](Automation‐and‐JSON‐Output)). A URL launch always needs a person to confirm it.

To test a URL without registering anything, pass it to the command that the registration runs:

```sh
./GoExport handle-url "goexport://record?movie_id=m-123"
```

## What happens when a link is opened

1. The operating system starts `GoExport handle-url -- <URL>` in a terminal window.
2. GoExport validates the URL. An invalid URL is reported and nothing else happens.
3. GoExport lists the requested movie, settings, servers and output file, and asks **Start this recording?** (default: no).
4. After you confirm, GoExport runs the `record` command. Missing managed runtime components are offered for installation exactly as for `record`.
5. When GoExport finishes, it waits for Enter so you can read the result before the window closes.

Recordings requested by URL are written to the `exports` folder inside the GoExport folder, named `<movie_id>-<YYYYMMDD-HHMMSS>.<format>`. Change the folder with `output_dir` in the `[protocol]` section of `config.toml` ([Configuration](Configuration#available-settings)). A URL can never choose where output is written.

## How registration works on each platform

Every registration runs `GoExport handle-url -- <URL>`. Each path is quoted and the URL is passed as one separate argument, so paths with spaces work and URL text is never interpreted by a shell. For a release this is the GoExport executable. For a source checkout or virtual environment it is the Python interpreter that ran the command, followed by the checkout's `main.py`.

GoExport marks each registration it creates as its own and records which executable it opens. It repairs and removes only registrations carrying that mark.

### Windows

GoExport writes a per-user URL protocol under

```text
HKEY_CURRENT_USER\Software\Classes\goexport
```

with `URL Protocol`, a `DefaultIcon`, and `shell\open\command` set to, for example:

```text
"C:\Tools\GoExport\GoExport.exe" handle-url -- "%1"
```

Two extra values, `GoExport.Owner` and `GoExport.Launcher`, mark the key as GoExport's. A key without them belongs to another application and is never changed. Uninstalling deletes only GoExport's key.

GoExport cannot register a path containing `%` or `"`, because Windows would expand or split it. Move GoExport to a folder without these characters.

If a GoExport V1 installer registered `goexport://` machine-wide (in `HKEY_LOCAL_MACHINE`), `status` mentions it. Windows uses the per-user registration in preference to it for your account. GoExport never modifies the machine-wide entry.

### Linux

GoExport creates a desktop entry at

```text
~/.local/share/applications/goexport-url-handler.desktop
```

(`$XDG_DATA_HOME/applications/` when that variable is set). The entry declares `MimeType=x-scheme-handler/goexport;` and has `Terminal=true` and `NoDisplay=true`. GoExport then makes it your default handler with `xdg-mime default`. If `xdg-mime` is not installed, it adds that one association to `~/.config/mimeapps.list` (`$XDG_CONFIG_HOME/mimeapps.list`) itself. It runs `update-desktop-database` on your applications folder when that tool is available. `sudo` is never used.

Uninstalling deletes the desktop entry only if GoExport created it, and removes only `goexport-url-handler.desktop` from `x-scheme-handler/goexport` lines in `mimeapps.list`. All other associations are preserved.

Requirements and limitations:

- Links are opened by `xdg-open`, part of your distribution's `xdg-utils` package. `status` warns when `xdg-open` is missing.
- `Terminal=true` needs a terminal emulator that your desktop environment can start. On a desktop without one, the link may fail to open; run `GoExport handle-url "<URL>"` in a terminal instead.
- Desktop environments decide whether to honour `mimeapps.list`. If another application is already the default `goexport://` handler, GoExport reports a conflict instead of replacing it.

### macOS

macOS delivers URLs to applications as Apple Events rather than command-line arguments, and only an application bundle that declares the scheme in its `Info.plist` can receive them. A bare GoExport executable cannot be a URL handler. GoExport therefore generates a small AppleScript applet beside itself:

```text
<GoExport folder>/GoExport URL Handler.app
```

It compiles the applet with `osacompile`, declares `goexport` in its `Info.plist` (bundle identifier `io.github.goexport.url-handler`, marked as GoExport's), ad-hoc signs it with `codesign`, registers it with Launch Services (`lsregister`), and makes it the default `goexport://` handler. `status` reports **Installed** only when Launch Services actually resolves `goexport://` to that applet. When a link is opened, the applet opens Terminal and runs `GoExport handle-url` there. The first time, macOS asks whether *GoExport URL Handler* may control Terminal; allow it.

Limitations:

- GoExport does not currently publish macOS release builds. This applies to running GoExport from source on macOS, and macOS registration has not yet been verified on real hardware.
- The GoExport folder must be writable, because the applet is created inside it.
- GoExport refuses to register while macOS runs it from a temporary *App Translocation* location (a quarantined download opened in place). Move the folder with Finder and start GoExport again.
- Uninstalling unregisters and deletes the applet only if GoExport created it.

## Moving GoExport

The registration stores the absolute path of the GoExport copy that installed it. If you move or delete that folder, `status` reports **Stale registration** and names the missing path. GoExport does not repair it on its own. Run `install protocol` (or **Reinstall / Repair** in the GUI) from the copy that should handle links, or `uninstall protocol` to remove it.

If two GoExport copies exist, links open the copy that installed the registration last. Installing from the other copy requires `--reinstall`, so one copy never silently takes over from another.

## Security

Treat a `goexport://` link like any other request to run software on your computer:

- A link can only request a recording through the parameters listed above. It cannot choose output paths, executables, plugins, or other command-line options. Values are validated and passed as separate arguments, never through a shell.
- Every link requires your confirmation in the terminal unless GoExport was started manually with `-y`. The registered command never includes `-y`. Only confirm links you opened yourself.
- GoExport's Chromium 87 and Flash player are deliberately old. Only record from servers you trust. The confirmation lists every server URL the request supplies; servers not listed come from your own defaults.
- Registration is per user and changes nothing outside your user account. GoExport never overwrites or removes another application's registration, and never installs Chromium, FFmpeg or other dependencies as part of registering the protocol.

## GoExport V1 links

GoExport V1 used links such as `goexport://local?video_id=m-1&resolution=1080p`, where the first part named a V1 *service* and V1-specific options followed. GoExport V2 does not accept them. V2 has no service list in the CLI: server settings are explicit URLs (or GUI presets), so the V1 format cannot be translated without guessing server addresses. A V1 link is rejected with a message pointing to the V2 format.

Integrations written for V1, including any browser extension that builds V1 links, must switch to `goexport://record?movie_id=...` with explicit `url` and related parameters for non-default servers. Compatibility with the existing GoExport browser extension has not been verified.

## Troubleshooting

### Nothing happens when a link is clicked

Run `GoExport status protocol`. If it is not **Installed**, install or repair it. On Linux, check that `xdg-open 'goexport://record?movie_id=test'` starts a terminal; if it does not, your desktop environment may need a default terminal configured. Browsers sometimes remember a "never open" choice for a protocol. Clear it in the browser's site or application settings.

### Stale registration

GoExport was moved or deleted after registering. Run `install protocol` from the copy you want to use.

### "goexport:// is registered by another application"

Another program owns the protocol for your account. GoExport will not change it. If you no longer need that program's registration, remove it using that program or your system settings, then run `install protocol` again. On Linux the message names the other `.desktop` file. To choose GoExport deliberately, run `xdg-mime default goexport-url-handler.desktop x-scheme-handler/goexport` yourself after installing.

### "This change needs confirmation, and GoExport cannot prompt for it here"

The command is running without an interactive terminal or in `--json` mode. Add `-y` after reviewing what will change.

### The link opens GoExport but it reports the URL is invalid

The message names the problem: an unsupported parameter, a missing `movie_id`, a V1 link, or an invalid value. Check the [request format](#request-format) and URL-encoding.

### macOS: Terminal does not open

Allow *GoExport URL Handler* under **System Settings ▸ Privacy & Security ▸ Automation ▸ Terminal**, then open the link again.
