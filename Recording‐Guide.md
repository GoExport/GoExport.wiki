# Recording Guide

`record` is GoExport's recommended WYSIWYG workflow. It opens the configured server in a temporary Flash-enabled Chromium window, injects the player page, records playback and audio, then uses FFmpeg to create the requested container. By default CaptureKit records only that Chromium's audio; `--capturekit-audio system` records everything on the default output device and `none` records silent video.

By default, it records at 1280×720 and 24 fps, writes an MP4, and appends `resources/outro.mp4`.

## Optional OBS backend

CaptureKit records the owned Chromium window and its process audio by default on Windows and Linux/X11. OBS Studio is the supported alternative on macOS and remains available on Windows and Linux/X11.
Start OBS, enable its WebSocket server, grant any operating-system capture
permission, and provide the password through `GOEXPORT_OBS_PASSWORD`:

```sh
GOEXPORT_OBS_PASSWORD='your-password' ./GoExport record \
  -id MOVIE_ID --capture-backend obs -out my_video --no-outro
```

The backend captures the uniquely titled GoExport Chromium window. It uses
macOS Screen Capture with window audio, Windows Window Capture with application
audio, or Xcomposite Window Capture plus PulseAudio output capture on Linux.
Linux requires OBS and GoExport to share the same X11 `DISPLAY`; Wayland is not
currently supported because portal selection is interactive. The backend
creates a persistent GoExport-owned profile and scene collection and restores
the user's previous selections during normal cleanup. These resources are
intentionally never automatically deleted. OBS is optional and is not bundled
or launched by GoExport. Add `--obs-force-profile` only when you want GoExport
to take over an existing profile and scene collection that are not marked as
GoExport's. OBS writes its temporary MKV beside the requested output, and
GoExport removes it after successful post-processing.

## Basic command

Start the target server first, then run one of these from the GoExport folder:

Before recording begins, GoExport verifies the managed browser, driver, Flash plugin, and FFmpeg files. If repair is required, approve the interactive prompt or place `-y` before `record`. The GUI supplies `-y` automatically.

```sh
# Release on Windows
.\GoExport.exe record -id MOVIE_ID -out my_video --no-outro

# Release on Linux/macOS
./GoExport record -id MOVIE_ID -out my_video --no-outro

# Source checkout
python main.py record -id MOVIE_ID -out my_video --no-outro
```

The output extension is added if it is absent. For example, `-out exports/demo` with the default format produces `exports/demo.mp4`. Parent directories are created when necessary.

## What happens during a recording

1. GoExport starts Chromium with the configured Pepper Flash plugin (on Linux, inside its private Xvfb display).
2. It opens the configured server URL, completes any Cloudflare or Anubis verification ([Browser Verification](Browser‐Verification)), enables Flash for that site, injects the movie player, and waits until the player is ready.
3. It binds the capture backend to its uniquely titled Chromium window.
4. It starts recording paused and resumes immediately before `player.play()`.
5. It stops at the page's playback-stop marker, muxes the captured video and audio, and optionally appends the outro.

Temporary files are stored beside the requested output as `<name>.video.mkv` and `<name>.audio.wav`. They are removed after success. If a recording fails after capture begins, GoExport keeps available temporary files so they can help diagnose the failure.

## Common examples

Use a 1920×1080 MP4 without an outro:

```sh
./GoExport record -id MOVIE_ID -r 1920x1080 -f mp4 -out exports/movie --no-outro
```

Keep the outro but use a custom one:

```sh
./GoExport record -id MOVIE_ID -out exports/movie --use-outro /path/to/outro.mp4
```

The custom outro must contain both video and audio. It is scaled/padded to the selected output size and re-encoded during concatenation.

Use a different Wrapper endpoint:

```sh
./GoExport record -id MOVIE_ID \
  -u http://127.0.0.1:4343/ \
  -api http://127.0.0.1:4343/ \
  -swf http://127.0.0.1:4664/animation/414827163ad4eb60/player.swf \
  -store 'http://127.0.0.1:4664/store/3a981f5cb2739137/<store>' \
  -theme 'http://127.0.0.1:4664/static/ad44370a650793d9/<client_theme>'
```

Add or override Flashvars:

```sh
./GoExport record -id MOVIE_ID --additional-flashvars 'customMode=true&movieId=override'
```

Flashvars use `NAME=VALUE&NAME=VALUE` syntax. If a name appears more than once, the last value wins.

## Recording limits

- The capture size must be at least the requested output size. GoExport crops to the requested size; it does not upscale a smaller capture.
- CaptureKit owns frame pacing and audio/video synchronization. Backend latency can still affect difficult host configurations, and exact alignment between the stop marker and the last frame is not guaranteed.
- Windows and Linux capture the owned Chromium window, cropped to its physical-pixel viewport. On Linux, GoExport's private Xvfb display is used and, only when XComposite window capture is unavailable, that display's region is captured instead.
- CaptureKit does not support Wayland-only sessions or macOS. Use the OBS backend on macOS.
- Recording without captured audio muxes a silent audio track into the requested container.

## Start a recording from a link

After registering the URL protocol, a link such as `goexport://record?movie_id=MOVIE_ID` starts this same command after you confirm it in a terminal. See [URL Protocol](URL‐Protocol).

For options not shown here, use [CLI Reference](CLI‐Reference#record). For GUI use, see [GUI Guide](GUI‐Guide).
