# Development

How to build and run FlipIt. For how the code is organised, read [ARCHITECTURE.md](ARCHITECTURE.md).

## Prerequisites

- **Windows** with **.NET Framework 4.8** and its developer pack.
- **Visual Studio** (or Build Tools with MSBuild) that can build an old-style `.csproj`.
- **LINQPad**, only to regenerate `res/TimeZoneCities.txt`.

## Build

Open [src/FlipIt.sln](../src/FlipIt.sln), or from a Developer PowerShell:

```powershell
msbuild src\FlipIt.sln /p:Configuration=Release /p:Platform=x86
```

The solution has `Debug|x86` and `Release|x86` only. The output is `src\FlipIt\bin\Release\FlipIt.exe` (or `bin\Debug\`).

The post-build event runs `copy "$(TargetPath)" %SystemRoot%\system32\FlipIt.scr`, so the build only completes when Visual Studio or MSBuild runs as administrator. That copy installs the screensaver on the build machine.

## Run

In Visual Studio, set the command line arguments in the project's Debug settings:

| Arguments | Shows |
|---|---|
| `/s` | The screensaver full screen on every monitor (move the mouse or press a key to exit) |
| `/c` or none | The settings dialog |

Settings are stored in `%LOCALAPPDATA%\FlipIt\Settings.ini`; delete it to return to the defaults. Painting errors are appended to `Errors.txt` in the same folder.

## City list

`res/TimeZoneCities.txt` is generated. To refresh it, download the CLDR [`windowsZones.xml`](https://github.com/unicode-org/cldr/blob/main/common/supplemental/windowsZones.xml), point the path in [GenerateFlipItTimeZoneCities.linq](../GenerateFlipItTimeZoneCities.linq) at it, run the script in LINQPad and replace the file with its output. Hand edits to the file are lost on the next run.

## Branches

Work lands on `master`. See [CONTRIBUTING.md](../CONTRIBUTING.md).
