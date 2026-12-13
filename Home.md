# quassel-qt6

> [!WARNING]
> This is an **unofficial** fork of [Quassel IRC](https://github.com/quassel/quassel), and most of
> its changes were written with AI assistance (Claude). They're reviewed and tested by the maintainer
> on a daily-use setup, but not by the Quassel developers. Don't report problems with this fork to
> upstream Quassel, and back up your database before pointing this core at it.

Quassel running on **Qt 6**, based on the port in
[quassel/quassel#631](https://github.com/quassel/quassel/pull/631), with fixes and new features on
top: in the core (IRCv3, backlog retention, admin tools) and in the desktop client.

## Pages

* **[Building](Building)**: dependencies, the build scripts, updating
* **[Running the core](Running-the-Core)**: systemd unit, TLS certificate reload, moving from a Qt 5 core
* **[Core options](Core-Options)**: backlog retention, empty private chats
* **[Admin tools](Admin-Tools)**: managing users, statistics, log export from the command line
* **[Per-user IP addresses](Per-User-IP)**: each user connects from their own IPv6 address; IPv6-only cores
* **[Differences from upstream](Differences-from-Upstream)**: every fix and feature in this fork
* **[Themes](Themes)**: the included stylesheets

Clients and cores of this fork work with stock Quassel 0.14 clients and cores. Features that need
both sides are negotiated with feature flags and simply stay off when the other side doesn't have them.
