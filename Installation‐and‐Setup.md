# Installation and Setup

## Use a release archive

Download the archive for Windows, Linux x64, or Intel macOS x64 from the [GoExport releases page](https://github.com/GoExport/GoExport/releases), then extract it to a normal writable folder.

Keep these items together:

```text
GoExport/
├── GoExport or GoExport.exe
├── GoExport-GUI or GoExport-GUI.exe
├── bin/
├── resources/
├── config.toml
└── presets.toml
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
6. Select **Export** and leave the application open until it finishes.

The GUI invokes `GoExport --json record ...`, so its progress bar reflects the same recording, muxing, outro, and finalization stages as the CLI.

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

The dependency script downloads a PPAPI-capable Chromium 87 build, a matching ChromeDriver where needed, FFmpeg, and the platform Flash plugin into `bin/`. It replaces the Chromium and FFmpeg directories, so do not store unrelated files there.

To run the GUI from its submodule checkout:

```sh
cd gui
python -m pip install -r requirements.txt
python gui_main.py
```

The GUI source checkout still needs a built or released GoExport executable in one of the locations it searches. See [GUI Guide](GUI-Guide) for the exact locations and an environment-variable override.

## Operating-system notes

### Windows

Run `GoExport.exe doctor` before first use. GoExport asks Windows to use physical pixels for capture, which avoids common DPI-scaling size mismatches. If an export still reports that the capture is smaller than the requested output, use a lower output resolution or move Chromium to a display with enough physical pixels.

### Linux

The capture backend is X11. GoExport attempts to start an Xvfb display for its browser and recording session; if that fails it falls back to the current `DISPLAY`. Install the shared libraries reported by `doctor` and make sure X11 or Xvfb is available. A Wayland-only session is not a supported recording path.

### macOS

Grant the executable screen-recording permission in **System Settings → Privacy & Security → Screen Recording**, then restart GoExport. The released macOS archive is Intel x64. Capture behavior can vary by macOS version and is still experimental; see [Troubleshooting](Troubleshooting) if window capture fails.
