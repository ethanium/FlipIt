@AGENTS.md

# CLAUDE.md

Claude Code reads this file at the start of every session. [AGENTS.md](AGENTS.md) (imported above) holds the shared project guidance; keep this file short and Claude-specific.

## Commands

- Build: `msbuild src\FlipIt.sln /p:Configuration=Release /p:Platform=x86`. The post-build copy to `%SystemRoot%\system32` needs administrator rights; a failure there is not a compile error.
- There are no tests. Report a change as built, not verified, unless it was run with `/s` or `/c`.

## Skills and agents

This repository has no `.claude/skills` or `.claude/agents` yet.
