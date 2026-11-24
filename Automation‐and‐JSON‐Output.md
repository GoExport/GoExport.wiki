# Automation and JSON Output

Place `--json` before a GoExport command to reserve stdout for newline-delimited JSON (JSON Lines). Human-readable logs and debug output are written to stderr instead.

```sh
./GoExport --json -y record -id MOVIE_ID -out exports/movie --no-outro
./GoExport --json -y export -id MOVIE_ID -xml movie.xml -ugc ugc -as theme-assets
./GoExport --json doctor
./GoExport --json status
./GoExport --json -y install protocol
```

This is the interface GoExport-GUI uses, and it suits scripts and other launchers. In JSON mode GoExport never prompts. Anything that needs approval (installing managed runtime dependencies, `install`, `uninstall`, `handle-url`) fails with an `error` event unless `-y` is given. The GUI always passes `--json -y`, after asking you itself where a change needs confirmation.

`doctor` and `status` never change anything and do not need `-y`.

## Events

Each line is one compact JSON object with an `event` field.

| Event | Fields | Meaning |
| --- | --- | --- |
| `progress` | `progress`, `stage` | Progress from 0 to 99. Stages include `preparing`, `recording`, `rendering`, `audio`, `muxing`, `outro`, and `finalizing`. Updates are rate-limited to whole-percentage changes. |
| `complete` | `progress`, `output` | A video command succeeded. `progress` is exactly `100`. |
| `error` | `message`, `code` | The command failed or was cancelled; `code` matches the exit code. |
| `result` | `command` plus command-specific fields | The structured result of `doctor`, `status`, `install`, or `uninstall`. |
| `verification_required`, `verification_complete`, `verification_failed` | see below | Browser verification during `record`/`export`. |

Example:

```json
{"event":"progress","progress":5.0,"stage":"recording"}
{"event":"progress","progress":85.0,"stage":"muxing"}
{"event":"complete","progress":100,"output":"exports/movie.mp4"}
```

Never treat `progress: 100` as success before a `complete` event arrives: `100` is reserved for completion.

### `doctor` result

```json
{"event":"result","command":"doctor","ok":false,"checks":[{"name":"FFmpeg","status":"error","detail":"Missing: ..."}]}
```

`status` is `ok`, `warning`, or `error`. `ok` is false when any check is an error.

### Component results

`status` reports every requested component:

```json
{"event":"result","command":"status","components":[{"id":"protocol","name":"GoExport URL Protocol","state":"installed","label":"Installed","valid":true,"system":"Windows","scope":"Current user (HKCU)","detail":"goexport:// links open this copy of GoExport.","owned":true,"current":true,"location":"HKEY_CURRENT_USER\\Software\\Classes\\goexport","launcher":["C:\\Tools\\GoExport\\GoExport.exe"],"registered_launcher":["C:\\Tools\\GoExport\\GoExport.exe"],"problems":[],"notes":[],"actions":["repair","uninstall"]}]}
```

`install` and `uninstall` report what they did and the resulting status:

```json
{"event":"result","command":"install","component":"protocol","action":"installed","message":"The GoExport URL protocol was installed.","status":{"id":"protocol","state":"installed","...":"..."}}
```

| Field | Values |
| --- | --- |
| `state` | `installed`, `not_installed`, `stale`, `error`, `unsupported` |
| `label` | Display text: `Installed`, `Not installed`, `Stale registration`, `Registration error`, `Unsupported` |
| `valid` | `true` only for `installed` |
| `owned` | `true` when the registration was created by GoExport |
| `current` | `true` when the registration opens the GoExport copy that answered |
| `launcher` | Command of the GoExport copy that answered |
| `registered_launcher` | Command the registration currently opens (GoExport-owned registrations only) |
| `problems`, `notes` | Human-readable lists; problems make a registration invalid |
| `actions` | Operations that may be offered: `install`, `repair` (`install --reinstall`), `uninstall` |
| `action` (install/uninstall) | `installed`, `repaired`, `removed`, or `unchanged` |

### Browser verification events

```json
{"event":"verification_required","reason":"cloudflare","provider":"cloudflare","interaction":"manual","message":"...","presentation":"window","timeout":300}
```

- `provider` is `cloudflare` or `anubis`; `reason` repeats it for older consumers.
- `interaction` is `automatic` while the browser completes an Anubis check by itself (`presentation` is then `null`) and `manual` when the user must act.
- For manual verification, `presentation` is `window` when the Chromium window is shown and `vnc` when the Linux verification viewer is shown. An automatic check that needs help is followed by a second, `manual` event.
- `timeout` is the configured verification timeout in seconds, or `null` when GoExport waits indefinitely.

Verification ends with `{"event":"verification_complete","provider":"anubis"}` or with `{"event":"verification_failed","message":"...","reason":"timeout","provider":"anubis"}` followed by the command's `error` event. Failure reasons include `timeout`, `cancelled`, `unsupported`, `blocked`, `repeated` and `failed`. Events never contain VNC ports or credentials. See [Browser Verification](Browser‐Verification).

While verification is pending, a controlling process may cancel cleanly by writing this line to GoExport's stdin:

```json
{"command": "cancel"}
```

The command then exits with code `130`.

## Consume from Python

```python
import json
import subprocess

process = subprocess.Popen(
    ["./GoExport", "--json", "-y", "record", "-id", "MOVIE_ID", "--no-outro"],
    stdout=subprocess.PIPE,
    stderr=subprocess.PIPE,
    text=True,
)

for line in process.stdout:
    event = json.loads(line)
    if event["event"] == "progress":
        print(f"{event['stage']}: {event['progress']}%")
    elif event["event"] == "complete":
        print("Created", event["output"])
    elif event["event"] == "error":
        print("GoExport failed:", event["message"])

exit_code = process.wait()
diagnostics = process.stderr.read()
```

Always read stderr as well as stdout; it contains the logs that explain browser, capture, and FFmpeg failures. For long runs, read stderr concurrently (for example on a thread) so a full pipe cannot block GoExport.

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Success |
| `1` | Command failure, failed `doctor` check, or missing approval |
| `2` | Invalid command-line arguments; reported on stderr by the argument parser, with no JSON event |
| `130` | Cancelled with Ctrl+C, termination by the GUI, or a stdin `cancel` command |

Use the process exit status as the final success signal.
