# GoExport Wiki

GoExport exports GoAnimate and Wrapper Offline movies using a Flash-enabled Chromium 87 runtime. It is intended for projects that still need a PPAPI Flash player, rather than modern web-video sites.

There are two export pipelines:

| Pipeline | Use it when | Status |
| --- | --- | --- |
| **Record** | You want the movie exactly as it plays, including its normal audio and timing. | Recommended |
| **Frame-by-frame export** | You have movie XML plus local UGC/theme assets and need locally rebuilt audio. | Alpha |

Most people should use **Record** through the included GoExport GUI. The GUI is a launcher for the CLI's `record` command; it does not include its own browser, Flash player, capture backend, encoder, or runtime dependency installer. It launches the CLI with automatic approval so the CLI can selectively repair missing GoExport-managed components.

## Start here

1. Download the archive for your operating system from [Releases](https://github.com/GoExport/GoExport/releases).
2. Extract the entire archive. Do not move only `GoExport` or `GoExport.exe`.
3. Start Wrapper Offline or the compatible server you plan to use.
4. Run `GoExport doctor` from the extracted folder.
5. Open `GoExport-GUI` and choose a preset, enter a movie ID, and select **Export Video**.
6. Optional: register `goexport://` links so web pages and other applications can start an export ([URL Protocol](URL‐Protocol)).

The bundled releases include the CLI, GUI, editable `config.toml` and `presets.toml`, Chromium, ChromeDriver, Flash, FFmpeg, resources, and license files. The browser and player are deliberately old because PPAPI Flash support was removed from newer Chromium releases. The CLI verifies those managed runtime files before recording or exporting and can repair missing or incomplete components without redownloading healthy ones.

## Documentation

- [Installation and Setup](Installation‐and‐Setup)
- [Recording Guide](Recording‐Guide)
- [GUI Guide](GUI‐Guide)
- [CLI Reference](CLI‐Reference)
- [Configuration](Configuration)
- [GUI Presets and Browser Picker](GUI‐Presets‐and‐Browser‐Picker)
- [Frame-by-Frame Export](Frame‐by‐Frame‐Export)
- [Browser Verification](Browser‐Verification)
- [URL Protocol](URL‐Protocol)
- [Automation and JSON Output](Automation‐and‐JSON‐Output)
- [Troubleshooting](Troubleshooting)
- [Development and Releases](Development‐and‐Releases)

## Important expectations

- Releases are published for Windows x64 and Linux x64. macOS has no release build and is not currently supported; running from source on macOS is experimental and needs the OBS backend and screen-recording permission.
- CaptureKit is the default recorder on Windows and Linux. Linux uses GoExport's private Xvfb/X11 display; Wayland-only capture is unsupported.
- By default `record` captures only the audio of GoExport's own Chromium. System audio or no audio can be selected instead. A silent recording can be caused by the host audio stack or capture backend, not necessarily by the movie itself.
- Cloudflare and Anubis challenges are completed in GoExport's own browser, with your help when needed ([Browser Verification](Browser‐Verification)).
- This project is for exporting content you are permitted to access and render.
