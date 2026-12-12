# Core options

These are global: they apply to every user on the core and are set by whoever runs it, on the
command line or as environment variables (e.g. `Environment=` in the systemd unit).

## Backlog retention

| Option | Environment | Default | What it does |
|---|---|---|---|
| `--backlog-retention <days>` | `QUASSEL_BACKLOG_RETENTION` | not set: keep everything | Delete messages older than this. `180` and `180d` both work. |
| `--backlog-keep-min <count>` | `QUASSEL_BACKLOG_KEEP_MIN` | `500` | Always keep this many of the newest messages in every chat, however old. |

* Runs 5 minutes after the core starts, then every 24 hours.
* Deletes in batches of 5,000 with short pauses, so a large first cleanup doesn't stall the core.
* After a run that deleted messages, sender entries (`nick!user@host`) no message uses any more are
  removed too.
* The log shows the settings at startup and `Backlog retention: deleted N messages older than D days`
  after each run.

> [!CAUTION]
> Deleted messages are gone. Take a database backup before the first run, and consider starting
> with a long period (e.g. `3650`) to watch a harmless run first.

To run it once right away instead of waiting, see `--purge-now` in [Admin tools](Admin-Tools).

## Empty private chats

| Option | Environment | What it does |
|---|---|---|
| `--delete-empty-pm` | `QUASSEL_DELETE_EMPTY_PM=1` | Once a day (first run 10 minutes after startup), delete private chats with no messages left. |

* Chats are removed the normal way, so they disappear from every connected client.
* A chat is kept while the other person is visible (e.g. shares a channel with you), so a query
  you've just opened doesn't vanish.
* With `--backlog-keep-min` above 0, retention never empties a chat, so this mostly removes queries
  that never had a message. Use `--backlog-keep-min 0` to let old queries empty out completely.

## Unchanged upstream options

Everything else (`--listen`, `--port`, `--require-ssl`, `--ident-daemon`, `--select-backend`, …) works
as in upstream Quassel; see `quasselcore --help`.
