# Core

The Lingmo session, system services and their helpers.

## Dependencies

lingmo-toolkit, the display client of lingmo-framework, libsystemd, ICU,
Fontconfig, Wayland development libraries and wayland-protocols (>= 1.39).
The screen recorder also needs FFmpeg, libva, libdrm, GBM and PipeWire; the
tests need GoogleTest.

The registry tools are built from `registry/`. `/system/bin/lingmo-registryd`
exports `org.lingmo.Registry` on the system D-Bus. The standalone
`/system/bin/lingmo-registry-ui` application is available from the desktop
application launcher, while `/system/bin/lingmo-registry` provides `list`,
`show`, `edit`, `replace` and `rollback` commands. Listing, reading and
modifying configuration files require PolicyKit authorization. File snapshots
for conflict detection and rollback are kept under `/var/lib/lingmo-registry`;
the most recent 32 transactions are retained and a successful rollback removes
its snapshot.

The CLI accepts paths relative to `/etc`; `edit` uses `VISUAL`, then `EDITOR`,
then `vi`. `replace` accepts a file path or `-` to read replacement bytes from
standard input.

The Registry window binds `Ctrl+S` to save, `Ctrl+R` to refresh, `Ctrl+Q` to
quit and `F1` for About; the global and in-window menus show the same
shortcuts.

To build its focused tests, configure Core with `-DBUILD_TESTING=ON` and run
`ctest --output-on-failure -R 'lingmo-registry|translations'` in the build
tree.

## Build

```shell
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX:PATH=/usr ..
make
```

## Install

```shell
sudo make install
```

Install `lingmo-aurora` and `lingmo-filemanager` as well, then select
`Lingmo (Wayland)` in the display manager.

## License

GPL-3.0-or-later; see [LICENSE](LICENSE).
