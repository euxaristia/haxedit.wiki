# Architecture

## High-level flow

1. Parse CLI args into `EditorState` settings.
2. Initialize terminal and input parser.
3. Open file (or prompt for one).
4. Enter raw mode.
5. Render loop:
   - draw via `Display.render`
   - read input via `InputParser`
   - map key to action via `KeyDispatcher`
   - execute action via `Commands.execute`

## Core components

- `main.swift`: startup, argument parsing, event loop.
- `EditorState`: central mutable state for file, cursor, layout, selection, clipboard, edits.
- `HaxFileHandle`: file I/O abstraction with read-only handling.
- `EditTracker`: sparse page-based staged writes.
- `Display` + `ANSIRenderer`: screen composition and ANSI formatting.
- `InputParser`: byte-stream to semantic `KeyEvent` parser.
- `KeyDispatcher`: key mapping table.
- `Commands`: semantic operations (save/search/goto/copy/etc.).

## Layout model

- `DisplayMode.bySector`: fixed geometry (`blocSize=8`, `lineLength=16`).
- `DisplayMode.maximized`: auto-fit based on terminal width.
- Viewport page size = `lineLength * (rows - 1)` in maximized mode.

## Platform notes

- Uses `Glibc`/`Darwin` shims for portability.
- Handles `SIGWINCH` through a self-pipe and poll loop.
- Enables mouse tracking and Kitty keyboard protocol in raw mode.
