# Contributing

FlipIt is a WinForms flip clock screensaver on .NET Framework 4.8. This repository, `ethanium/FlipIt`, is a fork of [phaselden/FlipIt](https://github.com/phaselden/FlipIt), which is the `upstream` remote.

See [AGENTS.md](AGENTS.md) for the layout and conventions and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for how the code fits together.

## Branches

- `master` is the only branch, here and upstream. Small changes go straight to it; larger ones go on a short-lived branch merged back into `master`.
- To pick up upstream changes: `git fetch upstream` and merge `upstream/master`.
- A change meant for upstream goes on its own branch from `upstream/master`, as a pull request to `phaselden/FlipIt`.
- Releases are tagged `vX.Y` (`v1.3`); betas `vX.Y-betaN`.

## Commits

Short imperative subject lines that say what changed, as in the history: `Order world times from east to west`, `Convert fonts used from OTF to TTF to ensure best support for PrivateFontCollection`.

## Build and check

```powershell
msbuild src\FlipIt.sln /p:Configuration=Release /p:Platform=x86
```

Run as administrator for the post-build copy. There are no automated tests; [docs/TESTING.md](docs/TESTING.md) lists the manual checks. Setup details are in [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

## Before opening a pull request

- It builds in `Release|x86` and the changed screen works with `/s` and `/c`.
- New source files are added to `FlipIt.csproj`.
- `res/TimeZoneCities.txt` changes come from the LINQPad generator, or the reason for a hand edit is in the commit message.
- The `CurrentCulture` test line in `Program.cs` is still commented out.
- A line is added under **Unreleased** in [CHANGELOG.md](CHANGELOG.md) for a change people will notice.
