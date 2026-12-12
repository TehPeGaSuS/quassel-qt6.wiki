# Admin tools

Command line options of `quasselcore` that do one job on the configured database (SQLite or
PostgreSQL) and exit. Use the same `--configdir` as the running core:

```sh
quasselcore --configdir ~/.config/quassel-irc.org --list-users
```

| Option | What it does |
|---|---|
| `--list-users` | All users: id, name, login method |
| `--list-networks <user>` | A user's networks, connected or not, and their servers |
| `--add-user` | Add a user (interactive; upstream) |
| `--change-userpass <user>` | Change a password (interactive; upstream) |
| `--set-userpass <user>` | Set a password read from standard input, for scripts: `echo 'secret' \| quasselcore … --set-userpass bob` |
| `--rename-user <user> --new-name <name>` | Rename a user |
| `--del-user <user> [--yes]` | Delete a user with all networks, identities and logs. Asks you to type the name again unless `--yes`. |
| `--db-stats` | Users, networks, chats and messages, plus the 20 largest chats |
| `--purge-now` | Run [backlog retention](Core-Options) once, now. Needs `--backlog-retention`. |
| `--export-logs <user> [--export-dir <dir>]` | Write the user's logs as text files |

**Stop the core** before `--del-user` and `--rename-user`; a running core keeps that user's session open.

## Log export

```sh
quasselcore --configdir ~/.config/quassel-irc.org --export-logs pegasus --export-dir ~/quassel-logs
```

Writes one file per chat, `<network>/<chat>.log`, oldest first, in local time, with IRC formatting
codes removed:

```
[2026-12-12 21:10:54] <@IdleGame> RAID: Abyssal Warlord is at 48% HP!
[2026-12-12 21:11:02] * PeGaSuS waves
[2026-12-12 21:11:05] -NickServ- You are now identified.
[2026-12-12 21:12:00] --> nuke (nuke!n@host) joined
```

Status buffers are written as `_status.log`; chats without messages are skipped.

## Note on environment configuration

When the core is configured through `QUASSEL_CONFIG_FROM_ENVIRONMENT` instead of `quasselcore.conf`,
these options (and upstream's `--add-user`) don't run; the core starts normally instead.
