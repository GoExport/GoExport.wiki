# Frame-by-Frame Export

`export` is GoExport's alpha frame-by-frame pipeline. Unlike `record`, it does not rely on captured system audio. It renders browser screenshots into H.264 video, parses the movie XML, resolves local sound assets, builds an audio timeline, and muxes them together.

Use it only when you have the movie XML and the corresponding UGC/theme asset folders. For typical Wrapper Offline exports, use [Recording Guide](Recording‐Guide) instead.

## Requirements

- A running, compatible Wrapper server and player SWF.
- A movie ID.
- The movie XML file for that movie.
- An existing UGC asset directory.
- An existing theme-assets directory. This is the folder containing the assets under the theme ID `3a981f5cb2739137`, not merely its parent server folder.
- Working Chromium, Flash, ChromeDriver, and FFmpeg. Run `doctor` first. The `export` command verifies GoExport's managed defaults and can install or repair them after interactive approval, or non-interactively when global `-y` appears before `export`.

## Command

```sh
./GoExport export \
  -id MOVIE_ID \
  -xml /path/to/movie.xml \
  -ugc /path/to/ugc \
  -as /path/to/3a981f5cb2739137 \
  -f mp4
```

`-ugc` and `-as` are enforced by the command parser. `-xml` is validated as an existing file and is required by the actual export workflow, even though it is not marked as required in the command's generated help.

## How it works

1. Chromium opens the configured server and enables the configured Pepper Flash plugin.
2. GoExport injects the player template at the requested resolution.
3. Once the movie starts, the renderer captures browser screenshots as it advances through frames and pipes PNGs to FFmpeg.
4. The timeline builder reads the movie XML. The asset resolver locates each sound in UGC or theme assets.
5. FFmpeg creates the local audio mix and muxes it with the H.264 video.

The output is `final_output.<format>` in the **current working directory**. It uses fixed working names `output.mkv` and `audio.wav`, so do not start two frame-by-frame exports from the same directory at once.

## Limitations

- This pipeline is labelled alpha in the CLI and can differ from normal live playback.
- The supplied `--movie-xml` path is for local audio reconstruction; the HTML player itself is loaded by movie ID.
- The renderer, browser resolution guard, Flash player, local assets, and FFmpeg must all agree on the movie data and display size.
- Video commands currently encode H.264 video with YUV 4:2:0 and use AAC audio at muxing time.

Use `--verbose` before `export` for additional logs. For machine-readable progress, add `--json` before `export`; see [Automation and JSON Output](Automation‐and‐JSON‐Output).
