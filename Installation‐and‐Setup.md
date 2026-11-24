# Installation and Setup

## Use a release archive

Download `GoExport-windows-x64.zip` or `GoExport-linux-x64.tar.gz` from the [GoExport releases page](https://github.com/GoExport/GoExport/releases), then extract it to a normal writable folder. There is currently no macOS release; see [macOS](#macos).

Keep these items together:

```text
GoExport/
├── GoExport.exe (Windows) or GoExport (Linux)
├── GoExport-GUI.exe (Windows) or GoExport-GUI-x86_64.AppImage (Linux)
├── bin/            Chromium 87, ChromeDriver, Pepper Flash, FFmpeg (and VNC tools on Linux)
├── resources/      player template and default outro
├── config.toml     CLI defaults (all commented out)
├── presets.toml    GUI server presets
├── README.md
└── LICENSE
```

`GoExport-GUI` starts the CLI located beside it. Moving the GUI alone will make it unable to find GoExport. Moving the CLI alone will make it unable to find its bundled Chromium, Flash, FFmpeg, and resources.

Open a terminal in that folder and run:

```sh
# Windows PowerShell
.\GoExport.exe doctor

# Linux or macOS
./GoExport doctor
```

The doctor command checks Python packages when applicable, the Chromium, ChromeDriver, Flash and FFmpeg paths, executable launchability, resources, and platform capture prerequisites. Fix every **ERROR** before attempting an export. Warnings do not always stop GoExport, but they are worth reading.

## First run with the GUI

1. Start your Wrapper Offline instance or compatible server.
2. Open `GoExport-GUI`.
3. Select the preset that matches the server. The included presets are Wrapper Offline 2.1+, Wrapper Offline 2.0 and earlier, and FlashThemes.
4. Enter a **Video ID**. Where a preset supports it, use **Browse** to select the ID from a matching page instead of copying it manually.
5. Choose an output name and location.
6. Select **Export Video** and leave the application open until it finishes.

The GUI invokes `GoExport --json -y record ...`, so its progress bar reflects the same recording, muxing, outro, and finalization stages as the CLI. The GUI does not download Chromium, ChromeDriver, Flash, or FFmpeg itself; it delegates that work to the CLI.

## Automatic runtime dependency bootstrap

GoExport manages four downloadable runtime components in its default `bin/` locations:

- Chromium 87
- ChromeDriver
- Pepper Flash
- FFmpeg

Before `record` or `export` starts, the CLI performs a quick local verification of the components required by that command. It distinguishes a healthy installation from a completely missing component and an incomplete or damaged one. A healthy release continues immediately without downloading anything.

If a managed component needs installation or repair in an interactive terminal, GoExport shows the affected components once and asks for confirmation. Approve automatically with the global option before the command:

```sh
./GoExport -y record -id MOVIE_ID
./GoExport --yes export -id MOVIE_ID -xml movie.xml -ugc ugc -as theme-assets
```

Non-interactive callers must use `-y` or `--yes`; GoExport exits with an explanation instead of waiting for input. The GUI supplies this option automatically.

Only affected managed components are repaired. Downloads and extraction happen in temporary locations, and a prepared component is verified before it replaces the managed destination. Explicit `--chrome-path`, `--chromedriver-path`, `--flash-plugin-path`, and `--ffmpeg-path` values are external overrides: GoExport validates them as user input and does not replace them.

`doctor` remains read-only. It reports managed files as healthy, missing, or broken and also checks host requirements. In particular, missing Linux shared libraries are operating-system concerns: GoExport reports them but never runs `apt`, `dnf`, `pacman`, or another system package manager.

## Optional: register goexport:// links

GoExport can register a per-user `goexport://` URL protocol so links such as `goexport://record?movie_id=m-123` open GoExport. It needs no installer or administrator rights and is never done automatically:

```sh
./GoExport install protocol
```

Or use **Advanced ▸ Manage components…** in the GUI. See [URL Protocol](URL‐Protocol). If you later move the GoExport folder, run the command again from the new location to repair the registration.

## Run from source

Source use needs Python 3.13 or newer. From the repository root:

```sh
python -m venv .venv

# Windows PowerShell
.\.venv\Scripts\Activate.ps1

# Linux/macOS sh, bash, or zsh
source .venv/bin/activate

python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python scripts/download_dependencies.py
python main.py doctor
python main.py --help
```

The dependency script is a non-interactive developer/build wrapper around the same dependency manager used by the CLI. It downloads a PPAPI-capable Chromium 87 build, a matching ChromeDriver where needed, FFmpeg, and the platform Flash plugin into `bin/`. Healthy components are left untouched; components selected for repair may replace their managed directories, so do not store unrelated files there.

To run the GUI from its submodule checkout:

```sh
cd gui
python -m pip install -r requirements.txt
python gui_main.py
```

The GUI source checkout still needs a built or released GoExport executable in one of the locations it searches. See [GUI Guide](GUI‐Guide) for the exact locations and an environment-variable override.

## Operating-system notes

### Windows

Run `GoExport.exe doctor` before first use. GoExport asks Windows to use physical pixels for capture, which avoids common DPI-scaling size mismatches. If an export still reports that the capture is smaller than the requested output, use a lower output resolution or move Chromium to a display with enough physical pixels.

### Linux

The release uses `GoExport-GUI-x86_64.AppImage` for the GUI. It contains the PyInstaller-collected Qt and QtWebEngine runtime and uses an adjacent `presets.toml` when available, with bundled defaults as a fallback. Keep the AppImage beside the CLI so it can find `GoExport` through the standard AppImage launch path.

The capture backend is X11. GoExport attempts to start an Xvfb display for its browser and recording session; if that fails it falls back to the current `DISPLAY`. Xvfb is a system requirement: install it with your distribution's package manager. Install the shared libraries reported by `doctor` and make sure X11 or Xvfb is available. A Wayland-only session is not a supported recording path. Core host components such as libc and Chromium's required system libraries remain system-provided.

### macOS

There is no macOS release, and macOS is not currently supported. Running from source on macOS is experimental: CaptureKit does not support macOS, so record with `--capture-backend obs` ([Recording Guide](Recording‐Guide#optional-obs-backend)). Grant screen-recording permission in **System Settings → Privacy & Security → Screen Recording** to the application that runs GoExport, then restart it. Contributions to macOS support are welcome.
