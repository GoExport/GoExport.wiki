# Development and Releases

This page is for contributors working from the `2.x` GoExport source branch and its `gui` submodule.

## Repository layout

| Path | Purpose |
| --- | --- |
| `main.py`, `goexport/cli.py` | CLI entry point, command parsing, logging, and dispatch. |
| `goexport/commands/record.py` | WYSIWYG recording command. |
| `goexport/commands/export.py` | Alpha frame-by-frame command. |
| `goexport/services/browser.py` | Selenium, Chromium, Flash permission, display, and capture-target setup. |
| `goexport/services/recorder.py` | Playback coordination, capture timestamps, audio alignment, muxing, and cleanup. |
| `goexport/services/ffmpeg.py` | Video/audio encoders, muxer, and outro concatenation. |
| `goexport/services/timeline_builder.py`, `asset_resolver.py`, `audio.py` | Local-asset audio reconstruction for alpha export. |
| `scripts/download_dependencies.py` | Downloads external runtime components into `bin/`. |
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

## Verify changes

Run the relevant checks before opening a pull request:

```sh
python -m unittest discover -s tests -v
python3 -m unittest tests.test_macos_capture_diagnostic -v
python -m ruff check goexport scripts tests main.py
python -m ruff format --check goexport scripts tests main.py
python -m mypy
python -m compileall -q goexport scripts tests main.py
python -m pip check
```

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

The GUI must be placed beside a matching GoExport CLI release/runtime to perform exports. See [GUI Guide](GUI-Guide).

## Release process

The root repository workflow triggers on tags matching `v2.*.*`. It:

1. Checks out the root project with submodules.
2. Builds on Windows, Ubuntu 22.04, and Intel macOS.
3. Downloads runtime dependencies, then ad-hoc signs the macOS Flash plugin.
4. Builds the CLI and GUI with PyInstaller.
5. Packages each platform archive with CLI, GUI, `bin/`, `resources/`, `config.toml`, `presets.toml`, README, and LICENSE.
6. Creates or updates the GitHub Release using the matching `CHANGELOG.md` section.

The produced macOS artifact is Intel x64. It is not an Apple Silicon native build.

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
