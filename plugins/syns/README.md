# `syns` plugin

The one to install:

```sh
claude plugin install syns --marketplace synsdev/syns-claude-plugins
```

It installs and enables [`syns-sync`](../syns-sync), which can also be installed alone: it installs the Syns CLI if
it is missing, pulls on session start and syncs on every Stop.

Uninstalling `syns` leaves `syns-sync` installed; `claude plugin prune` removes it.
