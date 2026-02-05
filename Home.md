# HaxEdit Wiki

HaxEdit is a modern, pure Swift reimplementation of the classic `hexedit` terminal editor.

This wiki documents usage, key bindings, architecture, and development workflows for the current codebase.

## Quick links

- [[Installation and Build]]
- [[Usage and Options]]
- [[Key Bindings]]
- [[Editing and Search]]
- [[Architecture]]
- [[Development and Testing]]
- [[Contributing]]
- [[License and History]]

## What HaxEdit does

- Views files in synchronized hex and ASCII panes.
- Supports in-place editing in hex or ASCII mode.
- Supports search (forward/backward) and goto by offset/sector.
- Supports region selection, copy/yank, fill, truncate, and undo of pending edits.
- Handles terminal resize and mouse selection in modern terminals.

## Current implementation notes

- Language: Swift (SwiftPM project).
- Binary target: `HaxEdit` (installed as `haxedit`).
- Terminal model: raw mode + ANSI renderer + key parser.
- License: GPL (inherited from original `hexedit`).
