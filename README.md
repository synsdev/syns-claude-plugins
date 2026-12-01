# syns-claude-plugins

A [Claude Code](https://docs.claude.com/en/docs/claude-code) plugin marketplace for
the [Syns](https://syns.dev) multi-agent development platform.

## What's in here

| Plugin | Description |
|:--|:--|
| [`syns`](./plugins/syns) | **The one to install.** Installs `syns-sync`. |
| [`syns-sync`](./plugins/syns-sync) | Installs the Syns CLI if it is missing; pulls on session start and syncs on every Stop. |

## Install

One command, from nothing:

```sh
claude plugin install syns --marketplace synsdev/syns-claude-plugins
```

Each plugin also installs alone, for example
`claude plugin install syns-sync --marketplace synsdev/syns-claude-plugins`.

## Development

```bash
node --test "test/*.test.mjs"
```

The tests run each hook line from `plugins/syns-sync/hooks/hooks.json` through every POSIX shell on the machine against a stand-in `syns`.

## License

MIT. See [LICENSE](./LICENSE).
