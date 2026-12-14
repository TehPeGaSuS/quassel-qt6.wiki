# Building

## Dependencies (Debian/Ubuntu)

Tested on Ubuntu 26.04:

```sh
sudo apt install build-essential cmake ninja-build git \
  qt6-base-dev qt6-tools-dev qt6-l10n-tools qt6-5compat-dev \
  qt6-multimedia-dev qt6-svg-dev libqt6sql6-sqlite libqt6sql6-psql \
  libqca-qt6-dev libqca-qt6-plugins libkf6sonnet-dev \
  libldap-dev libboost-dev zlib1g-dev libssl-dev
```

* `libqt6sql6-psql`: only for a core using PostgreSQL.
* `libkf6sonnet-dev`: spell checking, client only.
* `libqca-qt6-dev`: Blowfish/DH1080 channel encryption, optional.

> [!NOTE]
> The core finds its database drivers at runtime: without `libqt6sql6-sqlite`
> or `libqt6sql6-psql` installed it simply won't offer that database at setup
> (no error).

## Building

```sh
git clone --recurse-submodules https://github.com/TehPeGaSuS/quassel-qt6.git
cd quassel-qt6
./build-client.sh [install-folder]   # client only
./build-core.sh   [install-folder]   # core only
```

* The install folder defaults to `~/.local`, binaries in `~/.local/bin`. No root needed.
* `sudo` is used for the install step only when the folder isn't writable, e.g. `/opt/quassel-qt6`.
* Each script uses its own build folder (`client-build/`, `core-build/`), so their options never mix.
* The scripts fetch the translations submodule (`po/`) if it's missing and use Ninja when installed.
* `build-client.sh` adds a menu entry, *Quassel IRC (Qt 6)*, pointing at the new binary, so a distro
  Qt 5 client isn't started by mistake.
* `build-core.sh` prints the command line and a systemd `ExecStart=` line at the end.

KDE Frameworks integration (`WITH_KDE`) and WebEngine link previews are off; neither is needed.

## Updating

```sh
cd quassel-qt6
git pull
./build-core.sh          # and/or ./build-client.sh
systemctl --user restart quasselcore   # if the core runs as a service
```

Only what changed is rebuilt. Changes to headers every part of Quassel includes can still mean a
near-full rebuild (10+ minutes).

## Building by hand

The scripts only wrap CMake. The core, for example:

```sh
cmake -B build-core -G Ninja -DCMAKE_BUILD_TYPE=RelWithDebInfo \
  -DWANT_CORE=ON -DWANT_QTCLIENT=OFF -DWANT_MONO=OFF -DWITH_WEBENGINE=OFF \
  -DCMAKE_INSTALL_PREFIX=$HOME/.local
cmake --build build-core
cmake --install build-core
```

Without `-DCMAKE_BUILD_TYPE` Quassel builds a Debug build; without the `WANT_*`/`WITH_WEBENGINE`
options it tries to build everything and fails if WebEngine isn't installed.
