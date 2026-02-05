# Editing and Search

## Edit model

HaxEdit keeps pending changes in an in-memory edit tracker and overlays them on file reads.

- Edits are staged until save.
- Saving writes the edit pages to disk.
- Undo (`Ctrl+U` / `Ctrl+_`) discards pending edits.

## Hex vs ASCII editing

- Hex pane edits nibbles (`high` then `low`).
- ASCII pane writes raw byte values for typed characters.
- In read-only mode, edits are rejected and a message is shown.

## Selection and clipboard

- Selection is tracked by min/max file offsets.
- Copying large selections is limited to 1 MiB (`biggestCopying`).
- Internal clipboard supports yank and file output.
- System clipboard copy uses OSC 52 (terminal-dependent).

## Search

- Supports forward and backward search.
- Input can be interpreted as hex-string or ASCII text.
- Search uses chunked file reading (`blockSearchSize = 4096`) and checks for cancellation.
