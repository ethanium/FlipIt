# 0001. Record architecture decisions

- Status: Accepted
- Date: 2026-12-03

## Context

Decisions about FlipIt (staying on WinForms and .NET Framework 4.8, embedding the fonts, generating the city list from CLDR data, keeping a fork of `phaselden/FlipIt`) are recorded only in commit messages and the README. A newcomer, or an AI agent, cannot tell why the code is shaped the way it is without asking or guessing.

## Decision

Record each architecturally significant decision as a short Markdown file in `docs/decisions/`, in the format Michael Nygard described in "Documenting Architecture Decisions": title, status, date, context, decision, consequences. Files are numbered `NNNN-short-title.md`; numbers are never reused.

## Consequences

- The reasons behind a decision stay with the code and are reviewed with it.
- An accepted record is not rewritten. A change of course is a new record that supersedes the old one.
- Writing a record costs a few minutes per significant decision. Choices that only matter inside one change do not need one.
