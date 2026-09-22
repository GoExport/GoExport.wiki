# GUI Guide

GoExport-GUI is a small PyQt6 application that launches the CLI recorder in JSON mode. It is designed for normal exports; it does **not** expose the alpha frame-by-frame `export` command.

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

## How the GUI finds GoExport

The GUI looks for the platform executable in this order:

1. A valid path in the `GOEXPORT_EXECUTABLE` environment variable.
2. Beside the GUI executable.
3. In a `GoExport/` folder beside the GUI executable.
4. In `dist/GoExport-GUI/` beneath the GUI's application folder.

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
