# Installation and Build

## Requirements

- Swift 5.9+
- POSIX-like terminal environment (Linux/macOS)

## Build

```bash
swift build -c release
```

Or via Makefile:

```bash
make
```

`make` builds with `--static-swift-stdlib` and refuses to build as root.

## Run locally

```bash
.build/release/HaxEdit <filename>
```

## Install

System install (default prefix `/usr/local`):

```bash
make install
```

User-local install:

```bash
make local-install
```

## Uninstall

```bash
make uninstall
# or
make local-uninstall
```

## Man page

The project includes `haxedit.1` and installs it to:

- system: `${PREFIX}/share/man/man1/haxedit.1`
- local: `~/.local/share/man/man1/haxedit.1`
