# AGENTS.md

Guidance for AI coding agents working in this repository. [CLAUDE.md](CLAUDE.md) imports this file and adds Claude-specific notes; put shared rules here.

## What this is

FlipIt, a flip clock screensaver for Windows (WinForms, .NET Framework 4.8, C#). The primary screen shows the current time; other screens can show the time in cities around the world. This checkout is `ethanium/FlipIt`, a fork of `phaselden/FlipIt` (remote `upstream`). See [README.md](README.md) for installation.

## Layout

| Path | Holds |
|---|---|
| [src/FlipIt.sln](src/FlipIt.sln) | The solution, one project |
| [src/FlipIt/](src/FlipIt/) | The screensaver (`FlipIt.csproj`, assembly `FlipIt`, namespace `ScreenSaver`) |
| [src/FlipIt/res/](src/FlipIt/res/) | Embedded fonts, the preview image and `TimeZoneCities.txt` |
| [GenerateFlipItTimeZoneCities.linq](GenerateFlipItTimeZoneCities.linq) | LINQPad script that generates the time zone to city list from the CLDR `windowsZones.xml` |
| [LICENSE.txt](LICENSE.txt) | Creative Commons license |

## Commands

Build with Visual Studio or MSBuild (Windows only; the project is an old-style csproj targeting `v4.8`, platform `x86`):

```powershell
msbuild src\FlipIt.sln /p:Configuration=Release /p:Platform=x86
```

The post-build event copies the output to `%SystemRoot%\system32\FlipIt.scr`, so the build fails without administrator rights. Run the program with `/s` (full screen), `/c` (settings) or `/p <hwnd>` (preview). No tests, no CI. See [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

## Architecture

[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) has the detail. `Program.cs` parses the screensaver arguments; `MainForm` runs one window per monitor and paints a `TimeScreen` (`CurrentTimeScreen` or `WorldTimesScreen`); `FlipItSettings` loads and saves `Settings.ini` under `%LOCALAPPDATA%\FlipIt`; `SettingsForm` is the settings dialog. Record lasting decisions in [docs/decisions/](docs/decisions/README.md).

## Conventions

- Keep the code compatible with .NET Framework 4.8 and the old-style csproj; add new `.cs` files to `FlipIt.csproj` explicitly.
- Most files indent with four spaces; `MainForm.cs` and `Program.cs` use tabs. Follow the file you are editing.
- Bump `AssemblyVersion` / `AssemblyFileVersion` in `Properties/AssemblyInfo.cs` for a release; releases are tagged `vX.Y`.
- Changes that should go upstream must stay small and self-contained; keep fork-only changes out of those commits.
- Notable changes go under **Unreleased** in [CHANGELOG.md](CHANGELOG.md).
