# GUI Guide

GoExport-GUI is a small PyQt6 application that launches the CLI recorder as `GoExport --json -y record ...`. It is designed for normal exports; it does **not** expose the alpha frame-by-frame `export` command. Its [Components](#components) page manages optional system integrations, such as the `goexport://` URL protocol, through the same CLI.

The ownership boundary is intentional: the GUI owns Qt, QtWebEngine, presets, and desktop packaging. The CLI owns Chromium, ChromeDriver, Pepper Flash, FFmpeg, and future GoExport runtime components. The GUI never duplicates download URLs or runs a separate runtime installer.

## Before you begin

- Keep the GUI and GoExport CLI in the same extracted release folder.
- Start the Wrapper Offline or compatible server before exporting.
- Run `GoExport doctor` once and resolve errors.
- Pick a preset before entering advanced server values. Selecting another preset replaces those preset-controlled values.

## Standard workflow

1. Select a preset.
2. Enter the **Video ID**. Enter a **User ID** if the server requires one.
3. Set an output filename with **Browse** or type one directly.
4. Select **Export**.
5. Watch the progress and, if needed, open the details log.

The application offers a **Cancel** button while a recording is running. It asks GoExport to stop (a JSON `cancel` command plus normal process termination) so Chromium, its virtual display and any verification viewer are cleaned up, then force-closes GoExport if it has not exited after ten seconds.

If the server shows a Cloudflare or Anubis challenge, the status line says whether GoExport is completing it automatically or needs you to act in the Chromium window or verification viewer; see [Browser Verification](Browser‐Verification).

If a GoExport-managed runtime file was removed or damaged, the GUI's CLI process repairs it automatically because the GUI supplies `-y`. Existing healthy components are left untouched. Installation diagnostics appear in the details log, while structured progress remains on the JSON stdout channel used by the GUI.

## Browse for an ID

Some presets have browser-picker rules. Their **Browse** button opens an embedded browser at that preset's configured start URL.

- The Video ID picker only accepts matching video URLs.
- The User ID picker only accepts matching user URLs.
- The matched ID is shown at the bottom of the dialog before selection.
- Cookies persist only for the current GUI session.

If the button is disabled, the selected preset has no matching URL rule for that field. Enter the ID manually or add a rule to `presets.toml`; see [GUI Presets and Browser Picker](GUI‐Presets‐and‐Browser‐Picker).

## Advanced options

The Advanced section maps directly to the `record` command.

| GUI field | CLI option | Notes |
| --- | --- | --- |
| Output | `-out`, `--output` | The extension is added if absent. |
| Format | `-f`, `--format` | `mp4`, `mov`, or `mkv`. |
| Resolution | `-r`, `--resolution` | Use `WIDTHxHEIGHT`, such as `1280x720`. |
| Server/API/SWF/store/theme paths | `-u`, `-api`, `-swf`, `-store`, `-theme` | Taken from the preset unless changed. |
| Additional Flashvars | `--additional-flashvars` | `name=value&another=value`; last name wins. |
| Replacements | repeated `--replacement` | One `name=value` entry per line. |
| Outro | `--no-outro` or `--use-outro` | A custom outro needs audio as well as video. |
| Display mode | `--no-wide` | Turns off GoAnimate widescreen mode. |
| Browser integration | `--electron` | Enables the Chromium remote-debugging option used for Wrapper integration. |
| Flash timeout | `--no-flash-timeout` | Wait indefinitely instead of timing out during player startup. |
| Logging | `--verbose` | Adds debug detail to the log. |
| Chromium/ChromeDriver/Flash/FFmpeg paths, Flash plugin version | `--chrome-path`, `--chromedriver-path`, `--flash-plugin-path`, `--flash-plugin-version`, `--ffmpeg-path` | Leave blank to use GoExport's bundled default. |
| Capture backend | `--capture-backend` | CaptureKit (default) or OBS Studio. |
| Audio capture | `--capturekit-audio` | Application audio (Chromium only, default), System audio, or No audio. Disabled while OBS is selected, because OBS manages its own audio. |
| OBS WebSocket host/port, OBS profile, OBS scene collection | `--obs-host`, `--obs-port`, `--obs-profile`, `--obs-scene-collection` | Enabled only for the OBS backend. |
| OBS WebSocket password | `GOEXPORT_OBS_PASSWORD` environment variable | Masked and passed only to the GoExport process. Leave blank to keep an existing `GOEXPORT_OBS_PASSWORD`. |
| OBS profile reuse | `--obs-force-profile` | Let GoExport take over an existing profile and scene collection not marked as GoExport's. |
| Components | none | Opens the [Components](#components) page. |

An explicit runtime path is treated as an external user choice. The CLI validates it but does not replace or repair it. Leave a runtime field blank when you want GoExport to manage its default bundled location.

## Components

Open **Advanced** and select **Manage components…** next to **Components**. The Components page lists each optional system integration GoExport can manage for your user account, its current status, and the actions that are safe to perform now. Today it manages one component, the **GoExport URL Protocol** ([URL Protocol](URL‐Protocol)), which lets links such as `goexport://record?movie_id=m-123` open GoExport. Other components may be added in future versions.

Chromium, ChromeDriver, Pepper Flash and FFmpeg are not listed here: GoExport checks and repairs them automatically when an export needs them ([Installation and Setup](Installation‐and‐Setup#automatic-runtime-dependency-bootstrap)).

Each component card shows:

| Field | Meaning |
| --- | --- |
| Status | Installed, Not installed, Stale registration, Registration error, or Unsupported. |
| Description | What the status means and what to do about it. |
| Operating system, Scope | Where the registration lives, for example *Current user (HKCU)* on Windows or *Current user (XDG)* on Linux. |
| Location | The registry key, desktop entry, or macOS applet GoExport manages. |
| Opens | The GoExport executable the registration currently opens. |
| This GoExport | The GoExport executable this GUI is using. |
| Valid | Whether the registration works as GoExport expects. |
| Problems, Notes | Anything wrong with the registration, plus related information such as a machine-wide V1 registration on Windows. |

Only the actions that can be performed are shown:

| Status | Actions |
| --- | --- |
| Not installed | **Install** |
| Installed | **Reinstall / Repair**, **Uninstall** |
| Stale registration | **Reinstall / Repair**, **Uninstall** |
| Registration error (GoExport's own registration) | **Reinstall / Repair**, **Uninstall** |
| Registration error (another application owns `goexport://`) | None; the description explains how to resolve the conflict. |
| Unsupported | None; the page explains that the platform is unsupported. |

Every action asks for confirmation before anything changes. While GoExport works, the page shows a progress bar and disables its buttons, and it cannot be closed until the change finishes. The rest of the GUI stays responsive. Registration changes take only a moment and cannot be cancelled part-way. When an action finishes, the page refreshes the status from GoExport, whether it succeeded or failed. Errors are shown in a message box, and GoExport's diagnostic output appears below the cards.

The GUI performs no registration itself. **Install** runs `GoExport --json -y install protocol`, **Reinstall / Repair** adds `--reinstall`, **Uninstall** runs `GoExport --json -y uninstall protocol`, and the status comes from `GoExport --json status`. The GUI passes `-y` only after you confirm, so the CLI and the GUI behave identically. Windows and Linux are supported; macOS registration applies only to source runs and has not been verified ([URL Protocol](URL‐Protocol#macos)). If the GUI is paired with an older GoExport that lacks these commands, the page says that GoExport must be updated.

## Linux AppImage

Linux releases provide `GoExport-GUI-x86_64.AppImage`. The AppImage contains the GUI's PyInstaller-collected Qt and QtWebEngine runtime, but it does not contain the separately packaged GoExport CLI or the CLI's `bin/` directory. Keep the AppImage beside `GoExport`, `bin/`, and `resources/` in the extracted release folder.

The AppImage prefers an editable `presets.toml` beside it. If that file is absent, it uses its bundled default presets. Fundamental host components such as libc remain system-provided, and neither the GUI nor the CLI runs `sudo apt install` or another distribution package manager during startup.

## How the GUI finds GoExport

The GUI looks for the platform executable in this order:

1. A valid path in the `GOEXPORT_EXECUTABLE` environment variable.
2. Beside the GUI executable.
3. In a `GoExport/` folder beside the GUI executable.
4. In `dist/GoExport-GUI/` beneath the GUI's application folder.

When launched as an AppImage, “beside the GUI executable” means beside the `.AppImage` file, not inside its temporary mounted filesystem.

For example, in PowerShell you can point a source-run GUI at a release CLI:

```powershell
$env:GOEXPORT_EXECUTABLE = 'C:\Tools\GoExport\GoExport.exe'
python gui_main.py
```

On Linux/macOS:

```sh
GOEXPORT_EXECUTABLE=/opt/goexport/GoExport python gui_main.py
```

## Where output and logs go

The GUI sends normal status and errors from GoExport's stderr to its details log. Structured progress arrives on stdout as JSON. Outputs go to the path shown in the Output field. On failure, check the details log first, then look beside the requested output for retained `.video.mkv` and `.audio.wav` diagnostics.
