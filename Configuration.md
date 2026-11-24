# Configuration

`config.toml` is optional, user-editable configuration read from the GoExport application folder: the folder containing `GoExport`/`GoExport.exe` in a release, or the repository root in a source checkout. Omitted values retain built-in, platform-specific defaults. CLI options override these values for one command. Releases ship a `config.toml` in which every setting is commented out.

## Example

```toml
[video]
format = "mp4"
wide = true
width = 1280
height = 720
fps = 24

[wrapper]
url = "http://127.0.0.1:4343/"
api_url = "http://127.0.0.1:4343/"
swf_url = "http://127.0.0.1:4664/animation/414827163ad4eb60/player.swf"
store_path = "http://127.0.0.1:4664/store/3a981f5cb2739137/<store>"
client_theme_path = "http://127.0.0.1:4664/static/ad44370a650793d9/<client_theme>"

[browser]
# Paths may be absolute or relative to the GoExport folder.
chrome = "bin/ungoogled-chromium/chrome"
chromedriver = "bin/ungoogled-chromium/chromedriver"
ffmpeg = "bin/ffmpeg/bin/ffmpeg"
electron = false

[flash]
plugin_path = "bin/ungoogled-chromium/extensions/libpepflashplayer.so"
plugin_version = "32.0.0.371"

[replacements]
owner_id = "{user_id}"
asset_owner = "users/{user_id}"

[recording]
backend = "capturekit"

[capturekit]
audio = "process"
encoder = "auto"

[verification]
interactive = true
timeout = 300
automatic_timeout = 60

[protocol]
output_dir = "exports"

[obs]
host = "127.0.0.1"
port = 4455
profile = "GoExport"
scene_collection = "GoExport"
```

Use the correct path separators and executable/plugin names for your operating system. It is normally safer to leave `[browser]` and `[flash]` commented out so the bundled platform-specific defaults are used.

## Available settings

| Section | Keys | Rules |
| --- | --- | --- |
| `[video]` | `format`, `wide`, `width`, `height`, `fps` | Format is `mp4`, `mov`, or `mkv`. Width, height, and fps are positive integers. |
| `[wrapper]` | `url`, `api_url`, `swf_url`, `store_path`, `client_theme_path` | Non-empty strings. |
| `[browser]` | `chrome`, `chromedriver`, `ffmpeg`, `electron` | Paths are non-empty strings; relative paths resolve from the GoExport folder. `electron` is boolean. |
| `[flash]` | `plugin_path`, `plugin_version` | Non-empty string path/version. |
| `[replacements]` | aliases | Every alias name starts with a letter or `_` and then uses only letters, numbers, or `_`. Values are strings. |
| `[recording]` | `backend` | `capturekit` (default) or `obs`. CaptureKit supports Windows and Linux/X11. |
| `[capturekit]` | `audio` | `process` (Chromium only), `system`, or `none`. |
| `[capturekit]` | `encoder` | CaptureKit encoder name; `auto` validates hardware encoders before software fallback. |
| `[verification]` | `interactive`, `timeout`, `automatic_timeout` | `interactive` is boolean (default `true`; `false` fails instead of showing the browser). `timeout` (default `300`) and `automatic_timeout` (default `60`) are non-negative whole seconds; `0` waits indefinitely. See [Browser Verification](Browser‐Verification). |
| `[protocol]` | `output_dir` | Folder for recordings requested through `goexport://` links; default `exports`. Relative paths resolve from the GoExport folder. See [URL Protocol](URL‐Protocol). |
| `[obs]` | `host`, `port`, `profile`, `scene_collection` | WebSocket connection and persistent GoExport-owned resource names. `port` is 1–65535. Put the password in `GOEXPORT_OBS_PASSWORD`; it is not read from TOML. |

An invalid TOML document, wrong value type, unsupported video format, unsupported recording backend or audio mode, or invalid replacement name stops GoExport at startup with a configuration error. `backend = "pyscap"` is rejected with a migration message because PyScap was replaced by CaptureKit. `doctor` is a quick way to check the effective runtime paths after editing.

## Placeholder replacements

Store and client-theme paths often contain values that depend on the current user or movie. GoExport resolves `{name}` placeholders in player settings and extra Flashvars.

Two runtime fields are available during video commands:

- `{user_id}` from `-uid` / `--user-id`
- `{movie_id}` from `-id` / `--movie-id`

The built-in alias is:

```toml
[replacements]
owner_id = "{user_id}"
```

Use it in a path:

```toml
[wrapper]
store_path = "https://example.invalid/store/<store>?owner={owner_id}"
```

For a one-off override, keep the config unchanged and pass `--replacement`:

```sh
./GoExport record -id MOVIE_ID -uid 1042 \
  --replacement owner_id={user_id} \
  -store 'https://example.invalid/store/<store>?owner={owner_id}'
```

Replacement aliases can refer to other aliases, but circular references are rejected. An unresolved placeholder is also an error, which prevents a malformed server URL from silently being used.

## Precedence

1. Built-in platform defaults
2. Values present in `config.toml`
3. CLI options for the current command

Recordings started from `goexport://` links use the same defaults, with any values the link supplies taking the place of CLI options.

The GUI passes explicit values from its fields and selected preset to the CLI. For that reason, edit `presets.toml` for a reusable GUI server preset and use `config.toml` for reusable CLI defaults.
