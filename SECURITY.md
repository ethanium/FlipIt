# Security Policy

## Supported versions

Only the latest code on the default branch, `master`, is supported. Released `.scr` builds are not patched separately.

## Reporting a vulnerability

Do not report a suspected vulnerability in a public issue, pull request or discussion. Report it privately through a GitHub security advisory: <https://github.com/ethanium/FlipIt/security/advisories/new>.

Include the affected version or commit, what an attacker could do, and steps to reproduce. If the issue is also in the original project, say so; it may need reporting to [phaselden/FlipIt](https://github.com/phaselden/FlipIt) as well.

## Notes for this repository

- The screensaver has no network access and stores no credentials. Its only files are `Settings.ini` and `Errors.txt` under `%LOCALAPPDATA%\FlipIt`.
- Installing it means copying an executable into a Windows system folder. Only install a `.scr` you built yourself or downloaded from this repository's or upstream's releases.
- The Visual Studio post-build step writes to `%SystemRoot%\system32` and needs administrator rights; review changes to the build events in `FlipIt.csproj` before building elevated.
