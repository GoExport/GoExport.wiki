# Development and Releases

This page is for contributors working from the `2.x` GoExport source branch and its `gui` submodule.

## Repository layout

| Path | Purpose |
| --- | --- |
| `main.py`, `goexport/cli.py` | CLI entry point: parses once, sets up Rich logging, bootstraps declared runtime dependencies, and dispatches the commands registered in `goexport/commands/__init__.py`. |
| `goexport/commands/record.py` | WYSIWYG recording command. |
| `goexport/commands/export.py` | Alpha frame-by-frame command. |
| `goexport/commands/doctor.py` | Read-only environment diagnostics. |
| `goexport/commands/components.py` | `status`, `install`, and `uninstall` for system components. |
| `goexport/commands/handle_url.py` | `handle-url`: validates a `goexport://` request, confirms it, and runs `record`. |
| `goexport/helpers.py`, `goexport/config.py`, `goexport/configuration/` | Shared player options, argument validators and confirmation; defaults, platform paths, and `config.toml` loading. |
| `goexport/reporting.py` | Human and JSON Lines command reporting (`Reporter`). |
| `goexport/components/` | System components (currently the URL protocol): status model, launcher resolution, `ProtocolComponent`, and per-platform backends in `platforms/` (Windows registry, Linux XDG, macOS Launch Services). |
| `goexport/url_request.py` | Parser and validator for `goexport://` URLs. |
| `goexport/services/challenge.py`, `verification.py`, `window_presenter.py`, `vnc.py` | Cloudflare/Anubis detection, verification pauses, showing the Chromium window (Windows) or the Linux VNC viewer. |
| `goexport/services/recording_backends/` | CaptureKit and OBS recording backends. |
| `goexport/services/browser.py` | Selenium, Chromium, Flash permission, display, and capture-target setup. |
| `goexport/services/recorder.py` | Playback coordination, capture timestamps, audio alignment, muxing, and cleanup. |
| `goexport/services/ffmpeg.py` | Video/audio encoders, muxer, and outro concatenation. |
| `goexport/services/timeline_builder.py`, `asset_resolver.py`, `audio.py` | Local-asset audio reconstruction for alpha export. |
| `goexport/dependencies/` | Declarative runtime definitions, local health verification, repair planning, and staged installers. |
| `scripts/download_dependencies.py` | Thin build/developer wrapper around the application dependency manager. |
| `gui/` | Separate GoExport-GUI submodule. |
| `docs/` | This GitHub Wiki submodule. |

## Prepare a development environment

```sh
git clone --recurse-submodules --branch 2.x https://github.com/GoExport/GoExport.git
cd GoExport

python -m venv .venv
# Activate the environment for your shell.
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install -r requirements-dev.txt
python scripts/download_dependencies.py
python main.py doctor
```

Use Python 3.13. The release workflow uses that version too.

The CLI is independently packageable and must not import PyQt6, PyQt6-WebEngine, GUI modules, or GUI resources. GUI-only Python requirements stay in `gui/requirements.txt`.

## Runtime dependency architecture

GoExport has one authoritative dependency registry for Chromium, ChromeDriver, Pepper Flash, and FFmpeg. Each definition supplies its identifier, display name, required local resources, managed runtime path, installer, and installation relationships. Verification is local and classifies a component as installed, missing, or broken; it does not contact the network.

Command parsers declare their required dependency identifiers. Bootstrap happens after the single argument-parse pass and before command dispatch, never at import time. `doctor` reuses managed-file verification without mutating the machine. Linux Chromium host-library checks remain in the Chromium service and do not invoke a system package manager.

To add another managed runtime component:

1. add its declarative definition and required local resources;
2. add a focused staged installer;
3. register any installation ordering or invalidation relationship; and
4. add its identifier only to commands that actually require it.

The Chromium 87 and ChromeDriver downloads are pinned; the FFmpeg URLs use moving "latest" release endpoints and are not reproducibly pinned. `requirements.txt` holds the pinned Python runtime/build set; development tools stay in `requirements-dev.txt`.

Keep download URLs, verification rules, and installation behavior out of the GUI and the wrapper script. Installer changes must preserve custom runtime overrides, JSON stdout, and working installations when preparation fails.

## Component management architecture

System components are changes GoExport makes to the operating system on request, such as the `goexport://` registration. They are separate from runtime dependencies, which live in GoExport's own `bin/` folder.

- `ProtocolComponent` (`goexport/components/protocol.py`) is the only code that decides a registration's state (`installed`, `not_installed`, `stale`, `error`, `unsupported`) and which actions are allowed. `plan_install`/`plan_uninstall` let the CLI decide whether to ask before calling `install`/`uninstall`, which verify their result.
- Platform backends implement `inspect()`, `install(launcher)` and `uninstall()` and take their OS access (registry, command runner, Launch Services) as constructor arguments so tests can use fakes.
- Every registration carries a GoExport ownership marker and its launcher; anything without the marker is reported as a conflict and never changed.
- The CLI commands in `goexport/commands/components.py` are the only interface. The GUI runs them with `--json` and reads `result` events; it must never contain registry, XDG or Launch Services code.

To add a component, implement the same `status()`/`plan_install()`/`plan_uninstall()`/`install()`/`uninstall()` methods, register its identifier in `goexport/components/__init__.py` (`COMPONENT_IDS`, `get_component`), add `install`/`uninstall` subparsers in `commands/components.py`, and add tests with faked OS access. Expose only operations GoExport can perform safely and whose results it owns.

## Verify changes

Run the relevant checks before opening a pull request:

```sh
python -m unittest discover -s tests -v
python -m ruff check goexport scripts tests main.py
python -m ruff format --check goexport scripts tests main.py
python -m mypy
python -m compileall -q goexport scripts tests main.py
python -m pip check
```

Mypy checks annotated code and ignores missing third-party stubs; it is not strict checking of every service method.

Run the GUI tests from the submodule with `cd gui && python -m unittest discover -s tests -v` (they use Qt's offscreen platform).

No normal test changes the real registry, MIME associations, or Launch Services. Opt-in tests are enabled with environment variables:

| Variable | Enables |
| --- | --- |
| `GOEXPORT_PROTOCOL_INTEGRATION=1` | A Windows `winreg` round trip under a temporary `HKCU\Software\GoExport-test-*` key, removed afterwards. It does not touch `goexport://`. |
| `GOEXPORT_VNC_INTEGRATION=1` | Linux VNC viewer integration tests (needs the bundled `bin/vnc` tools and Xvfb). |
| `GOEXPORT_BROWSER_TESTS=1` | Chromium verification tests against local fixtures. |

To try the URL protocol end to end, use a throwaway user account or VM, then run `install protocol`, open a `goexport://` link, and `uninstall protocol`.

FFmpeg integration tests skip when the configured FFmpeg executable is absent. They exercise frame/audio decoding, silent export audio, and outro concatenation when available. Test capture changes on their target operating systems: native platform behavior cannot be fully covered by synthetic unit tests.

## Build local executables

CLI:

```sh
python -m PyInstaller GoExport.spec
```

GUI, from the `gui` submodule:

```sh
cd gui
python -m pip install -r requirements.txt
python -m PyInstaller GoExport-GUI.spec --noconfirm --clean
```

The Linux release workflow additionally runs `packaging/build_appimage.sh`. It creates a PyInstaller one-directory payload, verifies that Qt's XCB plugin and its bundled non-core XCB/EGL dependencies are complete, arranges the payload as an AppDir, and packages `GoExport-GUI-x86_64.AppImage` with a pinned, SHA-256-verified `appimagetool`. CI—not the user-facing AppImage—launches the finished GUI under Xvfb with `--smoke-test`, so merely producing a readable AppImage is not considered a successful build. This step must run on Linux; a Windows GUI build does not validate the AppImage.

The GUI must be placed beside a matching GoExport CLI release/runtime to perform exports. See [GUI Guide](GUI‐Guide).

## Release process

The root repository workflow (`.github/workflows/build_and_release.yml`) runs on tags matching `v2.*.*` and can be started manually. It:

1. Checks out the root project with submodules and writes the tag to `version.txt`.
2. Builds on Windows (`windows-latest`) and Ubuntu 22.04. There is no macOS build.
3. Downloads runtime dependencies with `scripts/download_dependencies.py`.
4. On Linux, bundles and smoke-tests the x11vnc/TigerVNC verification viewer (`scripts/bundle_linux_vnc.py`) and collects its GPL/LGPL sources.
5. Runs the verification unit tests.
6. Builds the CLI and GUI with PyInstaller, smoke-tests `GoExport --help`, and on Linux builds and launches `GoExport-GUI-x86_64.AppImage` under Xvfb.
7. Packages `GoExport-windows-x64.zip` and `GoExport-linux-x64.tar.gz` with the CLI, GUI, `bin/`, `resources/`, `config.toml`, `presets.toml`, README, and LICENSE, plus `GoExport-linux-vnc-sources.tar.gz`.
8. For tags, creates the GitHub Release from the matching `CHANGELOG.md` section (tags containing `b` are pre-releases) and announces full releases on Discord.

The GUI submodule has its own tag workflow that also builds an Intel macOS GUI executable; the root release does not ship it.

## Submodule workflow

`gui` and `docs` are separate repositories. When making a change inside either one, commit and push it from within that submodule first. Then, if the root branch should point at the new commit, commit the updated submodule reference in the root repository separately.

For documentation-only work, do not change application code. The GitHub Wiki uses the `docs` repository's own history and renders `Home.md` as its landing page and `_Sidebar.md` as its navigation.

## Contribution style

- Keep control flow explicit and platform branches visible.
- Prefer descriptive names and four-space Python indentation.
- Share genuinely repeated logic, but do not add abstraction layers without a concrete need.
- Raise errors at their source and preserve useful diagnostics during cleanup.
- Avoid deadlocks by keeping FFmpeg stderr file-backed rather than continually piping it in memory.
- Add tests for behavior changes, especially output cleanup, platform selection, and CLI argument handling.
