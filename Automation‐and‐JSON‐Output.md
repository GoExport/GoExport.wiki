# Automation and JSON Output

Place `--json` before a GoExport command to reserve stdout for newline-delimited JSON. Human-readable logs and debug output are written to stderr instead.

```sh
./GoExport --json -y record -id MOVIE_ID -out exports/movie --no-outro
./GoExport --json -y export -id MOVIE_ID -xml movie.xml -ugc ugc -as theme-assets
./GoExport --json doctor
```

This is the interface used by GoExport-GUI. It is also suitable for scripts and other launchers. The GUI always supplies both `--json` and `-y` so a missing managed runtime can be repaired without an interactive prompt.

For unattended `record` and `export` operations, use `--json -y` together. If a required managed component is missing or broken and `-y` is absent, GoExport emits one JSON `error` event and exits nonzero instead of reading from stdin. Installer progress and diagnostics do not print arbitrary text to stdout; stdout remains JSON Lines only.

`doctor` does not need `-y` because it diagnoses the environment without installing or repairing anything.

## Events

Each line is one compact JSON object.

| Event | Fields | Meaning |
| --- | --- | --- |
| `progress` | `progress`, `stage` | Progress from 0 through 99, with stages such as `preparing`, `recording`, `rendering`, `audio`, `muxing`, `outro`, and `finalizing`. Updates are rate-limited to meaningful percentage changes. |
| `complete` | `progress`, `output` | Successful command completion. `progress` is exactly `100`. |
| `error` | `message`, `code` | A command error or cancellation. |
| `result` | command-specific fields | Emitted by `doctor` after checks; includes `command`, `ok`, and `checks`. |

Example:

```json
{"event":"progress","progress":5.0,"stage":"recording"}
{"event":"progress","progress":85.0,"stage":"muxing"}
{"event":"complete","progress":100,"output":"exports/movie.mp4"}
```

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

Always read stderr as well as stdout. It contains the logs that explain browser, capture, and FFmpeg failures. Do not assume `progress: 100` until a `complete` event arrives: `100` is intentionally reserved for success.

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Success |
| `1` | Command failure or failed doctor check |
| `130` | Cancelled with Ctrl+C |

In JSON mode, uncaught failures use an `error` event with the same code. A script should still use the process exit status as its final success/failure signal.
