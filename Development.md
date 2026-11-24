[English](Development) | [한국어](개발-가이드) | [日本語](開発ガイド) | [中文](开发指南)

How to run VRCLT from source, test it, build the exe, and ship a release.
To install and use the app, see the [README](https://github.com/VRCLT/VRCLT/blob/main/README.md).

## Running From Source

VRCLT runs on Windows with Python 3.12.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m vrclt run --app vrchat
```

Source checkouts read `config.yaml` from the repository root. Copy
`config.example.yaml` to `config.yaml` if you want local defaults before opening
the app:

```powershell
Copy-Item config.example.yaml config.yaml
```

`VRCLT_CONFIG` can override the config path for development and debugging.

| Item | Path |
| --- | --- |
| Config | `config.yaml` in the repository root |
| Config override | `VRCLT_CONFIG` |
| Logs | `%LOCALAPPDATA%\vrclt\logs\vrclt.log` |
| Build output | `dist\vrclt.exe` (single file) and `dist\vrclt\` (folder) |

Do not commit `config.yaml`, `.venv/`, `build/`, `dist/`, `release/`, or log
files.

## Tests

```powershell
.\.venv\Scripts\python.exe scripts\run_tests.py
```

`scripts\run_tests.py` runs every script in `tests\`, each in its own process.
Pass script names to run only some, for example
`scripts\run_tests.py smoke_setup_check`. The tests use mock sessions and
off-screen rendering, so they need no API key, audio device, or headset; for
the same reason they do not prove live engine or headset behavior.

Quick checks:

```powershell
.\.venv\Scripts\python.exe -m compileall vrclt
.\.venv\Scripts\python.exe -m vrclt --help
```

For a real runtime test, run the exe, save settings in the native UI, confirm
that `%LOCALAPPDATA%\vrclt\config.yaml` is written, and verify that the target
app receives audio from `CABLE Output`.

## Build

```powershell
.\.venv\Scripts\python.exe -m pip install pyinstaller==6.21.0
.\.venv\Scripts\pyinstaller.exe vrclt.spec --noconfirm
```

The build creates `dist\vrclt.exe`, a single file, and `dist\vrclt\`, the same
app as a folder that starts without unpacking. Package both as release
artifacts named after the app version in `vrclt/__init__.py`:

```powershell
.\scripts\package_release.ps1
```

```text
release\vrclt-v<version>-windows-x64.exe
release\vrclt-v<version>-windows-x64.exe.sha256
release\vrclt-v<version>-windows-x64.zip
release\vrclt-v<version>-windows-x64.zip.sha256
```

## Branches And Releases

- `main` only receives merged pull requests. Work on a branch named after the
  change: `feature/<name>`, `fix/<name>`, or `docs/<name>`.
- Every pull request runs the **Build** workflow on a Windows runner: all tests
  and a build of the exe and the folder zip. Download them from the run's
  **Artifacts** to try the change.
- To release, bump `__version__` in `vrclt/__init__.py`, add a
  `## [<version>]` section to `CHANGELOG.md`, and write
  `docs/releases/v<version>.md` (its first line is the release title). For a
  new version, the pull request check fails if either is missing.
- Merging that pull request publishes the release: the workflow tags the merge
  commit and creates the GitHub Release with the exe, the zip, their `.sha256`
  files, and the notes.
- The full checklist, including live engine and headset checks, is in
  [docs/RELEASING.md](https://github.com/VRCLT/VRCLT/blob/main/docs/RELEASING.md).

When you add or change a `config.yaml` key, update the
[Configuration](Configuration) pages too.
