# Architecture

FlipIt is one WinForms project, [src/FlipIt/FlipIt.csproj](../src/FlipIt/FlipIt.csproj): .NET Framework 4.8, `WinExe`, platform `x86`, namespace `ScreenSaver`. It is renamed to `.scr` to run as a Windows screensaver.

## Entry point

[Program.cs](../src/FlipIt/Program.cs) loads the settings, then follows the Windows screensaver arguments:

| Argument | Mode |
|---|---|
| `/s` | Full screen: one `MainForm` per monitor |
| `/c` or none | The settings dialog, `SettingsForm` |
| `/p <hwnd>` | Preview inside the Screen Saver Settings window |

Arguments may also be joined with a colon (`/c:1234567`).

## Components

| File | Role |
|---|---|
| `MainForm.cs` | One window per monitor; paints on a timer through the screen's `TimeScreen`, exits on input, writes painting errors to `Errors.txt` in the settings folder |
| `TimeScreen.cs` | Abstract base for what a screen draws |
| `CurrentTimeScreen.cs` | The flip clock (12 or 24 hour, scaled to the screen) |
| `WorldTimesScreen.cs` | Times for a list of cities, with an optional DST indicator, ordered east to west |
| `FlipItSettings.cs`, `ScreenSetting.cs`, `DisplayType.cs`, `Location.cs` | Settings per monitor: display type and its locations |
| `IniFile.cs` | Reads and writes the INI file without P/Invoke |
| `SettingsForm.cs` | The settings dialog: 12/24 hour, scale, DST indicator, per-screen display and city search |
| `RoundedRectangle.cs`, `StringExtensions.cs`, `Int32Extensions.cs`, `SystemTime.cs` | Drawing and helper code |

## Data

- **Settings:** `%LOCALAPPDATA%\FlipIt\Settings.ini`, a `[General]` section plus one section per monitor (by device name) and its locations. Missing values fall back to defaults.
- **Fonts:** Helvetica condensed `.ttf` files in `res/`, embedded and loaded through `PrivateFontCollection`.
- **Cities:** `res/TimeZoneCities.txt` maps Windows time zone IDs to city names. [GenerateFlipItTimeZoneCities.linq](../GenerateFlipItTimeZoneCities.linq) generates it from the CLDR `windowsZones.xml`.

## Decisions

Lasting decisions are recorded in [decisions/](decisions/README.md).
