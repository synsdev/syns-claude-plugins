# `syns` plugin

```sh
claude plugin install syns --marketplace synsdev/syns-claude-plugins
```

Two lifecycle hooks. The plugin ships no skill: how Syns works, and how to build pages for syns.dev, is `syns guide`, which any agent runs with the CLI alone.

| Surface | Action |
|:--|:--|
| `SessionStart` | Installs `syns` if it is missing, then `syns pull --if-repo` — brings the folder to the repository head without discarding local work. |
| `Stop` | `syns sync --if-repo` — brings in the head and publishes everything written in the folder. |

## What the hooks do with the result

Each hook is one command line in `hooks/hooks.json`, with no script behind it. It runs the command a person would run, and only turns the CLI's exit code into Claude Code's hook answer:

| `syns` exits | `SessionStart` | `Stop` |
|:--|:--|:--|
| `0`: synced, no changes, or not a Syns folder | in a Syns folder, one line naming `syns guide` goes into Claude's context; elsewhere nothing | nothing |
| `4`: resolution required | the CLI's instruction goes into Claude's context, asking it to finish the resolution before new work, then the line naming `syns guide` | exit `2`: Claude is sent back with the CLI's instruction |
| anything else: a credential or permission failure, an unreachable server, a validation failure, attention required | the CLI's own line, shown to you | the CLI's own line, shown to you (`ctrl+o`); Claude is not continued |

The instruction tells Claude what advanced, what is preserved and how to finish, and nothing publishes past a moved head until Claude runs `syns resolution continue`. Stop sends Claude back once per turn. If Claude stops again in the same turn with the resolution unfinished, the hook shows you the instruction instead of blocking again, and your next prompt starts over.

## Provenance

Every publication records who published it. The hooks set `SYNS_INTEGRATION=claude-code`, `SYNS_RUN` (the session id) and `SYNS_TRIGGER` (`start` or `finish`). `SessionStart` also writes the same defaults, with `SYNS_TRIGGER=agent`, to Claude Code's `CLAUDE_ENV_FILE`. As a result, a `syns` command Claude runs itself, such as `syns resolution continue`, carries them too.

Each of these values is only a default: a value you set in your environment always wins. `SYNS_TASK`, if you set it, is sent alongside them.

## Requirements

- Syns CLI 0.3.0 or newer (`syns --version`; `syns upgrade` updates it). The plugin installs the CLI only when it is missing, and never updates it. An older CLI answers `Stop` with `unrecognized subcommand 'sync'`.
- macOS and Linux. The hook lines are POSIX shell.
- The hooks find `syns` on your `PATH`, else where the installer puts it: `$SYNS_INSTALL_DIR/bin`, `$CARGO_HOME/bin` (or `~/.cargo/bin`), then `~/.local/bin`. So a session started from a shell opened before the install still pulls and syncs. Found there, `SessionStart` also puts that folder on the `PATH` of the commands Claude runs (`CLAUDE_ENV_FILE`), so `syns guide` runs there too.

## Behavior contract

- **Outside Syns repos: silent no-op.** No stdout, no stderr, exit 0.
- **A successful pull or sync prints nothing** but, in a Syns folder, one line naming `syns guide`, and only where the CLI has that command.
- **Only a resolution continues Claude.** Every other failure is shown to you and ends the turn normally.
- **Stop is per-turn.** Each turn publishes what the folder holds at that moment, edits from other writers included; a turn that changed nothing publishes nothing.
- **`SYNS_PUSH_MESSAGE` is no longer read.** `syns sync` takes no commit message.
