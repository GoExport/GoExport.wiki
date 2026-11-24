# OBS Recording Backend Implementation Plan

> **Historical design document.** The OBS backend described here has been implemented, and PyScap has since been replaced by CaptureKit as the default recorder. References below to PyScap and to the code layout are out of date. For current behaviour see the [Recording Guide](Recording‐Guide#optional-obs-backend) and [CLI Reference](CLI‐Reference#record).

Status (original): design only; no application code is implemented by this document.

## 1. Purpose and motivation

Add OBS Studio as an optional recording backend for the existing `record`
command. The main purpose is to provide a reliable macOS alternative when
native PyScap/ScreenCaptureKit capture is unsuitable. OBS is an external,
user-installed application controlled through obs-websocket v5; it is not
bundled with GoExport.

PyScap remains supported and remains the default. Existing installations and
configuration files that do not mention OBS must behave exactly as they do
today. The frame-by-frame `export` command is out of scope.

## 2. Current GoExport recording architecture

The current implementation is deliberately linear:

```text
commands/record.py
    -> RecordingService.run()
       -> prepare BrowserService and Chromium
       -> configure/check PyScap
       -> finish browser/Flash setup
       -> RecordingService._record_playback()
          -> pause and await the player
          -> resolve the native capture target
          -> start PyScap before player.play()
          -> drain timestamped frames until the stop marker
       -> encode raw video/audio while draining
       -> FFmpegMuxer.mux()
       -> optionally append the outro
       -> close browser and remove successful intermediates
```

Concrete invariants that implementation must preserve:

- `goexport/services/recorder.py::RecordingService` owns browser/player
  sequencing, the watcher thread, progress, finalization, and cleanup.
- `goexport/services/browser.py::BrowserService` owns Chromium, Flash setup,
  display sizing, fullscreen behavior, and browser cleanup. It must not learn
  the OBS protocol.
- `goexport/services/capture.py` contains PyScap construction and timestamp/CFR
  logic. PyScap timestamps remain integer nanoseconds and are never compared
  with Python clocks.
- PyScap starts before `player.play()`. Frames dequeued before `play()` returns
  are discarded, and audio is padded/trimmed against the video origin.
- `goexport/services/ffmpeg.py::FFmpegMuxer` deletes inputs only after a
  successful mux. Recording intermediates live beside the selected output and
  remain after failure.
- The requested resolution is validated by `BrowserService`; recording defaults
  to 1280x720 at the configured `config.FPS` (currently 24).
- `Reporter` owns machine-readable output. With `--json`, stdout must contain
  JSON Lines only.

The abstraction should be introduced at the capture-engine boundary, not by
duplicating this orchestration.

## 3. Goals

- Select `pyscap` or `obs` for `record`, with `pyscap` as the default.
- Reuse the existing Chromium/Flash start and stop markers.
- Make GoExport's requested width, height, and FPS authoritative in OBS.
- Capture the unique `GoExport Recorder <uuid>` Chromium window and its movie
  audio without recording a microphone.
- Isolate OBS protocol and resource-management details.
- Persist and safely reuse GoExport-owned OBS resources.
- Obtain the exact recorded path from OBS and preserve useful failure artifacts.
- Restore the user's prior profile and scene collection on ordinary errors and
  interruption.
- Keep ordinary unit tests independent of a real OBS installation.

## 4. Non-goals

- Replacing PyScap or changing its timestamp/alignment behavior.
- Changing `export`, Flash playback, or BrowserService ownership.
- Bundling, launching, installing, or GUI-automating OBS.
- Capturing a monitor when deterministic window capture is available.
- Managing streams, stream keys, hotkeys, plugins, microphones, or user-owned
  profiles/scenes/sources.
- Guaranteeing restoration after SIGKILL, power loss, machine shutdown, or an
  OBS crash.
- Redesigning the GUI in the first implementation.

## 5. OBS integration constraints and verified API surface

Use obs-websocket v5, built into current OBS Studio releases, through
`obsws-python`. Version 1.8.0 is known to run on Python 3.13 and wraps all
requests needed here. At connection time call `GetVersion` and verify the
negotiated RPC version and `availableRequests`; fail with an actionable message
if any required request is absent.

The published protocol provides:

- `GetProfileList`, `CreateProfile`, and `SetCurrentProfile`;
- `GetSceneCollectionList`, `CreateSceneCollection`, and
  `SetCurrentSceneCollection`;
- `GetVideoSettings` and `SetVideoSettings`;
- `GetRecordDirectory` and `SetRecordDirectory`;
- input, scene, scene-item, and transform requests;
- `GetRecordStatus`, `StartRecord`, and `StopRecord`; and
- the exact saved `outputPath` in the `StopRecord` response.

References:

- [obs-websocket v5 protocol](https://github.com/obsproject/obs-websocket/blob/master/docs/generated/protocol.md)
- [obsws-python](https://github.com/aatikturk/obsws-python)
- [OBS macOS Screen Capture source](https://obsproject.com/kb/macos-screen-capture-source)
- [OBS macOS desktop audio guide](https://obsproject.com/kb/macos-desktop-audio-capture-guide)

Important limitation: obs-websocket transports input setting dictionaries but
does not define the platform plugins' setting keys or stability. Input kind
names and settings must be detected and validated on each supported platform;
they must not be treated as a portable part of the WebSocket protocol.

## 6. Proposed architecture

Add the smallest explicit backend package:

```text
goexport/services/recording_backends/
    __init__.py       # factory and supported backend names
    base.py           # CaptureResult and a small Protocol/ABC
    pyscap.py         # code moved from RecordingService, behavior unchanged
    obs.py            # OBS lifecycle; the only obsws_python import site
```

```text
                         +---------------------+
RecordingService ------> | RecordingBackend    |
(browser/player/FFmpeg)   +----------+----------+
                                    |
                         +----------+----------+
                         |                     |
                  PyScapBackend           OBSBackend
                  raw video/audio         one OBS media file
```

`RecordingService` selects one backend once through the factory. It contains no
OBS request calls and only one selection branch. `BrowserService` continues to
own browser behavior. `FFmpegMuxer` continues to own media conversion and
finalization.

Do not add a coordinator layer. The existing `RecordingService.run()` remains
the coordinator.

## 7. Backend interface and shared playback lifecycle

Use a narrow interface shaped by current sequencing, approximately:

```python
@dataclass(frozen=True)
class CaptureResult:
    video: Path
    audio: Path | None
    audio_is_muxed: bool = False
    owned_paths: tuple[Path, ...] = ()

class RecordingBackend(Protocol):
    def prepare(self, target: CaptureTarget, artifacts: CaptureArtifacts) -> None: ...
    def start(self) -> None: ...
    def capture_until_stopped(
        self,
        started: threading.Event,
        stopped: threading.Event,
        total_duration_ns: int,
        progress: Callable[[int], None],
    ) -> CaptureResult: ...
    def stop(self) -> CaptureResult | None: ...
    def close(self) -> None: ...
```

Exact return placement can be adjusted during implementation, but retain these
semantics:

- `prepare` may connect/configure and must not start recording.
- `start` starts capture before `player.play()`.
- `capture_until_stopped` handles backend-specific waiting: PyScap drains its
  blocking frame stream; OBS polls `GetRecordStatus`/connection health while
  waiting for the shared stop event.
- `stop` is idempotent and returns the final result when the engine only learns
  its path at stop time.
- `close` is idempotent and performs restoration/disconnection. It must be safe
  from `finally` even after partial `prepare`.

Introduce a backend-neutral `CaptureTarget` in `base.py`, carrying at least the
unique title, requested size, platform, and any PyScap-only native target/crop
data. `RecordingService` may obtain the PyScap fields using existing
`BrowserService` methods, but OBS receives only browser facts and does its own
OBS source lookup/configuration. Do not pass Selenium into `OBSBackend` or let it
call player scripts.

Refactor `_record_playback()` without changing its ordering:

```text
pause -> await_started -> prepare backend -> backend.start
      -> compute total frames/duration -> start watcher
      -> player.play -> set started
      -> backend.capture_until_stopped
      -> join/check watcher -> backend.stop
```

Both `RecordingService._record_playback()` and `run()` need `try/finally`
cleanup, because setup can fail before playback begins. Preserve the original
exception when stop/restoration also fails; log secondary cleanup failures with
tracebacks.

## 8. Persistent OBS profile strategy

Define resource names once in `recording_backends/obs.py`, initially:

```text
GOEXPORT_PROFILE = "GoExport"
GOEXPORT_SCENE_COLLECTION = "GoExport"
GOEXPORT_SCENE = "GoExport Recording"
GOEXPORT_VIDEO_INPUT = "GoExport Chromium Capture"
```

On prepare:

1. Read and store the current profile name.
2. If `GoExport` exists, switch to it; otherwise call `CreateProfile`, which
   creates and selects it.
3. Configure only the selected GoExport profile.
4. Store ownership metadata in the profile persistent-data realm if useful for
   schema/version migrations.

**The GoExport OBS profile is persistent and intentionally not removed after
recording.** OBS profile deletion may show an interactive confirmation prompt,
which is incompatible with unattended operation. There must be no production
call to `RemoveProfile` and a unit test must enforce this.

If a user already owns an unrelated profile named exactly `GoExport`, do not
blindly adopt it. Check an ownership marker in obs-websocket profile persistent
data. If the marker is missing, fail and ask the user to rename that profile or
configure a different GoExport profile name. A newly created profile receives
the marker immediately. Never overwrite an unmarked collision.

At close, restore the original profile if it differs and is still present.
After an abnormal previous termination, the next run may find OBS still on the
owned profile. That is safe: reuse it, then restore to a separately recorded
current profile only if one existed at the start of this run. The CLI should
also warn when it begins on the GoExport profile so the user understands why no
different profile can be inferred for recovery.

## 9. Scene collection, scene, and source ownership

Use a dedicated persistent `GoExport` scene collection. Profiles and scene
collections are independent OBS resources, so remember both original names
before switching either one. The dedicated collection prevents every source
mutation from touching the user's normal scenes.

The scene collection, scene, and source should persist. On each run:

- create missing owned resources;
- verify existing resources have the expected type/name and ownership marker;
- update the capture input settings and transform for this run;
- remove/recreate only a conflicting resource proven to be GoExport-owned;
- never enumerate and delete arbitrary inputs, scenes, or collections; and
- never delete the persistent profile or scene collection during cleanup.

Because obs-websocket persistent data is global/profile-scoped rather than
attached to a scene item, keep a versioned ownership manifest under a
namespaced slot such as `goexport.recording_backend.v1`. A name collision not
listed in the manifest is user-owned and must cause a clear error.

Disable global audio devices in the **GoExport profile only** (for example the
OBS `Audio` profile parameters for desktop/mic/aux devices), then use explicit
owned source audio. This prevents microphone capture and duplicated desktop
audio. Do not inspect or modify equivalent settings in the user's profile.

Restore scene collection first and profile second in the reverse order of
acquisition, unless live testing demonstrates OBS requires the opposite. Record
both names before any switch and test the chosen order against real OBS.

## 10. Browser and Chromium window targeting

Keep `RecordingService._capture_window_title` and the template replacement
unchanged. It provides a per-run exact title, so stale Chromium windows cannot
match.

The OBS backend should use `GetInputKindList(unversioned=True)` and select the
platform kind through an explicit platform table that is validated at runtime:

| Platform | Preferred source | Initial targeting plan |
| --- | --- | --- |
| macOS 13+ | macOS Screen Capture (`screen_capture`; exact kind/version to validate) | Window-capture mode; select the property item whose display label/title exactly matches the unique title, then submit its opaque value/window ID. Enable hidden/fullscreen windows if required. |
| Windows | Window Capture (`window_capture`) | Use the exact title plus Chromium class/executable tuple and title-priority matching; cursor off, client area as validated. |
| Linux/X11 | Xcomposite Window Capture (`xcomposite_input`; validate) | Select the exact uniquely titled X11 Chromium window. |
| Linux/Wayland | PipeWire source, if deterministic noninteractive window selection is proven | Otherwise report unsupported; do not silently record the monitor. |

Use `GetInputPropertiesListPropertyItems` where available to translate the
human-visible unique title into the source plugin's opaque setting value. Do
not guess a macOS CGWindowID from Selenium or reuse PyScap's native target.
Property-list enumeration itself has had plugin-specific defects, so pin a
tested OBS version range and treat enumeration failures as an actionable
compatibility error rather than falling back to display capture.

macOS fullscreen is the highest-risk area. `BrowserService` currently binds a
PyScap window ID before fullscreen because native title/identity can change.
For OBS, first attempt post-fullscreen enumeration by the final unique title.
The integration test must determine whether OBS exposes the same window and
whether `show_hidden_windows` is needed. If not reliable, add an OBS-specific
pre-fullscreen target-resolution hook to the neutral backend lifecycle; do not
put OBS logic in `BrowserService` and do not assume the PyScap ID is accepted by
OBS.

After creating/updating the source, use scene-item transform bounds to fit the
source to the canvas. Avoid stretching an incorrectly selected source. Validate
source width/height or take a small source screenshot before recording when
that can be done reliably; a black/zero-sized source should fail before
playback.

## 11. Resolution and FPS handling

After switching to the owned profile and before starting recording, call
`SetVideoSettings` with:

- `baseWidth/baseHeight` equal to the selected GoExport resolution;
- `outputWidth/outputHeight` equal to the same values; and
- `fpsNumerator=config.FPS`, `fpsDenominator=1`.

Read back `GetVideoSettings` and compare all six values. A mismatch is fatal.
The selected GoExport preset/CLI size is authoritative; post-recording resize is
not the design.

Use a bounded scene-item transform (fit/center, with explicit crop only for
known browser chrome) so the capture source fills the exact canvas. Preserve
`BrowserService.validate_screen_resolution()` and `assert_full_resolution()`;
OBS output sizing does not excuse an undersized browser viewport.

Changing video settings may fail while any OBS output is active. Before
mutation, require `GetRecordStatus.outputActive == false`; also detect active
stream/replay/virtual-camera outputs if they prevent the operation. Do not stop
an output owned by the user. Fail and ask the user to stop it.

## 12. Audio strategy

On macOS 13+, prefer audio emitted by the same macOS Screen Capture source in
window/application mode. OBS documents that this ScreenCaptureKit source can
capture audio on macOS 13 and later. This scopes audio to Chromium and avoids
microphone capture. Determine via live testing whether window mode captures the
movie audio consistently; application mode is an acceptable audio-only
companion if it can target this Chromium process without broad desktop audio.

On macOS 12.3-12.6, the modern source has video but no audio. Fail by default
with a message explaining that macOS 13+ is required for automatic audio, or
allow an explicit future `allow_silent` policy. Do not silently switch to a
microphone. Third-party loopback devices require manual user setup and are not
part of the initial implementation.

On Windows, validate the Window Capture source's application-audio option on
the supported OBS version. On Linux, validate a PulseAudio/PipeWire application
source separately. Initial platform support may be macOS-only if deterministic
window plus audio capture is not proven elsewhere; unsupported platforms must
fail clearly rather than capture unrelated audio.

Before recording:

- ensure OBS global microphone/auxiliary inputs are disabled in the GoExport
  profile;
- enable exactly the owned capture/application-audio source on track 1;
- ensure monitoring is off to avoid feedback; and
- use OBS meters/status where available, but do not require non-silence before
  playback begins.

After recording, use FFprobe/FFmpeg to verify whether an audio stream exists.
If absent, pass the established “missing audio” state into finalization so it
creates silence, and emit a warning. Whether macOS OBS missing audio is fatal by
default should be settled during integration testing; the recommended initial
behavior is fatal because the purpose is a faithful WYSIWYG recording.

## 13. OBS output and intermediate handling

Use an output-adjacent, per-run directory such as:

```text
.<output-stem>.goexport-obs-<uuid>/
```

Resolve it to an absolute path, create it before OBS configuration, and call
`SetRecordDirectory` while the GoExport profile is selected. Configure an MKV
recording container in the owned profile because MKV tolerates interruption
better than MP4. Configure a deterministic filename prefix containing the run
UUID, but never infer the final file by scanning or timestamps.

`StopRecord`'s `outputPath` is authoritative. Resolve and validate it:

- it must exist and be a regular file;
- its resolved parent must be the owned per-run directory;
- its name must match the run prefix; and
- it becomes the OBS `CaptureResult` path.

If OBS disconnects before `StopRecord` returns, preserve the whole run directory
and log its path. A later diagnostic command or the user may inspect it; GoExport
must not scan and adopt an arbitrary file automatically.

On success, finalization may delete only paths listed in `CaptureResult.owned_paths`
and then remove the owned directory if empty. On failure, retain the OBS file and
directory, matching current PyScap diagnostic behavior. Never delete a path
merely because OBS reported it unless it passes the containment and prefix
checks.

## 14. FFmpeg and finalization integration

Do not force OBS through the raw-frame encoder interface. Extend the finalization
boundary to understand two explicit media layouts:

```text
PyScap CaptureResult: video=.video.mkv, audio=.audio.wav, audio_is_muxed=False
OBS CaptureResult:    video=.obs/<uuid>.mkv, audio=None, audio_is_muxed=True
```

Add a method such as `FFmpegMuxer.mux_capture(result, output)` while preserving
`mux(video, audio, output)` for `export` and compatibility. For a combined OBS
input, explicitly map its first video and optional audio streams, copy video
when the requested container supports its codec, encode audio to AAC at the
existing 192 kb/s, and add the existing 48 kHz stereo silent source only when
probing confirms no audio. Avoid ambiguous `audio=None`: it currently means
“create silence,” while OBS uses `None` because audio is already muxed.

If OBS can produce a video codec incompatible with MP4/MOV, transcode video to
the same H.264/yuv420p expectations used by the outro path. Prefer configuring
the owned OBS profile for a portable H.264 recording, but still probe and
validate rather than assuming an encoder is installed. FFmpeg remains
responsible for the requested final container, audio normalization, silent
fallback, and outro concatenation.

The existing `append_outro()` remains shared and unchanged unless real files
expose a timestamp issue. Test OBS files with non-zero stream start timestamps;
normalize timestamps during mux if necessary before concatenation.

## 15. Configuration changes

Recommended backward-compatible schema:

```toml
[recording]
backend = "pyscap"

[obs]
host = "127.0.0.1"
port = 4455
profile = "GoExport"
scene_collection = "GoExport"
# password is intentionally not stored here by default
```

Add constants in `goexport/config.py` and parsing/validation in
`goexport/configuration/loader.py`:

- backend is exactly `pyscap` or `obs`;
- host/profile/scene collection are non-empty strings;
- port is 1 through 65535;
- the default host is loopback; and
- omitted sections retain PyScap behavior.

Accept the password from `GOEXPORT_OBS_PASSWORD`. An optional CLI password flag
is not recommended because process listings and shell history expose it. If a
future config password is supported, document the plaintext risk and give the
environment variable precedence. Never include the password in exceptions,
`Namespace` dumps, logs, reporter events, or tests.

Add commented examples to `config.toml` only during feature implementation.

## 16. CLI changes

In `goexport/commands/record.py`, add:

```text
--capture-backend {pyscap,obs}
--obs-host HOST
--obs-port PORT
--obs-profile NAME
--obs-scene-collection NAME
```

Use existing argparse naming and config-default conventions. Do not add these
to shared player arguments because `export` does not use them. The default is
`config.RECORDING_BACKEND`, whose built-in value is `pyscap`.

Remove the existing `print(args)` from `record_video()` as part of implementation:
it already threatens JSON isolation and would expose any future secret-bearing
argument. This is a directly related security/JSON fix, not a general cleanup.

`RecordingService` passes resolved OBS settings to the backend factory. It must
not log the entire namespace. The GUI can later add a backend selector and
connection fields in `gui/goexport_gui/window.py`, and add arguments in
`gui/goexport_gui/service.py::_arguments()`. No GUI change is required for the
initial backend and none belongs in this planning task.

## 17. Doctor and diagnostics

Make OBS diagnostics opt-in so default `doctor` does not require OBS. Prefer:

```text
goexport doctor --capture-backend obs
```

or an equivalent `--check-obs` flag if sharing the record option complicates
the current doctor parser. When selected, add checks in
`goexport/commands/doctor.py` for:

- TCP/WebSocket reachability;
- authentication;
- OBS and obs-websocket versions/RPC version;
- required request names;
- required platform input kinds;
- ownership/name collisions for the configured profile and scene collection;
- selected platform/macOS version and Screen Recording permission symptoms;
- no currently active recording/output that blocks setup; and
- write access to a temporary output-adjacent directory.

Doctor should be read-only: do not switch profiles, create resources, change
video settings, or start a recording. Some permissions/source enumeration
cannot be proven read-only without creating an input; report these as
“requires live recording test,” not false success.

Classify common failures distinctly: OBS not installed is informational because
GoExport does not launch it; “not running/unreachable,” WebSocket disabled,
authentication rejected, incompatible protocol, missing source kind, and macOS
permission failure each need different remediation. Avoid claiming that an
unreachable socket proves OBS is not installed.

## 18. Error handling, interruption, and restoration

`OBSBackend` should track completed lifecycle steps, not assume prepare finished.
Its cleanup order is:

1. If this backend started recording and it is still active, attempt
   `StopRecord` once and preserve any returned owned path.
2. Restore the original scene collection if it still exists.
3. Restore the original profile if it still exists.
4. Disconnect with `ReqClient.disconnect()`.

Every step belongs in nested `try/finally`. A cleanup exception is logged and
chained/aggregated only if there is no primary error; it must not hide playback,
recording, or FFmpeg failure. Handle `KeyboardInterrupt`/`BaseException` at the
same cleanup boundary used by `BrowserService` so CLI exit 130 behavior remains.

Poll `GetRecordStatus` while awaiting the player marker. If recording becomes
inactive early, fail immediately and do not continue silent playback. Treat a
socket error/disconnect as capture failure; attempt reconnection only for
restoration/status discovery, never blindly issue a second `StartRecord`.

If the process dies before restoration, owned persistent resources make the
state recoverable. The next run reuses them. It cannot know a pre-crash profile
unless a restoration journal was written. Store a small GoExport-owned journal
beside the intermediate before switching, containing original names and run ID,
and remove it after successful restoration. On the next run, if OBS is still on
the GoExport resources and the journal names still exist, offer/log an automatic
safe restore before beginning; never switch to a missing or renamed resource.
This recovery path requires focused tests and must not claim recovery from an
OBS crash is guaranteed.

## 19. Security considerations

- Default to loopback and document that unauthenticated/non-loopback OBS
  WebSocket exposure is unsafe.
- Read `GOEXPORT_OBS_PASSWORD` only when constructing the OBS backend.
- Never serialize or log the password.
- `obsws-python` 1.8.0 logs its connection parameters, including the plaintext
  password, at INFO in `obsws_python.baseclient.ObsClient.__init__`. Before
  constructing `ReqClient`, set the `obsws_python`/`obsws_python.baseclient`
  loggers to at least WARNING (or install a narrowly scoped redaction filter).
  Add a regression test that captures all logs and JSON stdout with a sentinel
  password.
- Always pass host, port, and password explicitly. This avoids obsws-python's
  fallback search for unrelated `config.toml` files.
- Do not expose raw request/response payloads at normal logging levels because
  plugin settings may contain device identifiers.
- Validate OBS-returned paths before deletion or FFmpeg invocation.
- Never touch stream service settings, stream keys, hotkeys, or plugins.

## 20. Dependency and packaging considerations

Add and pin `obsws-python==1.8.0` (or the version validated by implementation)
to `requirements.txt`. It supports Python >=3.9 and depends on
`websocket-client`, which GoExport already pins. Use it instead of an internal
protocol implementation so authentication, request/response dataclasses, and
v5 request naming are maintained upstream.

Wrap it behind a small GoExport adapter in `recording_backends/obs.py`. The
adapter translates SDK-specific exceptions (`OBSSDKError`,
`OBSSDKTimeoutError`, `OBSSDKRequestError`, socket/WebSocket errors) into clear
GoExport errors and makes tests independent of generated response classes.
Import `obsws_python` only inside OBS backend construction, so importing the
normal CLI/record/PyScap path does not initialize it.

PyInstaller should collect this pure-Python package and its existing
`websocket-client` dependency automatically. Confirm with a clean build of
`GoExport.spec`; add hidden imports only if the analysis/build log proves they
are needed. Do not add OBS binaries, plugins, profiles, or data files to the
spec. Test the packaged executable both with OBS absent and with OBS selected.

Note the package's GPL-3.0-only metadata and have the project maintainer confirm
license compatibility/distribution obligations before release.

## 21. Unit testing plan

Keep the main suite free of a real OBS requirement. Inject a fake adapter/client
into `OBSBackend`. Add focused tests, likely in
`tests/test_recording_backends.py`, plus existing test modules:

### Selection and configuration

- no new config selects PyScap;
- CLI overrides TOML;
- valid OBS host/port/names parse;
- invalid backend/port/empty name fails clearly;
- `export` arguments and behavior are unchanged;
- OBS SDK is not imported/connected for PyScap.

### Connection and compatibility

- unreachable, timeout, disabled WebSocket, missing password, rejected
  authentication, RPC mismatch, and missing required request each map to a
  distinct safe message;
- no SDK logging or exception exposes the password;
- JSON stdout remains JSON Lines with SDK diagnostics on stderr/logging only.

### Ownership and resources

- missing owned profile is created and marked;
- marked profile is reused;
- unmarked same-name profile fails without mutation;
- `RemoveProfile` is never called;
- scene collection/scene/input creation and reuse are idempotent;
- unowned collisions are not removed or overwritten;
- no user scenes/sources or streaming settings are mutated;
- microphone/global inputs are disabled only in the owned profile.

### Target and media settings

- exact unique title selects exactly one property item;
- zero/multiple matches fail;
- platform source-kind absence fails without monitor fallback;
- macOS opaque property value is passed unchanged into source settings;
- requested resolution sets base and output sizes and is read back;
- configured FPS sets numerator/denominator and is read back;
- scene transform fills the canvas;
- active user output blocks configuration without being stopped.

### Recording and finalization

- start happens before the injected player-play callback/event;
- stop returns and validates the exact `outputPath`;
- early stop and mid-record disconnect fail;
- missing audio takes the explicit warning/silent or fatal policy;
- combined OBS A/V maps correctly to MP4, MOV, and MKV;
- output paths outside the owned directory are never deleted;
- successful cleanup removes only owned intermediates;
- failure retains diagnostics;
- outro operates on finalized OBS media.

### Restoration

- previous profile and scene collection restore after success;
- each prepare/start/play/stop/FFmpeg exception still attempts restoration;
- partial prepare cleanup is idempotent;
- cleanup failure does not hide the primary exception;
- beginning on the GoExport profile is safe;
- recovery journal is validated and removed only after restoration.

Update `tests/test_workflows.py` so its current ordering and cleanup assertions
run through a fake backend. Keep the existing PyScap timing tests in
`tests/test_capture_and_cli.py` unchanged or move them with behavior-preserving
coverage. Extend `tests/test_config.py`, `tests/test_doctor.py`, and reporting
tests for their respective surfaces.

## 22. Real macOS integration test plan

Mocks cannot validate ScreenCaptureKit. Establish a documented matrix using the
minimum supported OBS release, current OBS, macOS 13, and a current supported
macOS version, on Intel and Apple Silicon where available.

For each matrix entry:

1. Start OBS manually, enable WebSocket, and grant OBS Screen Recording
   permission. Do not grant microphone permission unless separately testing
   that it remains unused.
2. Begin from non-GoExport user profile/scene resources containing sentinel
   settings and sources.
3. Record a deterministic movie with known motion, audible tones, and exact
   duration at 1280x720/24 and 1920x1080/24.
4. Verify the OBS source selects only the unique GoExport Chromium window before
   and after fullscreen; leave stale similarly named Chromium windows open.
5. Verify pixels, decoded dimensions, average/frame rate, A/V streams, duration,
   start timestamps, stop-marker tail, and audio/video sync with FFprobe and
   visual/listening checks.
6. Verify no cursor, unrelated desktop content, microphone, notifications, or
   other application audio is present.
7. Exercise no-outro and outro output for MP4, MOV, and MKV.
8. Interrupt during setup, recording, and finalization; disconnect WebSocket;
   quit/crash OBS; deny/revoke Screen Recording permission; and fill/deny the
   output directory.
9. Confirm ordinary failures restore the sentinel user profile/scene collection
   and preserve diagnostics.
10. Kill GoExport ungracefully, then verify the next-run recovery behavior and
    that the persistent GoExport profile/collection are reused, never deleted.

Inspect OBS logs in every failure case. Record exact source kind and setting
keys validated for each OBS version in tests/constants before declaring support.

## 23. Windows and Linux considerations

The architecture should be portable, but macOS is the initial required platform.
Enable Windows only after real tests prove exact unique-title capture, Chromium
fullscreen behavior, application audio, DPI/client-area sizing, and microphone
exclusion. Compare output against existing PyScap rather than changing PyScap.

For Linux, test X11 separately from Wayland. X11 Window Capture can be
deterministic even though the current PyScap path captures the Xvfb root; OBS
must be on the same display/session as Chromium. Wayland portals may require an
interactive picker and may not permit title-based unattended selection. Mark
Wayland unsupported until a noninteractive, window-scoped path is proven.
Never fall back silently to whole-display capture.

Windows/Linux gaps do not justify platform-neutral guessed setting dictionaries.
Keep source settings in explicit, tested platform strategy functions inside
`obs.py` (split into small modules later only if they become large).

## 24. Implementation phases

1. **Refactor without behavior change.** Add `CaptureResult`, factory, and
   `PyScapBackend`; move current capture code and preserve all tests/order.
2. **Configuration and CLI.** Add validated backend/OBS settings, environment
   password, factory selection, and JSON/password regression tests.
3. **OBS client and ownership.** Add lazy obsws-python adapter, compatibility
   checks, persistent profile/scene collection, manifests, restoration, and
   fake-client tests.
4. **macOS source/audio.** Validate live source kinds/settings and fullscreen
   targeting, implement the proven settings, and document the supported matrix.
5. **Recording/finalization.** Configure video/output, start/monitor/stop,
   validate `outputPath`, finalize combined A/V, and preserve artifacts.
6. **Diagnostics and packaging.** Add opt-in doctor checks, PyInstaller smoke
   tests, license review, and packaged no-OBS/with-OBS tests.
7. **Optional platforms/GUI.** Enable only validated Windows/Linux strategies;
   expose GUI selection in a separate scoped change.

Each phase should leave PyScap tests green. Do not merge a platform strategy
based only on mocks.

## 25. Files expected to change during implementation

| File | Intended change |
| --- | --- |
| `goexport/services/recorder.py` | Keep shared orchestration; select/use backend; consume `CaptureResult`; remove embedded PyScap mechanics. |
| `goexport/services/recording_backends/base.py` | Add neutral result, target/artifact values, and lifecycle contract. |
| `goexport/services/recording_backends/pyscap.py` | Move current capturer and raw encoding behavior without timing changes. |
| `goexport/services/recording_backends/obs.py` | Lazy obsws-python adapter, resources, platform source strategy, recording, restoration, and path safety. |
| `goexport/services/capture.py` | Retain PyScap timestamp/CFR helpers; only move construction if the backend owns it cleanly. |
| `goexport/services/browser.py` | Ideally unchanged; at most expose backend-neutral title/viewport facts or a lifecycle hook proven necessary for pre-fullscreen targeting. |
| `goexport/services/ffmpeg.py` | Finalize a combined A/V input explicitly; probe audio/codec; preserve deletion-on-success semantics. |
| `goexport/commands/record.py` | Add backend/OBS CLI flags and remove `print(args)`. |
| `goexport/commands/doctor.py` | Add opt-in, read-only OBS diagnostics. |
| `goexport/config.py` | Add backward-compatible OBS/default constants. |
| `goexport/configuration/loader.py` | Parse and validate `[recording]`/`[obs]`. |
| `config.toml` | Add commented examples without a secret. |
| `requirements.txt` | Pin validated `obsws-python`. |
| `GoExport.spec` | Change only if a clean build proves collection hints are necessary; never add OBS binaries. |
| `tests/test_recording_backends.py` | New fake-client backend lifecycle/ownership/security tests. |
| `tests/test_workflows.py` | Shared orchestration, ordering, cleanup, and combined finalization. |
| `tests/test_capture_and_cli.py` | Selection/CLI and unchanged PyScap timing coverage. |
| `tests/test_config.py` | New TOML validation/default tests. |
| `tests/test_doctor.py` | Opt-in OBS diagnostic tests. |
| `tests/test_reporting.py` | JSON isolation and password non-disclosure. |
| `README.md` and `docs/*` | User setup, security, supported versions/platforms, persistent resources, and troubleshooting after implementation. |
| `gui/goexport_gui/window.py`, `service.py`, presets/tests | Later optional selector/connection UI; not required for the initial CLI implementation. |

## 26. Acceptance criteria

- Existing config and `record` invocations select PyScap and behave unchanged.
- `export` is unaffected.
- OBS is not imported or contacted unless selected (except explicit doctor OBS
  diagnostics).
- A supported macOS/OBS combination records only the uniquely titled Chromium
  content at exactly the requested dimensions and configured FPS, with movie
  audio and no microphone.
- OBS output is written under a GoExport-owned adjacent intermediate directory,
  and the path comes from `StopRecord.outputPath` rather than discovery.
- MP4, MOV, MKV, missing-audio policy, and outro behavior are validated.
- User profile/scene collection restores after all catchable tested failures.
- The persistent GoExport profile and scene collection are reused and are never
  automatically deleted.
- Unmarked name collisions fail without modifying user resources.
- User scenes, sources, recording/stream settings, microphone configuration,
  hotkeys, plugins, and stream keys remain unchanged.
- Passwords never appear in logs, JSON, command echoes, or exception text.
- Failed runs retain only GoExport-owned useful artifacts; successful runs
  remove only validated owned intermediates.
- Unit tests require no OBS; the real macOS matrix passes before support is
  advertised.
- The PyInstaller artifact works with OBS absent when PyScap is selected.

## 27. Open questions and live-validation gates

These must be answered with the exact supported OBS/macOS build before coding a
platform strategy as stable:

1. What unversioned input kind and exact setting keys does current OBS expose
   for macOS Screen Capture window mode, audio, cursor, and hidden/fullscreen
   windows?
2. Does `GetInputPropertiesListPropertyItems` reliably enumerate the Chromium
   window and return a stable opaque ID without opening a properties dialog?
3. Does the unique title remain visible after Selenium fullscreen, or must the
   source be bound before fullscreen? Does a source bound before fullscreen
   survive the identity/title change?
4. Does window mode on macOS 13+ include Chromium audio reliably, or is a
   separate application-audio source required?
5. Which minimum OBS version provides the tested source behavior and safe
   `SetRecordDirectory` implementation? The protocol request may exist while a
   particular OBS/source plugin still behaves differently.
6. Which owned-profile output parameters reliably select MKV, H.264, track 1,
   and filename formatting across the supported OBS range? `SetProfileParameter`
   exposes profile configuration, but category/key names are OBS configuration
   implementation details and require read-back/live validation.
7. Can video settings be changed immediately after switching/creating a profile,
   or is a bounded readiness retry needed?
8. What status/event best distinguishes a permission-denied black source from a
   valid temporarily black movie frame? A source screenshot may help but cannot
   be the sole correctness test.
9. Does switching scene collection/profile in the proposed restore order remain
   safe with Studio Mode and other outputs active? The implementation should
   refuse active conflicting outputs rather than altering them.
10. What are the exact Windows and X11 source setting formats on the minimum
    supported OBS versions, and can their audio remain application-scoped?
11. Is GPL-3.0-only `obsws-python` distribution compatible with GoExport's
    release policy and license obligations?

Until these gates are validated, describe OBS support as experimental and pin
the documented tested matrix. None of the uncertainty changes the ownership
rule: GoExport-owned OBS profiles and scene collections are persistent, are
safe to update only after ownership verification, and are never automatically
deleted.
