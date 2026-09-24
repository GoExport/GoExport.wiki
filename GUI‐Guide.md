# GUI Guide

GoExport-GUI is a small PyQt6 application that launches the CLI recorder as `GoExport --json -y record ...`. It is designed for normal exports; it does **not** expose the alpha frame-by-frame `export` command.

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

The application offers a cancel action while a recording is running. It first requests normal process termination, then force-closes GoExport if it has not exited after three seconds.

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
| Runtime paths | `--chrome-path`, etc. | Leave blank to use GoExport's bundled default. |

An explicit runtime path is treated as an external user choice. The CLI validates it but does not replace or repair it. Leave a runtime field blank when you want GoExport to manage its default bundled location.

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
