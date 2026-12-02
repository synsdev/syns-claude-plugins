# Changelog

All notable changes to `syns-claude-plugins` are documented here. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions
follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.9.1] — 2026-12-02

### Fixed

- `syns` 0.9.1: a session started from a shell opened before the Syns CLI was installed pulls and syncs again. The hooks used to look for `syns` only on that shell's `PATH`, so they did nothing, silently, and each session start ran the installer again. They now look where the installer puts it when it is not on `PATH`: `$SYNS_INSTALL_DIR/bin`, `$CARGO_HOME/bin` (or `~/.cargo/bin`), then `~/.local/bin`, and the session that installs the CLI uses it at once. Found there, the session start also puts that folder on the `PATH` of the commands Claude runs, so `syns guide` runs there too. Update with `claude plugin marketplace update syns`, then `claude plugin update syns@syns`.

## [0.9.0] — 2026-12-01

### Changed

- `syns-sync` is now part of `syns`: `syns` 0.9.0 carries the same two hooks, unchanged, and `syns-sync` is no longer listed. Update with `claude plugin marketplace update syns`, then `claude plugin update syns@syns`, before your next session: Claude Code moves `syns-sync@syns` in your settings to `syns@syns` and uninstalls `syns-sync`. A session that starts between the two commands has no sync, and `/plugin` shows that `syns-sync@syns` isn't installed; `claude plugin update syns@syns` brings sync back.
- If you installed `syns-sync` alone, Claude Code moves it to `syns` by itself. The first session after the marketplace update has no sync, and `/plugin` shows that `syns` isn't cached; `/reload-plugins` in it, or your next session, brings sync back.
- `syns`'s README says how to see and update the Syns CLI's version: `syns --version`, `syns upgrade`.

## [0.8.1] — 2026-12-01

### Added

- `syns-sync` 0.6.0: in a Syns folder, the session start adds one line to Claude's context: "This folder is a Syns workspace, shown on syns.dev. Before you build or change its pages, run `syns guide`." It comes after a pull that lands, and after the resolution instruction when one is pending. Outside a Syns folder, and with a CLI that has no `syns guide`, nothing is added. `syns upgrade` brings the command.

## [0.8.0] — 2026-12-01

### Removed

- `syns-pages` and `unife-pages` are no longer listed here, and `syns` installs `syns-sync` only. Update with `claude plugin marketplace update syns`, then `claude plugin update syns@syns`. Claude Code then turns both off, and uninstalls them at your next session start; where you installed them for one project only, the next session in that project turns them off.
- To keep Unife Pages, install it from its own marketplace right after the marketplace update: `claude plugin install unife-pages --marketplace unifedev/unife-pages`. If you don't keep it, its daemon runs until you restart the computer or stop it: `node ~/.claude/plugins/cache/syns/unife-pages/<version>/bin/unife-pages.js daemon stop`.
- `syns`: `machine/`, the program for a computer at your Syns live door. Syns live is retired.

## [0.7.1] — 2026-11-13

### Fixed

- `syns`: the README says what `machine/machine.mjs` needs: a Syns login made by `syns login` with Syns CLI 0.3.29 or later and approved in your browser, whose name the computer takes at your door. It also says what the program changes on the computer: Unife Pages' `remoteOrigins` and `publicOrigin`, and a restart or start of its daemon, after which your agents' page links are at the computer's address at your door. And it says that Ctrl-C leaves those settings, and how Disconnect, or you, put them back. The program is unchanged.
- The repository's README no longer says that `syns` has no code of its own.

## [0.7.0] — 2026-11-12

### Added

- `syns`: `machine/machine.mjs`, a program you run on a computer of your own to make it one of your machines at your Syns live door, at `https://<you>--<name>.syns.dev`. Start it in a terminal with `node <plugin root>/machine/machine.mjs` (Node 22 or later); nothing starts it by itself. See the plugin's README.

## [0.6.1] — 2026-10-12

### Fixed

- `unife-pages` is fetched over HTTPS. Its `github` source cloned over SSH, so on a machine with no GitHub SSH key, or github.com not in `known_hosts`, `syns@syns` failed to load. Installs that worked need nothing. If `syns@syns` failed to load, run `claude plugin marketplace update syns`, then `claude plugin uninstall syns@syns` and `claude plugin install syns@syns`.

## [0.6.0] — 2026-10-11

### Removed

- `plan-sharing`: no longer offered. `syns` now installs `syns-sync` and `syns-pages`. To remove an installed copy: `claude plugin uninstall plan-sharing@syns`.

## [0.5.0] — 2026-10-10

### Changed

- The marketplace is named `syns`. Added fresh, plugin ids are `<plugin>@syns`. Upgrading: see the README's *Upgrading from 0.4*.
- The hooks plugin is now `syns-sync` (was `syns`).

### Added

- `syns`: one install for everything. A plugin with no code that depends on `syns-sync`, `syns-pages` and `plan-sharing`.
- `syns-pages` (from `synsdev/syns-bb-plugin`, `hosts/claude`) and `unife-pages` (from `unifedev/unife-pages`), listed here so they come from the same place. Both follow their repository's `main`, which only receives reviewed releases.

## [0.4.0] — 2026-09-30

### Removed

- The syns-init skill. Setting up Syns is now https://syns.app/skill.md, which any agent reads with nothing installed.

## [0.3.1] — 2026-09-14

### Changed

- The finish hook sends the agent back once per turn, keyed on `stop_hook_active`, for a resolution. If the agent stops again in the same turn with the resolution unfinished, the hook reports it instead of blocking again, and the next prompt starts over. Before, an agent that declined a resolution was blocked on every stop, until the host gave up.

## [0.3.0] — 2026-09-13

### Changed

- `syns` plugin: `Stop` runs `syns sync --if-repo` instead of `syns push`. It brings in the repository head and publishes the whole folder; where the head moved, it prepares a resolution instead of refusing.
- Only a resolution continues Claude:
  - `Stop` exits `2` with the CLI's instruction.
  - `SessionStart` puts a pending resolution into Claude's context before new work.
- Synced, no changes and the no-repository skip print nothing. Every other failure is shown to the user with the CLI's own line, and Claude is not continued.
- Every publication carries published-by provenance: `SYNS_INTEGRATION=claude-code`, `SYNS_RUN` (the session id) and `SYNS_TRIGGER` (`start` or `finish`).
  - `SessionStart` writes the same defaults, with `SYNS_TRIGGER=agent`, to `CLAUDE_ENV_FILE`, so Claude's own `syns` commands carry them too.
  - Each value is a default only: one set in the environment wins.
- Both hooks remain single command lines in `hooks/hooks.json`. `SessionStart` now installs the CLI and pulls in one command, because Claude Code runs a group's hooks in parallel.

### Removed

- `SYNS_PUSH_MESSAGE`: `syns sync` takes no commit message.

### Requires

- Syns CLI 0.3.0 or newer.

## [0.2.1]

### Added

- `/syns-init` in the `syns` plugin: mines an existing project, proposes a repository through a digest-bound local HTML review, stages and compares it with matched read-only tasks, and adopts or privately publishes only separately approved operations. An explicit `owner/name` joins an existing repository.
- The skill's hosted and plugin distributions are generated from the same canonical source and carry verifiable package checksums.
- `plan-sharing` plugin: coordinates agents at plan time. On `ExitPlanMode`, when inside a Syns repo, it saves the
  approved plan to that repo's own `plans/<slug>.md`. If other agents' plans exist in that folder, it injects them as
  `additionalContext` and asks the running agent to compare and stop & report on conflict (same files, duplicate work,
  contradictions). Outside a Syns repo the plugin does nothing.

## [0.1.0] — 2026-05-25

First public release. One plugin, two hooks.

### Added

- `syns` plugin with `SessionStart` and `Stop` hooks that invoke `syns pull --if-repo` and `syns push --if-repo`.
  Outside a Syns repo every hook is a silent no-op; inside a Syns repo every Claude turn becomes one commit on the
  server.
- First-session bootstrap inlined in the `SessionStart` hook: if `syns` isn't on the user's `PATH`, runs
  `curl -fsSL https://install.syns.dev/install.sh | sh` to install it.
- Stop hook reads the commit message from `$SYNS_PUSH_MESSAGE` and falls back to `claude code session` when the variable
  is unset. Set the variable to customize.

### Known limitations

- macOS and Linux only. Windows users can install the CLI manually via Scoop; the hook commands themselves don't yet run
  under PowerShell.

[0.6.1]: https://github.com/synsdev/syns-claude-plugins/releases/tag/v0.6.1
[0.5.0]: https://github.com/synsdev/syns-claude-plugins/releases/tag/v0.5.0
[0.4.0]: https://github.com/synsdev/syns-claude-plugins/releases/tag/v0.4.0
[0.3.1]: https://github.com/synsdev/syns-claude-plugins/releases/tag/v0.3.1
[0.3.0]: https://github.com/synsdev/syns-claude-plugins/releases/tag/v0.3.0
[0.1.0]: https://github.com/synsdev/syns-claude-plugins/releases/tag/v0.1.0
