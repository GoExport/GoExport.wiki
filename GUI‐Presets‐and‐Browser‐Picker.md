# GUI Presets and Browser Picker

`presets.toml`, located beside GoExport-GUI, contains reusable server settings for the GUI. Selecting a preset fills the advanced controls. Manual changes remain in the fields until another preset is selected.

## Included presets

| Preset | Intended endpoint |
| --- | --- |
| `Wrapper Offline 2.1+` | `http://127.0.0.1:4343/`, redirect-style movie pages |
| `Wrapper Offline 2.0 and earlier` | `http://127.0.0.1:4343/`, `/player?movieId=...` pages |
| `FlashThemes` | `https://flashthemes.net/` and its Lightspeed player/assets |

The preset file is editable. It is not overwritten by the GUI.

## Create a preset

Add a TOML table under `preset`:

```toml
[preset."My Wrapper"]
resolution = "1280x720"
format = "mp4"
url = "http://127.0.0.1:4343/"
api_url = "http://127.0.0.1:4343/"
swf_url = "http://127.0.0.1:4664/animation/414827163ad4eb60/player.swf"
store_path = "http://127.0.0.1:4664/store/3a981f5cb2739137/<store>"
client_theme_path = "http://127.0.0.1:4664/static/ad44370a650793d9/<client_theme>"
no_outro = false
```

Supported values map to the GUI/CLI recorder fields:

| Key | Meaning |
| --- | --- |
| `resolution` | `WIDTHxHEIGHT`, for example `1280x720`. |
| `format` | `mp4`, `mov`, or `mkv`. |
| `url`, `api_url`, `swf_url` | Wrapper page, API, and player SWF URLs. |
| `store_path`, `client_theme_path` | Paths passed to the player. These may use placeholders. |
| `no_outro`, `no_wide`, `electron`, `no_flash_timeout`, `verbose` | Boolean options matching the Advanced controls. |
| `use_outro` | Custom outro path. |
| `additional_flashvars` | Flashvar string, for example `customMode=true`. |

## Per-preset replacements

Use nested `replacements` to make placeholders work without typing them on every export:

```toml
[preset.FlashThemes]
store_path = "https://example.invalid/store/<store>?v={user_id}"

[preset.FlashThemes.replacements]
owner_id = "{user_id}"
```

Values are passed as repeated `--replacement name=value` CLI options. `{user_id}` and `{movie_id}` are available at export time. See [Configuration](Configuration) for placeholder behavior and validation.

## Add a browser picker

The picker uses regular expressions to recognize URLs and extract the ID from a named capture group called `id`.

```toml
[preset."My Wrapper".browser_picker]
start_url = "http://127.0.0.1:4343/"
video_url_regex = '^http://127\.0\.0\.1:4343/player\?movieId=(?P<id>[A-Za-z0-9_-]+)(?:[&#].*)?$'
user_url_regex = '^http://127\.0\.0\.1:4343/user/(?P<id>[0-9]+)/?(?:[?#].*)?$'
```

`video_url_regex` and `user_url_regex` are independently optional, but at least one is required when `browser_picker` exists. `start_url` is where the embedded browser opens. Regexes must compile and include `(?P<id>...)`; invalid rules are reported when the GUI starts.

Keep a regex narrow enough that it only accepts the correct kind of page. The GUI does not scrape an ID from arbitrary page text; it accepts only a URL matching the selected preset's rule.

## Test safely

1. Close GoExport-GUI.
2. Edit and save `presets.toml`.
3. Start the GUI again.
4. Select the new preset and verify the advanced values before recording.
5. If the Browse button is enabled, navigate to a known matching URL and confirm the displayed ID.

If TOML fails to load, restore the last known-good syntax first. One malformed preset can prevent the GUI from loading all presets.
