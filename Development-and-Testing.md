# Development and Testing

## Project layout

- `Sources/HaxEdit`: application source.
- `Tests/HaxEditTests`: unit and fuzz-style tests.
- `haxedit.1`: man page.
- `Makefile`: build/test/install tasks.

## Common commands

```bash
swift build
swift build -c release
swift test
make
make test
```

## Test coverage areas

Current tests include:

- Input parsing and key decoding.
- Cursor navigation and viewport behavior.
- Selection behavior.
- Search behavior.
- Edit tracker behavior.
- Layout and state operations.

## Implementation conventions

- Central state lives in `EditorState`.
- Input is parsed to semantic events before command dispatch.
- Screen updates are full-frame render strings for deterministic output.
