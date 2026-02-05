# Key Bindings

This page combines the man page and the current `KeyDispatcher` mapping.

## Movement

- Arrow keys: move cursor.
- `Ctrl+F/B/N/P`: move right/left/down/up.
- `Alt+Arrow`: jump by block/line increments.
- `Home`, `Ctrl+A`: beginning of line.
- `End`, `Ctrl+E`: end of line.
- `PageUp`, `Alt+V`, `F5`: page up (backward in file).
- `PageDown`, `Ctrl+V`, `F6`: page down (forward in file).
- `<`, `Alt+<`: beginning of file.
- `>`, `Alt+>`: end of file.
- `Alt+L`: recenter.

## Mode and editing

- `Tab`, `Ctrl+T`: toggle hex/ASCII pane.
- Printable chars: edit current byte (hex pane accepts hex digits only).
- `Backspace`: delete previous byte.
- `Ctrl+Alt+H`: delete previous block.
- `Alt+Q`: quoted insert.

## Search and navigation

- `/`, `Ctrl+S`: search forward.
- `Ctrl+R`: search backward.
- `Enter`: goto position (or goto sector in sector mode).
- `Ctrl+G`, `F4`: goto position.

## File and session

- `Ctrl+W`, `F2`: save.
- `Ctrl+O`, `F3`: open another file.
- `Ctrl+L`: redraw.
- `Ctrl+Z`: suspend.
- `Ctrl+Q`: quit immediately.
- `Ctrl+X`, `F10`: save/quit prompt.
- `F1`, `Alt+H`: help.

## Mark, copy, paste

- `Ctrl+Space`, `F9`, `v`: set mark.
- `Ctrl+D`, `Alt+W`, `F7`, `y`: copy region.
- `Ctrl+C` / `Ctrl+Shift+C`: copy selection to system clipboard (OSC 52).
- `Ctrl+Y`, `Insert`, `F8`, `p`: yank/paste.
- `Alt+Y`, `F11`: yank to file.
- `Alt+I`, `F12`: fill selection with string (hex or ASCII).
- `Alt+T`: truncate at cursor.

## Undo

- `Ctrl+U`, `Ctrl+_`: discard all pending edits.
