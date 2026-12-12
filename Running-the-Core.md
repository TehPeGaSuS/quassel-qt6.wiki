# Running the core

## As a systemd user service

No root needed. `~/.config/systemd/user/quasselcore.service`:

```ini
[Unit]
Description=Quassel IRC core (Qt 6)
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
ExecStart=%h/.local/bin/quasselcore --configdir %h/.config/quassel-irc.org --port 4242
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=5
TimeoutStopSec=30

[Install]
WantedBy=default.target
```

```sh
systemctl --user daemon-reload
systemctl --user enable --now quasselcore
loginctl enable-linger "$USER"     # keep it running while you're logged out
journalctl --user -u quasselcore -f
```

Add [core options](Core-Options) to `ExecStart=`. After editing the unit, run `daemon-reload` and restart.

## TLS certificate

The core reads `quasselCert.pem` (certificate and key in one file) from its config folder. A
self-signed one:

```sh
openssl req -x509 -nodes -days 3650 -newkey rsa:4096 \
  -keyout ~/.config/quassel-irc.org/quasselCert.pem \
  -out ~/.config/quassel-irc.org/quasselCert.pem -subj "/CN=$(hostname)"
chmod 600 ~/.config/quassel-irc.org/quasselCert.pem
```

**Renewals don't need a restart:** on `SIGHUP` (`systemctl --user reload quasselcore`) the core
reloads the certificate. New client connections use it; open ones keep the old one until they
reconnect. A certbot deploy hook can copy the new certificate into place and run the reload.

## Moving from a Qt 5 (0.14) core

The Qt 6 core uses the same database schema as 0.14, so it can take over an existing database.

1. **Back up the database.** PostgreSQL: `pg_dump -Fc <database> > before-qt6.dump`.
   SQLite: copy `quassel-storage.sqlite` while the core is stopped.
2. Stop the old core. Never run two cores on the same database.
3. Copy `quasselcore.conf` (database login) and `quasselCert.pem` into the new config folder.
   The distro package keeps them in `/var/lib/quassel`. Check the files' ownership.
4. Start the new core and watch the log: `PostgreSQL storage backend is ready. Schema version: …`.

The first connection may show networks as disconnected; connect them once and later restarts
reconnect them by themselves.

If you add `--backlog-retention`, remember it deletes old messages from whatever database the core
is pointed at. Try it on a copy first.

## Debugging IRC traffic

`--debug-irc --loglevel Debug` logs every raw IRC line in both directions. **It includes passwords**
(SASL, NickServ). Turn it off again when done, and never paste lines containing them.
