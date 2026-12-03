# Deployment

FlipIt ships as a single `.scr` file: the built `FlipIt.exe`, renamed. Nothing deploys automatically.

## Install

Copy `FlipIt.scr` to:

- `C:\Windows\SysWOW64` on 64-bit Windows;
- `C:\Windows\System32` on 32-bit Windows.

Then pick FlipIt in Windows Screen Saver Settings. Building in Visual Studio as administrator does the copy through the post-build event ([DEVELOPMENT.md](DEVELOPMENT.md)).

## Release

Earlier releases (`v1.1` to `v1.3`) were published as a `.scr` on the upstream project's [Releases](https://github.com/phaselden/FlipIt/releases) page. To release from this fork:

1. Bump `AssemblyVersion` and `AssemblyFileVersion` in [Properties/AssemblyInfo.cs](../src/FlipIt/Properties/AssemblyInfo.cs).
2. Build `Release|x86`, rename `FlipIt.exe` to `FlipIt.scr`.
3. Tag the commit `vX.Y`, and attach the `.scr` to a GitHub release on `ethanium/FlipIt`.
4. Move the **Unreleased** entries in [CHANGELOG.md](../CHANGELOG.md) under the new version.
