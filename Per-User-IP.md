# Per-user IP addresses

On a core with several users, each user can connect to IRC from their **own IP address**. An IRC
network that has to ban one user then bans only that user, not your whole core. This works like
soju's `upstream-user-ip`.

You can also make the core **IPv6 only** for IRC connections, with exceptions for trusted users.

## Core options

| Option | Environment | What it does |
|---|---|---|
| `--upstream-user-ip <cidr>[,<cidr>]` | `QUASSEL_UPSTREAM_USER_IP` | One IPv6 and/or one IPv4 range. User N connects from **range start + N + 1**: user 1 from `…::2`, user 2 from `…::3` and so on (the first address is left for the host). |
| `--upstream-ipv6-only` | `QUASSEL_UPSTREAM_IPV6_ONLY=1` | Users may only connect to IRC servers over IPv6. A server without an IPv6 address fails with a message in the network's status buffer. |
| `--upstream-ipv4-users <user>[,...]` | `QUASSEL_UPSTREAM_IPV4_USERS` | Core users (login names) exempt from `--upstream-ipv6-only` and allowed to use proxies. Quassel has no "admin" role; this list is it. |

With any of these set, users who aren't on the `--upstream-ipv4-users` list **can't use per-network
proxies** (SOCKS/HTTP): a proxy would hide their own address from the IRC server, so bans wouldn't
follow them. The connection fails with a message telling them to turn the proxy off.

The core logs the active setup at startup:

```
[Info ] Per-user IPv6 addresses from 2001:db8:1234:5678::/96
[Info ] IRC connections are IPv6 only, except for alice
```

Use `--list-users` to see each user's ID, and so their address.

## Setting up the host (Linux)

The core binds to addresses that aren't configured on any network interface, so the host needs
two things. In the examples, `2001:db8:1234:5678::/96` stands for your range.

1. **Your provider or router must route the range to this host.** A typical VPS gets a /64, so any
   smaller range inside it works.

2. **Allow binding to addresses that aren't configured on an interface:**

   ```
   # /etc/sysctl.d/nonlocal-bind.conf
   net.ipv6.ip_nonlocal_bind = 1
   ```

   Apply it now with `sudo sysctl --system`. For an IPv4 range, also add `net.ipv4.ip_nonlocal_bind = 1`.

3. **Treat the whole range as local**, so replies to those addresses reach the core. This
   systemd unit adds the route at boot:

   ```
   # /etc/systemd/system/local-route.service
   [Unit]
   Description=Local route for per-user IPv6 pool
   After=network-online.target
   Wants=network-online.target

   [Service]
   Type=oneshot
   ExecStart=/sbin/ip route add local 2001:db8:1234:5678::/96 dev lo
   RemainAfterExit=yes

   [Install]
   WantedBy=multi-user.target
   ```

   ```
   sudo systemctl daemon-reload
   sudo systemctl enable --now local-route.service
   ```

4. **Check it works** before starting the core, with an address from the range:

   ```
   curl -6 --interface 2001:db8:1234:5678::42 https://ifconfig.co
   ```

   It should print `2001:db8:1234:5678::42`.

5. **Start the core with the option**, e.g. in its systemd unit:

   ```
   ExecStart=%h/.local/bin/quasselcore --configdir %h/.config/quassel-irc.org --port 4242 --upstream-user-ip 2001:db8:1234:5678::/96 --upstream-ipv6-only --upstream-ipv4-users alice
   ```

6. **Check on IRC:** `/whois yournick` shows the address you connect from (if the network shows
   it to you).

## When it fails

Problems show up in the network's status buffer, and the core retries as usual:

* **"Can't use this user's address …"**: the host can't bind it. Check steps 2 and 3.
* **"… has no IPv6 address, and this core only allows IPv6 connections"**: the server is IPv4
  only. Use another server of that network, or add the user to `--upstream-ipv4-users`.
* **"This core doesn't allow proxies …"**: turn off the proxy in the network's server settings.
* **"… doesn't fit in the --upstream-user-ip range"**: the range is too small for the user IDs on
  this core. Use a bigger range.
