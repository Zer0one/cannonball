# Rules for coding agents

These apply to any AI agent working in this repository (Claude Code reads them through `CLAUDE.md`).

## Shared Framework

Use `../libretro-core-framework/FRAMEWORK.md` (the developer's local checkout) as the shared reference for behaviour, options, input, saves, logging and delivery common to all the cores. When this file and the Framework differ, this file wins. Report a missing or conflicting shared rule to the developer instead of adding it here.

## What this repository is

- The libretro core of CannonBall (OutRun), a GitHub fork of `libretro/cannonball`, which is the reference core for default behaviour.
- `docs/development-history.md` records the lineage, the integrated revisions and the maintenance workflow: follow it for every update. Custom music resources are in the separate repository `cannonball-libretro-resources`.

## Remotes and branches

- `origin` is `Zer0one/cannonball`. Work directly on `cannonball-modern`, the only long-lived branch, without feature branches; releases are tags on it.
- `upstream` is the official port, `libretro/cannonball`; the standalone engine is `djyt/cannonball`. They are separate references and both are read-only: never push to them. Do not call either just "upstream" in the documentation.
- After each integration, update the revisions in `docs/development-history.md` in the same commit.

## Decisions already taken

- Options that need a restart carry the suffix `(Restart)`.
- Custom music is described by `res/music.list`, in the sectioned format documented in `README.md`.
- The adapter is in `src/main/libretro/`. Changes needed by Libretro belong in this core, not in the standalone project.

## Working rules

- Check the branch, `git status`, the remotes and the submodules before starting. Preserve uncommitted changes that are not yours.
- Commit and push only with the developer's explicit authorization for the current work. Small commits, one kind of change each, imperative messages in English.
- Do not rewrite published history: no force-push, rebase, or amending published commits.
- Do not start, re-run or cancel GitHub Actions runs without the developer's explicit approval.
- Code, comments, documentation and commit messages are in English. `README.md` is updated in the same commit as the change it describes.
- Never commit ROMs, BIOS files, saves, logs, credentials, host names or generated binaries.
- State exactly what was verified: compiled, loaded in RetroArch, in game (and how far). A build proves nothing about audio, input or gameplay. Tests use fixtures and separate RetroArch settings, never the real libraries.
- The reference core defines the default behaviour. Propose a deviation to the developer before writing code.
- Only the developer decides changes to `AGENTS.md` and `CLAUDE.md`. An agent proposes them.
