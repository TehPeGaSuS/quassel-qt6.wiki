# Differences from upstream

Compared to Quassel 0.14 / master. **Core** changes need the core of this fork, **client** changes
the client, **both** need both (negotiated with feature flags, off otherwise).

## Qt 6

* Builds and runs on Qt 6 (from [quassel/quassel#631](https://github.com/quassel/quassel/pull/631)).
* Fixes for things the port broke: saving a network with "Use Custom Encodings" off (SQL error;
  **core**), crash when applying *Settings → Chat Lists* (**client**), topic bar showing colour codes
  and emoji as `?` (**client**), missing toolbar text labels (**client**), translations not built,
  networks not reconnecting after a core restart (**core**), stricter pattern matching in a few places.

## IRC and IRCv3 (core)

* **STS**: a server's TLS policy is honoured; plaintext connections are upgraded and remembered.
* **Standard replies** (`FAIL`/`WARN`/`NOTE`) are shown as readable messages; `standard-replies` is requested.
* **SASL SCRAM-SHA-256** when the server offers it (the password never leaves the core), falling back to
  PLAIN. PLAIN handles non-Latin characters.
* **History gap fill**: after downtime the core asks servers with `draft/chathistory` for missed
  messages on rejoin (UnrealIRCd: channels with `+H`).
* **MONITOR**: query partners are watched; their online state is kept current and changes are noted in the query.
* **echo-message**: your messages appear as the server accepted them.
* UnrealIRCd's hidden-oper `!` WHO flag is no longer mistaken for a channel prefix.

## Storage and administration (core)

* [Backlog retention and empty private chat cleanup](Core-Options).
* [Admin tools](Admin-Tools): users, statistics, log export, one-off purge.

## Synced to every client (both)

* **Mute** a chat: no notifications, no unread state; stored in the core.
* **Per-chat filters** ("hide joins/parts…"), the default filter and where notices/errors are shown
  are stored in the core. Existing local filters are uploaded on first connection.

## Desktop client

* Timestamp and nick columns size themselves, with an optional nick length limit
  (*Settings → Interface → Chat View*); long nicks keep their `<>` brackets when faded.
* "Sort alphabetically" no longer drifts out of order.
* *Mark as Read* for chats, networks, and everything (*View → Mark All Chats as Read*).
* Redirected notices are no longer shown twice in the current chat (an upstream bug).
* Colour emoji (thanks to Qt 6).
* [Themes](Themes).
