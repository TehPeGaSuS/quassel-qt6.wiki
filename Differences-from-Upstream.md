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
* **Bot badge** (IRCv3 bot mode): bots get a small `BOT` label after their nick in the nick list and a "Bot" row in nick and query tooltips. Detected from WHO (also for people who join later) and from the `bot` message tag when it isn't stripped by a bouncer; stored as the server's `BOT=` user mode, so no protocol change: older clients just show the mode letter.
* **Avatars** (IRCv3 metadata, key `avatar`): a small round picture before the nick in the chat view; hover over it for a bigger one. The core subscribes with `METADATA * SUB avatar` and asks once (`METADATA nick GET avatar`) for people who talk before it knows theirs, so it also works behind ZNC, which doesn't pass the `draft/metadata` capability on. The URL is stored with each message in the existing avatar field (no database change). Off by default, like link previews: the pictures are fetched straight from the address each person set, which shows your IP to that server. Turn it on in Settings → Interface → Chat View.
  The core also syncs each user's avatar to clients that support it (feature `UserAvatars`), so mobile clients like QuasselPocket can show it in the user list.
  Each identity has its own avatar link, which the core sets on networks that support it, and users can upload pictures if the admin allows it: see [Avatars](Avatars).
* **Pin to top**: right-click a channel or private chat → Pin to top. Pinned chats stay at the top of their network in the chat list. The pin is kept in the core's synced settings, so it follows you to every client (QuasselPocket included).
* **WeeChat-style chat lines**: consecutive messages from the same sender show the nick only once, with a `├`/`└` connector on the following lines (a group's avatar is two lines tall), and a thin line separates nicks from messages. Both can be turned off in Settings → Interface → Chat View.
* **Per-user IP addresses** (core): each user connects to IRC from their own address in a routed range, like soju's `upstream-user-ip`, plus an optional IPv6-only mode with exempt users. See [Per-user IP addresses](Per-User-IP).
* File upload errors are shown in a popup.
* What you send is never stuck behind the core's own requests: after connecting, the core's automatic MODE, WHO, avatar and history lookups wait in a separate queue and go out only when you're not sending. Flood protection is unchanged.
* **MONITOR** (online/offline notifications), on servers that support it. Nothing is watched automatically: you choose who.
  * Right-click a nick → **Monitor → Watch Online Status**; right-click a network → **Monitor** → Show Watch List, Add Nick…, Remove Nick…, Clear All…
  * Or type `/monitor +nick[,nick]`, `/monitor -nick`, `/monitor` (show the list with who's online), `/monitor clear`.
  * The watch list is stored in the core per network and shared by all your clients; the core sends it again after every reconnect.
  * "nick is online/offline" appears in the query if you have one open, otherwise in the status buffer. Reconnecting doesn't repeat them.
* **echo-message**: your messages appear as the server accepted them.
* **Capabilities announced later** (`CAP NEW`, e.g. by ZNC once it reaches the server) are requested on their own, one request at a time, instead of restarting the negotiation; an unanswered request is given up after 30 seconds.
* UnrealIRCd's hidden-oper `!` WHO flag is no longer mistaken for a channel prefix.

## Storage and administration (core)

* [Backlog retention and empty private chat cleanup](Core-Options).
* [Admin tools](Admin-Tools): users, statistics, log export, one-off purge.

## Synced to every client (both)

* **Mute** a chat: no notifications, no unread state; stored in the core.
* **Per-chat filters** ("hide joins/parts…"), the default filter and where notices/errors are shown
  are stored in the core. Existing local filters are uploaded on first connection.
* **Show filtered messages for now** (client only, like WeeChat's `Alt+-`): the filter button on the
  topic bar, **View → Show Filtered Messages in This Chat** or `Alt+-` shows the hidden types in the
  current chat until toggled again or the client restarts. Not saved, not synced; QuasselPocket has the
  same button in the chat toolbar.
* **Log exports**, like IRCCloud's: the core builds a `.tar.gz` of your logs in the background (one chat,
  a network or everything, optionally a date range); you download it from any client through the normal
  connection, no extra port. **File → Log Exports...** or right-click a chat/network → **Export Log(s)...**.
  See [Core options](Core-Options#log-exports) for the admin limits.
* **Typing notifications** (IRCv3 `+typing`): "nick is typing…" above the input line, and others see
  when you type in channels and queries. Both can be turned off in *Settings → Interface → Input Widget*.
  Needs a server that allows the `typing` client tag (check `CLIENTTAGDENY` in its 005 lines).
* **Search History** (*View → Search History...*, <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F</kbd>): finds
  text in messages, actions and notices across the whole history stored on the core, in one chat, one
  network or everywhere, newest first. Double-click a match to open its chat. No database change: your
  database stays usable by a stock Quassel core.

## Desktop client

* Timestamp and nick columns size themselves, with an optional nick length limit
  (*Settings → Interface → Chat View*); long nicks keep their `<>` brackets when faded.
* "Sort alphabetically" no longer drifts out of order.
* *Mark as Read* for chats, networks, and everything (*View → Mark All Chats as Read*).
* No raw `%1` in WHOIS replies on English systems: upstream's out-of-date British English translation is no longer loaded.
* Redirected notices are no longer shown twice in the current chat (an upstream bug).
* Colour emoji (thanks to Qt 6).
* [Themes](Themes).
* **Link previews without WebEngine**: hovering a link shows a small card with the page title and
  description, or the image itself. Off by default (the site sees your IP address): *Settings → Interface →
  Chat View*. Downloads are size-limited and local network addresses are never fetched.
* **File uploads** to a file host: drop files on the input line, paste an image, or use the paperclip
  button; the link lands in the input line. Presets: catbox.moe, Litterbox (24 h), Uguu (3 h),
  plus *Custom* for any host that works with `curl -F file=@picture.png https://host/` (form field,
  extra fields, headers, plain or JSON reply). Off until you pick a host in *Settings → Interface → File
  Upload*, which also has a test button. Asks before uploading pasted or dropped files.
