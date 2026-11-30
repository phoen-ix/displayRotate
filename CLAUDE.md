# DisplayRotate

Rotates any display on Windows 10/11 from the tray, a hotkey or the command line. C# / .NET 11,
WinForms, Win32 `ChangeDisplaySettingsEx`; SDK pinned in `global.json`. Sibling of pawse and
WinLogRotate (shared build settings, installer adapted from pawse's). README is the user guide.

## Commands

```
dotnet build DisplayRotate.slnx -c Release
dotnet test --solution DisplayRotate.slnx -c Release --no-build
dotnet format DisplayRotate.slnx --verify-no-changes --severity warn   # the CI format gate
dotnet list DisplayRotate.slnx package --vulnerable --include-transitive # CI audit (linux job)
packaging/build.sh <version>                 # publish both builds + all three installers (makensis)
bash scripts/docs-screenshots.sh [outdir]    # Windows only: docs tour -> docs/screenshots/
bash scripts/e2e.sh                          # Windows only: the e2e suite (tests/COVERAGE.md)
fleet check displayRotate                    # build, test, format, NSIS compile
```

## Layout

- `src/DisplayRotate.Core` - platform-neutral: `Names.cs` (names shared with the installer),
  `ProductInfo.cs`, `Updates/` (release lookup, SHA256SUMS check, install scope, schedule).
- `src/DisplayRotate` - the WinForms tray app: `DisplayManager`, `TrayApp`, `SettingsForm`,
  `OverlayForm` (Identify), `Updater`, `NativeMethods`.
- `tests/DisplayRotate.Tests` - unit and contract tests (run on Linux too).
- `tests/DisplayRotate.DocsTests` - docs tour (trait `Category=Docs`) and `E2E/` journeys;
  Windows only, not in the slnx.
- `packaging/displayrotate.nsi` - the installer (packaging/README.md); `.github/scripts/` -
  installer-smoke helpers.

## Conventions

- Conventional Commits; the subject decides the release (see Invariants).
- Build settings come from `Directory.Build.Common.props`, a `fleet-copy` of WinLogRotate's:
  change it there and port it; repo-only settings go in `Directory.Build.props`.
- `TreatWarningsAsErrors`, `latest-recommended` analyzers, code style enforced in build.
- Version is `0.0.0-dev` outside CI; the release job injects it with `-p:Version`.

## Invariants

- **Every push to main can cut a release** (ci.yml `version` + `release` jobs): `fix:` -> patch,
  `feat:` -> minor, `type!:` or a `BREAKING CHANGE:` footer -> major; `docs:`, `ci:`, `chore:`,
  `refactor:`, `test:` release nothing. The release job `needs:` every other job, and
  `InstallerContractTests` fails if one is missing or a job has no `timeout-minutes`.
- The mutex, quit event and uninstall key in `src/DisplayRotate.Core/Names.cs` are duplicated
  in `packaging/displayrotate.nsi`; a test pins them together. Change both or neither.
- Every NSIS `MessageBox` carries `/SD`, or a silent install hangs; a test enforces it.
- No network connection unless the user checks for updates or turns on the daily check
  (README "Privacy").
- Build and run only on Windows; Linux compiles via `EnableWindowsTargeting` and runs the
  `DisplayRotate.Tests` suite. CI Windows jobs run on `windows-2025`.
