# Troubleshooting

Run `GoExport doctor` first. It is the quickest way to distinguish an incomplete release, missing Linux library, bad runtime override, and platform capture problem.

```sh
./GoExport doctor
./GoExport --verbose doctor
```

When reporting a problem, include your operating system, GoExport version, the complete command or GUI preset, and the details log. Remove private server addresses, account IDs, and tokens first.

## Setup and runtime files

### `GoExport` or `GoExport.exe` cannot be found by the GUI

Keep the GUI and CLI in the same release folder. The GUI searches beside itself, then `GoExport/`, then `dist/GoExport-GUI/`. For an unusual layout, set `GOEXPORT_EXECUTABLE` to the absolute path of the CLI before starting the GUI. See [GUI Guide](GUI‐Guide).

### Doctor reports missing Chromium, ChromeDriver, Flash, FFmpeg, or resources

You likely moved one executable out of the archive or have a partial source checkout. `doctor` is diagnostic and never repairs the machine automatically.

For a normal CLI operation, GoExport can repair its managed runtime locations. Run the command interactively and approve the single repair prompt, or approve it in advance:

```sh
./GoExport -y record -id MOVIE_ID
```

For source and release-build preparation, run:

```sh
python -m pip install -r requirements.txt
python scripts/download_dependencies.py
python main.py doctor
```

If you intentionally use alternate binaries, pass their paths to `doctor` using `--chrome-path`, `--chromedriver-path`, `--flash-plugin-path`, and `--ffmpeg-path` before using those same overrides for recording.

GoExport does not overwrite an explicit alternate path. If that path does not exist, correct the argument rather than expecting the managed default to be installed in its place.

### GoExport says it cannot prompt for dependency installation

The process has no usable interactive terminal, or it is running in `--json` mode. Re-run the operation with the global option before the command:

```sh
./GoExport -y record -id MOVIE_ID
./GoExport --json -y record -id MOVIE_ID
```

The second form is intended for GUI, CI, and other machine callers. It keeps stdout as newline-delimited JSON and sends diagnostics to stderr.

### A dependency download or extraction failed

Read the reported HTTP, archive, or verification error and retry after correcting network or disk-space problems. GoExport prepares downloads in a temporary location and does not replace the managed destination until the prepared component passes its local checks. A failed repair should therefore leave an existing working installation available.

### Linux doctor reports missing Chromium libraries

Install the named system packages using your distribution's package manager, then run doctor again. GoExport obtains the missing library names by running `ldd` against its bundled Chromium; the exact package names differ between distributions. GoExport deliberately does not run `apt`, `dnf`, `pacman`, or another package manager for you.

### The Linux AppImage starts but cannot find GoExport

Keep `GoExport-GUI-x86_64.AppImage` in the same extracted release folder as the `GoExport` CLI. The GUI resolves “beside the application” from the outer AppImage file, not its temporary mount. For a custom layout, set `GOEXPORT_EXECUTABLE` to the absolute CLI path.

If the AppImage itself cannot initialize Qt, verify that it is executable and report the complete platform-plugin error and distribution. Release builds bundle Qt's non-core XCB/EGL dependencies and CI runs a real GUI startup check under Xvfb; an error naming `libxcb-cursor.so.0`, `libxkbcommon-x11.so.0`, or another XCB helper therefore indicates an incomplete or older AppImage rather than a package users are expected to install. Xvfb is only a CI test display and is not used when a user launches the AppImage. Fundamental components such as libc remain host-provided. Do not add startup-time `sudo apt install` commands.

## Player and server errors

### The movie never loads, or `Timed out waiting for the Flash player to become ready`

Check all of the following:

1. The target server is running and reachable at the configured **Server URL**.
2. The API, SWF, store, and theme paths match the server version/preset.
3. The movie ID is correct.
4. The selected Flash plugin exists and its version matches the plugin build.

Use `--verbose` or enable **Verbose logging** in the GUI. On player-readiness timeout, GoExport tries to save `player_ready_timeout.png` in the working directory. The screenshot can reveal a bad URL, Flash permission page, or server error.

`--no-flash-timeout` only makes GoExport wait indefinitely. It is useful for a slow but working player, not a fix for an incorrect URL or broken Flash plugin.

### The wrong server settings are being used

Choose the preset first, then edit advanced fields. Selecting a preset later reloads those values. For repeatable CLI settings, edit `config.toml`; for repeatable GUI settings, edit `presets.toml`.

### A placeholder is unresolved or circular

Every `{name}` must be either a runtime field (`{user_id}` or `{movie_id}`) or an alias defined in `[replacements]`/`--replacement`. Verify spelling and remove circular definitions such as `first = "{second}"` plus `second = "{first}"`.

## Capture and audio

### `This platform does not support screen capture`

If CaptureKit cannot initialize, run `doctor` for capability details. On Linux, install Xvfb and ensure X11/XComposite support is available; GoExport passes its private display directly to CaptureKit. If process audio is unavailable, explicitly choose `--capturekit-audio system` or `none` after reviewing the privacy tradeoff. CaptureKit does not support macOS; use `--capture-backend obs` there.

### macOS reports screen-capture permission denied

Allow GoExport under **System Settings → Privacy & Security → Screen Recording**, then fully quit and restart the application. If you run a different build or executable path later, macOS may treat it as a different application and request permission again.

### macOS cannot identify the Chromium capture window or reports an invalid capture parameter

macOS window capture remains experimental. Close other GoExport/Chromium windows, grant permission, and try again. GoExport gives its capture window a temporary unique identity before fullscreen to reduce ambiguous matching, but macOS can still fail while creating a window stream. Include the exact error and macOS version in an issue; display capture working does not guarantee window capture will work.

### Linux recording opens but captures the wrong/blank area

CaptureKit captures GoExport's Chromium window on its private Xvfb display. When XComposite window capture is unavailable it captures that display's region instead; `doctor` reports which applies. Install Xvfb so GoExport can start its own display, avoid switching displays during an export, and make sure `DISPLAY` points to the intended X11 session when Xvfb cannot start.

### `Capture WIDTHxHEIGHT is smaller than requested output WIDTHxHEIGHT`

The capture backend produced fewer physical pixels than requested. Choose a lower `-r` resolution, use a larger display/VM framebuffer, or adjust the display scaling so Chromium can render at the desired physical size. GoExport crops captures to the selected output; it does not upscale them.

### Video has no audio or A/V timing is off

By default CaptureKit records only the audio of GoExport's Chromium (`--capturekit-audio process`). If application audio capture is unavailable, GoExport stops with an explanation; choose `--capturekit-audio system` (everything on the default output device, including other applications) or `none`, or the matching **Audio capture** setting in the GUI. Verify that the host audio stack is running and that the movie itself produces sound. Linux PipeWire/Pulse configurations and virtual machines can introduce latency. Test a short recording at the default 1280×720/24 fps, retain the temporary `.video.mkv`/`.audio.wav` files after a failure, and include logs rather than assuming FFmpeg caused it.

### Recording stops too early or too late

The player exposes start/stop markers, but a native capture read can already have queued frames when a marker is seen. A small boundary difference is a known limitation. Verify the movie timeline and player compatibility before filing an issue.

## Browser verification

### Verification timed out or was refused

Complete the check in the Chromium window (Windows) or the GoExport verification viewer (Linux) before the timeout, or raise it with `--verification-timeout` (`0` waits indefinitely). Cloudflare can refuse or endlessly repeat challenges for GoExport's Chromium 87; this is reported as unsupported or a timeout and cannot be worked around. See [Browser Verification](Browser‐Verification).

### The Linux verification viewer does not appear

The viewer needs a graphical X11 or XWayland desktop and the bundled `bin/vnc` tools. Run `doctor` to check them. On a headless server, use `--no-interactive-verification` to fail immediately instead of waiting.

## URL protocol

### goexport:// links do nothing, or the registration is stale

Run `GoExport status protocol`. Install or repair it with `GoExport install protocol`, or use **Advanced ▸ Manage components…** in the GUI. A stale registration means GoExport was moved after registering. See [URL Protocol troubleshooting](URL‐Protocol#troubleshooting) for conflicts with other applications and platform-specific problems.

## Output and FFmpeg

### Output file has no extension

Use `-out name` normally. GoExport adds `.mp4`, `.mov`, or `.mkv` when it is missing. If the output name already ends in the selected format, it leaves it unchanged.

### Outro append fails

Make sure both the main recording and custom outro exist. The outro must have audio as well as video because FFmpeg concatenation combines both streams. Try `--no-outro` to confirm the core recording succeeds, then re-encode or replace the custom outro.

### Frame-by-frame export conflicts with another run

The alpha exporter uses `output.mkv`, `audio.wav`, and `final_output.<format>` in the current working directory. Run each export from a separate working folder and do not start two from the same one.

## Getting help

Search [open issues](https://github.com/GoExport/GoExport/issues) first, then open a new issue with reproducible steps. Do not attach private movies, credentials, or full browser profiles.
