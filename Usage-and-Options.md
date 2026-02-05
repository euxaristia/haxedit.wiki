# Usage and Options

## Command line

```bash
haxedit [options] filename
```

Usage string from source:

```text
haxedit [-s | --sector] [-m | --maximize] [-l<n> | --linelength <n>] [-r | --readonly] [--color] [-h | --help] filename
```

## Options

- `-s`, `--sector`: Fixed sector-style layout.
- `-m`, `--maximize`: Auto-fit layout to terminal size.
- `-l<n>`, `--linelength <n>`: Explicit bytes per line (`0..4096`).
- `-r`, `--readonly`: Open file read-only.
- `--color`: Enable byte-class color rendering.
- `-h`, `--help`: Show help.

## Startup behavior

- If no filename is provided, HaxEdit prompts for one.
- On open, it reads the visible page and renders both panes.
- Terminal resize (`SIGWINCH`) triggers display recomputation.

## Status line indicators

The status line includes file name, cursor position, size, and percent.

Modification/read-only marker:

- `%` read-only
- `*` unsaved edits
- `-` clean/writable
