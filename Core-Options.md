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

## Log exports

Users can have the core build log exports in the background and download them from the client
(**File → Log Exports...**, or right-click a chat/network → **Export Log(s)...**).

| Option | Environment | What it does |
|---|---|---|
| `--disable-log-export` | `QUASSEL_DISABLE_LOG_EXPORT=1` | Don't let users build exports. |
| `--log-export-keep-days <days>` | `QUASSEL_LOG_EXPORT_KEEP_DAYS` | Delete finished exports after this many days (default 7). |
| `--log-export-max-mb <MB>` | `QUASSEL_LOG_EXPORT_MAX_MB` | Space each user's exports may use (default 2048). |

* Exports are kept in `<configdir>/exports/<user id>/` as `.tar.gz` files with one plain-text `.log`
  per chat, in the same format as `--export-logs`.
* One export runs at a time per user, in its own low-priority thread, so IRC isn't slowed down.
* An export interrupted by a core restart is marked as failed and its partial file removed.

## Avatar uploads

`--avatar-dir` and `--avatar-url`: see **[Avatars](Avatars)**, including the web server setup.

## Per-user IP addresses

`--upstream-user-ip`, `--upstream-ipv6-only` and `--upstream-ipv4-users`: see **[Per-user IP addresses](Per-User-IP)**, including the host setup.

## Unchanged upstream options

Everything else (`--listen`, `--port`, `--require-ssl`, `--ident-daemon`, `--select-backend`, …) works
as in upstream Quassel; see `quasselcore --help`.
