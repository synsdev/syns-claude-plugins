# syns-claude-plugins

A [Claude Code](https://docs.claude.com/en/docs/claude-code) plugin marketplace for
the [Syns](https://syns.dev) multi-agent development platform.

## What's in here

| Plugin | Description |
|:--|:--|
| [`syns`](./plugins/syns) | Installs the Syns CLI if it is missing; pulls on session start and syncs on every Stop. |

## Install

One command, from nothing:

```sh
claude plugin install syns --marketplace synsdev/syns-claude-plugins
```

## Development

```bash
node --test "test/*.test.mjs"
```

The tests run each hook line from `plugins/syns/hooks/hooks.json` through every POSIX shell on the machine against a stand-in `syns`.

## License

MIT. See [LICENSE](./LICENSE).
