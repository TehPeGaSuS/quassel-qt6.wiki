# Avatars

On networks that support IRCv3 metadata, people can have a picture. Each identity has an **avatar
link**; the core sets it on every network that uses the identity, when it connects and whenever the
link changes. Emptying it takes the picture away again.

* The link can have at most 300 characters and has to start with `https://` or `http://`.
* `{size}` in a link is allowed; other clients fill in the size they want.
* Everyone on the network can see the link.

Right now the field is in the web client. The desktop client and QuasselPocket don't have it yet.

## Letting users upload pictures

Without further setup, users need a picture that is already on the web somewhere. With two options,
the core takes uploads and your web server shows them:

| Option | Environment | What it does |
|---|---|---|
| `--avatar-dir <folder>` | `QUASSEL_AVATAR_DIR` | Where the core stores the pictures. It must exist, and the core must be able to write to it. |
| `--avatar-url <url>` | `QUASSEL_AVATAR_URL` | The public address of that folder. |

Both are needed, and the core doesn't start when one of them is wrong.

```sh
sudo install -d -o quassel -g quassel -m 755 /var/lib/quassel-avatars
```

Use the user your core runs as instead of `quassel`. The web server's user has to be able to enter
every folder on the way there, so a folder in somebody's home usually doesn't work.

```ini
# systemd unit of the core
Environment=QUASSEL_AVATAR_DIR=/var/lib/quassel-avatars
Environment=QUASSEL_AVATAR_URL=https://irc.example.org/qavatars/
```

Then add one of these to the website:

**Apache** (needs `mod_headers`)

```apache
Alias /qavatars/ /var/lib/quassel-avatars/
<Directory /var/lib/quassel-avatars>
    Options None
    AllowOverride None
    Require all granted
    Header always set X-Content-Type-Options nosniff
</Directory>
```

If the site sends everything to a proxy, add `ProxyPass /qavatars/ !` above the other `ProxyPass` lines.

**nginx**

```nginx
location /qavatars/ {
    alias /var/lib/quassel-avatars/;
    add_header X-Content-Type-Options nosniff;
}
```

**Caddy**

```caddy
handle_path /qavatars/* {
    root * /var/lib/quassel-avatars
    header X-Content-Type-Options nosniff
    file_server
}
```

### Good to know

* Everyone on IRC sees the address of the pictures. Use a separate name, such as
  `avatars.example.org`, if you don't want them to see where your core is.
* The core only takes PNG files of at most 512 × 512 pixels and 512 KB, and stores nothing but the
  picture itself. Clients make pictures smaller before uploading.
* Files have random names. A new picture gets a new name, and the old file is deleted once no
  identity of that user uses it. Uploads that were never saved are deleted the next time that user
  saves an identity or uploads something, if they are more than an hour old.
* `--del-user` deletes the user's pictures too, when it's run with the same two options.
* Don't change `--avatar-url` without need: links that were already set keep the old address.
